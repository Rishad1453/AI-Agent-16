# Final System Architecture Diagram
## AI Healthcare Support Agent System

### Document Information
| Item | Details |
|------|---------|
| **Project Name** | AI Healthcare Support Agent |
| **Version** | 1.0 |
| **Date** | February 18, 2026 |
| **Document Type** | Final Architecture Diagram |

---

## Complete System Architecture

This document presents the comprehensive system architecture showing all components, data flows, and integration points for the AI Healthcare Support Agent system.

---

## 1. Overall System Architecture

```
┌─────────────────────────────────────────────────────────────────────────────────────────────────────────┐
│                              AI HEALTHCARE SUPPORT AGENT - COMPLETE ARCHITECTURE                         │
└─────────────────────────────────────────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────────────────────────────────────────┐
│  LAYER 1: USER CHANNELS                                                                                 │
│  ┌──────────────────┐      ┌──────────────────┐      ┌──────────────────┐      ┌──────────────────┐    │
│  │   Web Portal     │      │   Mobile App     │      │   SMS Gateway    │      │  Phone/Voice     │    │
│  │   - Chat Widget  │      │   - iOS          │      │   - Twilio       │      │   (Future)       │    │
│  │   - Patient      │      │   - Android      │      │   - 2-way SMS    │      │                  │    │
│  │     Portal       │      │   - Push Notif   │      │                  │      │                  │    │
│  └────────┬─────────┘      └────────┬─────────┘      └────────┬─────────┘      └────────┬─────────┘    │
└───────────┼──────────────────────────┼──────────────────────────┼──────────────────────────┼─────────────┘
            │                          │                          │                          │
            │                          │  HTTPS/WSS              │                          │
            └──────────────────────────┴──────────────────────────┴──────────────────────────┘
                                               │
                                               ▼
┌─────────────────────────────────────────────────────────────────────────────────────────────────────────┐
│  LAYER 2: SECURITY & INGRESS                                                                            │
│  ┌─────────────────────────────────────────────────────────────────────────────────────────────────┐   │
│  │                                    API GATEWAY                                                   │   │
│  │  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐     │   │
│  │  │     WAF      │  │  DDoS Protect│  │Rate Limiter  │  │  SSL/TLS     │  │  IP Allow    │     │   │
│  │  │  (Security)  │  │  (CloudFlare)│  │  (Kong)      │  │  Termination │  │  List        │     │   │
│  │  └──────────────┘  └──────────────┘  └──────────────┘  └──────────────┘  └──────────────┘     │   │
│  │                                                                                                  │   │
│  │  ┌─────────────────────────────────────────────────────────────────────────────────────────┐   │   │
│  │  │                            LOAD BALANCER (ALB/NLB)                                       │   │   │
│  │  │  - Health Checks   - SSL Offloading   - Connection Pooling   - Auto-scaling             │   │   │
│  │  └─────────────────────────────────────────────────────────────────────────────────────────┘   │   │
│  └─────────────────────────────────────────────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────────────────────────────────────────────┘
                                               │
                                               ▼
┌─────────────────────────────────────────────────────────────────────────────────────────────────────────┐
│  LAYER 3: SESSION & ROUTING SERVICE                                                                     │
│  ┌─────────────────────────────────────────────────────────────────────────────────────────────────┐   │
│  │  ┌──────────────────┐    ┌──────────────────┐    ┌──────────────────┐    ┌──────────────────┐  │   │
│  │  │  Authentication  │    │     Session      │    │     Message      │    │     Channel      │  │   │
│  │  │    Service       │───▶│     Manager      │───▶│     Router       │───▶│     Adapter      │  │   │
│  │  │  - OAuth 2.0     │    │  - Create        │    │  - Intent-based  │    │  - Normalize     │  │   │
│  │  │  - JWT Tokens    │    │  - Load/Save     │    │  - Priority      │    │  - Format        │  │   │
│  │  │  - MFA           │    │  - Timeout       │    │  - Queue         │    │  - Validate      │  │   │
│  │  └──────────────────┘    └──────────────────┘    └──────────────────┘    └──────────────────┘  │   │
│  │                                   │                                                              │   │
│  │                                   │ Load Context from Redis                                      │   │
│  │                                   ▼                                                              │   │
│  │  ┌──────────────────────────────────────────────────────────────────────────────────────────┐  │   │
│  │  │                        REDIS CACHE (Session Store)                                        │  │   │
│  │  │  - Active Sessions   - Conversation Context   - User Preferences   - Rate Limit Counters │  │   │
│  │  └──────────────────────────────────────────────────────────────────────────────────────────┘  │   │
│  └─────────────────────────────────────────────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────────────────────────────────────────────┘
                                               │
                                               ▼
┌─────────────────────────────────────────────────────────────────────────────────────────────────────────┐
│  LAYER 4: AI PROCESSING ENGINE                                                                          │
│  ┌─────────────────────────────────────────────────────────────────────────────────────────────────┐   │
│  │                           NATURAL LANGUAGE UNDERSTANDING (NLU)                                   │   │
│  │  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐     │   │
│  │  │  Input       │  │   Intent     │  │   Entity     │  │  Sentiment   │  │  Confidence  │     │   │
│  │  │  Tokenizer   │─▶│  Classifier  │─▶│  Extractor   │─▶│  Analyzer    │─▶│  Scorer      │     │   │
│  │  │  (spaCy)     │  │ (Fine-tuned) │  │  (NER Model) │  │  (BERT)      │  │              │     │   │
│  │  └──────────────┘  └──────────────┘  └──────────────┘  └──────────────┘  └──────────────┘     │   │
│  └───────────────────────────────────────────────┬───────────────────────────────────────────────────┘   │
│                                                  │                                                       │
│                                                  ▼                                                       │
│  ┌─────────────────────────────────────────────────────────────────────────────────────────────────┐   │
│  │                              DIALOG & CONTEXT MANAGEMENT                                         │   │
│  │  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐     │   │
│  │  │   Context    │  │    Dialog    │  │    State     │  │   Memory     │  │    Slot      │     │   │
│  │  │   Tracker    │─▶│   Manager    │─▶│   Machine    │─▶│   Manager    │─▶│   Filling    │     │   │
│  │  │              │  │              │  │              │  │              │  │              │     │   │
│  │  └──────────────┘  └──────────────┘  └──────────────┘  └──────────────┘  └──────────────┘     │   │
│  │                                                                                                  │   │
│  │  Dialog States: INITIAL → INTENT_ID → COLLECT_INFO → EXECUTE → COMPLETE → ESCALATE            │   │
│  └───────────────────────────────────────────────┬───────────────────────────────────────────────────┘   │
│                                                  │                                                       │
│                    ┌─────────────────────────────┼─────────────────────────────┐                        │
│                    │                             ▼                             │                        │
│  ┌─────────────────┴───────────────┐  ┌──────────────────────┐  ┌─────────────┴───────────────┐       │
│  │   KNOWLEDGE RETRIEVAL (RAG)     │  │   LLM REASONING      │  │   ACTION EXECUTION          │       │
│  │  ┌────────────────────────────┐ │  │  ┌────────────────┐  │  │  ┌────────────────────────┐ │       │
│  │  │  Query Embedding           │ │  │  │  Prompt        │  │  │  │  Appointment Handler   │ │       │
│  │  │  (OpenAI Ada)              │ │  │  │  Builder       │  │  │  │  - Check Availability  │ │       │
│  │  └──────────┬─────────────────┘ │  │  └────────┬───────┘  │  │  │  - Book/Cancel/Update  │ │       │
│  │             ▼                    │  │           ▼          │  │  └────────────────────────┘ │       │
│  │  ┌────────────────────────────┐ │  │  ┌────────────────┐  │  │  ┌────────────────────────┐ │       │
│  │  │  Vector Similarity Search  │ │  │  │  LLM Gateway   │  │  │  │ Prescription Handler   │ │       │
│  │  │  (Pinecone/Weaviate)       │ │  │  │  - GPT-4       │  │  │  │  - Verify Eligibility  │ │       │
│  │  └──────────┬─────────────────┘ │  │  │  - Claude      │  │  │  │  - Submit Refill       │ │       │
│  │             ▼                    │  │  │  - Azure OpenAI│  │  │  └────────────────────────┘ │       │
│  │  ┌────────────────────────────┐ │  │  └────────┬───────┘  │  │  ┌────────────────────────┐ │       │
│  │  │  Context Augmentation      │ │  │           ▼          │  │  │  Insurance Handler     │ │       │
│  │  │  (Top 3-5 Documents)       │ │  │  ┌────────────────┐  │  │  │  - Check Eligibility   │ │       │
│  │  └────────────────────────────┘ │  │  │  Response      │  │  │  │  - Coverage Info       │ │       │
│  └─────────────────────────────────┘  │  │  Parser        │  │  │  └────────────────────────┘ │       │
│                                        │  └────────────────┘  │  │  ┌────────────────────────┐ │       │
│                                        └──────────────────────┘  │  │  Medical Info Handler  │ │       │
│                                                                  │  │  - Knowledge Retrieval │ │       │
│                                                                  │  │  - General Guidance    │ │       │
│                                                                  │  └────────────────────────┘ │       │
│                                                                  └─────────────────────────────┘       │
└─────────────────────────────────────────────────────────────────────────────────────────────────────────┘
                                               │
              ┌────────────────────────────────┼────────────────────────────────┐
              ▼                                ▼                                ▼
┌─────────────────────────────┐  ┌─────────────────────────────┐  ┌─────────────────────────────┐
│  LAYER 5: DATA PERSISTENCE  │  │  LAYER 6: INTEGRATION       │  │  LAYER 7: ESCALATION        │
│  ┌────────────────────────┐ │  │  ┌────────────────────────┐ │  │  ┌────────────────────────┐ │
│  │  PostgreSQL            │ │  │  │  EHR System Connector  │ │  │  │  Escalation Router     │ │
│  │  - Users               │ │  │  │  - Epic FHIR API       │ │  │  │  - Trigger Detection   │ │
│  │  - Conversations       │ │  │  │  - Cerner HL7          │ │  │  │  - Priority Scoring    │ │
│  │  - Messages            │ │  │  │  - Patient Records     │ │  │  │  - Queue Assignment    │ │
│  │  - Actions             │ │  │  └────────────────────────┘ │  │  └────────┬───────────────┘ │
│  │  - Audit Logs          │ │  │  ┌────────────────────────┐ │  │           ▼                 │
│  └────────────────────────┘ │  │  │  Scheduling Connector  │ │  │  ┌────────────────────────┐ │
│  ┌────────────────────────┐ │  │  │  - Appointment API     │ │  │  │  Agent Dashboard       │ │
│  │  Vector Database       │ │  │  │  - Slot Management     │ │  │  │  - Live Conversations  │ │
│  │  - Knowledge Embeddings│ │  │  │  - Calendar Sync       │ │  │  │  - Patient Context     │ │
│  │  - Semantic Search     │ │  │  └────────────────────────┘ │  │  │  - Handoff Controls    │ │
│  └────────────────────────┘ │  │  ┌────────────────────────┐ │  │  └────────────────────────┘ │
│  ┌────────────────────────┐ │  │  │  Pharmacy Connector    │ │  │  ┌────────────────────────┐ │
│  │  Elasticsearch         │ │  │  │  - Prescription API    │ │  │  │  Queue Manager         │ │
│  │  - Full-text Search    │ │  │  │  - Refill Processing   │ │  │  │  - Prioritization      │ │
│  │  - Audit Logs          │ │  │  │  - Medication Info     │ │  │  │  - Wait Time Estimates │ │
│  │  - Analytics           │ │  │  └────────────────────────┘ │  │  └────────────────────────┘ │
│  └────────────────────────┘ │  │  ┌────────────────────────┐ │  │                            │
│                              │  │  │  Insurance Connector   │ │  │  CRM Integration:          │
│                              │  │  │  - Eligibility Check   │ │  │  - Salesforce / Zendesk    │
│                              │  │  │  - Coverage Lookup     │ │  │  - Ticket Creation         │
│                              │  │  └────────────────────────┘ │  │  - Case Management         │
└─────────────────────────────┘  └─────────────────────────────┘  └─────────────────────────────┘
                                               │
                                               ▼
┌─────────────────────────────────────────────────────────────────────────────────────────────────────────┐
│  LAYER 8: CROSS-CUTTING CONCERNS                                                                        │
│  ┌─────────────────────────────────────────────────────────────────────────────────────────────────┐   │
│  │  SECURITY & COMPLIANCE                                                                           │   │
│  │  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐     │   │
│  │  │ Encryption   │  │Authorization │  │  Audit Log   │  │   PHI        │  │  Compliance  │     │   │
│  │  │ Service      │  │ (RBAC)       │  │  Service     │  │  Masking     │  │  Monitor     │     │   │
│  │  │ - AES-256    │  │ - Policies   │  │  - Immutable │  │  - Tokenize  │  │  - HIPAA     │     │   │
│  │  │ - TLS 1.3    │  │ - Roles      │  │  - 7yr Retain│  │  - Redact    │  │  - Alerts    │     │   │
│  │  └──────────────┘  └──────────────┘  └──────────────┘  └──────────────┘  └──────────────┘     │   │
│  └─────────────────────────────────────────────────────────────────────────────────────────────────┘   │
│  ┌─────────────────────────────────────────────────────────────────────────────────────────────────┐   │
│  │  MONITORING & OBSERVABILITY                                                                      │   │
│  │  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐     │   │
│  │  │ Metrics      │  │  Logging     │  │   Tracing    │  │   Alerts     │  │  Dashboards  │     │   │
│  │  │ (Prometheus) │  │ (ELK Stack)  │  │  (Jaeger)    │  │ (PagerDuty)  │  │  (Grafana)   │     │   │
│  │  │ - Latency    │  │ - Errors     │  │ - Distributed│  │ - On-call    │  │ - Real-time  │     │   │
│  │  │ - Throughput │  │ - Audit      │  │ - Request ID │  │ - Escalation │  │ - Analytics  │     │   │
│  │  └──────────────┘  └──────────────┘  └──────────────┘  └──────────────┘  └──────────────┘     │   │
│  └─────────────────────────────────────────────────────────────────────────────────────────────────┘   │
│  ┌─────────────────────────────────────────────────────────────────────────────────────────────────┐   │
│  │  NOTIFICATION & COMMUNICATION                                                                    │   │
│  │  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐                        │   │
│  │  │  SMS Service │  │Email Service │  │Push Notif    │  │  WebSocket   │                        │   │
│  │  │  (Twilio)    │  │ (SendGrid)   │  │ (FCM/APNS)   │  │  (Real-time) │                        │   │
│  │  └──────────────┘  └──────────────┘  └──────────────┘  └──────────────┘                        │   │
│  └─────────────────────────────────────────────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────────────────────────────────────────┐
│  INFRASTRUCTURE LAYER (Kubernetes on AWS/Azure/GCP)                                                     │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐            │
│  │   Ingress    │  │   Services   │  │  Deployments │  │  StatefulSets│  │   ConfigMaps │            │
│  │   (NGINX)    │  │   (K8s)      │  │  (Pods)      │  │  (Databases) │  │   Secrets    │            │
│  └──────────────┘  └──────────────┘  └──────────────┘  └──────────────┘  └──────────────┘            │
│  Auto-scaling • High Availability • Self-healing • Rolling Updates • Blue-Green Deployment            │
└─────────────────────────────────────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Data Flow Visualization

### Complete Request-Response Flow

```
┌──────────┐
│  PATIENT │  "I need to refill my blood pressure medication"
└─────┬────┘
      │
      ▼
┌─────────────────────────────────────────────────────────────────────────────────┐
│ 1. INGRESS & SECURITY                                                           │
│    API Gateway → WAF Check → Rate Limit Check → SSL Termination → Load Balance │
└─────┬───────────────────────────────────────────────────────────────────────────┘
      │
      ▼
┌─────────────────────────────────────────────────────────────────────────────────┐
│ 2. AUTHENTICATION & SESSION                                                     │
│    Verify JWT Token → Load Session from Redis → Attach User Context            │
└─────┬───────────────────────────────────────────────────────────────────────────┘
      │
      ▼
┌─────────────────────────────────────────────────────────────────────────────────┐
│ 3. NLU PROCESSING                                                               │
│    Tokenize → Extract Intent: "prescription_refill" (0.94 confidence)         │
│             → Extract Entities: {"medication_type": "blood_pressure"}          │
│             → Sentiment: neutral                                               │
└─────┬───────────────────────────────────────────────────────────────────────────┘
      │
      ▼
┌─────────────────────────────────────────────────────────────────────────────────┐
│ 4. DIALOG MANAGEMENT                                                            │
│    State Machine: COLLECTING_INFO                                               │
│    Required Slots: [patient_id ✓, medication_name ❌]                          │
│    Decision: ASK_FOR_SLOT(medication_name)                                      │
└─────┬───────────────────────────────────────────────────────────────────────────┘
      │
      ▼
┌──────────┐
│  PATIENT │ ← "Which medication would you like to refill?"
└─────┬────┘
      │
      ▼  "Lisinopril"
      │
┌─────────────────────────────────────────────────────────────────────────────────┐
│ 5. ENTITY EXTRACTION                                                            │
│    Extract: medication_name = "Lisinopril"                                      │
│    All Slots Filled ✓                                                           │
└─────┬───────────────────────────────────────────────────────────────────────────┘
      │
      ▼
┌─────────────────────────────────────────────────────────────────────────────────┐
│ 6. ACTION EXECUTION                                                             │
│    Handler: PrescriptionHandler                                                 │
│    ├─→ Call Pharmacy API                                                        │
│    │   GET /prescriptions?patient=P12345&medication=Lisinopril                  │
│    │   Response: {active: true, refills_remaining: 2, ...}                      │
│    │                                                                             │
│    ├─→ Submit Refill Request                                                    │
│    │   POST /refills {prescription_id: "RX789", patient: "P12345"}              │
│    │   Response: {refill_id: "RF456", status: "approved", pickup_date: ...}     │
│    │                                                                             │
│    └─→ Trigger Notification                                                     │
│        SMS via Twilio: "Prescription refill approved. Ready in 24-48hrs."       │
└─────┬───────────────────────────────────────────────────────────────────────────┘
      │
      ▼
┌─────────────────────────────────────────────────────────────────────────────────┐
│ 7. RESPONSE GENERATION                                                          │
│    LLM Prompt: "Generate friendly confirmation for prescription refill..."      │
│    Response: "Great! I've submitted your Lisinopril refill request. It will    │
│              be ready for pickup at CVS on Main St within 24-48 hours. You'll  │
│              receive an SMS when it's ready. Is there anything else I can      │
│              help you with?"                                                    │
└─────┬───────────────────────────────────────────────────────────────────────────┘
      │
      ▼
┌─────────────────────────────────────────────────────────────────────────────────┐
│ 8. LOGGING & PERSISTENCE                                                        │
│    ├─→ Save Message to PostgreSQL                                               │
│    ├─→ Update Session Context in Redis                                          │
│    ├─→ Log Action to Audit Log (encrypted)                                      │
│    └─→ Record Metrics (latency, success rate)                                   │
└─────┬───────────────────────────────────────────────────────────────────────────┘
      │
      ▼
┌──────────┐
│  PATIENT │ ← "Great! I've submitted your Lisinopril refill request..."
└──────────┘

Total Latency: ~1.8 seconds
```

---

## 3. Component Interaction Matrix

| Component | Interacts With | Interface | Protocol |
|-----------|----------------|-----------|----------|
| **Web/Mobile Client** | API Gateway | REST API, WebSocket | HTTPS, WSS |
| **API Gateway** | Auth Service, Session Manager | Internal API | HTTP/2 |
| **Auth Service** | PostgreSQL, Redis | Database queries | SQL, Redis protocol |
| **Session Manager** | Redis, PostgreSQL | Cache & DB | Redis protocol, SQL |
| **NLU Engine** | Dialog Manager | gRPC | gRPC |
| **Dialog Manager** | Action Handlers, LLM Gateway | Function calls | In-process / gRPC |
| **Action Handlers** | External APIs (EHR, Pharmacy) | REST API | HTTPS |
| **Knowledge Retriever** | Vector Database, LLM Gateway | API calls | HTTPS |
| **LLM Gateway** | Azure OpenAI / OpenAI | REST API | HTTPS |
| **Escalation Manager** | CRM, Queue Manager | REST API | HTTPS |
| **All Services** | Monitoring, Logging | Metrics export, Log streaming | Prometheus, Fluentd |

---

## 4. Deployment Architecture

```
┌───────────────────────────────────────────────────────────────────────────────────┐
│                          CLOUD INFRASTRUCTURE (AWS Example)                        │
├───────────────────────────────────────────────────────────────────────────────────┤
│                                                                                   │
│  REGION: us-east-1                                    REGION: us-west-2 (DR)     │
│  ┌─────────────────────────────────────┐             ┌────────────────────────┐ │
│  │  VPC: 10.0.0.0/16                   │   Replicate │  VPC: 10.1.0.0/16      │ │
│  │  ┌───────────────────────────────┐  │   ========▶ │  (Disaster Recovery)   │ │
│  │  │ Public Subnet (ALB)           │  │             │                        │ │
│  │  │ - Load Balancers              │  │             │                        │ │
│  │  │ - NAT Gateways                │  │             │                        │ │
│  │  └───────────────────────────────┘  │             │                        │ │
│  │  ┌───────────────────────────────┐  │             │                        │ │
│  │  │ Private Subnet (EKS)          │  │             │                        │ │
│  │  │ ┌─────────────────────────┐   │  │             │                        │ │
│  │  │ │ EKS Cluster             │   │  │             │                        │ │
│  │  │ │ ┌─────────────────────┐ │   │  │             │                        │ │
│  │  │ │ │ Node Group 1        │ │   │  │             │                        │ │
│  │  │ │ │ - API Pods (x10)    │ │   │  │             │                        │ │
│  │  │ │ │ - NLU Pods (x5)     │ │   │  │             │                        │ │
│  │  │ │ └─────────────────────┘ │   │  │             │                        │ │
│  │  │ │ ┌─────────────────────┐ │   │  │             │                        │ │
│  │  │ │ │ Node Group 2        │ │   │  │             │                        │ │
│  │  │ │ │ - LLM Gateway (x3)  │ │   │  │             │                        │ │
│  │  │ │ │ - Handlers (x8)     │ │   │  │             │                        │ │
│  │  │ │ └─────────────────────┘ │   │  │             │                        │ │
│  │  │ └─────────────────────────┘   │  │             │                        │ │
│  │  └───────────────────────────────┘  │             │                        │ │
│  │  ┌───────────────────────────────┐  │             │                        │ │
│  │  │ Data Subnet                   │  │             │                        │ │
│  │  │ - RDS PostgreSQL (Multi-AZ)   │  │             │                        │ │
│  │  │ - ElastiCache Redis (Cluster) │  │             │                        │ │
│  │  │ - Elasticsearch (3 nodes)     │  │             │                        │ │
│  │  └───────────────────────────────┘  │             │                        │ │
│  └─────────────────────────────────────┘             └────────────────────────┘ │
│                                                                                   │
│  External Services:                                                               │
│  - CloudFront (CDN)                                                              │
│  - Route 53 (DNS)                                                                │
│  - S3 (Static Assets, Backups)                                                   │
│  - Secrets Manager (API Keys, Credentials)                                        │
│  - CloudWatch (Monitoring)                                                        │
└───────────────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Scalability Model

```
┌────────────────────────────────────────────────────────────────────────────────┐
│                          AUTO-SCALING ARCHITECTURE                             │
└────────────────────────────────────────────────────────────────────────────────┘

Normal Load (9-5 PM)              Peak Load (Emergency)           Night Time
───────────────────              ──────────────────────           ──────────

API Pods: 10                     API Pods: 50                     API Pods: 3
NLU Pods: 5                      NLU Pods: 20                     NLU Pods: 2
Handler Pods: 8                  Handler Pods: 30                 Handler Pods: 3

CPU: ~40%                        CPU: ~70%                        CPU: ~20%
Requests/sec: 500               Requests/sec: 3000               Requests/sec: 50

Cost: $1,500/day               Cost: $5,000/day                 Cost: $400/day


Scaling Triggers:
├─ CPU > 70% for 5 minutes → Scale up 50%
├─ Memory > 80% → Scale up 30%
├─ Request queue > 100 → Add 3 pods immediately
├─ Response time p95 > 2s → Scale up 40%
└─ CPU < 30% for 15 minutes → Scale down 20%
```

---

## 6. Security Architecture

```
┌────────────────────────────────────────────────────────────────────────────────┐
│                    DEFENSE IN DEPTH - SECURITY LAYERS                          │
└────────────────────────────────────────────────────────────────────────────────┘

LAYER 1: PERIMETER SECURITY
┌──────────────────────────────────────────────────────────────────────────────┐
│ • WAF (Block SQL Injection, XSS, etc.)                                       │
│ • DDoS Protection (CloudFlare / AWS Shield)                                  │
│ • Geographic Restrictions (US-only initially)                                │
│ • Rate Limiting (100 req/min per user)                                       │
└──────────────────────────────────────────────────────────────────────────────┘
                                 ↓
LAYER 2: NETWORK SECURITY
┌──────────────────────────────────────────────────────────────────────────────┐
│ • VPC Isolation (Private Subnets)                                            │
│ • Security Groups (Whitelist IPs/Ports)                                      │
│ • Network ACLs (Deny-by-default)                                             │
│ • VPN for Admin Access                                                       │
└──────────────────────────────────────────────────────────────────────────────┘
                                 ↓
LAYER 3: APPLICATION SECURITY
┌──────────────────────────────────────────────────────────────────────────────┐
│ • OAuth 2.0 + JWT Authentication                                             │
│ • MFA for Sensitive Operations                                               │
│ • RBAC Authorization (Patient / Agent / Admin)                               │
│ • Input Validation & Sanitization                                            │
│ • OWASP Top 10 Protections                                                   │
└──────────────────────────────────────────────────────────────────────────────┘
                                 ↓
LAYER 4: DATA SECURITY
┌──────────────────────────────────────────────────────────────────────────────┐
│ • Encryption at Rest (AES-256)                                               │
│ • Encryption in Transit (TLS 1.3, Certificate Pinning)                       │
│ • PHI Tokenization (Replace sensitive data with tokens)                      │
│ • Data Masking in Logs                                                       │
│ • Database Encryption (Transparent Data Encryption)                          │
└──────────────────────────────────────────────────────────────────────────────┘
                                 ↓
LAYER 5: MONITORING & AUDIT
┌──────────────────────────────────────────────────────────────────────────────┐
│ • Comprehensive Audit Logging (All PHI access)                               │
│ • Anomaly Detection (ML-based)                                               │
│ • Security Information & Event Management (SIEM)                             │
│ • Intrusion Detection System (IDS)                                           │
│ • Regular Penetration Testing                                                │
└──────────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Disaster Recovery Plan

```
┌────────────────────────────────────────────────────────────────────────────────┐
│                         DISASTER RECOVERY STRATEGY                             │
└────────────────────────────────────────────────────────────────────────────────┘

SCENARIO 1: Service Failure
─────────────────────────────
Detection: Health check fails                     Time to Detect: < 30 seconds
Action: Auto-restart pod / Route to healthy pod   Time to Recover: < 1 minute
Impact: No user-visible downtime (thanks to redundancy)


SCENARIO 2: Database Failure
─────────────────────────────
Detection: Connection timeout                     Time to Detect: < 1 minute
Action: Automatic failover to standby replica     Time to Recover: < 5 minutes
Impact: Read operations continue; Writes queued temporarily


SCENARIO 3: Availability Zone Outage
─────────────────────────────────────
Detection: Multiple service failures              Time to Detect: < 2 minutes
Action: Route traffic to other AZs                Time to Recover: < 10 minutes
Impact: Possible minor degradation; All services remain operational


SCENARIO 4: Regional Disaster
──────────────────────────────
Detection: Complete region unavailable            Time to Detect: < 5 minutes
Action: DNS failover to DR region (us-west-2)     Time to Recover: < 1 hour
Impact: Service interruption for 10-60 minutes; Resume from last backup

RTO: 1 hour  |  RPO: 15 minutes
```

---

## Summary

This comprehensive architecture provides:

✅ **Scalability**: Handle 10,000+ concurrent users with auto-scaling
✅ **Reliability**: 99.9% uptime with multi-region redundancy
✅ **Security**: Defense-in-depth with HIPAA compliance
✅ **Performance**: < 2 second response times at p95
✅ **Observability**: Full monitoring, logging, and tracing
✅ **Maintainability**: Modular, cloud-native architecture
✅ **Extensibility**: Easy to add new intents, handlers, integrations

---

*Document End - Final Architecture Diagram*
