# Sequence Diagrams

## 1. Main Query Processing Flow

```mermaid
sequenceDiagram
    actor User
    participant WhatsApp
    participant OpenWA
    participant FastAPI as FastAPI<br/>(Orchestrator)
    participant Intent as Intent<br/>Detector
    participant RAG as RAG<br/>Pipeline
    participant VectorDB as pgvector<br/>Search
    participant HRIS as HRIS<br/>API
    participant LLM as LLM<br/>API
    participant Audit as Audit<br/>Logger
    
    User->>WhatsApp: Send: "What is leave policy?"
    WhatsApp->>OpenWA: Webhook (message)
    OpenWA->>FastAPI: HTTP POST /chat<br/>{"user": "1234567890", "text": "..."}
    
    Note over FastAPI: 1. Auth & Rate Limit
    FastAPI->>FastAPI: Verify JWT<br/>Check rate limit ✓
    
    Note over FastAPI: 2. Parse & Intent
    FastAPI->>Intent: Parse message
    Intent->>Intent: Regex: "leave policy"<br/>Classification: knowledge_query
    Intent-->>FastAPI: intent="knowledge_query"<br/>confidence=0.95
    
    Note over FastAPI: 3. Route & Retrieve
    FastAPI->>RAG: retrieve_and_answer()<br/>query="What is leave policy?"
    
    RAG->>RAG: 1. Embed query
    RAG->>VectorDB: Vector search (top-5)
    VectorDB->>VectorDB: SELECT embeddings<br/>ORDER BY cosine_distance
    VectorDB-->>RAG: [(chunk_1, 0.92),<br/>(chunk_2, 0.88), ...]
    
    RAG->>RAG: 2. Retrieve chunks
    Note over RAG: Chunks retrieved:<br/>- Annual leave policy<br/>- Sick leave policy<br/>- Leave approval process
    
    RAG->>RAG: 3. Build context
    RAG->>RAG: Assemble prompt with<br/>system + context + query
    
    Note over RAG: 4. Call LLM
    RAG->>LLM: POST /generateContent<br/>messages=[...]
    LLM->>LLM: (Streaming generation)
    LLM-->>RAG: Response: "Annual leave is...<br/>[CHUNK_1] [CHUNK_5]"
    
    RAG->>RAG: 5. Validate response
    RAG->>RAG: Check: citations present?<br/>Hallucination score: 0.02
    RAG->>RAG: Response valid ✓
    
    RAG-->>FastAPI: {"response": "...",<br/>"sources": [...],<br/>"confidence": 0.94}
    
    Note over FastAPI: 4. Log & Return
    FastAPI->>Audit: Log query
    Audit->>Audit: INSERT INTO audit_logs
    
    FastAPI-->>OpenWA: HTTP 200<br/>{"response": "...",<br/>"sources": [...]}
    OpenWA-->>WhatsApp: Send message
    WhatsApp-->>User: Display: "Annual leave..."
    User->>User: Reads response ✓
```

**Timing Breakdown:**
- Auth & Rate Limit: 50ms
- Intent Detection: 100ms
- Vector Search: 300ms
- LLM Generation: 800-1200ms (streaming)
- Response Validation: 50ms
- Logging: 30ms
- **Total P95: ~1.8 seconds** ✓

---

## 2. Leave Balance Lookup (Tool Calling)

```mermaid
sequenceDiagram
    actor User
    participant FastAPI
    participant Intent as Intent<br/>Detector
    participant RAG
    participant Tool as Tool<br/>Engine
    participant Cache
    participant HRIS as HRIS<br/>API
    participant DB
    
    User->>FastAPI: "How many annual leave days<br/>do I have left?"
    
    FastAPI->>Intent: Parse intent
    Intent-->>FastAPI: intent="leave_balance_check"<br/>(specific tool)
    
    FastAPI->>Tool: execute_tool()<br/>tool="hris_leave_balance"<br/>user_id="12345"
    
    Note over Tool: Check cache
    Tool->>Cache: GET cache:leave_balance:12345
    
    alt Cache HIT (< 5 min old)
        Cache-->>Tool: {"annual": 15,<br/>"taken": 5, "remaining": 10}
        Tool-->>FastAPI: Cached result
    else Cache MISS
        Note over Tool: Call HRIS API
        Tool->>HRIS: GET /api/hris/employees/12345/leave
        HRIS->>HRIS: Lookup in system
        HRIS-->>Tool: {"annual_leave": {<br/>"balance": 15,<br/>"taken": 5,<br/>"remaining": 10},<br/>"sick_leave": {...}}
        
        Note over Tool: Update cache
        Tool->>Cache: SET cache:leave_balance:12345<br/>TTL=300s
        
        Tool->>DB: Store in hris_cache table
        Tool-->>FastAPI: {"annual": 10, "remaining": 10}
    end
    
    Note over FastAPI: Format response
    FastAPI->>FastAPI: "You have 10 annual leave<br/>days remaining.<br/>Taken: 5 days so far."
    
    FastAPI-->>User: Send WhatsApp response
```

**Why Caching:**
- Reduces HRIS API calls (load on HR system)
- Improves response time (5 min cache TTL)
- Trade-off: 5 minute stale data (acceptable for leave balance)

---

## 3. Document Upload and Ingestion

```mermaid
sequenceDiagram
    actor HR as HR Staff
    participant Dashboard as React<br/>Dashboard
    participant FastAPI
    participant FileStorage as File<br/>Storage
    participant TextExtractor as Text<br/>Extractor
    participant Chunker
    participant EmbedAPI as Embedding<br/>API
    participant DB as PostgreSQL
    participant Vectorizer as pgvector<br/>Index
    
    HR->>Dashboard: Upload policy.pdf
    
    Dashboard->>FastAPI: POST /documents<br/>multipart/form-data
    
    FastAPI->>FileStorage: Save file<br/>policy_20240703.pdf
    
    Note over FastAPI: Extract text from PDF
    FastAPI->>TextExtractor: Extract text
    TextExtractor-->>FastAPI: Full text: "Annual Leave...<br/>Employees are entitled..."
    
    Note over FastAPI: Chunk document
    FastAPI->>Chunker: Split into semantic chunks<br/>max_tokens=1000
    
    Chunker-->>FastAPI: [<br/>{"text": "Chunk 1", "metadata": {}},<br/>{"text": "Chunk 2", "metadata": {}},<br/>...<br/>] (20 chunks)
    
    Note over FastAPI: Store chunks in DB
    FastAPI->>DB: INSERT INTO documents<br/>{"title": "Annual Leave Policy",<br/>"version": 1}
    DB-->>FastAPI: document_id = "doc_123"
    
    FastAPI->>DB: INSERT INTO document_chunks<br/>(bulk insert 20 chunks)
    DB-->>FastAPI: chunk_ids = ["chunk_1", ..., "chunk_20"]
    
    Note over FastAPI: Generate embeddings
    FastAPI->>EmbedAPI: POST /embedContent<br/>texts = [chunk1, chunk2, ...]
    
    EmbedAPI->>EmbedAPI: Generate 1536-dim<br/>vectors for each chunk
    EmbedAPI-->>FastAPI: embeddings = [<br/>{"text": "...", "embedding": [0.1, 0.2, ...]},<br/>...<br/>]
    
    Note over FastAPI: Store embeddings
    FastAPI->>DB: INSERT INTO embeddings<br/>(bulk insert 20 embeddings)
    DB-->>FastAPI: Success
    
    Note over DB: pgvector automatically<br/>indexes with IVFFLAT
    
    FastAPI->>DB: UPDATE documents<br/>SET processed_at = NOW()
    
    FastAPI-->>Dashboard: {"status": "success",<br/>"document_id": "doc_123",<br/>"chunks": 20}
    
    Dashboard->>HR: Document uploaded!
    
    Note over FastAPI: Notify users
    FastAPI->>FastAPI: Send WebSocket update<br/>to admin dashboard
    FastAPI->>FastAPI: Send WhatsApp notification<br/>to all users:<br/>"New policy added..."
```

**Processing Time:**
- Text Extraction: 2-5 seconds (depends on PDF size)
- Chunking: <1 second
- Embedding Generation: 10-30 seconds (20 chunks @ 1-2 sec per API call, parallelized)
- Database Storage: <1 second
- **Total: ~30 seconds** (acceptable for async background job)

---

## 4. Authentication Flow

```mermaid
sequenceDiagram
    participant User
    participant WhatsApp
    participant OpenWA
    participant FastAPI
    participant DB as PostgreSQL
    
    alt First Time User
        User->>WhatsApp: Send message to bot
        WhatsApp->>OpenWA: Webhook
        OpenWA->>FastAPI: Inbound message<br/>sender="+1234567890"
        
        FastAPI->>DB: SELECT user WHERE<br/>whatsapp_id = "+1234567890"
        DB-->>FastAPI: NULL (user not found)
        
        Note over FastAPI: Create new user
        FastAPI->>DB: INSERT INTO users<br/>whatsapp_id="+1234567890"<br/>role="employee"<br/>created_at=NOW()
        DB-->>FastAPI: user_id="uuid_123"
        
        Note over FastAPI: Send verification
        FastAPI->>OpenWA: Send WhatsApp message<br/>"Welcome! Enter code: 1234"
        OpenWA->>WhatsApp: Send message
        WhatsApp->>User: Display code
        
        User->>WhatsApp: Send code
        WhatsApp->>OpenWA: Webhook
        OpenWA->>FastAPI: Code verification
        
        FastAPI->>DB: Verify code & mark verified
        DB-->>FastAPI: ✓
        
        FastAPI->>FastAPI: Generate JWT token
        FastAPI->>OpenWA: Allow chat ✓
        
    else Existing User
        User->>WhatsApp: Send message
        OpenWA->>FastAPI: Inbound message
        
        FastAPI->>DB: SELECT user WHERE<br/>whatsapp_id=...
        DB-->>FastAPI: user_id, role
        
        FastAPI->>FastAPI: Token = JWT(user_id=...,<br/>role=...)
        
        FastAPI->>FastAPI: Process message with auth ✓
    end
```

**Security Measures:**
- WhatsApp number = unique identifier
- OTP verification on first login (optional, can skip for MVP)
- JWT tokens stored in memory (not sent to client in MVP)
- Rate limiting prevents brute force

---

## 5. Escalation Flow (Out-of-Scope Question)

```mermaid
sequenceDiagram
    actor User
    participant FastAPI as FastAPI<br/>(Orchestrator)
    participant Intent as Intent<br/>Detector
    participant RAG as RAG<br/>Pipeline
    participant VectorDB
    participant Confidence as Confidence<br/>Scorer
    participant Mail as Email<br/>Service
    participant Dashboard as HR<br/>Dashboard
    
    User->>FastAPI: "What is the CEO's salary?"
    
    FastAPI->>Intent: Classify intent
    Intent-->>FastAPI: "out_of_scope"<br/>confidence=0.98
    
    alt Out-of-scope detected early
        Note over FastAPI: Don't attempt RAG
        FastAPI->>FastAPI: Response: "I can't help with that.<br/>Please contact HR."
        FastAPI-->>User: Send message
        FastAPI->>Mail: Log escalation
    else Ambiguous (low confidence RAG)
        FastAPI->>RAG: Search anyway
        RAG->>VectorDB: Search
        VectorDB-->>RAG: No relevant results<br/>top_match_score=0.45
        
        RAG->>Confidence: Score response
        Confidence-->>RAG: confidence=0.2 (too low)
        
        Note over RAG: Confidence < threshold
        RAG-->>FastAPI: response_quality="low"
        
        FastAPI->>FastAPI: Escalation needed
        FastAPI->>Mail: Send to HR<br/>User: "+1234567890"<br/>Question: "What is CEO's salary?"<br/>Bot Attempt: "[irrelevant result]"
        
        FastAPI->>Dashboard: Create escalation<br/>status="pending_human_review"
        
        FastAPI-->>User: "I'm not sure about that.<br/>An HR agent will<br/>follow up soon."
    end
    
    Mail-->>HR: Email with escalation
    HR->>Dashboard: View escalation
    HR->>Dashboard: Type response
    HR->>Mail: Send response via WhatsApp
    Mail-->>User: HR response received
```

**Escalation Triggers:**
1. Explicit out-of-scope intent
2. Vector search confidence < 0.6
3. Hallucination score > 0.3
4. User feedback: "Didn't help"

---

## 6. Feedback Loop

```mermaid
sequenceDiagram
    participant User
    participant WhatsApp
    participant FastAPI as FastAPI
    participant DB as PostgreSQL
    participant Dashboard as HR Dashboard
    
    User->>WhatsApp: [Receives response]
    
    Note over WhatsApp: Message includes<br/>quick reply buttons:<br/>👍 Helpful / 👎 Not helpful
    
    User->>WhatsApp: Click 👎 Not helpful
    WhatsApp->>FastAPI: Feedback webhook<br/>reaction=negative
    
    FastAPI->>DB: INSERT INTO feedback<br/>message_id=...
    helpful=false
    timestamp=NOW()
    
    DB-->>FastAPI: ✓
    
    Note over FastAPI: Aggregate feedback
    FastAPI->>DB: SELECT * FROM feedback<br/>WHERE created_at > 7_days_ago
    
    DB-->>FastAPI: [{message_id: "msg_1", helpful: false}, ...]
    
    FastAPI->>Dashboard: Expose feedback metrics<br/>Unhelpful rate = 15%
    
    HR->>Dashboard: Review unhelpful responses
    HR->>Dashboard: See pattern: Leave policy<br/>questions have 40%<br/>unhelpful rate
    
    HR->>Dashboard: Action: Upload improved<br/>leave policy document
    
    Note over FastAPI: New document available
    FastAPI->>FastAPI: Vector search now<br/>returns better results
    
    Note over HR: Feedback loop closes:
    Note over HR: User feedback → Identify problem<br/>→ Update knowledge base<br/>→ Improve responses
```

---

## 7. Admin Analytics Dashboard Update

```mermaid
sequenceDiagram
    participant Admin as HR Admin
    participant Dashboard as React Dashboard
    participant FastAPI as FastAPI
    participant WebSocket as WebSocket
    participant Prometheus as Prometheus
    participant DB as PostgreSQL
    
    Admin->>Dashboard: Load analytics page
    
    Dashboard->>FastAPI: GET /analytics/dashboard
    
    FastAPI->>Prometheus: Query:<br/>sum(rate(chat_messages_total[5m]))
    Prometheus-->>FastAPI: 12 messages/min
    
    FastAPI->>DB: SELECT COUNT(*)<br/>FROM messages<br/>WHERE created_at > NOW() - INTERVAL '24 hours'
    DB-->>FastAPI: 450 messages today
    
    FastAPI->>DB: SELECT intent, COUNT(*)<br/>FROM messages<br/>GROUP BY intent<br/>ORDER BY COUNT(*) DESC
    DB-->>FastAPI: [(leave_query, 200),<br/>(benefits, 120), ...]
    
    FastAPI->>DB: SELECT * FROM feedback<br/>WHERE created_at > NOW() - INTERVAL '7 days'
    DB-->>FastAPI: Helpful: 380, Unhelpful: 70<br/>Satisfaction: 84%
    
    FastAPI-->>Dashboard: Dashboard data JSON
    
    Dashboard->>Dashboard: Render charts
    Dashboard->>Admin: Display:<br/>- 12 queries/min<br/>- 450 today<br/>- Top questions<br/>- 84% satisfaction
    
    Note over WebSocket: Live updates
    loop Every 10 seconds
        FastAPI->>WebSocket: Push latest metrics
        WebSocket->>Dashboard: Real-time update
        Dashboard->>Dashboard: Update charts smoothly
    end
```

---

**Document Version:** 1.0  
**Status:** Final
