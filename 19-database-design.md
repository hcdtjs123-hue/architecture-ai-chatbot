# Database Design and Schema

## 1. Complete ERD

```sql
-- Users Table
CREATE TABLE users (
    user_id UUID PRIMARY KEY,
    whatsapp_id VARCHAR(255) UNIQUE NOT NULL,
    email VARCHAR(255),
    name VARCHAR(255),
    role VARCHAR(50) DEFAULT 'employee',  -- employee, hr, admin
    status VARCHAR(50) DEFAULT 'active',
    created_at TIMESTAMP DEFAULT NOW(),
    last_active TIMESTAMP
);

-- Conversations Table
CREATE TABLE conversations (
    conversation_id UUID PRIMARY KEY,
    user_id UUID NOT NULL REFERENCES users(user_id),
    topic VARCHAR(100),  -- leave, benefits, policy, form
    status VARCHAR(50) DEFAULT 'active',  -- active, resolved, escalated
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW(),
    INDEX idx_user_id (user_id)
);

-- Messages Table
CREATE TABLE messages (
    message_id UUID PRIMARY KEY,
    conversation_id UUID NOT NULL REFERENCES conversations(conversation_id),
    sender VARCHAR(50),  -- user, bot
    content TEXT NOT NULL,
    intent_type VARCHAR(100),
    confidence_score FLOAT,
    created_at TIMESTAMP DEFAULT NOW(),
    INDEX idx_conversation_id (conversation_id)
);

-- Documents Table
CREATE TABLE documents (
    document_id UUID PRIMARY KEY,
    title VARCHAR(255) NOT NULL,
    category VARCHAR(100),  -- Policy, FAQ, Form, Guide
    version INT DEFAULT 1,
    uploaded_by UUID REFERENCES users(user_id),
    uploaded_at TIMESTAMP DEFAULT NOW(),
    archived_at TIMESTAMP,
    INDEX idx_category (category)
);

-- Document Chunks Table
CREATE TABLE document_chunks (
    chunk_id UUID PRIMARY KEY,
    document_id UUID NOT NULL REFERENCES documents(document_id),
    chunk_index INT,
    text_content TEXT NOT NULL,
    token_count INT,
    metadata JSONB,
    INDEX idx_document_id (document_id)
);

-- Embeddings Table (Vector Search)
CREATE TABLE embeddings (
    embedding_id UUID PRIMARY KEY,
    chunk_id UUID NOT NULL UNIQUE REFERENCES document_chunks(chunk_id),
    embedding VECTOR(1536),
    model VARCHAR(100) DEFAULT 'gemini-embedding-002',
    created_at TIMESTAMP DEFAULT NOW()
);
CREATE INDEX idx_embedding_ivfflat 
ON embeddings USING ivfflat (embedding vector_cosine_ops)
WITH (lists = 256, probes = 32);

-- Audit Logs Table
CREATE TABLE audit_logs (
    log_id BIGSERIAL PRIMARY KEY,
    message_id UUID REFERENCES messages(message_id),
    user_id UUID NOT NULL,
    action VARCHAR(100),
    query_text TEXT,
    response_text TEXT,
    tools_called VARCHAR(255)[],
    sources_cited UUID[],
    hallucination_score FLOAT,
    latency_ms INT,
    token_count INT,
    created_at TIMESTAMP DEFAULT NOW(),
    INDEX idx_created_at (created_at)
);

-- Feedback Table
CREATE TABLE feedback (
    feedback_id UUID PRIMARY KEY,
    message_id UUID NOT NULL REFERENCES messages(message_id),
    user_id UUID NOT NULL,
    rating INT,  -- 1-5
    helpful BOOLEAN,
    comment TEXT,
    created_at TIMESTAMP DEFAULT NOW(),
    INDEX idx_helpful (helpful)
);

-- Tool Calls Table
CREATE TABLE tool_calls (
    tool_call_id UUID PRIMARY KEY,
    message_id UUID NOT NULL REFERENCES messages(message_id),
    tool_name VARCHAR(100),
    tool_input JSONB,
    tool_output JSONB,
    duration_ms INT,
    created_at TIMESTAMP DEFAULT NOW()
);

-- HRIS Cache
CREATE TABLE hris_cache (
    cache_id UUID PRIMARY KEY,
    employee_id VARCHAR(255) UNIQUE,
    name VARCHAR(255),
    email VARCHAR(255),
    department VARCHAR(255),
    leave_remaining INT,
    attendance_current_month INT,
    last_synced TIMESTAMP DEFAULT NOW(),
    INDEX idx_last_synced (last_synced)
);

-- Settings Table
CREATE TABLE settings (
    setting_key VARCHAR(255) PRIMARY KEY,
    setting_value TEXT,
    data_type VARCHAR(50),
    updated_at TIMESTAMP DEFAULT NOW()
);
```

## 2. Indexing Strategy

**Critical Indexes:**
- `embeddings.embedding` (IVFFLAT): Vector search primary index
- `messages.conversation_id`: Conversation retrieval
- `document_chunks.document_id`: Document chunk lookup
- `audit_logs.created_at`: Time-range analytics queries
- `hris_cache.last_synced`: Cache expiry management
- `users.whatsapp_id`: User lookup by WhatsApp ID

## 3. Connection Pooling

```python
# Configuration for FastAPI
DATABASE_URL = "postgresql+asyncpg://postgres:password@localhost:5432/hrbot_db"

# Connection pool settings
db_pool_config = {
    "min_size": 5,      # Minimum connections
    "max_size": 20,     # Maximum connections (2vCPU: max 20)
    "max_queries": 50000,  # Recycle connections after N queries
    "max_inactive_connection_lifetime": 300,  # Idle timeout: 5 min
}
```

---

**Document Version:** 1.0  
**Status:** Final
