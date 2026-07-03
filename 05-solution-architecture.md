# Solution Architecture

## 1. Architecture Overview

The AI-powered HR Virtual Assistant is built on a **Retrieval-Augmented Generation (RAG)** architecture, where user queries are answered by combining:

1. **Semantic search** over company documents (vector database)
2. **Dynamic tool calling** to fetch real-time data (HRIS, employee records)
3. **Large Language Model** (LLM) synthesis of retrieved context into natural responses

This architecture is **model-agnostic** (can swap Gemini ↔ Claude ↔ GPT), **scalable** (from 100 to 2000+ employees), and **cost-efficient** (single VPS deployment).

### Why RAG Instead of Fine-Tuning?

| Approach | Cost | Update Speed | Knowledge Freshness | Implementation |
|----------|------|--------------|-------------------|-----------------|
| **RAG (Chosen)** | $150-300/mo (API) | Minutes to hours | Immediate updates | 4-6 weeks |
| Fine-tuning | $5K-15K one-time + $300/mo | Days to weeks | Stale (requires retraining) | 8-12 weeks |
| Prompt engineering only | $0 | Minutes | Manual prompt updates only | High hallucination risk |

**RAG wins because:**
- Knowledge base updates instantly when HR uploads new policy
- No retraining cycles required for policy changes
- Lower latency (only 1-2 forward passes through LLM, not fine-tuning training)
- Auditable: Can show which document each answer comes from
- Hallucination rate <2% with proper guardrails

---

## 2. High-Level Architecture Diagram

```mermaid
graph TB
    User["👤 Employee<br/>(WhatsApp)"]
    
    subgraph External["External Systems"]
        WA["WhatsApp Servers"]
        HRISExternal["HRIS System<br/>(Existing)"]
        GeminiAPI["Gemini Flash API<br/>(Google Cloud)"]
    end
    
    subgraph VPS["Single VPS (2vCPU, 2GB RAM)"]
        subgraph Gateway["Gateway Layer"]
            OpenWA["OpenWA<br/>WhatsApp Gateway"]
        end
        
        subgraph API["API Layer"]
            FastAPI["FastAPI<br/>Application Server"]
        end
        
        subgraph Logic["Business Logic Layer"]
            QueryParser["Query Parser<br/>(Intent Detection)"]
            RAG["RAG Pipeline<br/>(Retrieval + Synthesis)"]
            ToolCaller["Tool Caller<br/>(HRIS API, etc)"]
            ResponseFormatter["Response Formatter"]
        end
        
        subgraph Storage["Storage Layer"]
            PostgreSQL["PostgreSQL<br/>(Data + Vectors)"]
            pgvector["pgvector<br/>(Vector Search)"]
        end
    end
    
    User -->|Send Query| WA
    WA -->|Webhook| OpenWA
    OpenWA -->|HTTP| FastAPI
    
    FastAPI --> QueryParser
    QueryParser --> RAG
    RAG -->|Search| pgvector
    pgvector -->|Query| PostgreSQL
    
    QueryParser -->|Check Intent| ToolCaller
    ToolCaller -->|REST Call| HRISExternal
    
    RAG -->|API Call| GeminiAPI
    GeminiAPI -->|Response| RAG
    
    RAG --> ResponseFormatter
    ResponseFormatter -->|Format| FastAPI
    FastAPI -->|HTTP| OpenWA
    OpenWA -->|Send Message| WA
    WA -->|Display| User
    
    PostgreSQL ---|Persists| FastAPI
```

---

## 3. System Context Diagram (C4 Model - Level 0)

```mermaid
graph LR
    HR["HR Team<br/>(Admin)"]
    Employee["Employee<br/>(User)"]
    Manager["Manager<br/>(Approver)"]
    
    subgraph System["HR Virtual Assistant"]
        AI["AI Platform"]
    end
    
    subgraph External["External Systems"]
        WhatsApp["WhatsApp<br/>(Messaging)"]
        HRIS["HRIS System<br/>(Employee Data)"]
        Email["Email System<br/>(Notifications)"]
    end
    
    Employee -->|"Ask Questions"| System
    System -->|"Send Responses"| WhatsApp
    WhatsApp -->|"Display"| Employee
    
    HR -->|"Manage Knowledge"| System
    System -->|"Query Employee Data"| HRIS
    HRIS -->|"Return Data"| System
    
    Manager -->|"Receive Requests"| Email
    System -->|"Send Notifications"| Email
    
    style System fill:#e1f5ff
    style External fill:#fff3e0
```

---

## 4. Container Diagram (C4 Model - Level 1)

```mermaid
graph TB
    subgraph Users["Users"]
        U1["👤 Employee"]
        U2["👤 HR Staff"]
    end
    
    subgraph WhatsApp["WhatsApp"]
        WA["WhatsApp Service"]
    end
    
    subgraph VPS["VPS (Ubuntu Docker)"]
        subgraph Docker["Docker Containers"]
            WA_Container["Container: OpenWA<br/>WhatsApp Gateway<br/>(Node.js)"]
            API_Container["Container: FastAPI<br/>REST API & WebSocket<br/>(Python)"]
            WebUI_Container["Container: Admin Dashboard<br/>(React)"]
        end
        
        subgraph Storage_Internal["Storage (Same VPS)"]
            PG["Container: PostgreSQL<br/>Relational Data<br/>+ pgvector"]
        end
    end
    
    subgraph External["External Services"]
        HRIS["HRIS REST API<br/>(Existing System)"]
        LLM["LLM API<br/>(Gemini Flash<br/>Primary)"]
        LLM_Fallback["LLM Fallback<br/>(Claude/GPT<br/>Optional)"]
        Email_Svc["Email Service<br/>(SMTP)"]
        S3["Cloud Storage<br/>(Backups)"]
    end
    
    U1 -->|"Message"| WA
    WA -->|"Webhook"| WA_Container
    
    U2 -->|"Browse"| WebUI_Container
    
    WA_Container -->|"HTTP"| API_Container
    WebUI_Container -->|"API Calls"| API_Container
    
    API_Container -->|"Query"| PG
    API_Container -->|"Call"| LLM
    API_Container -->|"Fallback"| LLM_Fallback
    API_Container -->|"Query"| HRIS
    API_Container -->|"Send"| Email_Svc
    
    PG -->|"Backup"| S3
    
    WA_Container -->|"Send"| WA
    WA -->|"Message"| U1
    
    style VPS fill:#c8e6c9
    style Docker fill:#e0f2f1
    style Storage_Internal fill:#ffe0b2
    style External fill:#ffccbc
```

---

## 5. Component Diagram (C4 Model - Level 2)

```mermaid
graph TB
    subgraph FastAPI_Internal["FastAPI Application"]
        HTTPRouter["HTTP Router<br/>(Chat, Health, Admin)"]
        AuthMiddleware["Auth Middleware<br/>(JWT, RBAC)"]
        RateLimiter["Rate Limiter<br/>(100 req/min)"]
        
        QueryHandler["Query Handler<br/>(Main orchestrator)"]
        IntentDetector["Intent Detector<br/>(Rule-based)"]
        RAGPipeline["RAG Pipeline"]
        ToolExecutor["Tool Executor"]
        ErrorHandler["Error Handler<br/>(Graceful fallback)"]
        
        MetricsCollector["Metrics Collector<br/>(Prometheus)"]
        AuditLogger["Audit Logger<br/>(Immutable logs)"]
    end
    
    subgraph RAG_Internal["RAG Pipeline"]
        VectorSearcher["Vector Searcher<br/>(pgvector)"]
        DocumentRetriever["Document Retriever<br/>(Query builder)"]
        PromptComposer["Prompt Composer<br/>(Context assembly)"]
        LLMCaller["LLM Caller<br/>(API client)"]
        ResponseCleaner["Response Cleaner<br/>(PII masking)"]
    end
    
    subgraph Tool_Internal["Tool Executor"]
        HRISTool["HRIS Tool<br/>(Employee, Leave, Attend)"]
        SearchTool["Search Tool<br/>(Doc search)"]
        ContextTool["Context Tool<br/>(Conversation history)"]
    end
    
    subgraph DB_Internal["PostgreSQL + pgvector"]
        UsersTable["users<br/>(auth, roles)"]
        ConversationsTable["conversations<br/>(chat history)"]
        DocumentChunksTable["document_chunks<br/>(split docs)"]
        EmbeddingsTable["embeddings<br/>(vectors)"]
        HRISCacheTable["hris_cache<br/>(leave, attend)"]
        AuditLogsTable["audit_logs<br/>(immutable)"]
    end
    
    OpenWA -->|"Receive Message"| HTTPRouter
    HTTPRouter -->|"Route"| AuthMiddleware
    AuthMiddleware -->|"Check Token"| RateLimiter
    RateLimiter -->|"Allow"| QueryHandler
    
    QueryHandler -->|"Parse"| IntentDetector
    IntentDetector -->|"Route"| RAGPipeline
    IntentDetector -->|"Route"| ToolExecutor
    
    RAGPipeline -->|"Retrieve"| VectorSearcher
    VectorSearcher -->|"Search"| DocumentRetriever
    DocumentRetriever -->|"Query"| EmbeddingsTable
    DocumentRetriever -->|"Fetch"| DocumentChunksTable
    
    PromptComposer -->|"Build"| LLMCaller
    LLMCaller -->|"Call"| LLMService["LLM API"]
    LLMCaller -->|"Response"| ResponseCleaner
    
    ToolExecutor -->|"Call"| HRISTool
    HRISTool -->|"Check Cache"| HRISCacheTable
    
    ResponseCleaner -->|"Format"| QueryHandler
    QueryHandler -->|"Collect"| MetricsCollector
    QueryHandler -->|"Log"| AuditLogger
    
    AuditLogger -->|"Persist"| AuditLogsTable
    MetricsCollector -->|"Expose"| PrometheusMetrics["Prometheus Metrics"]
    
    QueryHandler -->|"Error"| ErrorHandler
    ErrorHandler -->|"Fallback Response"| QueryHandler
    
    style FastAPI_Internal fill:#c8e6c9
    style RAG_Internal fill:#bbdefb
    style Tool_Internal fill:#ffccbc
    style DB_Internal fill:#ffe0b2
```

---

## 6. Data Flow Diagram

### 6.1 Query Processing Flow

```mermaid
graph TD
    Start["User sends query<br/>via WhatsApp"] --> 1["1. Ingest Message<br/>(OpenWA gateway)"]
    1 --> 2["2. Parse & Authenticate<br/>(FastAPI middleware)"]
    2 --> 3["3. Detect Intent<br/>(Rule-based classifier)"]
    
    3 --> 4{Intent Type?}
    
    4 -->|Knowledge Q| 5["RAG Pipeline"]
    4 -->|Tool Call| 6["Tool Executor"]
    4 -->|Hybrid| 7["Both RAG + Tool"]
    
    5 --> 5a["Vector Search<br/>(pgvector)"]
    5a --> 5b["Retrieve Top-5 Docs"]
    5b --> 5c["Build Context"]
    5c --> 5d["Call LLM"]
    5d --> 5e["Parse Response"]
    
    6 --> 6a["Call HRIS API"]
    6a --> 6b["Format Result"]
    
    7 --> 7a["Execute Tool"]
    7a --> 7b["RAG with Tool Result"]
    7b --> 5d
    
    5e --> 8["Validation<br/>(Hallucination check)"]
    6b --> 8
    
    8 --> 9["Add Citation<br/>(Document sources)"]
    9 --> 10["Audit Log Entry"]
    10 --> 11["Format for WhatsApp"]
    11 --> 12["Send Response"]
    12 --> End["User receives answer"]
    
    style 5 fill:#bbdefb
    style 6 fill:#ffccbc
    style 8 fill:#c8e6c9
    style 12 fill:#e1f5ff
```

### 6.2 Document Ingestion Flow

```mermaid
graph TD
    Start["HR uploads new policy<br/>(Admin Dashboard)"] --> 1["1. Receive File<br/>(PDF/DOCX)"]
    1 --> 2["2. Extract Text<br/>(PDF parser)"]
    2 --> 3["3. Split into Chunks<br/>(Semantic chunking)"]
    3 --> 4["4. Generate Embeddings<br/>(Gemini Embeddings API)"]
    4 --> 5["5. Store in PostgreSQL<br/>(document_chunks)"]
    5 --> 6["6. Index in pgvector"]
    6 --> 7["7. Update Knowledge Version<br/>(track changes)"]
    7 --> 8["8. Notify Users<br/>(Policy update message)"]
    8 --> End["New knowledge available"]
    
    style 2 fill:#ffccbc
    style 4 fill:#bbdefb
    style 6 fill:#ffe0b2
    style 8 fill:#c8e6c9
```

---

## 7. Deployment Architecture

```mermaid
graph TB
    subgraph Internet["Internet"]
        User["👤 User<br/>(WhatsApp)"]
        HRISServer["HRIS Server<br/>(Internal Network)"]
    end
    
    subgraph Firewall["Corporate Firewall"]
    end
    
    subgraph VPS_Provider["VPS (Ubuntu 22.04)"]
        subgraph SystemD["Systemd Supervisor"]
            Docker["Docker Daemon"]
        end
        
        subgraph Docker_Network["Docker Network (bridge)"]
            OpenWA_C["Container 1: OpenWA<br/>Port 3000"]
            FastAPI_C["Container 2: FastAPI<br/>Port 8000"]
            React_C["Container 3: React UI<br/>Port 3001"]
        end
        
        subgraph Storage["Storage"]
            PG_C["Container 4: PostgreSQL<br/>Port 5432<br/>(persistent volume)"]
            Volumes["Volumes:<br/>- postgres_data<br/>- logs"]
        end
        
        subgraph Reverse_Proxy["Nginx Reverse Proxy<br/>(on host)"]
            Proxy["Port 80/443<br/>(SSL termination)"]
        end
    end
    
    User -->|HTTPS| Proxy
    Proxy -->|HTTP| OpenWA_C
    OpenWA_C -->|HTTP| FastAPI_C
    FastAPI_C -->|Query| PG_C
    FastAPI_C -->|REST| HRISServer
    
    FastAPI_C -->|Serve| React_C
    React_C -->|API| FastAPI_C
    
    style VPS_Provider fill:#c8e6c9
    style Docker_Network fill:#e0f2f1
    style Storage fill:#ffe0b2
    style Reverse_Proxy fill:#ffccbc
```

---

## 8. Deployment Topology (Phase 1-3 Scaling)

```mermaid
graph TB
    subgraph Phase1["Phase 1: 100 Employees<br/>(Single VPS)"]
        VPS1["2vCPU, 2GB RAM<br/>Docker Compose<br/>(OpenWA + FastAPI<br/>+ PostgreSQL)"]
    end
    
    subgraph Phase2["Phase 2: 500 Employees<br/>(Larger VPS)"]
        VPS2["4vCPU, 4GB RAM<br/>Docker Compose<br/>(Vertical scaling)"]
    end
    
    subgraph Phase3["Phase 3: 2000 Employees<br/>(Horizontal Scaling)"]
        LoadBalancer["Load Balancer<br/>(Nginx)"]
        
        FastAPI1["FastAPI-1<br/>(App server)"]
        FastAPI2["FastAPI-2<br/>(App server)"]
        FastAPI3["FastAPI-3<br/>(App server)"]
        
        PGPrimary["PostgreSQL Primary<br/>(Master)"]
        PGReplica["PostgreSQL Replica<br/>(Read-only)"]
        
        LoadBalancer --> FastAPI1
        LoadBalancer --> FastAPI2
        LoadBalancer --> FastAPI3
        
        FastAPI1 --> PGPrimary
        FastAPI2 --> PGReplica
        FastAPI3 --> PGPrimary
        
        PGPrimary -.->|replication| PGReplica
    end
    
    Phase1 -->|"Grow to 500 users"| Phase2
    Phase2 -->|"Grow to 2000 users"| Phase3
    
    style Phase1 fill:#c8e6c9
    style Phase2 fill:#bbdefb
    style Phase3 fill:#ffccbc
```

---

## 9. API Gateway and Authentication Flow

```mermaid
graph TD
    Client["Client<br/>(WhatsApp or Admin)"] --> 1["HTTPS Request"]
    1 --> 2["Nginx Reverse Proxy<br/>(TLS termination)"]
    2 --> 3["FastAPI Middleware<br/>(CORS check)"]
    3 --> 4{Auth Header Present?}
    
    4 -->|No| 5["WhatsApp Webhook<br/>(No auth required)<br/>Verify webhook signature"]
    4 -->|Yes| 6["Extract JWT Token"]
    
    6 --> 7["Validate JWT<br/>(signature, expiry)"]
    7 --> 8{Valid Token?}
    
    8 -->|No| 9["401 Unauthorized"]
    8 -->|Yes| 10["Decode Token<br/>(user_id, role)"]
    
    10 --> 11["Rate Limiter<br/>(100 req/min per user)"]
    11 --> 12{Rate Limit OK?}
    
    12 -->|No| 13["429 Too Many Requests"]
    12 -->|Yes| 14["RBAC Check<br/>(verify route permission)"]
    
    14 --> 15{Authorized?}
    15 -->|No| 16["403 Forbidden"]
    15 -->|Yes| 17["✓ Allow Request<br/>(route to handler)"]
    
    5 --> 17
    9 --> Client
    13 --> Client
    16 --> Client
    17 --> Handler["Route Handler<br/>(Business Logic)"]
    Handler --> Response["Response<br/>(JSON + Status)"]
    Response --> Client
    
    style 2 fill:#ffccbc
    style 7 fill:#f8bbd0
    style 11 fill:#e1bee7
    style 14 fill:#c5e1a5
    style 17 fill:#c8e6c9
```

---

## 10. Architectural Principles

| Principle | Implementation | Benefit |
|-----------|----------------|---------|
| **Separation of Concerns** | Layers: Gateway → API → Business Logic → Storage | Easy to modify, test, scale each layer independently |
| **Stateless Design** | All state in database; no in-memory session state | Enables horizontal scaling; easy failover |
| **RAG-First** | Answers grounded in documents, not hallucinations | Auditable, low hallucination risk, updateable without retraining |
| **Gradual Degradation** | Fallbacks at each layer (e.g., cache if vector search fails) | Higher availability; graceful degradation |
| **Single Database** | PostgreSQL with pgvector; no microservices | Simpler deployment; lower ops overhead; sufficient for scale |
| **Model Agnostic** | Abstract LLM interface; swappable providers | Avoids lock-in; can optimize cost/quality per use case |
| **Security by Default** | Encryption, audit logging, RBAC in core design | Compliance built-in, not bolted-on |
| **Cost Optimization** | Choose PostgreSQL over separate vector DB; FastAPI over Django | Saves ~$3K/year infrastructure cost |

---

**Document Version:** 1.0  
**Status:** Final
