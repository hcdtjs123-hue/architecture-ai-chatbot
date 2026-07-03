# Cost Estimation and Analysis

## 1. Phase 1 (100 Employees) - Year 1 Estimate

### Infrastructure Costs

| Item | Unit Cost | Monthly | Annual |
|------|-----------|---------|--------|
| VPS (2vCPU, 2GB, 30GB) | $20/month | $20 | $240 |
| Domain name | - | $2 | $24 |
| SSL certificate | Free (Let's Encrypt) | $0 | $0 |
| **Subtotal** | | **$22** | **$264** |

### API Costs (Estimated Usage)

**Gemini API:**
- Queries/day: 60 (100 employees × 40% active × 1.5 avg)
- Input tokens/query: 2000 (context + docs)
- Output tokens/query: 200 (typical response)
- Daily tokens: (60 queries) × (2000 + 200) = 132,000 tokens
- Monthly: 132,000 × 30 = 3,960,000 tokens
- Cost: 3,960,000 × $0.0001 = $396/month (input + output combined rate ~$0.0001/1000)

Actually, Gemini Flash pricing:
- Input: $0.075/1M tokens
- Output: $0.30/1M tokens  
- Monthly input: 120M × $0.075/M = $9
- Monthly output: 12M × $0.30/M = $3.60
- **Subtotal: ~$13/month**

**Embedding API:**
- Document uploads: 2/week = ~9/month
- Chunks per document: ~20
- Total embeddings: 180/month
- Cost: 180 × $0.00001 = $0.002/month (negligible)

**Total API: ~$13/month**

### Operational Costs

| Item | Monthly | Annual |
|------|---------|--------|
| Monitoring/Logging | $10 | $120 |
| Database backups (S3) | $5 | $60 |
| Email service (SendGrid) | $20 | $240 |
| Support/On-call | $50 | $600 |
| **Subtotal** | **$85** | **$1,020** |

### **Phase 1 Total: $120/month (~$1,440/year) or IDR 1,920,000/year**

---

## 2. Phase 2 (500 Employees) - Year 2 Estimate

**Scaling Changes:**
- VPS upgrade to 4vCPU/4GB: $40/month
- Query volume increases 5x: $60/month API
- Database replicas (not needed yet, but consider): $0
- HR staff time for maintenance: +$500/month

**Phase 2 Total: $640/month (~$7,680/year) or IDR 10,944,000/year**

---

## 3. Phase 3 (2000 Employees) - Year 3+ Estimate

**Scaling Changes:**
- Load balancer: $50/month
- 2-3 application servers: $80/month
- PostgreSQL read replicas: $60/month
- Advanced monitoring: $30/month
- API costs (higher volume): $150/month

**Phase 3 Total: $1,200/month (~$14,400/year) or IDR 20,160,000/year**

---

## 4. Cost per Employee

| Phase | Employees | Monthly Cost | Cost/Employee/Month |
|-------|-----------|--------------|-------------------|
| 1 | 100 | $120 | $1.20 |
| 2 | 500 | $640 | $1.28 |
| 3 | 2000 | $1,200 | $0.60 |

**Key Insight:** Cost per employee decreases as scale increases (economies of scale)

---

## 5. ROI Analysis (Year 1)

**Assumptions:**
- HR team: 2 FTE @ $60K/year = $120K
- AI bot handles 70% of routine inquiries
- Routine inquiries = 40% of HR time
- HR time freed: 2 FTE × 40% × 70% = 0.56 FTE ≈ $33.6K/year

**Costs:**
- AI bot implementation: $1,440
- HR team time for setup: $5,000 (estimated)
- **Total Year 1 Cost: $6,440**

**Savings:**
- Freed HR capacity: $33,600
- Improved employee satisfaction (reduced complaints): ~$2,000 (estimated)
- **Total Year 1 Savings: $35,600**

**ROI: ($35,600 - $6,440) / $6,440 = 452% in Year 1** ✓

---

## 6. Breakeven Analysis

Assuming 100 employees with $1,440/year cost and $33,600/year benefit:
- **Breakeven: ~16 days** (implementation pays for itself in 2 weeks)

---

**Document Version:** 1.0  
**Status:** Final
