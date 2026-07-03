# Architecture Decision Records (ADRs)

## ADR-001: RAG over Fine-Tuning

**Status:** Accepted

**Context:**
Need to build HR assistant that answers company-specific policy questions without hallucinations.

**Decision:**
Use Retrieval-Augmented Generation (RAG) architecture over fine-tuning LLM.

**Rationale:**
- Policies change frequently; fine-tuning has 1-2 week lag
- RAG enables real-time knowledge updates
- Lower cost ($150/mo vs. $5K+ for fine-tuning)
- Auditable: Can cite which documents answer came from
- Hallucination rate <2% with guardrails

**Consequences:**
- Requires vector database (PostgreSQL + pgvector)
- Embedding generation costs (minimal ~$0.01/mo)
- Added latency from vector search (300ms, acceptable)

---

## ADR-002: Single VPS Deployment (No Kubernetes)

**Status:** Accepted

**Context:**
Need cost-effective deployment for 100-500 employees. Evaluate Kubernetes vs. Docker Compose.

**Decision:**
Use Docker Compose on single VPS for MVP. Migrate to Kubernetes only if scaling >2000 employees.

**Rationale:**
- Kubernetes overhead (learning curve, operational complexity) not justified for 100 employees
- Docker Compose sufficient for <200K queries/day
- Single VPS ($20/mo) vs. Kubernetes cluster ($100+/mo)
- Simpler debugging and operational tasks
- Vertical scaling first (2vCPU → 4vCPU → 8vCPU) before horizontal

**Consequences:**
- Single point of failure (mitigated by automated backups)
- Limited auto-scaling capabilities
- Will need migration plan for Phase 3 (2000+ employees)

---

## ADR-003: PostgreSQL + pgvector (No Separate Vector DB)

**Status:** Accepted

**Context:**
Need vector search for 50K+ document chunks. Evaluate Qdrant vs. pgvector.

**Decision:**
Use PostgreSQL with pgvector extension. No separate vector database.

**Rationale:**
- pgvector supports IVFFLAT indexing (fast approximate search)
- Single database reduces operational complexity
- Sufficient for <500K vectors (Phase 1-2)
- Transactions span both relational and vector data
- Cost: $0 incremental (already running PostgreSQL)
- Qdrant adds $50+/mo and operational overhead

**Consequences:**
- May need upgrade to Qdrant/Milvus at Phase 3+ (>1M vectors)
- pgvector indexing requires tuning (lists, probes parameters)

---

## ADR-004: Gemini Flash API (Primary) with Claude Fallback

**Status:** Accepted

**Context:**
Select LLM provider for RAG synthesis.

**Decision:**
Use Gemini Flash API as primary, Claude as fallback.

**Rationale:**
- Gemini Flash: Lowest cost ($0.075/1M input), fastest (800ms)
- Claude: Higher quality (88% vs. 78% MMLU) but 40x cost
- For HR domain (factual Q&A): Gemini Flash sufficient
- Quality improvement from Claude doesn't justify 40x cost increase at MVP stage
- Model-agnostic architecture allows future switching

**Consequences:**
- Hallucination rate 2-3% (managed via RAG + guardrails)
- May need to switch to Claude if hallucination becomes issue
- Vendor lock-in risk (mitigated by LLM provider abstraction)

---

## ADR-005: OpenWA Self-Hosted (No Official WhatsApp Business API)

**Status:** Accepted

**Context:**
Choose WhatsApp integration approach.

**Decision:**
Use OpenWA (self-hosted WhatsApp gateway) instead of official WhatsApp Business API.

**Rationale:**
- Official API: Requires business verification ($0.001/msg cost, 4-week approval)
- OpenWA: Self-hosted, free, instant setup
- OpenWA handles all WhatsApp protocol complexity
- Trade-off: More operational responsibility, but acceptable for MVP

**Consequences:**
- Must maintain OpenWA session (Docker container)
- WhatsApp could ban account if misused (must follow ToS)
- Plan B: Switch to official API if OpenWA becomes unreliable

---

## ADR-006: JWT Authentication (Stateless Sessions)

**Status:** Accepted

**Context:**
Choose authentication mechanism for API.

**Decision:**
Use JWT tokens with no server-side session storage.

**Rationale:**
- Stateless: Enables horizontal scaling without session replication
- Secure: Tokens signed with secret key
- Simple: Standard JWT libraries available
- Token TTL: 24 hours (refreshable)
- First login: OTP verification via WhatsApp

**Consequences:**
- Token revocation requires blacklist (implement if needed)
- Must protect JWT_SECRET rigorously

---

**Document Version:** 1.0  
**Status:** Final
