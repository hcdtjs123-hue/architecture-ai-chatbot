# REST API Design

## 1. Chat Endpoint

```
POST /api/v1/chat
Content-Type: application/json
Authorization: Bearer {jwt_token}

Request:
{
  "message": "What is the leave policy?",
  "conversation_id": "uuid",  // Optional; creates new if omitted
  "context": {
    "language": "en",
    "timezone": "Asia/Jakarta"
  }
}

Response 200:
{
  "response": "Annual leave is 15 days per year...",
  "conversation_id": "uuid",
  "sources": ["POLICY_DOC_1"],
  "confidence": 0.92,
  "metadata": {
    "response_time_ms": 1200,
    "tokens_used": 245
  }
}

Response 400: Bad request (missing message)
Response 401: Unauthorized (invalid token)
Response 429: Rate limited (>100 req/min)
Response 500: Server error
```

## 2. Conversations Endpoint

```
GET /api/v1/conversations/{conversation_id}
Authorization: Bearer {jwt_token}

Response 200:
{
  "conversation_id": "uuid",
  "user_id": "uuid",
  "messages": [
    {
      "message_id": "uuid",
      "sender": "user",
      "content": "What is leave policy?",
      "timestamp": "2024-07-03T10:30:00Z"
    },
    {
      "message_id": "uuid",
      "sender": "bot",
      "content": "Annual leave is 15 days...",
      "sources": ["POLICY_DOC_1"],
      "timestamp": "2024-07-03T10:30:02Z"
    }
  ],
  "topic": "leave",
  "status": "active"
}
```

## 3. Documents Endpoint (Admin)

```
POST /api/v1/documents/upload
Authorization: Bearer {jwt_token}
Content-Type: multipart/form-data

Form data:
- file: <PDF/DOCX file>
- title: "Annual Leave Policy"
- category: "Policy"
- expires_at: "2025-07-03" (optional)

Response 200:
{
  "document_id": "uuid",
  "title": "Annual Leave Policy",
  "chunks": 25,
  "status": "processing",
  "message": "Document uploaded. Processing embeddings..."
}
```

## 4. Analytics Endpoint (Admin)

```
GET /api/v1/analytics/dashboard
Authorization: Bearer {jwt_token}

Response 200:
{
  "summary": {
    "total_queries_today": 450,
    "avg_response_time_ms": 1200,
    "user_satisfaction_nps": 65,
    "hallucination_rate": 0.015
  },
  "top_questions": [
    {"question": "leave policy", "count": 120},
    {"question": "benefits", "count": 95}
  ],
  "unanswered_queries": [
    {"query": "salary information", "count": 12}
  ],
  "system_health": {
    "uptime_percent": 99.7,
    "db_latency_ms": 45,
    "llm_latency_ms": 850
  }
}
```

## 5. Feedback Endpoint

```
POST /api/v1/feedback
Authorization: Bearer {jwt_token}

Request:
{
  "message_id": "uuid",
  "helpful": true,  // Boolean or 1-5 rating
  "comment": "Very helpful, thank you!"
}

Response 200:
{
  "status": "success",
  "feedback_id": "uuid"
}
```

## 6. Health Check

```
GET /health

Response 200:
{
  "status": "healthy",
  "timestamp": "2024-07-03T10:30:00Z",
  "components": {
    "database": "ok",
    "llm_api": "ok",
    "hris_api": "ok",
    "whatsapp_gateway": "ok"
  }
}
```

## 7. Authentication

```
POST /api/v1/auth/login

Request:
{
  "whatsapp_id": "+1234567890",
  "verification_code": "123456"  // OTP from WhatsApp
}

Response 200:
{
  "access_token": "eyJhbGci...",
  "token_type": "bearer",
  "expires_in": 86400,  // Seconds (24 hours)
  "user_id": "uuid",
  "role": "employee"
}
```

---

**Document Version:** 1.0  
**Status:** Final
