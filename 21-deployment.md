# Deployment Strategy

## 1. VPS Deployment (Phase 1)

```bash
# Prerequisites
- Ubuntu 22.04 LTS
- 2 vCPU, 2GB RAM, 30GB SSD
- Public IP with domain SSL certificate
- Docker and Docker Compose

# Step 1: Clone repository
git clone https://github.com/company/hrbot.git
cd hrbot

# Step 2: Environment setup
cp .env.example .env
# Edit .env with API keys, secrets

# Step 3: Deploy with Docker Compose
docker-compose -f docker-compose.yml up -d

# Step 4: Verify deployment
docker ps  # Should show 4 containers running
curl http://localhost:8000/health  # Should return 200 OK
```

## 2. Docker Compose Configuration

```yaml
version: '3.8'

services:
  openwa:
    image: openwa/openwa:latest
    ports:
      - "3000:3000"
    volumes:
      - ./config/openwa_session:/root/.openwa
    environment:
      - FASTAPI_URL=http://fastapi:8000
    restart: unless-stopped
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:3000/health"]
      interval: 60s
      timeout: 10s
      retries: 3

  fastapi:
    build: ./backend
    ports:
      - "8000:8000"
    environment:
      - DATABASE_URL=postgresql+asyncpg://postgres:${DB_PASSWORD}@postgres:5432/hrbot_db
      - LLM_API_KEY=${GEMINI_API_KEY}
      - JWT_SECRET=${JWT_SECRET}
    depends_on:
      postgres:
        condition: service_healthy
    restart: unless-stopped
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8000/health"]
      interval: 30s
      timeout: 10s
      retries: 3

  postgres:
    image: postgres:15-alpine
    environment:
      POSTGRES_DB: hrbot_db
      POSTGRES_PASSWORD: ${DB_PASSWORD}
    volumes:
      - postgres_data:/var/lib/postgresql/data
      - ./init.sql:/docker-entrypoint-initdb.d/init.sql
    restart: unless-stopped
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres"]
      interval: 10s
      timeout: 5s
      retries: 5

  react:
    build: ./frontend
    ports:
      - "3001:3000"
    restart: unless-stopped

volumes:
  postgres_data:
```

## 3. SSL/TLS Setup

```bash
# Use Let's Encrypt for free SSL
sudo apt install certbot python3-certbot-nginx

# Get certificate
sudo certbot certonly --standalone -d yourdomain.com -d www.yourdomain.com

# Configure Nginx
server {
    listen 443 ssl http2;
    server_name yourdomain.com;
    
    ssl_certificate /etc/letsencrypt/live/yourdomain.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/yourdomain.com/privkey.pem;
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_ciphers HIGH:!aNULL:!MD5;
}

# Auto-renewal
sudo systemctl enable certbot.timer
sudo systemctl start certbot.timer
```

## 4. Database Initialization

```sql
-- init.sql (runs on first docker-compose up)
CREATE EXTENSION IF NOT EXISTS vector;
CREATE EXTENSION IF NOT EXISTS pgcrypto;

-- Run all table creation scripts
\i ./database/schema.sql

-- Create indexes
\i ./database/indexes.sql

-- Insert initial settings
INSERT INTO settings (setting_key, setting_value, data_type)
VALUES ('LLM_PROVIDER', 'gemini', 'string');
```

---

**Document Version:** 1.0  
**Status:** Final
