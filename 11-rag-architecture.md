# RAG (Retrieval-Augmented Generation) Architecture

## 1. RAG Pipeline Overview

```mermaid
graph TB
    Query["User Query<br/>'What is leave policy?'"]
    
    subgraph Retrieval["RETRIEVAL PHASE"]
        Embed["1. Embed Query<br/>(Gemini Embeddings API)"]
        Search["2. Vector Search<br/>(pgvector IVFFLAT)"]
        Rerank["3. Re-rank Results<br/>(Semantic similarity)"]
    end
    
    subgraph Synthesis["SYNTHESIS PHASE"]
        BuildPrompt["4. Build Prompt<br/>(System + Context + Query)"]
        GenerateResponse["5. Generate Response<br/>(LLM)"]
        ValidateResponse["6. Validate & Format<br/>(Check hallucination)"]
    end
    
    Output["Final Response<br/>with Citations"]
    
    Query -->|"Text"| Embed
    Embed -->|"Vector (1536 dims)"| Search
    Search -->|"Top-5 Chunks"| Rerank
    Rerank -->|"Ranked Chunks<br/>(by relevance)"| BuildPrompt
    BuildPrompt -->|"Assembled Prompt"| GenerateResponse
    GenerateResponse -->|"Response Text"| ValidateResponse
    ValidateResponse -->|"Validated + Cited"| Output
    
    style Retrieval fill:#bbdefb
    style Synthesis fill:#e1bee7
    style Output fill:#c8e6c9
```

---

## 2. Retrieval Phase (Details)

### 2.1 Query Embedding

```python
class EmbeddingService:
    def __init__(self, provider: str, api_key: str):
        if provider == "gemini":
            self.client = genai.Client(api_key=api_key)
            self.model = "models/embedding-001"  # Or newer model
        elif provider == "openai":
            self.client = openai.Client(api_key=api_key)
            self.model = "text-embedding-3-small"
    
    async def embed_query(self, query: str) -> List[float]:
        """Embed user query into 1536-dimensional vector"""
        
        # Normalize query
        query = query.strip().lower()
        
        # For Gemini:
        response = await self.client.embed_content(
            model=self.model,
            content=query
        )
        
        return response.embedding  # List[float, length=1536]
    
    async def embed_documents(self, texts: List[str]) -> List[List[float]]:
        """Batch embed documents"""
        
        # Gemini supports batch embedding
        embeddings = []
        for text in texts:
            embedding = await self.embed_query(text)
            embeddings.append(embedding)
        
        return embeddings
```

**Why Vector Search?**

| Search Type | Finds | Pros | Cons |
|------------|-------|------|------|
| **Keyword** (BM25) | Exact/partial word matches | Fast, simple, deterministic | Misses synonyms, semantic meaning |
| **Vector** (Semantic) | Similar meaning vectors | Understands synonyms, context | Slower, requires embedding model |
| **Hybrid** | Combines both | Best of both worlds | More complex |

**Example:**
```
Query: "How much vacation can I take?"
BM25 search: "MISS" (keyword "vacation" might not match "annual leave")
Vector search: "HIT" (semantically similar to leave policy docs)
```

For HR domain: **Vector search essential** due to policy terminology variations.

### 2.2 Vector Search (pgvector with IVFFLAT)

```python
class VectorSearchService:
    def __init__(self, db_pool):
        self.pool = db_pool
    
    async def search_similar_chunks(
        self, 
        embedding: List[float],
        k: int = 5,
        similarity_threshold: float = 0.6
    ) -> List[Dict]:
        """Search for k most similar document chunks"""
        
        async with self.pool.acquire() as conn:
            # Convert list to pgvector format
            query_vector = f"[{','.join(map(str, embedding))}]"
            
            # Cosine distance operator: <->
            # Returns 1 - cosine_similarity
            results = await conn.fetch("""
                SELECT 
                    e.embedding_id,
                    dc.chunk_id,
                    dc.document_id,
                    dc.text_content,
                    d.title,
                    d.category,
                    (1 - (e.embedding <-> %s::vector)) as similarity,
                    dc.metadata
                FROM embeddings e
                JOIN document_chunks dc ON e.chunk_id = dc.chunk_id
                JOIN documents d ON dc.document_id = d.document_id
                WHERE d.archived_at IS NULL  -- Exclude archived
                  AND (1 - (e.embedding <-> %s::vector)) > %s
                ORDER BY e.embedding <-> %s::vector  -- Sort by distance
                LIMIT %s
            """, query_vector, query_vector, similarity_threshold, query_vector, k)
            
            return results
```

**IVFFLAT Index Explanation:**
- **IVF** (Inverted File): Partition vectors into clusters
- **FLAT**: Store original vectors in each partition
- **Benefit**: Fast approximate nearest neighbor search
- **Trade-off**: Slightly less accurate than exact search, but 100x faster

**Index Creation (SQL):**
```sql
CREATE INDEX idx_embedding_ivfflat 
ON embeddings 
USING ivfflat (embedding vector_cosine_ops)
WITH (lists = 100);  -- Number of clusters; tune based on data size
```

**Tuning IVFFLAT for 50K embeddings (Phase 1):**
```
Rule of thumb: lists = sqrt(total_vectors)
50K vectors → lists = ~223 ≈ 200-256

CREATE INDEX idx_embedding_ivfflat 
ON embeddings 
USING ivfflat (embedding vector_cosine_ops)
WITH (lists = 256, probes = 32);

# probes: How many clusters to search
# Higher probes = better accuracy but slower
# Start with probes = sqrt(lists) = 16
# Tune based on latency vs accuracy tradeoff
```

### 2.3 Re-ranking (Optional Second Pass)

```python
class RerankingService:
    """Cross-encoder re-ranking for better accuracy
    
    Rationale: Initial retrieval might return 5 chunks.
    Re-ranker re-scores them using a cross-encoder model
    that sees both query and chunk together (more accurate).
    
    Trade-off: Takes extra 200-300ms, improves MRR by 5-10%
    MVP Decision: Skip for speed; add in Phase 2 if needed
    """
    
    async def rerank(
        self,
        query: str,
        chunks: List[Dict],
        top_k: int = 3
    ) -> List[Dict]:
        """Re-rank chunks using cross-encoder"""
        
        # In Phase 2, could use:
        # - Cohere Rerank API
        # - Jina Rerank
        # - Local model (but adds latency)
        
        # For now, just sort by retriever score
        return sorted(chunks, key=lambda x: x['similarity'], reverse=True)[:top_k]
```

**When to Add Re-ranking:**
- If MRR (Mean Reciprocal Rank) < 0.8 in testing
- If hallucination rate increases (wrong chunks ranked high)
- If budget allows (Cohere Rerank: $0.02 per 1000 requests)

---

## 3. Synthesis Phase (Details)

### 3.1 Prompt Construction

```python
class PromptBuilder:
    def build_rag_prompt(
        self,
        system_prompt: str,
        retrieved_chunks: List[Dict],
        user_query: str,
        conversation_history: Optional[List[Dict]] = None
    ) -> List[Dict]:
        """Build multi-turn prompt with RAG context"""
        
        # Format retrieved chunks as context
        context_chunks = []
        for i, chunk in enumerate(retrieved_chunks[:5], 1):
            context_chunks.append(
                f"[SOURCE_{i}]\n"
                f"Title: {chunk['title']}\n"
                f"Content: {chunk['text_content']}\n"
            )
        
        context_str = "\n---\n".join(context_chunks)
        
        # Build user message
        user_content = (
            f"Based on the following company documents:\n\n"
            f"{context_str}\n\n"
            f"---\n\n"
            f"Answer the following question based ONLY on the above documents:\n"
            f"Question: {user_query}\n\n"
            f"If you cannot answer based on the documents, say 'I don't have that information'."
        )
        
        # Build messages array
        messages = [
            {"role": "system", "content": system_prompt},
        ]
        
        # Add conversation history if follow-up
        if conversation_history:
            for msg in conversation_history[-3:]:  # Last 3 turns
                messages.append({
                    "role": msg["sender"],  # "user" or "assistant"
                    "content": msg["content"]
                })
        
        # Add current user message
        messages.append({"role": "user", "content": user_content})
        
        return messages
```

### 3.2 LLM Generation with Streaming

```python
async def generate_response_streaming(
    llm_provider: LLMProvider,
    messages: List[Dict],
    user_id: str
):
    """Generate response with streaming for reduced latency perception"""
    
    # Stream to user in real-time (WhatsApp can show "typing...")
    response_buffer = ""
    token_count = 0
    
    async for chunk in llm_provider.stream_generate(messages):
        # Chunk: {"text": "some text", "tokens": 5}
        response_buffer += chunk.text
        token_count += chunk.tokens
        
        # Send partial response to WhatsApp (optional)
        # This makes it feel faster even if total time is same
        if len(response_buffer) > 100:
            await send_to_whatsapp(user_id, response_buffer)
            response_buffer = ""
    
    # Send final chunk if any
    if response_buffer:
        await send_to_whatsapp(user_id, response_buffer)
    
    return {
        "text": response_buffer,
        "tokens": token_count
    }
```

**Streaming Benefits:**
- Latency perception: User sees response starting within 500ms
- Actual time: Same, but feels faster
- Resource: Streaming doesn't reduce token cost, just distribution

### 3.3 Response Validation

```python
class ResponseValidator:
    async def validate_response(
        self,
        response_text: str,
        retrieved_chunks: List[Dict],
        query: str
    ) -> Dict:
        """Validate response quality before returning to user"""
        
        # Check 1: Citations present?
        source_pattern = r'\[SOURCE_\d+\]'
        citations = re.findall(source_pattern, response_text)
        has_citations = len(citations) > 0
        
        # Check 2: Semantic similarity to context
        response_embedding = await embedding_service.embed_query(response_text)
        chunk_embeddings = [
            await embedding_service.embed_query(c['text_content'])
            for c in retrieved_chunks[:3]
        ]
        
        max_similarity = max([
            cosine_similarity(response_embedding, c)
            for c in chunk_embeddings
        ])
        
        # Check 3: Length reasonable?
        word_count = len(response_text.split())
        length_ok = 50 <= word_count <= 500
        
        # Check 4: Confidence score
        confidence = (
            (0.3 if has_citations else 0) +
            (0.4 * max_similarity) +
            (0.3 if length_ok else 0.15)
        )
        
        return {
            "confidence": confidence,
            "has_citations": has_citations,
            "semantic_similarity": max_similarity,
            "length_ok": length_ok,
            "quality": "high" if confidence > 0.8 else "medium" if confidence > 0.6 else "low"
        }
    
    async def should_escalate(self, validation_result: Dict) -> bool:
        """Decide if response should be escalated to HR"""
        
        # Escalate if confidence too low
        if validation_result["confidence"] < 0.5:
            return True
        
        # Escalate if semantic similarity poor (hallucination risk)
        if validation_result["semantic_similarity"] < 0.5:
            return True
        
        return False
```

---

## 4. RAG vs No-RAG Comparison

```
Scenario: "What is the company's leave policy?"

WITHOUT RAG (Direct LLM):
User Query
    ↓
LLM: "Companies typically offer 15-20 days annual leave..."
     "Common types are annual, sick, maternity..."
     "Approval usually requires manager..."
    ↓
Response: Generic information (not company-specific!)
Issues: Hallucination, wrong information, not grounded

WITH RAG (This System):
User Query
    ↓
Search: Retrieve company's actual leave policy doc
Context: "Annual Leave: 15 days per year for all employees.
          Accrual: 1.25 days per month.
          Approval: Manager approval required.
          Max carryover: 5 days to next year."
    ↓
LLM: "According to company policy [POLICY_DOC_1],
      annual leave is 15 days per year..."
    ↓
Response: Company-specific, accurate, grounded, cited
Benefits: Factual, auditable, updatable without retraining
```

---

## 5. Edge Cases and Fallback Strategies

### 5.1 No Relevant Documents Found

```python
async def handle_no_results(query: str):
    """When vector search returns no relevant chunks"""
    
    # Fallback 1: BM25 keyword search
    keyword_results = await bm25_search(query)
    if keyword_results and max_similarity(keyword_results) > 0.5:
        return await generate_with_fallback_context(keyword_results)
    
    # Fallback 2: Query rewriting
    # "How much vacation?" → Try "leave policy", "annual leave", "paid time off"
    rewrites = [
        "annual leave policy",
        "paid leave",
        "vacation days",
        "time off"
    ]
    
    for rewrite in rewrites:
        results = await vector_search(rewrite)
        if results:
            return await generate_with_fallback_context(results)
    
    # Fallback 3: Escalate to HR
    return {
        "text": "I couldn't find information about that. An HR agent will follow up soon.",
        "escalated": True,
        "reason": "No relevant documents found"
    }
```

### 5.2 Contradictory Information in Retrieved Docs

```python
async def detect_contradictions(retrieved_chunks: List[Dict]):
    """Detect if multiple chunks contain contradictory info"""
    
    # Simple heuristic: If chunks have conflicting numbers
    # e.g., "15 days" vs "20 days"
    
    numbers = re.findall(r'\b(\d+)\s*days\b', 
                        "\n".join([c['text'] for c in retrieved_chunks]))
    
    if len(set(numbers)) > 1:
        log.warning(f"Contradictory info found: {set(numbers)}")
        return {
            "contradictory": True,
            "values": set(numbers)
        }
    
    return {"contradictory": False}

# In synthesis:
if detect_contradictions(chunks)["contradictory"]:
    return {
        "text": "I found conflicting information in our policies. "
                "An HR agent will clarify.",
        "escalated": True
    }
```

### 5.3 Highly Technical Queries (Escalate)

```python
class QueryComplexityDetector:
    async def assess_complexity(self, query: str) -> str:
        """Assess if query is too complex for RAG"""
        
        # Red flags:
        red_flags = [
            r"combine|merge|aggregate",  # Multi-policy interactions
            r"exception|special case",   # Requires human judgment
            r"urgently? needs? approval", # Time-sensitive decisions
            r"calculate|compute|math"    # Calculations needed
        ]
        
        for flag in red_flags:
            if re.search(flag, query.lower()):
                return "high_complexity"
        
        return "normal"

# In workflow:
if complexity_detector.assess_complexity(query) == "high_complexity":
    return escalate_to_hr(query)
```

---

## 6. RAG Performance Metrics

### 6.1 Metrics to Track

```python
class RAGMetrics:
    async def log_retrieval_metrics(
        self,
        query: str,
        retrieved_chunks: List[Dict],
        response_text: str,
        latency_ms: int
    ):
        """Log metrics for RAG pipeline analysis"""
        
        metrics = {
            "timestamp": datetime.utcnow(),
            "query": query,
            "num_retrieved": len(retrieved_chunks),
            "top_similarity": retrieved_chunks[0]["similarity"] if retrieved_chunks else 0,
            "avg_similarity": mean([c["similarity"] for c in retrieved_chunks]),
            "response_length": len(response_text),
            "latency_ms": latency_ms,
            "has_citations": "[SOURCE_" in response_text,
            "mrr": self.calculate_mrr(retrieved_chunks, response_text)  # Mean Reciprocal Rank
        }
        
        await metrics_service.log(metrics)
        return metrics
    
    def calculate_mrr(self, chunks: List[Dict], response: str) -> float:
        """Calculate Mean Reciprocal Rank of retrieved docs
        
        Measures if relevant docs ranked highly.
        1.0 = Most relevant at position 1
        0.5 = Most relevant at position 2
        """
        # Simplified: check if top chunk is cited in response
        if f"[SOURCE_1]" in response:
            return 1.0
        elif f"[SOURCE_2]" in response:
            return 0.5
        else:
            return 0.0
```

### 6.2 Evaluation Targets

| Metric | Target | Measurement |
|--------|--------|-------------|
| **MRR** (Mean Reciprocal Rank) | >0.8 | Are relevant docs ranked high? |
| **Top-3 Precision** | >85% | Are top-3 results relevant? |
| **NDCG@5** | >0.75 | Overall ranking quality |
| **Citation Rate** | >95% | % of answers with sources |
| **Hallucination Rate** | <2% | % of factual errors |
| **Latency (P95)** | <2s | Query speed acceptable? |

---

**Document Version:** 1.0  
**Status:** Final
