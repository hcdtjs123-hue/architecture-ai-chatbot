# Component Diagram (C4 Level 3 - Detailed)

## 1. FastAPI Component Architecture

```mermaid
graph TB
    subgraph API_Layer["API / Routing Layer"]
        Router["HTTP Router<br/>(FastAPI router)"]
        WS["WebSocket Handler<br/>(Admin dashboard)"]
    end
    
    subgraph Middleware_Layer["Middleware & Cross-Cutting"]
        AuthMW["Auth Middleware<br/>(JWT validation)"]
        RateLimitMW["Rate Limiter<br/>(Token bucket)"]
        CORS["CORS Handler"]
        ErrorHandler["Error Handler<br/>(Exception catching)"]
        MetricsMiddleware["Metrics Middleware<br/>(Prometheus)"]
    end
    
    subgraph Service_Layer["Business Logic / Services"]
        QueryOrchestrator["Query Orchestrator<br/>(Main flow)"]
        IntentDetector["Intent Detector<br/>(Rule-based classification)"]
        RAGEngine["RAG Engine<br/>(Retrieval + Synthesis)"]
        ToolEngine["Tool Engine<br/>(HRIS, search, etc)"]
    end
    
    subgraph RAG_Components["RAG Components"]
        VectorDB["Vector Search<br/>(pgvector client)"]
        LLMClient["LLM Client<br/>(Gemini/Claude wrapper)"]
        PromptBuilder["Prompt Builder<br/>(Context assembly)"]
        ResponseProcessor["Response Processor<br/>(Validation, citation)"]
    end
    
    subgraph Tool_Components["Tool Components"]
        HRISTool["HRIS Tool<br/>(Employee, leave, attendance)"]
        SearchTool["Search Tool<br/>(BM25 fallback)"]
        ContextTool["Context Tool<br/>(Conversation history)"]
    end
    
    subgraph Data_Access["Data Access Layer"]
        UserDAO["User DAO"]
        ConversationDAO["Conversation DAO"]
        DocumentDAO["Document DAO"]
        AuditLogDAO["Audit Log DAO"]
    end
    
    subgraph External["External Services"]
        PostgreSQL["PostgreSQL<br/>Database"]
        LLMService["LLM Service<br/>(Gemini/Claude API)"]
        HRISService["HRIS REST API<br/>(Company system)"]
    end
    
    subgraph Utilities["Utilities"]
        Logger["Structured Logger<br/>(structlog)"]
        Cache["Cache Manager<br/>(In-memory + Redis)"]
        Validator["Validation<br/>(Pydantic)"]
    end
    
    %% Data flow
    Router -->|Process request| AuthMW
    AuthMW -->|Authenticated| RateLimitMW
    RateLimitMW -->|Within limits| QueryOrchestrator
    
    QueryOrchestrator -->|Parse intent| IntentDetector
    IntentDetector -->|Routing decision| RAGEngine
    IntentDetector -->|Routing decision| ToolEngine
    
    RAGEngine -->|Retrieve docs| VectorDB
    RAGEngine -->|Assemble context| PromptBuilder
    PromptBuilder -->|Generate response| LLMClient
    LLMClient -->|Validate & cite| ResponseProcessor
    
    ToolEngine -->|Call tools| HRISTool
    ToolEngine -->|Fallback search| SearchTool
    
    RAGEngine -->|Fetch context| ContextTool
    
    VectorDB -->|Query| PostgreSQL
    LLMClient -->|API call| LLMService
    HRISTool -->|API call| HRISService
    
    QueryOrchestrator -->|Save| AuditLogDAO
    AuditLogDAO -->|Persist| PostgreSQL
    
    QueryOrchestrator -->|Logging| Logger
    QueryOrchestrator -->|Cache hit?| Cache
    QueryOrchestrator -->|Validate input| Validator
    
    ErrorHandler -->|Catch errors| Logger
    MetricsMiddleware -->|Collect metrics| Logger
    
    style API_Layer fill:#c8e6c9
    style Middleware_Layer fill:#ffccbc
    style Service_Layer fill:#bbdefb
    style RAG_Components fill:#e1bee7
    style Tool_Components fill:#fff9c4
    style Data_Access fill:#b2dfdb
    style External fill:#efebe9
    style Utilities fill:#f0f4c3
```

---

## 2. Component Responsibilities

### 2.1 API / Routing Layer

**HTTP Router**
```python
# Routes exposed
POST /api/v1/chat
  - User sends query
  - Returns answer + sources + confidence

GET /api/v1/conversations/{id}
  - Retrieve conversation history
  
POST /api/v1/documents
  - Admin uploads policy document
  
GET /api/v1/analytics/dashboard
  - Metrics and KPIs

POST /api/v1/feedback
  - User rates response

GET /health
  - System health status
```

**WebSocket Handler**
- Real-time updates for admin dashboard
- Metrics streaming (live query latency, active users)
- Document ingestion progress

---

### 2.2 Middleware & Cross-Cutting Concerns

**Auth Middleware (JWT Validation)**
```python
# Validates JWT token on every request
header_token = request.headers.get("Authorization")
payload = jwt.decode(header_token, secret_key)
user_id = payload["sub"]
role = payload["role"]
request.state.user_id = user_id
request.state.role = role
```

**Rate Limiter (Token Bucket)**
```python
# Per-user rate limiting: 100 requests/minute
redis_key = f"rate_limit:{user_id}"
current_tokens = redis.get(redis_key) or 100
if current_tokens > 0:
    redis.decr(redis_key)
    proceed_with_request()
else:
    return 429 Too Many Requests
```

**CORS Handler**
- Allow requests from react admin domain
- Allow requests from WhatsApp webhook domain

**Error Handler (Exception Catching)**
- Catches all exceptions before returning to user
- Returns appropriate HTTP status code (500, 400, 401, etc.)
- Logs full stack trace for debugging
- Returns user-friendly error message

**Metrics Middleware**
- Records response time, status code for every request
- Exposes metrics endpoint for Prometheus scraping

---

### 2.3 Service Layer

**Query Orchestrator** (Main workflow)
```python
def handle_query(user_id, message_text):
    # 1. Validate input
    # 2. Fetch user role (for permissions)
    # 3. Detect intent
    # 4. Route to RAG or Tool engine
    # 5. Generate response
    # 6. Validate response (hallucination check)
    # 7. Log to audit trail
    # 8. Return to user
```

**Intent Detector** (Rule-based classification)
```python
# Examples of intent types:
- "knowledge_query": "What is the leave policy?" → RAG
- "balance_check": "How many days left?" → Tool (HRIS)
- "form_help": "How do I submit expense?" → RAG
- "small_talk": "Hi" → Template response
- "out_of_scope": "What's the CEO email?" → Escalate to HR

# Implementation: Rule-based regex + LLM classification
# Fast rules first (regex), fallback to LLM if ambiguous
```

**RAG Engine**
- Orchestrates retrieval and synthesis
- Handles multiple document types (policies, FAQs, forms)
- Merges tool results with RAG answers

**Tool Engine**
- Routes to appropriate tool based on intent
- Handles tool failures gracefully
- Caches HRIS results (5 minute TTL)

---

### 2.4 RAG Components

**Vector Search** (pgvector client)
```python
# Pseudo-code
query_text = "What is the leave policy?"
query_vector = embedding_api.embed(query_text)  # 1536 dims
results = db.query("""
  SELECT chunk_id, text_content, similarity
  FROM embeddings
  WHERE chunk_id IN document_chunks
  ORDER BY embedding <-> %s  -- cosine distance operator
  LIMIT 5
""", query_vector)
# Returns: [(chunk_1, 0.92), (chunk_2, 0.88), ...]
```

**LLM Client** (Wrapper for Gemini/Claude/GPT)
```python
# Abstraction layer for LLM providers
class LLMProvider:
  def generate(context, question) -> str
  def embed(text) -> Vector

class GeminiProvider(LLMProvider):
  # Calls Google Gemini API

class ClaudeProvider(LLMProvider):
  # Calls Anthropic Claude API

# Usage: provider = LLMProvider.create(config.LLM_PROVIDER)
```

**Prompt Builder** (Context assembly)
```python
# Constructs prompt with instructions + context + question
system_prompt = """You are an HR assistant.
Rules:
- Only answer based on provided documents
- If unsure, say 'I don't know'
- Cite sources for answers
- Keep responses under 200 words"""

context = "\n".join([
  f"[{chunk_id}] {text}"
  for chunk_id, text in retrieved_docs
])

user_message = f"""Based on the following documents:
{context}

Answer this question: {question}
Include citation like [SOURCE_DOC_1]"""

messages = [
  {"role": "system", "content": system_prompt},
  {"role": "user", "content": user_message}
]
```

**Response Processor** (Validation, citation)
```python
def process_response(raw_response):
  # 1. Extract citations [SOURCE_1] from response
  # 2. Validate citations exist
  # 3. Mask PII if detected
  # 4. Score hallucination likelihood
  # 5. Return structured response
  
return {
  "text": "Answer text...",
  "citations": ["doc_123", "doc_456"],
  "confidence": 0.95,  # Based on source relevance
  "hallucination_score": 0.05
}
```

---

### 2.5 Tool Components

**HRIS Tool** (Employee data)
```python
class HRISTool:
  def lookup_employee(employee_id):
    # Caches result for 5 min
    # GET /api/hris/employees/{id}
    # Returns: name, department, role, manager
  
  def get_leave_balance(employee_id):
    # GET /api/hris/employees/{id}/leave
    # Returns: annual, sick, maternity balances
  
  def get_attendance(employee_id, month):
    # GET /api/hris/employees/{id}/attendance
    # Returns: present, absent, leave, WFH count
```

**Search Tool** (BM25 fallback)
```python
# If vector search fails or returns low confidence:
def bm25_search(query):
  # Full-text search in PostgreSQL
  # SELECT * FROM documents
  # WHERE documents @@ plainto_tsquery('query')
  # ORDER BY ts_rank()
```

**Context Tool** (Conversation history)
```python
def get_conversation_context(user_id, limit=10):
  # Retrieve last N messages from user's conversation
  # Useful for follow-up questions
  # Example: "Yes, but for other leaves?" 
  #          → Use previous answer about leave types as context
```

---

### 2.6 Data Access Layer (DAO Pattern)

**Pattern Explanation:**
DAO (Data Access Object) separates data access logic from business logic. Each entity (User, Conversation, Document) has its DAO.

```python
# User DAO
class UserDAO:
  def get_by_id(user_id):
    # SELECT * FROM users WHERE user_id = %s
  def get_by_whatsapp_id(whatsapp_id):
  def create(whatsapp_id, name, email):
    # INSERT INTO users (...)
  def update_role(user_id, role):

# Conversation DAO  
class ConversationDAO:
  def get_by_id(conversation_id):
  def create(user_id, topic):
    # INSERT INTO conversations (...)
  def add_message(conversation_id, sender, content):
  def get_messages(conversation_id, limit=50):
  
# Document DAO
class DocumentDAO:
  def get_chunks_by_ids(chunk_ids):
    # SELECT * FROM document_chunks WHERE chunk_id = ANY(%s)
  def search_by_vector(embedding_vector, k=5):
    # SELECT ... ORDER BY embedding <-> %s LIMIT k
  def create_document(title, category, content):
  def create_chunks(document_id, chunks):
    # Batch insert chunks
  def create_embeddings(chunk_ids, embeddings):
    # Batch insert embeddings

# Audit Log DAO
class AuditLogDAO:
  def log_query(user_id, query_text, response_text, sources, confidence):
    # INSERT INTO audit_logs
```

**Benefits:**
- Single place to modify database queries
- Easy to add caching layer
- Testable with mock DAO
- Clear separation of concerns

---

## 3. Component Interactions - Query Flow

```mermaid
sequenceDiagram
    participant User as User<br/>(WhatsApp)
    participant OpenWA as OpenWA<br/>Gateway
    participant Router as HTTP<br/>Router
    participant Auth as Auth MW
    participant RateLimit as Rate Limit
    participant Orchestrator as Query<br/>Orchestrator
    participant Intent as Intent<br/>Detector
    participant RAG as RAG Engine
    participant VectorDB as Vector<br/>Search
    participant LLM as LLM Client
    participant AuditDAO as Audit DAO
    participant Postgres as PostgreSQL
    
    User->>OpenWA: Send WhatsApp message
    OpenWA->>Router: HTTP POST /chat<br/>{"message": "What is leave policy?"}
    
    Router->>Auth: Validate JWT
    Auth->>Router: ✓ Authenticated
    
    Router->>RateLimit: Check rate limit
    RateLimit->>Router: ✓ Within limits
    
    Router->>Orchestrator: handle_query()
    
    Orchestrator->>Intent: detect_intent()
    Intent->>Orchestrator: "knowledge_query"
    
    Orchestrator->>RAG: generate_answer()
    
    RAG->>VectorDB: search_similar_docs()
    VectorDB->>Postgres: SELECT from embeddings<br/>ORDER BY embedding <-> query_vector
    Postgres->>VectorDB: Top-5 documents
    VectorDB->>RAG: [("doc_1", "leave policy text", 0.92), ...]
    
    RAG->>LLM: generate_content()<br/>System + Context + Question
    LLM->>LLM: Call Gemini API
    LLM->>RAG: Response with citations
    
    RAG->>Orchestrator: Validated response
    
    Orchestrator->>AuditDAO: log_query()
    AuditDAO->>Postgres: INSERT INTO audit_logs
    
    Orchestrator->>Router: {"response": "...", "sources": [...]}
    Router->>OpenWA: HTTP 200 with response
    OpenWA->>User: Send WhatsApp message
```

---

## 4. Component Dependency Graph

```mermaid
graph TB
    Router["Router<br/>(Entry point)"]
    
    Router -->|depends| AuthMW["Auth MW"]
    Router -->|depends| RateLimitMW["Rate Limit MW"]
    Router -->|depends| ErrorHandler["Error Handler"]
    Router -->|depends| MetricsMW["Metrics MW"]
    
    ErrorHandler -->|uses| Logger["Logger"]
    MetricsMW -->|uses| Logger
    
    AuthMW -->|uses| Validator["Validator"]
    RateLimitMW -->|uses| Cache["Cache"]
    
    Router -->|depends| Orchestrator["Query Orchestrator"]
    
    Orchestrator -->|uses| IntentDetector["Intent Detector"]
    Orchestrator -->|uses| RAGEngine["RAG Engine"]
    Orchestrator -->|uses| ToolEngine["Tool Engine"]
    Orchestrator -->|uses| Logger
    Orchestrator -->|uses| AuditDAO["Audit DAO"]
    
    IntentDetector -->|uses| Validator
    
    RAGEngine -->|uses| VectorDB["Vector Search<br/>(pgvector)"]
    RAGEngine -->|uses| LLMClient["LLM Client"]
    RAGEngine -->|uses| PromptBuilder["Prompt Builder"]
    RAGEngine -->|uses| ResponseProcessor["Response Processor"]
    RAGEngine -->|uses| DocumentDAO["Document DAO"]
    RAGEngine -->|uses| Logger
    
    ToolEngine -->|uses| HRISTool["HRIS Tool"]
    ToolEngine -->|uses| SearchTool["Search Tool"]
    ToolEngine -->|uses| Cache
    ToolEngine -->|uses| Logger
    
    VectorDB -->|queries| Postgres["PostgreSQL"]
    DocumentDAO -->|queries| Postgres
    AuditDAO -->|queries| Postgres
    
    LLMClient -->|calls| LLMService["LLM API<br/>(Gemini/Claude)"]
    HRISTool -->|calls| HRISService["HRIS API"]
    
    Validator -->|uses| Pydantic["Pydantic<br/>(Schema validation)"]
    Logger -->|uses| Structlog["Structlog<br/>(JSON logging)"]
    
    style Router fill:#c8e6c9
    style Orchestrator fill:#bbdefb
    style RAGEngine fill:#e1bee7
    style ToolEngine fill:#fff9c4
    style Postgres fill:#b2dfdb
    style LLMService fill:#ffccbc
```

---

## 5. Component Deployment and Isolation

**Single Container (FastAPI):**
- All components run in same Python process
- Shared connection pool to PostgreSQL
- In-memory cache (not distributed)
- Suitable for Phase 1-2 (single VPS)

**Multi-Container Deployment (Phase 3+):**
```
Container A: FastAPI Instance 1
  - Router, Middleware, Orchestrator, RAG Engine, Tools
  
Container B: FastAPI Instance 2
  - (Same components, load balanced)

Shared:
  - PostgreSQL (single database)
  - Redis (distributed cache)
  - LLM API (shared quota)
  
Load Balancer:
  - Nginx or cloud load balancer
  - Distributes requests across Container A, B, ...
```

**Scaling Considerations:**
- RAG Engine CPU-bound (LLM API call): Horizontal scaling helps latency
- VectorDB query (pgvector): Vertical scaling (larger instance) or read replicas
- Cache layer: Distributed Redis if deploying multiple FastAPI instances

---

**Document Version:** 1.0  
**Status:** Final
