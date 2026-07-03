# Functional Requirements

## 1. Use Cases

### 1.1 Core Use Cases - MVP

#### UC1: Ask HR Question
**Actor:** Employee  
**Precondition:** User is registered WhatsApp contact, has WhatsApp account  
**Flow:**
1. Employee sends message on WhatsApp (e.g., "What is the leave policy for vacation?")
2. System receives message via OpenWA gateway
3. System processes question using RAG pipeline
4. System retrieves relevant HR documents from vector database
5. System generates response using LLM
6. System sends response back via WhatsApp
7. System logs conversation for audit and feedback

**Postcondition:** Employee receives answer; conversation is logged

**Variations:**
- Follow-up question: Employee asks clarifying question about previous answer
- Negative feedback: Employee indicates answer was not helpful
- Out-of-scope question: System recognizes question is outside its knowledge base and escalates

**Success Criteria:**
- Response time <2 seconds
- Answer relevance >90%
- No hallucinations

---

#### UC2: Check Leave Balance
**Actor:** Employee  
**Precondition:** User is registered in HRIS  
**Flow:**
1. Employee asks "How much leave do I have?" or similar
2. System recognizes intent as leave balance query
3. System calls HRIS API to fetch employee leave data
4. System formats response with remaining leave, used leave, etc.
5. System sends response via WhatsApp

**Postcondition:** Employee knows current leave balance

**Alternative:**
- If HRIS API unavailable: System returns cached data with timestamp

---

#### UC3: Check Attendance History
**Actor:** Employee  
**Precondition:** User is registered in HRIS  
**Flow:**
1. Employee asks "What is my attendance for this month?"
2. System recognizes intent as attendance query
3. System calls HRIS API to fetch attendance data (30 days)
4. System formats response with present/absent/on-leave breakdown
5. System sends response via WhatsApp

**Success Criteria:** Accurate reflection of actual attendance from HRIS

---

#### UC4: Get Form Instructions
**Actor:** Employee  
**Precondition:** Form templates exist in knowledge base  
**Flow:**
1. Employee asks "How do I submit an expense report?"
2. System recognizes question is about a specific form
3. System retrieves form instructions and requirements
4. System sends response with step-by-step instructions

**Postcondition:** Employee has clear instructions for form completion

---

#### UC5: Submit Feedback on Response
**Actor:** Employee  
**Precondition:** User has received a response from the bot  
**Flow:**
1. Employee rates response (thumbs up/down) or provides comment
2. System logs feedback with conversation ID, timestamp, rating
3. System uses feedback to improve future responses (via model retraining or prompt optimization)

**Postcondition:** Feedback stored for analysis and improvement

---

### 1.2 Administrative Use Cases

#### UC6: Update HR Knowledge Base
**Actor:** HR Administrator  
**Precondition:** HR has updated policy document  
**Flow:**
1. HR uploads new/updated policy document via admin interface
2. System processes document (text extraction if PDF)
3. System chunks document into semantic units
4. System generates embeddings for each chunk
5. System stores chunks and embeddings in database
6. System marks previous version as archived

**Postcondition:** New information available for next query

**Success Criteria:**
- Update reflected in system within 5 minutes
- Automatic notification to users about policy change

---

#### UC7: Monitor System Health
**Actor:** Operations/DevOps  
**Precondition:** System is operational  
**Flow:**
1. Operator accesses admin dashboard
2. System displays real-time metrics: uptime, API response time, error rate, active conversations
3. System shows query volume trends and top questions
4. System alerts if any threshold is breached

**Success Criteria:** Dashboard updates every 10 seconds; alerts sent within 1 minute of threshold breach

---

#### UC8: Manage User Access and Roles
**Actor:** System Administrator  
**Flow:**
1. Admin creates new user account in system
2. Admin assigns role (Employee, HR, Admin)
3. System applies role-based access controls
4. User can now access features permitted by role

**Roles:**
- **Employee:** Can ask questions, view own data
- **HR:** Can update knowledge base, view analytics, manage escalations
- **Admin:** Full system access

---

### 1.3 Future Use Cases (Phase 2+)

#### UC9: Submit Leave Request
**Actor:** Employee  
**Precondition:** Employee has available leave balance  
**Flow:**
1. Employee sends message: "I want to request leave from July 5 to July 10"
2. System recognizes leave submission intent
3. System creates leave request record
4. System routes to manager for approval (via email/WhatsApp)
5. Upon approval, system submits to HRIS system
6. System notifies employee of status

**Postcondition:** Leave request submitted and visible in HRIS

---

#### UC10: Track Approval Workflow
**Actor:** Manager  
**Precondition:** Leave request pending approval  
**Flow:**
1. Manager receives leave request notification on WhatsApp
2. Manager reviews leave details and approves/rejects
3. System updates request status
4. System notifies employee of decision

---

## 2. Feature Requirements

### 2.1 Conversational Interface

**F1: Natural Language Understanding**
- System accepts free-form text questions
- System understands variations of same question (e.g., "vacation days", "annual leave", "PTO")
- System handles typos and informal language
- System identifies query intent (question, request, statement)
- System recognizes out-of-scope questions

**Acceptance Criteria:**
- >90% intent recognition accuracy on test set
- <2 second processing time

**F2: Multi-turn Conversation**
- System maintains conversation context across multiple messages
- System understands follow-up questions in context
- System can correct misunderstandings
- System can provide clarifications

**Acceptance Criteria:**
- Successfully handle 5+ turn conversations
- Context window: 10 previous messages

**F3: Personalization**
- System recognizes user identity from WhatsApp number
- System provides personalized responses (e.g., "Your current leave balance is X")
- System remembers user preferences

---

### 2.2 Knowledge Retrieval

**F4: Semantic Search**
- System finds relevant documents even with different wording
- System ranks results by relevance
- System can retrieve from multiple document types (policies, FAQs, forms)

**Acceptance Criteria:**
- Mean reciprocal rank (MRR) >0.8
- Top-3 precision >85%

**F5: Document Versioning**
- System tracks document version history
- System can reference specific policy version for audit
- System automatically alerts users to policy changes

---

### 2.3 Data Retrieval and Tool Calling

**F6: HRIS Integration**
- System can retrieve employee data (name, department, role)
- System can fetch leave balances and history
- System can retrieve attendance records
- System can lookup organizational structure

**Acceptance Criteria:**
- 99.9% accuracy in data retrieval
- <1 second latency for HRIS API calls

**F7: Dynamic Tool Calling**
- System can call different tools based on query type
- System chains multiple tools for complex queries
- System handles tool failures gracefully

**Acceptance Criteria:**
- Tool identification accuracy >95%
- Graceful fallback if tool unavailable

---

### 2.4 Response Generation

**F8: LLM Response Generation**
- System generates natural, conversational responses
- System cites sources (which document was answer from)
- System includes confidence level (high/medium/low confidence)
- System avoids hallucinations through grounded generation

**Acceptance Criteria:**
- Hallucination rate <2%
- Citation provided for >95% of answers
- Response relevance >90%

**F9: Response Formatting**
- Responses are properly formatted for WhatsApp (line breaks, emojis where appropriate)
- Long responses are broken into multiple messages
- Include quick-reply buttons for common follow-ups

---

### 2.5 Feedback and Learning

**F10: User Feedback Collection**
- System requests feedback after each response (optional)
- System tracks positive/negative feedback
- System identifies consistently poor responses

**Acceptance Criteria:**
- Feedback collection rate >30%
- Feedback actionable for prompt improvement

**F11: Analytics and Insights**
- System tracks query volume by topic
- System identifies top 10 most common questions
- System identifies unanswered questions (escalations)
- System provides HR team with dashboard

---

### 2.6 Security and Compliance

**F12: Authentication and Authorization**
- System verifies WhatsApp user identity (via phone number and verification code)
- System applies role-based access control
- System prevents unauthorized access to sensitive data

**Acceptance Criteria:**
- 100% successful authentication
- No unauthorized data access

**F13: Encryption**
- System encrypts sensitive data at rest
- System encrypts data in transit (HTTPS, TLS)
- System encrypts database credentials

**F14: Audit Logging**
- System logs all queries and responses
- System logs all data access
- System logs all administrative actions
- Logs retained for 1 year

**Acceptance Criteria:**
- Log completeness: 100%
- Log integrity: tamper-evident (checksums)
- Query performance impact <5%

**F15: Data Privacy**
- System identifies PII in queries and responses
- System masks or omits PII from logs where possible
- System implements data retention policies
- System supports data deletion requests

---

### 2.7 System Reliability

**F16: Error Handling**
- System handles missing documents gracefully
- System provides fallback responses if LLM unavailable
- System retries failed API calls
- System provides meaningful error messages

**F17: Monitoring and Alerting**
- System monitors API latency
- System monitors error rates
- System monitors system resource usage
- System alerts on anomalies

---

## 3. Data Requirements

### 3.1 Input Data

**Documents:**
- HR Policies (company handbook)
- Standard Operating Procedures
- Benefits information (insurance, retirement, etc.)
- Organization chart
- Form templates and instructions
- FAQ documents

**Database Records:**
- Employee information (name, department, role, manager)
- Leave records (balance, history, accrual)
- Attendance records
- User preferences and settings

### 3.2 Output Data

**Query Results:**
- Answers to employee questions
- Leave balance information
- Attendance summary
- Document references

**Analytics Data:**
- Query volume trends
- User satisfaction ratings
- Response quality metrics
- Cost metrics

---

## 4. Integration Requirements

### 4.1 External System Integrations

**HRIS System (Phase 1)**
- Read-only access to employee data
- Read-only access to leave and attendance
- API endpoint requirement: REST/GraphQL
- Update frequency: Near real-time (cache TTL: 5 minutes)

**WhatsApp (Phase 1)**
- Inbound message gateway (via OpenWA)
- Outbound message sending
- Message delivery confirmation
- User identity verification

### 4.2 Future Integrations (Phase 2+)

**Email System**
- Send notifications and escalations
- Parse incoming emails for HR queries
- Send approval workflows

**Calendar System**
- Check manager availability for approvals
- Schedule leave on calendar
- Generate conflict notifications

**Workflow Automation**
- Trigger approval workflows
- Route to appropriate approvers
- Log workflow execution

---

## 5. Reporting and Analytics

### 5.1 HR Dashboard

**Metrics Displayed:**
- Daily query volume
- Top 10 most asked questions
- Unanswered questions (escalations needed)
- User satisfaction (NPS)
- Response quality trends
- System health (uptime, latency)

### 5.2 Executive Reports

**Monthly Report:**
- HR time saved (estimated hours)
- Cost analysis
- User adoption rate
- Query resolution rate
- Top policy improvement opportunities

---

## 6. Performance Requirements

| Requirement | Target | Justification |
|-------------|--------|---------------|
| Response Time (P95) | <2 seconds | WhatsApp conversation feels natural |
| System Uptime | 99.5% | Business hours critical; some downtime acceptable |
| Concurrent Users | 10+ simultaneous conversations | 100 employees; 40% daily active |
| Query Processing Throughput | 100+ queries/minute | Handle peak usage (lunch time, end of day) |
| Knowledge Base Freshness | <30 days for all documents | Policies change regularly; users expect current info |

---

## 7. Constraint Handling

**Out-of-Scope Queries:**
- Payroll and salary information (non-employee cannot access peer data)
- Personal medical information (confidential)
- Performance evaluation details (confidential)
- System responds: "I don't have access to that information. Please contact HR directly." + escalation

**Ambiguous Queries:**
- System asks for clarification
- Example: "What is the leave policy?" → "Are you asking about annual leave, sick leave, or maternity leave?"

**Dangerous Queries (Prompt Injection Attempts):**
- System detects prompt injection attempts
- System logs attempt and ignores malicious instruction
- System continues with legitimate query if identifiable

---

**Document Version:** 1.0  
**Status:** Final
