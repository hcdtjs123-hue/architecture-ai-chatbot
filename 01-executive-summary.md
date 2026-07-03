# Executive Summary

## Overview

This document presents a comprehensive Enterprise Software Architecture for an AI-powered HR Virtual Assistant designed to serve as an internal company resource. The platform leverages modern AI capabilities (Large Language Models), Retrieval-Augmented Generation (RAG), and conversational interfaces to provide employees with instant access to HR information, policies, and self-service capabilities through WhatsApp.

## Business Context

The HR Virtual Assistant addresses a critical business need: **reducing HR operational overhead while improving employee experience**. Traditional HR support channels (email, helpdesk, scheduled meetings) create bottlenecks, especially as the organization scales from 100 to 2000+ employees.

**Key Business Drivers:**
- **Operational Cost Reduction**: Automate 60-70% of routine HR inquiries (leave policies, company procedures, insurance details, form instructions)
- **24/7 Availability**: Provide instant answers outside business hours
- **Employee Satisfaction**: Reduce wait times from days to seconds
- **Scalability**: Support growth from 100 to 2000+ employees without proportional HR headcount increase
- **Consistency**: Ensure all employees receive accurate, uniform policy information
- **Data Capture**: Build valuable insights from employee questions to identify policy gaps and training needs

## Strategic Positioning

This architecture prioritizes **pragmatism over complexity**:
- **RAG-First, Not Agent-First**: Answers are grounded in company documents and databases rather than allowing autonomous decision-making
- **Single VPS Deployment**: Entire platform runs on 2 vCPU / 2GB RAM during MVP—no Kubernetes, no distributed systems complexity
- **Model-Agnostic Design**: Lock-in free; swap between Gemini, Claude, GPT-4, or open-source models without architectural changes
- **Progressive Complexity**: Future agentic capabilities (approval workflows, automated submissions) can be added incrementally

## Solution Architecture at a Glance

```
WhatsApp User → OpenWA Gateway → FastAPI Backend → PostgreSQL + pgvector
                                      ↓
                            LLM (Gemini / Claude / GPT)
                                      ↓
                            RAG Pipeline (Vector Search + Context)
```

**Core Components:**
1. **Conversational Interface** (WhatsApp via OpenWA)
2. **API Layer** (Python FastAPI)
3. **AI/RAG Engine** (LLM + Vector Database)
4. **Knowledge Base** (PostgreSQL + pgvector)
5. **Integration Layer** (HRIS, ERP, Email, Calendar APIs)
6. **Audit & Security** (JWT, RBAC, encryption, logging)

## Key Architectural Decisions

| Decision | Rationale |
|----------|-----------|
| **RAG over Fine-Tuning** | Lower cost, faster iteration, knowledge updates without retraining |
| **PostgreSQL + pgvector** | Single database eliminates operational complexity; pgvector native support |
| **FastAPI** | Async performance, automatic API docs, type safety, rapid development |
| **OpenWA** | Self-hosted, WhatsApp native, no dependency on official API (availability concerns) |
| **Single VPS (MVP)** | Fits business timeline and budget; scales vertically before horizontal distribution |
| **No Kubernetes** | Premature for 100-500 employees; complexity cost exceeds operational benefit |
| **Vector Search over BM25** | Superior semantic matching for HR policy questions; handles synonyms naturally |

## Success Metrics

| Metric | Target (Year 1) |
|--------|-----------------|
| Query Resolution Rate | >85% without human escalation |
| Average Response Time | <2 seconds |
| User Satisfaction (NPS) | >60 |
| HR Cost Savings | 15-20 hours/week freed for strategic work |
| System Uptime | 99.5% |
| Hallucination Rate | <2% (measured by audit logs) |

## Phased Rollout

**Phase 1 (Months 1-3):** MVP for 100 employees
- Core RAG pipeline with policies and SOPs
- Basic chat interface
- Leave and attendance lookup only

**Phase 2 (Months 4-6):** Expand to 500 employees
- Full knowledge base (HR forms, benefits, organization chart)
- Tool-calling for leave submission and attendance verification
- Integration with existing HRIS system

**Phase 3 (Months 7-12):** Scale to 2000+ employees
- Advanced agentic workflows (approval chains)
- Email and calendar integration
- Performance analytics and insights dashboard

## Total Cost of Ownership

**Year 1 Estimate (100 employees):**
- Infrastructure: $4,200 (VPS, domain, SSL)
- API Costs: $1,800 (Gemini Flash at scale)
- Operational: $2,000 (monitoring, backups, support)
- **Total: ~$8,000 USD / ~$128,000 IDR per year**

**Scales to 2000 employees: ~$15,000 USD / ~$240,000 IDR annually** (minimal increase due to efficiency gains)

## Risk Mitigation

| Risk | Impact | Mitigation |
|------|--------|-----------|
| LLM Hallucination | High | RAG with retrieval fallback; prompt guardrails; audit logging |
| Data Privacy | High | Encryption at rest/transit; PII detection; audit logs; RBAC |
| API Availability | Medium | Fallback to cached responses; circuit breaker pattern |
| Knowledge Staleness | Medium | Version control for documents; automated notifications on updates |
| Scalability Limit | Low | Vertical scaling to 4vCPU/8GB before horizontal distribution needed |

## Next Steps

1. **Week 1-2:** Finalize knowledge base (document collection from HR team)
2. **Week 3-4:** Set up development environment and CI/CD pipeline
3. **Week 5-8:** Implement core RAG pipeline and FastAPI backend
4. **Week 9-10:** Integrate WhatsApp via OpenWA
5. **Week 11-12:** Testing, hardening, and pilot with 10-20 employees

---

## Document Structure

This architecture document is organized as follows:

- **Business Context** (Chapters 2-4): Requirements and constraints
- **Solution Design** (Chapters 5-9): Overall architecture and diagrams
- **AI/RAG Technical** (Chapters 10-16): LLM, vector search, prompt engineering, memory, tools
- **Implementation** (Chapters 17-22): APIs, database, security, deployment, DevOps, monitoring
- **Operational** (Chapters 23-27): Cost, risk, roadmap, decisions
- **Appendices**: Code structure, database schema, API specifications

Each chapter is designed to be self-contained while cross-referencing related sections.

---

**Document Version:** 1.0  
**Last Updated:** 2026-07-03  
**Status:** Ready for Technical Review
