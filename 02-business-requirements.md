# Business Requirements

## 1. Business Drivers

### 1.1 Problem Statement

The HR department faces increasing pressure as the organization scales:

**Current State:**
- 100 employees generating ~50-70 routine HR inquiries daily via email, chat, and in-person
- Average resolution time: 24-48 hours
- Repetitive questions (e.g., leave policy, company procedures, form submission) consume 40-60% of HR staff time
- After-hours and weekend inquiries go unanswered, creating employee frustration
- No consistent response quality; different HR staff provide varying levels of detail and accuracy
- Limited visibility into common employee knowledge gaps

**Impact:**
- HR team cannot focus on strategic initiatives (talent development, policy improvement, employee retention programs)
- Employees experience delays in accessing critical information
- High-touch resolution creates bottlenecks during peak periods (end of quarter, year-end)
- No institutional memory for policy changes or updates

### 1.2 Strategic Objectives

**Primary:**
1. **Reduce HR operational burden** by 40-60% for routine inquiries
2. **Improve employee experience** with 24/7 instant access to HR information
3. **Enable HR team** to focus on strategic and high-value activities

**Secondary:**
1. Build a foundation for future workflow automation (leave submissions, approvals, attendance verification)
2. Create a knowledge repository that improves as the organization scales
3. Gather analytics on employee questions to identify training and policy gaps

### 1.3 Business Value

| Benefit | Quantification | Justification |
|---------|----------------|---------------|
| HR Time Savings | 15-20 hours/week | 60-70 of 100 daily inquiries are routine and automation-eligible |
| Employee Satisfaction | NPS +15-20 points | Faster resolution, consistent information, 24/7 availability |
| Operational Cost | $8K-12K/year | Fewer escalations, better resource utilization |
| Knowledge Preservation | Enables growth to 500-2000 employees | Without scaling HR headcount proportionally |
| Competitive Advantage | Attracts talent-focused culture | Modern, accessible HR support signals investment in employee experience |

---

## 2. Stakeholder Analysis

### 2.1 Primary Stakeholders

**HR Department**
- **Needs**: Reduced operational load; accurate information provision; analytics on common questions
- **Pain Points**: Repetitive inquiries; context-switching; information inconsistency
- **Success Criteria**: >85% of simple questions resolved without human intervention

**Employees**
- **Needs**: Quick answers to HR questions; 24/7 availability; accurate information
- **Pain Points**: Slow email responses; incomplete information; inconsistent answers
- **Success Criteria**: <2 second response time; >90% relevance

**Leadership / Finance**
- **Needs**: Cost control; scalability; measurable ROI
- **Pain Points**: HR headcount scaling linearly with employees; operational inefficiency
- **Success Criteria**: <$5K annual incremental cost per 100 employees

### 2.2 Secondary Stakeholders

**IT / Security Team**
- Requires: Secure integration; audit logging; data protection
- Concerns: Data privacy; system availability; vendor lock-in

**Compliance / Legal**
- Requires: Accurate policy representation; audit trails; data retention compliance

---

## 3. Scope Definition

### 3.1 In Scope - MVP (Phase 1)

**Knowledge Domains:**
- Company policies and procedures
- Leave policies and calculations
- Benefits and insurance information
- Company organizational structure
- Employee onboarding guides
- Frequently asked HR questions
- Forms and their submission procedures

**Capabilities:**
- Natural language Q&A via WhatsApp
- Retrieval of HR documents and policies
- Leave balance lookup
- Attendance history lookup
- Form instruction retrieval
- Basic feedback collection

**Integration:**
- HRIS system (read-only for employee and leave data)
- Document repository (policies, SOPs)

### 3.2 Out of Scope - MVP

**Workflow Automation:**
- Leave submission (future phase)
- Approval workflows (future phase)
- Expense reimbursement submission (future phase)

**Advanced Integrations:**
- Payroll system (out of scope)
- Calendar integration (future)
- Email automation (future)
- Performance management (out of scope)

**Capabilities Not in MVP:**
- Document processing from images
- Multi-language support (future)
- Sentiment analysis (future)
- Predictive analytics (future)

### 3.3 Phased Scope

**Phase 2 (Months 4-6):**
- Leave submission and approval workflow
- Attendance check-in
- HRIS integration for real-time data
- Feedback and satisfaction tracking

**Phase 3 (Months 7-12):**
- Email and calendar integration
- Expense management
- Employee profile self-service
- Advanced analytics dashboard

---

## 4. Organizational Context

### 4.1 Current Infrastructure

**Existing Systems:**
- HRIS: [To be specified by customer] (assumes REST API available)
- Document Storage: File server or SharePoint (requires extraction)
- Email: Microsoft 365 or Google Workspace
- Communication: Slack for internal, WhatsApp for personal

**Team Capability:**
- HR Team: 2-3 FTE (non-technical)
- IT Team: 2-3 engineers (Python/DevOps capable)
- No dedicated AI/ML team
- Limited prior experience with LLMs

### 4.2 Technical Constraints

**Current Infrastructure:**
- Hosting: VPS on standard cloud provider (AWS, DigitalOcean, Linode)
- Database: PostgreSQL (already in use)
- Network: Standard internet connection; no dedicated WAN

**Operational Constraints:**
- Budget: Modest (startup/scale-up environment)
- Time: MVP needed within 3 months
- Skillset: Python developers available; no ML specialists required
- Change Management: Moderate (tech-forward company)

---

## 5. Success Criteria and KPIs

### 5.1 Functional KPIs

| KPI | Target | Measurement |
|-----|--------|-------------|
| Automated Resolution Rate | >85% | Questions fully answered without human escalation |
| First Response Time | <2 seconds | P95 latency from user message to bot response |
| Answer Relevance | >90% | Audit sample of 100 conversations |
| User Satisfaction | NPS >60 | Monthly survey of active users |
| Hallucination Rate | <2% | Factual accuracy audit of sample responses |

### 5.2 Operational KPIs

| KPI | Target | Measurement |
|-----|--------|-------------|
| System Uptime | 99.5% | Monthly availability (excludes maintenance) |
| Knowledge Base Freshness | 95% current | Policy documents updated within 30 days |
| Average Daily Active Users | 40+ (40% of 100) | Daily active conversation participants |
| HR Time Freed | 15-20 hours/week | Time tracking by HR team |

### 5.3 Cost KPIs

| Metric | Target |
|--------|--------|
| Total Cost of Ownership (Year 1) | <$10K USD for 100 employees |
| Cost per Employee per Month | <$1.50 at 100 employees; <$0.75 at 500 |
| API Cost per Query | <$0.01 USD |

### 5.4 Quality KPIs

| KPI | Target |
|-----|--------|
| Knowledge Base Coverage | >95% of common HR questions answerable |
| False Positive Rate | <2% (incorrect information provided) |
| Information Consistency | 100% across multiple queries on same topic |

---

## 6. Constraints and Assumptions

### 6.1 Technical Constraints

**Deployment:**
- Single VPS for MVP (2 vCPU, 2GB RAM, 30GB SSD)
- No Kubernetes or container orchestration
- Docker Compose for local orchestration
- Standard Ubuntu Linux

**Database:**
- PostgreSQL (existing standard)
- pgvector for vector search (no separate vector DB)
- Single database instance (replication only if scaling to Phase 3)

**Communication:**
- WhatsApp as primary channel (via OpenWA self-hosted gateway)
- No dependency on official WhatsApp Business API (licensing and approval concerns)

### 6.2 Business Constraints

**Budget:**
- Infrastructure: $300-400/month
- API costs: $150-200/month (Gemini Flash)
- Operational: $150-200/month
- Total: $600-800/month (~$8,000/year for MVP)

**Timeline:**
- MVP launch: 12 weeks from start
- Pilot: 10-20 employees for 2 weeks
- Full rollout: 100 employees by month 4

**Team:**
- 1-2 Python/FastAPI developers
- 0.5 FTE DevOps/Infrastructure
- 0.5 FTE AI/Prompt Engineering
- 1 FTE HR for knowledge base creation and validation

### 6.3 Assumptions

**Technology:**
- Gemini Flash API will remain available and stable (with fallback to Claude/GPT option)
- PostgreSQL is suitable for vector search (pgvector performance acceptable for <500K documents)
- OpenWA gateway is stable enough for production use (with proper failover strategy)
- Employees have WhatsApp access and willingness to use for HR queries

**Business:**
- HR team can dedicate 40 hours to knowledge base creation
- HRIS system has accessible API for employee and leave data
- Organization has document repository of HR policies
- Employee attrition is low (stable workforce)

**Regulatory:**
- No specific data residency requirements outside cloud provider
- GDPR/local regulations applicable (standard PII protection sufficient)
- No special compliance regime (e.g., healthcare, finance)

---

## 7. Acceptance Criteria

The solution will be considered successful if:

1. **Functional Acceptance:**
   - System correctly answers >85% of test questions from HR knowledge base
   - Achieves <2 second response time (P95)
   - Handles concurrent users without degradation (10+ simultaneous conversations)

2. **User Acceptance:**
   - HR team signs off on knowledge base accuracy
   - Pilot users report satisfaction >4/5
   - No unresolved data privacy concerns

3. **Operational Acceptance:**
   - System operates 99.5% uptime over 30-day period
   - All audit and compliance requirements met
   - Deployment process documented and repeatable

4. **Business Acceptance:**
   - HR staff report reduction in routine inquiries
   - Cost per month does not exceed $800
   - Scalability plan validated for 500+ employees

---

## 8. Risk and Dependencies

### 8.1 Key Dependencies

- **Knowledge Base Readiness:** HR must compile and validate all policies, SOPs, and FAQs (critical path)
- **HRIS API Access:** System requires REST API for employee lookup and leave data
- **Document Extraction:** Policies must be converted to structured text format
- **Change Management:** Organization must communicate new channel to employees

### 8.2 Key Risks

- **LLM Accuracy:** Model provides incorrect information (hallucination) → Mitigated by RAG + audit logging
- **Knowledge Base Incompleteness:** Important policies missing → Mitigated by phased rollout and feedback loop
- **Adoption:** Employees don't use WhatsApp channel → Mitigated by communication plan and integration with existing workflows

---

**Document Version:** 1.0  
**Status:** Final
