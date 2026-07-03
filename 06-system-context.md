# System Context and Domain Model

## 1. System Context (C4 Level 0 - Detailed)

### 1.1 Stakeholders and External Systems

```mermaid
graph TB
    subgraph Users["User Community"]
        EMP["Employees<br/>(Primary Users)"]
        HR["HR Staff<br/>(Admins)"]
        MGR["Managers<br/>(Approvers)"]
    end
    
    subgraph Internal["Internal Systems"]
        HRIS["HRIS System<br/>(Existing)<br/>- Employee Data<br/>- Leave Management<br/>- Attendance"]
        EMAIL["Email System<br/>(Notifications)<br/>- SendGrid/SMTP<br/>- Leave approvals"]
        DOCS["Document Store<br/>(Policies)<br/>- SharePoint/Drive<br/>- HR Handbook"]
    end
    
    subgraph AI_System["HR Virtual Assistant<br/>(This System)"]
        BOT["Bot Engine"]
    end
    
    subgraph External["External Services"]
        WHATSAPP["WhatsApp<br/>(Communication)"]
        LLM["LLM API<br/>(Gemini/Claude/GPT)"]
        EMBED["Embedding API<br/>(Vector Gen)"]
    end
    
    EMP -->|"Ask Questions<br/>via WhatsApp"| BOT
    BOT -->|"Send Answers"| WHATSAPP
    WHATSAPP -->|"Display"| EMP
    
    HR -->|"Manage Knowledge<br/>Upload Docs"| BOT
    BOT -->|"Feedback<br/>Metrics"| HR
    
    MGR -->|"Receive Approvals<br/>via Email"| EMAIL
    BOT -->|"Send Notifications"| EMAIL
    
    BOT -->|"Query Employee Data<br/>Leave, Attendance"| HRIS
    HRIS -->|"Return Data"| BOT
    
    BOT -->|"Generate Embeddings"| EMBED
    BOT -->|"Synthesize Answers"| LLM
    
    style AI_System fill:#e1f5ff
    style Users fill:#c8e6c9
    style Internal fill:#ffe0b2
    style External fill:#ffccbc
```

### 1.2 System Interactions

| System | Interaction | Frequency | Purpose |
|--------|-------------|-----------|---------|
| **HRIS** | REST API: GET /employees, /leave, /attendance | Per query (cached) | Real-time employee data |
| **Email** | SMTP: Send notifications | Per approval | Notify managers, HR |
| **WhatsApp** | Webhook (OpenWA): Send/receive messages | Per user interaction | User communication |
| **Gemini API** | REST API: POST /generateContent | Per query | LLM response synthesis |
| **Embedding API** | REST API: POST /embedContent | Per document upload | Vector generation |
| **Document Store** | File download via API or FTP | Weekly manual | Knowledge base refresh |

---

## 2. Domain Model

### 2.1 Core Entities

```mermaid
erDiagram
    USERS ||--o{ CONVERSATIONS : has
    CONVERSATIONS ||--o{ MESSAGES : contains
    MESSAGES ||--o{ AUDIT_LOGS : logged_in
    DOCUMENTS ||--o{ DOCUMENT_CHUNKS : split_into
    DOCUMENT_CHUNKS ||--o{ EMBEDDINGS : has
    MESSAGES ||--o{ TOOLS_USED : references
    EMPLOYEES ||--o{ CHAT_SESSIONS : initiates
    
    USERS {
        string user_id PK
        string whatsapp_id UK
        string name
        string email
        string role
        timestamp created_at
        timestamp last_active
    }
    
    CONVERSATIONS {
        string conversation_id PK
        string user_id FK
        string topic
        string status
        timestamp created_at
        timestamp updated_at
    }
    
    MESSAGES {
        string message_id PK
        string conversation_id FK
        string sender
        string content
        string intent_type
        timestamp created_at
    }
    
    DOCUMENTS {
        string document_id PK
        string title
        string category
        string version
        timestamp created_at
        timestamp updated_at
    }
    
    DOCUMENT_CHUNKS {
        string chunk_id PK
        string document_id FK
        int chunk_index
        string text_content
        string metadata
    }
    
    EMBEDDINGS {
        string embedding_id PK
        string chunk_id FK
        vector vector_1536
        float similarity_score
    }
    
    AUDIT_LOGS {
        string log_id PK
        string message_id FK
        string user_id FK
        string action
        string tool_called
        timestamp created_at
    }
    
    TOOLS_USED {
        string tool_use_id PK
        string message_id FK
        string tool_name
        string tool_input
        string tool_output
    }
    
    EMPLOYEES {
        string employee_id PK
        string name
        string email
        string department
        string role
        string manager_id
    }
    
    CHAT_SESSIONS {
        string session_id PK
        string employee_id FK
        timestamp start_time
        timestamp end_time
    }
```

### 2.2 Entity Descriptions

**USERS:** Represents system users (employees accessing via WhatsApp, HR staff using admin interface)
- `whatsapp_id`: Phone number + WhatsApp ID mapping
- `role`: Employee, HR, Admin
- `last_active`: For analytics on adoption

**CONVERSATIONS:** Groups related messages into a logical conversation thread
- `topic`: Categorized (e.g., "leave_policy", "benefits", "onboarding")
- `status`: "active", "closed", "escalated"

**MESSAGES:** Individual messages in a conversation
- Stores both user queries and bot responses
- `intent_type`: Identifies what the user is asking (for analytics)

**DOCUMENTS:** Original uploaded HR documents (policies, SOPs)
- `version`: Tracks document changes; when policy updates, new version created
- `category`: "Policy", "FAQ", "Form", "Guide"

**DOCUMENT_CHUNKS:** Split documents for RAG retrieval
- Semantic chunking (not just word count)
- Each chunk ~500-1000 tokens (optimal for LLM context window)

**EMBEDDINGS:** Vector representations of document chunks
- `vector_1536`: pgvector column (Gemini Embeddings has 768 dims; pgvector is flexible)
- Used for similarity search

**AUDIT_LOGS:** Immutable record of all bot actions
- For compliance, debugging, hallucination detection
- Who asked what, bot response, confidence, sources

**TOOLS_USED:** Record of tool calls within a message
- `tool_name`: "hris_employee_lookup", "hris_leave_check", etc.
- `tool_input`: What was sent to tool
- `tool_output`: What tool returned (may be sanitized before storing)

**EMPLOYEES:** Cache of employee data from HRIS
- Prevents repeated HRIS API calls
- TTL: 5 minutes (refresh on cache miss)

---

## 3. Data Model - Relational

### 3.1 Key Tables (PostgreSQL Schema)

```sql
-- Users Table
CREATE TABLE users (
    user_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    whatsapp_id VARCHAR(255) UNIQUE NOT NULL,
    whatsapp_name VARCHAR(255),
    email VARCHAR(255),
    role VARCHAR(50) DEFAULT 'employee',  -- 'employee', 'hr', 'admin'
    status VARCHAR(50) DEFAULT 'active',  -- 'active', 'inactive', 'blocked'
    created_at TIMESTAMP DEFAULT NOW(),
    last_active TIMESTAMP,
    metadata JSONB,
    INDEX idx_whatsapp_id (whatsapp_id),
    INDEX idx_role (role)
);

-- Conversations Table (groups messages by topic)
CREATE TABLE conversations (
    conversation_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL REFERENCES users(user_id),
    topic VARCHAR(100),  -- 'leave', 'benefits', 'policy', 'form', 'general'
    status VARCHAR(50) DEFAULT 'active',  -- 'active', 'resolved', 'escalated'
    summary TEXT,  -- Automated summary of conversation
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW(),
    INDEX idx_user_id (user_id),
    INDEX idx_status (status)
);

-- Messages Table
CREATE TABLE messages (
    message_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    conversation_id UUID NOT NULL REFERENCES conversations(conversation_id),
    sender VARCHAR(50),  -- 'user' or 'bot'
    content TEXT NOT NULL,
    intent_type VARCHAR(100),  -- 'query', 'feedback', 'request', etc.
    confidence_score FLOAT,  -- 0-1 confidence the bot understood correctly
    created_at TIMESTAMP DEFAULT NOW(),
    INDEX idx_conversation_id (conversation_id),
    INDEX idx_sender (sender)
);

-- Documents Table (Original policies/FAQs)
CREATE TABLE documents (
    document_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    title VARCHAR(255) NOT NULL,
    category VARCHAR(100),  -- 'Policy', 'FAQ', 'Form', 'Guide', 'Procedure'
    version INT DEFAULT 1,
    content TEXT,  -- Full text (for reference)
    source_url VARCHAR(500),  -- Where it came from
    uploaded_by UUID REFERENCES users(user_id),
    uploaded_at TIMESTAMP DEFAULT NOW(),
    expires_at TIMESTAMP,  -- If policy has expiry
    archived_at TIMESTAMP,  -- When superseded
    metadata JSONB,  -- Custom metadata
    INDEX idx_category (category),
    INDEX idx_uploaded_at (uploaded_at)
);

-- Document Chunks (Split for RAG)
CREATE TABLE document_chunks (
    chunk_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    document_id UUID NOT NULL REFERENCES documents(document_id),
    chunk_index INT,  -- Position in document
    text_content TEXT NOT NULL,
    token_count INT,  -- For cost calculation
    metadata JSONB,  -- Section headers, context
    created_at TIMESTAMP DEFAULT NOW(),
    INDEX idx_document_id (document_id),
    INDEX idx_chunk_index (document_id, chunk_index)
);

-- Embeddings Table (Vectors)
CREATE TABLE embeddings (
    embedding_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    chunk_id UUID NOT NULL UNIQUE REFERENCES document_chunks(chunk_id),
    embedding VECTOR(1536),  -- pgvector column
    model VARCHAR(100) DEFAULT 'gemini-embedding-002',
    created_at TIMESTAMP DEFAULT NOW(),
    INDEX idx_chunk_id (chunk_id),
    INDEX idx_embedding USING ivfflat (embedding VECTOR_COSINE_OPS)
);

-- Audit Logs (Immutable)
CREATE TABLE audit_logs (
    log_id BIGSERIAL PRIMARY KEY,
    message_id UUID REFERENCES messages(message_id),
    user_id UUID NOT NULL,
    action VARCHAR(100),  -- 'query', 'response', 'escalation', 'feedback'
    query_text TEXT,
    response_text TEXT,
    tools_called VARCHAR(255)[],  -- Array of tool names
    sources_cited UUID[],  -- Array of chunk_ids referenced
    hallucination_score FLOAT,  -- 0-1, higher = more likely hallucinated
    latency_ms INT,  -- Query latency
    token_count INT,  -- For cost tracking
    created_at TIMESTAMP DEFAULT NOW() ON CONFLICT DO NOTHING,
    INDEX idx_user_id (user_id),
    INDEX idx_created_at (created_at),
    INDEX idx_action (action)
);

-- HRIS Cache (Real-time employee data)
CREATE TABLE hris_cache (
    cache_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    employee_id VARCHAR(255) UNIQUE,  -- From HRIS
    name VARCHAR(255),
    email VARCHAR(255),
    department VARCHAR(255),
    role VARCHAR(255),
    manager_id VARCHAR(255),
    leave_balance_annual INT,
    leave_taken INT,
    leave_remaining INT,
    attendance_current_month INT,  -- Days attended
    last_synced TIMESTAMP DEFAULT NOW(),
    INDEX idx_employee_id (employee_id),
    INDEX idx_last_synced (last_synced)
);

-- Feedback Table
CREATE TABLE feedback (
    feedback_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    message_id UUID NOT NULL REFERENCES messages(message_id),
    user_id UUID NOT NULL,
    rating INT,  -- 1-5 stars
    comment TEXT,
    helpful BOOLEAN,  -- Thumbs up/down
    created_at TIMESTAMP DEFAULT NOW(),
    INDEX idx_message_id (message_id),
    INDEX idx_helpful (helpful)
);

-- Tool Calls (Audit trail for tool executions)
CREATE TABLE tool_calls (
    tool_call_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    message_id UUID NOT NULL REFERENCES messages(message_id),
    tool_name VARCHAR(100),  -- 'hris_employee_lookup', 'hris_leave_check', etc.
    tool_input JSONB,
    tool_output JSONB,
    tool_error TEXT,
    duration_ms INT,
    created_at TIMESTAMP DEFAULT NOW(),
    INDEX idx_message_id (message_id),
    INDEX idx_tool_name (tool_name)
);

-- Settings (System configuration)
CREATE TABLE settings (
    setting_key VARCHAR(255) PRIMARY KEY,
    setting_value TEXT,
    data_type VARCHAR(50),  -- 'string', 'int', 'boolean', 'json'
    description VARCHAR(500),
    updated_at TIMESTAMP DEFAULT NOW(),
    updated_by UUID REFERENCES users(user_id)
);
```

### 3.2 Indexing Strategy

**Performance-Critical Indexes:**
- `embeddings.embedding`: IVFFLAT index for vector similarity search (most critical)
- `messages.conversation_id`: For conversation retrieval
- `document_chunks.document_id`: For document lookup
- `audit_logs.created_at`: For time-range queries (analytics)
- `hris_cache.last_synced`: For cache expiry management

**Query Patterns Optimized:**
1. **User Queries by Conversation:** `users.user_id` → `conversations` → `messages`
2. **Vector Search:** `embeddings.embedding` (IVFFLAT index for cosine similarity)
3. **Document Lookup:** `documents.category`, `documents.version`
4. **Audit Trail:** `audit_logs.created_at`, `audit_logs.user_id`
5. **Cache Expiry:** `hris_cache.last_synced`

---

## 4. Integration Points

### 4.1 HRIS Integration

**API Contract:**
```
GET /api/hris/employees/{employee_id}
Response: {
  "id": "EMP001",
  "name": "John Doe",
  "email": "john@company.com",
  "department": "Engineering",
  "role": "Senior Engineer",
  "manager_id": "MGR001"
}

GET /api/hris/employees/{employee_id}/leave
Response: {
  "annual_leave_balance": 15,
  "annual_leave_taken": 5,
  "annual_leave_remaining": 10,
  "sick_leave_balance": 5,
  "sick_leave_taken": 1,
  "maternity_leave": true
}

GET /api/hris/employees/{employee_id}/attendance?month=2024-07
Response: {
  "present": 18,
  "absent": 1,
  "leave": 2,
  "work_from_home": 1
}
```

**Caching Strategy:**
- Cache employee data for 5 minutes (TTL)
- Refresh on cache miss or explicit invalidation
- Prevents excessive API calls to HRIS

### 4.2 WhatsApp Integration

**Message Flow:**
1. User sends WhatsApp message to bot number
2. WhatsApp sends webhook to OpenWA gateway
3. OpenWA parses message and forwards to FastAPI via HTTP
4. FastAPI processes and generates response
5. FastAPI sends response back to OpenWA
6. OpenWA sends message back to user via WhatsApp API

**Webhook Signature Verification:**
- All incoming webhooks signed with HMAC-SHA256
- FastAPI verifies signature before processing

### 4.3 LLM API Integration

**API Contract (Gemini Flash):**
```
POST /v1beta/generateContent
{
  "contents": [
    {
      "parts": [
        {"text": "You are an HR assistant..."},  // System prompt
        {"text": "Context from documents..."},  // Retrieved context
        {"text": "User question..."}  // User query
      ]
    }
  ],
  "generationConfig": {
    "temperature": 0.3,  // Low: factual answers
    "maxOutputTokens": 500,
    "topP": 0.8
  }
}

Response: {
  "candidates": [
    {
      "content": {
        "parts": [{"text": "Answer text..."}]
      },
      "finishReason": "STOP"
    }
  ],
  "usageMetadata": {
    "promptTokens": 250,
    "candidatesTokens": 100
  }
}
```

**Error Handling:**
- 429 (Rate limit): Queue request, retry after exponential backoff
- 503 (Service unavailable): Fallback to Claude API if configured
- Timeout (>10s): Return cached response or "I'm having trouble, please try again"

---

## 5. Data Classification

### 5.1 Sensitivity Levels

| Data | Classification | Handling | Retention |
|------|----------------|----------|-----------|
| User Identity (name, email) | Internal | Encrypted at rest; audit logged | 7 years |
| Conversation Logs | Internal | Encrypted at rest | 90 days (then archived) |
| Employee Leave Data | Confidential | Encrypt; PII masking in logs | As per HRIS policy |
| HR Policies | Internal | No special handling | Indefinite (archived versions) |
| Audit Logs | Confidential | Immutable; no deletion | 1 year |
| API Keys & Secrets | Highly Sensitive | Vault/KMS; never logged | Rotate quarterly |

### 5.2 Data Privacy Measures

**PII Detection:**
- Regex patterns for phone numbers, email addresses, employee IDs, names
- Mark sensitive fields in logs before storage

**Data Masking in Audit Logs:**
```
User Query: "Show my leave for John Doe" (contains name)
Stored Query: "Show my leave for [NAME]"

Bot Response: "You have 10 days remaining. Manager: John Smith approved 2 days."
Stored Response: "You have 10 days remaining. Manager: [NAME] approved [COUNT] days."
```

**Right to Be Forgotten:**
- Admin can request deletion of user's conversation history
- Audit logs preserved but user_id anonymized
- Compliance: <30 days to process deletion request

---

## 6. Operational Metrics

### 6.1 Metrics Stored in Prometheus

```
# Query Performance
rag_query_latency_seconds{endpoint="/chat", percentile="p95"}
vector_search_latency_seconds{k="5", index_type="ivfflat"}
llm_api_latency_seconds{model="gemini-flash", provider="google"}

# Business Metrics
chat_messages_total{direction="inbound", user_role="employee"}
queries_resolved_without_escalation_total
average_messages_per_conversation

# System Health
http_requests_total{method="POST", endpoint="/chat", status="200"}
database_connection_pool_usage{role="reader"}
embedding_vector_search_recall{k="5"}

# Cost Tracking
llm_tokens_total{model="gemini-flash", type="input"}
llm_tokens_total{model="gemini-flash", type="output"}
embedding_api_calls_total
```

---

**Document Version:** 1.0  
**Status:** Final
