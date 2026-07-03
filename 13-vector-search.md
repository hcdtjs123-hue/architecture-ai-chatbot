# Vector Search Architecture

## 1. pgvector Setup and Configuration

### 1.1 Installation and Initialization

```sql
-- Enable pgvector extension
CREATE EXTENSION IF NOT EXISTS vector;

-- Verify installation
SELECT version();  -- Should show pgvector version
```

### 1.2 Vector Index Strategy

```sql
-- Main embeddings table with vector column
CREATE TABLE embeddings (
    embedding_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    chunk_id UUID NOT NULL UNIQUE REFERENCES document_chunks(chunk_id),
    embedding VECTOR(1536),  -- Gemini embeddings are 1536-dimensional
    model VARCHAR(100) DEFAULT 'gemini-embedding-002',
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW()
);

-- Index strategy for Phase 1-2 (optimal for <500K vectors)
-- IVFFLAT (Inverted File Flat) - approximate but fast
CREATE INDEX idx_embedding_ivfflat 
ON embeddings 
USING ivfflat (embedding vector_cosine_ops)
WITH (lists = 256, probes = 32);

-- Tuning parameters:
-- lists: Number of clusters in inverted file
--   Rule: sqrt(total_vectors)
--   For 50K vectors: sqrt(50000) ≈ 223 ≈ 256
--   Adjust based on latency vs. accuracy tradeoff
-- 
-- probes: How many nearest clusters to search
--   Rule: sqrt(lists)
--   Increase probes = better accuracy, slower
--   Decrease probes = faster, less accurate
```

**Index Tuning Workflow:**
```
1. Start with defaults: lists=256, probes=32
2. Measure: Check query latency
3. If latency > 500ms: Decrease probes (32 → 16)
4. If accuracy drops: Increase probes (16 → 48)
5. Iterate until optimal balance found
```

### 1.3 Alternative Index Methods

```sql
-- For Phase 3+: HNSW (Hierarchical Navigable Small World)
-- Better for >1M vectors, supports concurrent updates
CREATE INDEX idx_embedding_hnsw 
ON embeddings 
USING hnsw (embedding vector_cosine_ops)
WITH (m = 16, ef_construction = 64);

-- Parameters:
-- m: Number of connections per node (16-32 typical)
-- ef_construction: Construction parameter (64-200)
-- Trade-off: Larger = better quality, slower building

-- Comparison: IVFFLAT vs HNSW
-- IVFFLAT: Simpler, fast to build, good for <500K vectors
-- HNSW: Complex, slower to build, better for >1M vectors, supports concurrent writes
```

---

## 2. Similarity Search Queries

### 2.1 Cosine Distance Query

```sql
-- Basic cosine similarity search
-- Operator: <-> (cosine distance)
-- Distance = 1 - cosine_similarity
-- So: ORDER BY <-> limits distance (closest vectors)

EXPLAIN ANALYZE
SELECT 
    chunk_id,
    text_content,
    (1 - (embedding <-> query_vector::vector)) AS similarity
FROM embeddings e
JOIN document_chunks dc ON e.chunk_id = dc.chunk_id
WHERE embedding <-> query_vector::vector < 0.4  -- Cosine distance < 0.4
ORDER BY embedding <-> query_vector::vector
LIMIT 5;

-- Performance:
-- With IVFFLAT index: ~50-200ms (Phase 1 scale)
-- Without index: ~2-5 seconds (full scan)
```

### 2.2 Different Distance Metrics

```sql
-- Cosine Distance (Chosen)
-- Best for high-dimensional vectors (embeddings)
-- Operator: <->
ORDER BY embedding <-> query_vector::vector

-- Euclidean Distance
-- Operator: <-|
-- Use when scaling/magnitude important
ORDER BY embedding <-| query_vector::vector

-- Manhattan Distance (L1)
-- Operator: <#>
-- Use when sparsity important
ORDER BY embedding <#> query_vector::vector

-- For embeddings: Cosine distance universally preferred
-- (normalized vectors, direction matters more than magnitude)
```

### 2.3 Parameterized Queries (Safe)

```python
# Python implementation with async query
async def vector_search(
    embedding_vector: List[float],
    k: int = 5,
    threshold: float = 0.6
) -> List[Dict]:
    """Search for k nearest chunks"""
    
    # Convert embedding to pgvector string format
    vector_string = f"[{','.join(map(str, embedding_vector))}]"
    
    # Use parameterized query (prevents SQL injection)
    async with db_pool.acquire() as conn:
        results = await conn.fetch("""
            SELECT 
                e.embedding_id,
                dc.chunk_id,
                dc.document_id,
                dc.text_content,
                d.title,
                d.category,
                (1 - (e.embedding <-> %s::vector)) as similarity
            FROM embeddings e
            JOIN document_chunks dc ON e.chunk_id = dc.chunk_id
            JOIN documents d ON dc.document_id = d.document_id
            WHERE d.archived_at IS NULL
              AND (1 - (e.embedding <-> %s::vector)) > %s
            ORDER BY e.embedding <-> %s::vector
            LIMIT %s
        """, vector_string, vector_string, threshold, vector_string, k)
    
    return results
```

**Why use %s placeholders:**
- Prevents SQL injection attacks
- Database driver properly escapes vector format
- Cleaner code than string concatenation

---

## 3. Performance Optimization

### 3.1 Query Optimization Techniques

```sql
-- 1. Use index on frequently searched column
CREATE INDEX idx_documents_archived ON documents(archived_at);

-- 2. Pre-filter before vector search
-- Exclude archived documents early
SELECT e.embedding <-> query_vector::vector AS distance
FROM embeddings e
JOIN document_chunks dc ON e.chunk_id = dc.chunk_id
JOIN documents d ON dc.document_id = d.document_id
WHERE d.archived_at IS NULL  -- Filter before distance calc
ORDER BY distance
LIMIT 5;

-- 3. Increase work_mem for large result sets
SET work_mem = '256MB';

-- 4. Enable sequential scan if needed (rarely)
-- SET enable_seqscan = ON;

-- 5. Use prepared statements
PREPARE vector_search(vector, int) AS
SELECT chunk_id, (1 - (embedding <-> $1)) as sim
FROM embeddings
WHERE embedding <-> $1 < 0.4
ORDER BY embedding <-> $1
LIMIT $2;
```

### 3.2 Batch Query Optimization

```python
async def batch_vector_search(
    embedding_vectors: List[List[float]],
    k: int = 5
) -> List[List[Dict]]:
    """Search for multiple queries efficiently"""
    
    results = []
    
    # Option 1: Sequential (simple, good for <10 queries)
    for embedding in embedding_vectors:
        result = await vector_search(embedding, k)
        results.append(result)
    
    # Option 2: Parallel (good for 10+ queries)
    tasks = [
        vector_search(embedding, k)
        for embedding in embedding_vectors
    ]
    results = await asyncio.gather(*tasks)
    
    return results
```

### 3.3 Caching Strategy

```python
class VectorSearchCache:
    def __init__(self, ttl_seconds: int = 300):
        self.cache = {}  # In-memory (Phase 1)
        self.ttl = ttl_seconds
    
    def get_cache_key(self, embedding: List[float], k: int) -> str:
        """Create cache key from embedding"""
        # Hash first 100 elements (enough for uniqueness, not full hash)
        key = hashlib.md5(
            str(embedding[:100]).encode()
        ).hexdigest()
        return f"vsearch:{key}:k{k}"
    
    async def search_with_cache(
        self,
        embedding: List[float],
        k: int = 5
    ) -> List[Dict]:
        """Search with caching"""
        
        cache_key = self.get_cache_key(embedding, k)
        
        # Check cache
        if cache_key in self.cache:
            cached_result, timestamp = self.cache[cache_key]
            if (time.time() - timestamp) < self.ttl:
                return cached_result  # Cache hit ✓
        
        # Cache miss: search and store
        result = await vector_search(embedding, k)
        self.cache[cache_key] = (result, time.time())
        
        return result

# Usage
search_cache = VectorSearchCache(ttl_seconds=600)  # 10 min cache
results = await search_cache.search_with_cache(query_embedding)
```

---

## 4. Monitoring and Debugging

### 4.1 Index Performance Monitoring

```sql
-- Check index statistics
SELECT 
    indexname,
    idx_scan,
    idx_tup_read,
    idx_tup_fetch
FROM pg_stat_user_indexes
WHERE tablename = 'embeddings';

-- Index effectiveness
-- idx_tup_read / idx_tup_fetch should be close to 1
-- (ratio of tuples read vs tuples fetched)
-- Lower = more effective index

-- Check index size
SELECT
    indexname,
    pg_size_pretty(pg_relation_size(indexrelid)) as index_size
FROM pg_stat_user_indexes
WHERE tablename = 'embeddings';
```

### 4.2 Query Execution Plan Analysis

```sql
-- Analyze query plan
EXPLAIN ANALYZE
SELECT 
    chunk_id,
    (1 - (embedding <-> '[0.1, 0.2, ..., 0.3]'::vector)) as sim
FROM embeddings
WHERE (1 - (embedding <-> '[0.1, 0.2, ..., 0.3]'::vector)) > 0.6
ORDER BY embedding <-> '[0.1, 0.2, ..., 0.3]'::vector
LIMIT 5;

-- Output should show:
-- - "Index Scan using idx_embedding_ivfflat" (using our index ✓)
-- - Rows: 5 (limited correctly)
-- - Planning/Execution time: should be <200ms
```

### 4.3 Slow Query Detection

```python
class SlowQueryDetector:
    SLOW_QUERY_THRESHOLD_MS = 500
    
    async def log_query_performance(
        self,
        query_text: str,
        execution_time_ms: float,
        num_results: int
    ):
        """Log slow vector search queries"""
        
        if execution_time_ms > self.SLOW_QUERY_THRESHOLD_MS:
            log.warning(
                f"SLOW VECTOR SEARCH: {execution_time_ms}ms "
                f"returned {num_results} results"
            )
            
            # Action items:
            # 1. Re-tune IVFFLAT parameters
            # 2. Check index statistics
            # 3. Consider HNSW if >1M vectors
```

---

## 5. Scaling Strategy

### 5.1 Phase 1-2: Single IVFFLAT Index

```
Vectors: <500K
Latency requirement: <300ms per query
Strategy: Single node IVFFLAT
- Simple, maintainable
- Sufficient performance
- No replication needed
```

### 5.2 Phase 3: Read Replicas

```
Vectors: >500K
Queries/sec: >100
Strategy: PostgreSQL streaming replication
- Primary: Handles writes (embeddings insertion)
- Replica: Handles reads (vector search)
- Connection pool routes queries appropriately
```

### 5.3 Phase 4+: Separate Vector Database

```
If pgvector becomes bottleneck after 1M vectors:
- Evaluate Qdrant (vector DB optimized for large scale)
- Evaluate Milvus (open-source vector DB)
- Still keep PostgreSQL for relational data

NOT recommended for MVP/Phase 1-2:
- Adds operational complexity
- Not justified by scale
- pgvector sufficient for 500K+ vectors
```

---

## 6. Similarity Metrics Comparison

| Metric | Use Case | Formula |
|--------|----------|---------|
| **Cosine** (chosen) | Embeddings, normalized vectors | 1 - (A·B)/(\\|A\\|\\|B\\|) |
| **Euclidean** | Geometric distance | √(Σ(a_i - b_i)²) |
| **Manhattan** | Sparse vectors | Σ\|a_i - b_i\| |
| **Hamming** | Binary vectors | Count of differing bits |

**Why Cosine for embeddings:**
- Embeddings are normalized (magnitude ≈ 1)
- Direction of vector matters; magnitude doesn't
- Robust to scale differences
- Standard in NLP/embedding space

---

**Document Version:** 1.0  
**Status:** Final
