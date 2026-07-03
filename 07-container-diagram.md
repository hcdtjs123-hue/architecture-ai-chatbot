# Container Diagram (C4 Level 1 - Detailed)

## 1. Container Overview

A "container" in C4 terminology is a significant architectural unit that executes independently. For this system, we have the following containers:

```mermaid
graph TB
    subgraph Outside["External (Outside VPS)"]
        WA_Service["WhatsApp Service<br/>(Cloud)"]
        LLM_API["LLM API<br/>(Gemini/Claude/GPT)"]
        HRIS_Server["HRIS System<br/>(Internal Network)"]
        Email_Service["Email Service<br/>(SMTP)"]
        Cloud_Storage["Cloud Storage<br/>(S3 Backups)"]
    end
    
    subgraph VPS["Single VPS Instance<br/>(Ubuntu 22.04 LTS)"]
        subgraph Docker_Compose["Docker Compose Orchestration"]
            
            subgraph Container1["Container 1: OpenWA Gateway"]
                OpenWA["OpenWA<br/>(Node.js App)<br/>- WhatsApp webhook receiver<br/>- Message parser<br/>- Rate limiter per user"]
                OpenWA_Logs["Local Logs"]
            end
            
            subgraph Container2["Container 2: FastAPI Backend"]
                FastAPI["FastAPI<br/>(Python 3.11)<br/>- REST API endpoints<br/>- WebSocket for admin UI<br/>- RAG orchestration<br/>- Tool execution"]
                FastAPI_Logs["Local Logs"]
            end
            
            subgraph Container3["Container 3: React Admin Dashboard"]
                React["React UI<br/>(Node.js)<br/>- Knowledge base management<br/>- User management<br/>- Analytics dashboard<br/>- Audit log viewer"]
                React_Build["Static Assets"]
            end
            
            subgraph Container4["Container 4: PostgreSQL"]
                PG["PostgreSQL 15<br/>(SQL + pgvector)<br/>- All application data<br/>- Vector embeddings<br/>- Audit logs"]
                PG_Volume["Persistent Volume:<br/>/var/lib/postgresql"]
            end
        end
        
        subgraph Volumes["Named Volumes"]
            Logs_Vol["logs/<br/>Application logs"]
            Config_Vol["config/<br/>Environment variables"]
        end
        
        subgraph Host["Host System"]
            Nginx["Nginx Reverse Proxy<br/>(TLS termination)<br/>Port 80/443"]
            Systemd["Systemd<br/>(Service management)"]
            CronJobs["Cron Jobs<br/>- Daily backups<br/>- Cache cleanup<br/>- Model downloads"]
        end
    end
    
    %% External connections
    WA_Service -->|HTTPS<br/>Webhook| Nginx
    Nginx -->|HTTP| OpenWA
    
    OpenWA -->|HTTP| FastAPI
    FastAPI -->|Query| PG
    
    FastAPI -->|HTTPS| LLM_API
    FastAPI -->|REST| HRIS_Server
    FastAPI -->|SMTP| Email_Service
    
    CronJobs -->|Upload<br/>Daily| Cloud_Storage
    PG -->|Backup<br/>Daily| Logs_Vol
    
    React -->|API| FastAPI
    Nginx -->|Serve<br/>Port 3001| React
    
    OpenWA --> OpenWA_Logs
    FastAPI --> FastAPI_Logs
    
    %% Styling
    style Container1 fill:#e3f2fd
    style Container2 fill:#c8e6c9
    style Container3 fill:#fff3e0
    style Container4 fill:#f3e5f5
    style Host fill:#ffebee
    style Outside fill:#e0e0e0
```

---

## 2. Container Specifications

### 2.1 Container 1: OpenWA WhatsApp Gateway

**Purpose:** Receive WhatsApp messages and forward to application

**Technology Stack:**
- Language: JavaScript/TypeScript
- Runtime: Node.js 18+
- Libraries: OpenWA, Express (for health checks)
- Port: 3000 (internal), 443 (external via nginx)

**Responsibilities:**
- Webhook receiver for WhatsApp messages
- WhatsApp message sender (outbound)
- Webhook signature verification (security)
- Rate limiting per WhatsApp user (abuse prevention)
- Message parsing (text, media, reactions)
- Error handling and retry logic

**Configuration:**
- `OPENWA_SESSION_DATA`: Stored in Docker named volume (persistent)
- `FASTAPI_URL`: URL of FastAPI backend
- `RATE_LIMIT_PER_USER`: 100 messages/minute (configurable)

**Data Flow (Inbound):**
```
WhatsApp User sends message
    ↓
WhatsApp Service
    ↓
OpenWA receives webhook
    ↓
Verify webhook signature (HMAC-SHA256)
    ↓
Rate limit check (per-user bucket)
    ↓
Parse message (extract text, sender, timestamp)
    ↓
Forward to FastAPI via HTTP POST /chat
    ↓
Receive response from FastAPI
    ↓
Send response back to WhatsApp user
```

**Health Check:**
- Endpoint: `GET /health`
- Response: `{"status": "ok", "uptime_seconds": 12345}`
- Monitored every 60 seconds

---

### 2.2 Container 2: FastAPI Backend

**Purpose:** Core application logic, RAG pipeline, API endpoints

**Technology Stack:**
- Language: Python 3.11
- Framework: FastAPI (async, performance-optimized)
- ORM: SQLAlchemy (async driver: asyncpg)
- Vector Client: pgvector-python
- API Clients: httpx (async HTTP), anthropic SDK, google-generativeai
- Logging: structlog (structured JSON logs)

**Responsibilities:**
- REST API endpoints (chat, admin, health)
- WebSocket connection for admin dashboard
- Authentication and authorization (JWT, RBAC)
- Rate limiting (token bucket per user)
- Intent detection and routing
- RAG pipeline orchestration
- Tool calling (HRIS API, etc.)
- Response generation via LLM
- Audit logging (all actions)
- Error handling and graceful fallback
- Metrics collection (Prometheus)

**Key Endpoints:**
```
POST /api/v1/chat
  Input: { "message": "What is leave policy?" }
  Output: { "response": "...", "sources": [...], "confidence": 0.95 }

GET /api/v1/health
  Output: { "status": "ok", "db": "connected", "llm": "available" }

POST /api/v1/documents
  (Admin) Upload new HR policy

GET /api/v1/conversations/{conversation_id}
  (User) View conversation history

GET /api/v1/analytics/dashboard
  (Admin) View metrics and insights
```

**Configuration Files:**
- `config/settings.py`: FastAPI settings (host, port, log level)
- `config/database.py`: PostgreSQL connection settings
- `config/llm_config.py`: LLM API keys and model choices
- `config/security.py`: JWT secrets, rate limit thresholds
- `.env`: Environment variables (never committed to git)

**Error Handling Strategy:**
```
If Vector Search fails
  → Fall back to keyword search (BM25)
  → If both fail: "I couldn't find that information"
  
If LLM API is down
  → Return cached responses if available
  → Otherwise: "I'm having trouble, please try again"
  
If HRIS API returns 500
  → Return cached employee data
  → Alert operations team
  
If database connection fails
  → All health checks fail
  → Container stops; Docker restarts it
```

---

### 2.3 Container 3: React Admin Dashboard

**Purpose:** Allow HR staff to manage knowledge base, view analytics, manage users

**Technology Stack:**
- Language: TypeScript
- Framework: React 18+
- UI Library: Material-UI (MUI)
- State Management: Redux or Zustand
- HTTP Client: Axios
- Build Tool: Vite
- Port: 3001 (internal), served via nginx

**Pages:**
1. **Knowledge Base Management**
   - Upload documents (PDF/DOCX)
   - Edit policy information
   - View document versions
   - Track which documents are used in responses

2. **User Management**
   - View all users
   - Assign roles
   - View activity by user
   - Block/disable users

3. **Analytics Dashboard**
   - Daily query volume
   - Top 10 questions
   - Unanswered questions (escalations)
   - Response satisfaction (NPS)
   - System health metrics

4. **Audit Log Viewer**
   - Search logs by user, date, action
   - View query and response text
   - Identify potential hallucinations
   - Export logs for compliance

5. **Settings**
   - LLM model selection (Gemini/Claude/GPT)
   - API rate limits
   - Temperature/sampling settings
   - Data retention policies

**Authentication:**
- JWT token obtained via login form
- Token stored in localStorage (secure cookie alternative not feasible without HTTPS domain)
- Token refreshed via refresh endpoint

---

### 2.4 Container 4: PostgreSQL Database

**Purpose:** Persistent data storage, vector search

**Technology Stack:**
- Database: PostgreSQL 15 (latest stable)
- Extension: pgvector (vector search)
- Extensions: uuid-ossp, hstore
- Replication: Not in Phase 1; added in Phase 3
- Persistent Volume: `/var/lib/postgresql`

**Data Stored:**
- User accounts and sessions
- Conversation history
- Document chunks and embeddings
- HRIS cache (employee data)
- Audit logs
- System settings
- Feedback ratings

**Performance Tuning (for 2vCPU/2GB RAM):**
```
# Memory Configuration
shared_buffers = 512MB (25% of RAM)
effective_cache_size = 1536MB (75% of RAM)
work_mem = 16MB (shared_buffers / max_connections)
maintenance_work_mem = 128MB

# Query Performance
random_page_cost = 1.1 (SSD)
effective_io_concurrency = 200

# Logging
log_min_duration_statement = 1000ms (log slow queries >1 second)
log_statement = 'mod' (log DDL and DML, not SELECT)
```

**Connection Pool:**
- pgBouncer (optional) if connection exhaustion occurs
- Initial config: max_connections = 200

**Backup Strategy:**
```
Daily full backup (Sunday midnight):
  pg_dump --format=custom --jobs=2 /backup/db_full_latest.dump

Hourly incremental (WAL archive):
  Archive to /backup/wal_archive/
  Retention: 7 days rolling

Off-site backup (weekly):
  Upload full_latest.dump to S3
  Retention: 30 days rolling
```

**Maintenance:**
- VACUUM: Auto-vacuum enabled (default settings adequate)
- ANALYZE: Auto-analyze enabled
- REINDEX: Weekly (during maintenance window)

---

## 3. Container Communication

### 3.1 Synchronous Communication

```mermaid
graph LR
    User["User<br/>(WhatsApp)"]
    
    WA["WhatsApp<br/>Service"]
    
    OpenWA_["OpenWA<br/>Container"]
    
    FastAPI_["FastAPI<br/>Container"]
    
    PG_["PostgreSQL<br/>Container"]
    
    LLM["LLM API<br/>(External)"]
    
    HRIS["HRIS System<br/>(External)"]
    
    User -->|1. Send message| WA
    WA -->|2. Webhook| OpenWA_
    OpenWA_ -->|3. HTTP POST /chat<br/>{'message': '...'}| FastAPI_
    FastAPI_ -->|4. Query| PG_
    PG_ -->|5. Return results| FastAPI_
    FastAPI_ -->|6. Call LLM<br/>With context| LLM
    LLM -->|7. Response| FastAPI_
    FastAPI_ -->|8. Query HRIS<br/>for leave data| HRIS
    HRIS -->|9. Return data| FastAPI_
    FastAPI_ -->|10. HTTP Response<br/>{'response': '...'}| OpenWA_
    OpenWA_ -->|11. Send message| WA
    WA -->|12. Display| User
    
    style OpenWA_ fill:#e3f2fd
    style FastAPI_ fill:#c8e6c9
    style PG_ fill:#f3e5f5
    style LLM fill:#ffccbc
    style HRIS fill:#ffccbc
```

**Typical Latency Breakdown:**
- Steps 1-2: 50ms (WhatsApp to webhook)
- Step 3: 100ms (OpenWA → FastAPI)
- Step 4-5: 200ms (database query)
- Step 6-7: 800ms (LLM generation with streaming)
- Step 8-9: 150ms (HRIS API call)
- Step 10-11: 100ms (response transmission)
- Step 12: 100ms (WhatsApp delivery)
- **Total P95: ~1.5 seconds**

### 3.2 Asynchronous Communication

**Future enhancements** (not in MVP):
- Message queue (e.g., RabbitMQ) for:
  - Batch document processing
  - Notification scheduling
  - Long-running analytics jobs

For MVP, synchronous communication sufficient due to <2 second latency requirement.

---

## 4. Container Networking

```mermaid
graph TB
    subgraph Internet["Internet"]
        User_Internet["User (WhatsApp)"]
    end
    
    subgraph Firewall["Firewall<br/>(Port Forwarding)"]
    end
    
    subgraph VPS["VPS Network (172.17.0.0/16)"]
        subgraph Host_Network["Host (172.17.0.1)"]
            Nginx_["Nginx<br/>(Port 443)"]
        end
        
        subgraph Docker_Network["Docker Bridge Network<br/>(172.17.0.0/16)"]
            OpenWA_IP["OpenWA<br/>(172.17.0.2:3000)"]
            FastAPI_IP["FastAPI<br/>(172.17.0.3:8000)"]
            React_IP["React<br/>(172.17.0.4:3000)"]
            PG_IP["PostgreSQL<br/>(172.17.0.5:5432)"]
        end
    end
    
    User_Internet -->|HTTPS<br/>Port 443| Firewall
    Firewall -->|Forward| Nginx_
    Nginx_ -->|Route<br/>to /webhook| OpenWA_IP
    Nginx_ -->|Route<br/>to /api| FastAPI_IP
    Nginx_ -->|Route<br/>to /admin| React_IP
    
    OpenWA_IP -->|HTTP<br/>localhost:8000| FastAPI_IP
    FastAPI_IP -->|TCP<br/>localhost:5432| PG_IP
    React_IP -->|HTTP<br/>localhost:8000| FastAPI_IP
    
    style Docker_Network fill:#e0f2f1
    style Nginx_ fill:#ffccbc
```

**Network Security:**
- Only Nginx exposed to internet (port 443)
- OpenWA, FastAPI, React, PostgreSQL on internal Docker bridge network
- Container-to-container communication via DNS names (docker-compose service names)
- PostgreSQL only accessible from FastAPI container (no external access)

**DNS Resolution (Docker Compose):**
```
# Inside FastAPI container:
postgresql://postgres:password@postgres:5432/hrbot_db

# Docker's embedded DNS resolves 'postgres' to container IP (172.17.0.5)
# Other containers resolve similarly: openwa, fastapi, react
```

---

## 5. Container Deployment (Docker Compose)

```yaml
version: '3.8'

services:
  # OpenWA WhatsApp Gateway
  openwa:
    image: openwa/openwa:latest
    container_name: hrbot_openwa
    ports:
      - "3000:3000"
    environment:
      - FASTAPI_URL=http://fastapi:8000
      - RATE_LIMIT_PER_USER=100
      - LOG_LEVEL=info
    volumes:
      - ./config/openwa_session:/root/.openwa  # Persistent session
      - logs:/var/log/openwa
    networks:
      - hrbot_network
    restart: unless-stopped
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:3000/health"]
      interval: 60s
      timeout: 10s
      retries: 3
      start_period: 30s

  # FastAPI Backend
  fastapi:
    build:
      context: ./backend
      dockerfile: Dockerfile
    container_name: hrbot_fastapi
    ports:
      - "8000:8000"
    environment:
      - DATABASE_URL=postgresql+asyncpg://postgres:postgres@postgres:5432/hrbot_db
      - LLM_API_KEY=${GEMINI_API_KEY}
      - LLM_PROVIDER=gemini
      - HRIS_API_URL=https://hris.internal/api
      - HRIS_API_KEY=${HRIS_API_KEY}
      - JWT_SECRET=${JWT_SECRET}
      - ENVIRONMENT=production
      - LOG_LEVEL=info
    volumes:
      - ./config:/app/config
      - logs:/var/log/fastapi
    depends_on:
      postgres:
        condition: service_healthy
    networks:
      - hrbot_network
    restart: unless-stopped
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8000/health"]
      interval: 30s
      timeout: 10s
      retries: 3

  # React Admin Dashboard
  react:
    build:
      context: ./frontend
      dockerfile: Dockerfile
    container_name: hrbot_react
    ports:
      - "3001:3000"
    environment:
      - REACT_APP_API_URL=http://localhost:8000
      - REACT_APP_ENVIRONMENT=production
    volumes:
      - logs:/var/log/react
    depends_on:
      - fastapi
    networks:
      - hrbot_network
    restart: unless-stopped

  # PostgreSQL Database
  postgres:
    image: postgres:15-alpine
    container_name: hrbot_postgres
    environment:
      POSTGRES_DB: hrbot_db
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: ${DB_PASSWORD}
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data
      - ./init.sql:/docker-entrypoint-initdb.d/init.sql  # Initialize DB
    networks:
      - hrbot_network
    restart: unless-stopped
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres -d hrbot_db"]
      interval: 10s
      timeout: 5s
      retries: 5
    # Performance tuning for 2GB RAM
    command: 
      - "postgres"
      - "-c"
      - "shared_buffers=512MB"
      - "-c"
      - "effective_cache_size=1536MB"
      - "-c"
      - "work_mem=16MB"
      - "-c"
      - "random_page_cost=1.1"

volumes:
  postgres_data:
    driver: local
  logs:
    driver: local

networks:
  hrbot_network:
    driver: bridge
    ipam:
      config:
        - subnet: 172.17.0.0/16
```

---

## 6. Container Lifecycle Management

### 6.1 Startup Sequence

```
1. Systemd detects docker-compose service needs restart
2. Systemd runs: docker-compose -f /app/docker-compose.yml up -d
3. Docker starts containers in dependency order:
   - postgres (first, must be healthy)
   - fastapi (waits for postgres health check)
   - openwa (depends on fastapi)
   - react (depends on fastapi)
4. Each container runs healthcheck
5. Systemd confirms all containers running
6. System considers deployment successful after 5 minutes with no crashes
```

### 6.2 Graceful Shutdown

```
1. Systemd sends SIGTERM to docker-compose
2. Docker sends SIGTERM to all containers (10 second timeout)
3. Containers:
   - fastapi: Stops accepting new requests, drains in-flight requests
   - postgres: Closes connections, syncs data
   - openwa: Closes WhatsApp connection
   - react: N/A (static assets)
4. After 10 seconds, docker-compose force-kills (SIGKILL) any remaining processes
5. Volumes preserved (postgres_data persists)
6. On restart, postgres recovers from WAL
```

---

**Document Version:** 1.0  
**Status:** Final
