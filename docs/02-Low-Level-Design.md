# Low-Level Design (LLD) Document
## AI Healthcare Support Agent System

### Document Information
| Item | Details |
|------|---------|
| **Project Name** | AI Healthcare Support Agent |
| **Version** | 1.0 |
| **Date** | February 18, 2026 |
| **Document Type** | Low-Level Design |

---

## 1. Component-Level Breakdown

### 1.1 Session Manager Service

**Responsibilities:**
- Create and maintain user sessions
- Store conversation context in Redis
- Handle session timeout and cleanup
- Manage concurrent session limits per user

**Implementation Details:**
```python
class SessionManager:
    def create_session(user_id: str, channel: str) -> Session:
        session_id = generate_uuid()
        session = {
            "session_id": session_id,
            "user_id": user_id,
            "channel": channel,
            "created_at": timestamp(),
            "context": {},
            "history": []
        }
        redis.setex(f"session:{session_id}", TTL=3600, value=session)
        return session
    
    def get_session(session_id: str) -> Session:
        return redis.get(f"session:{session_id}")
    
    def update_context(session_id: str, new_context: dict):
        session = redis.get(f"session:{session_id}")
        session["context"].update(new_context)
        redis.setex(f"session:{session_id}", TTL=3600, value=session)
```

**Dependencies:** Redis, Authentication Service

---

### 1.2 NLU Engine

**Responsibilities:**
- Parse and tokenize user input
- Extract intent and entities
- Calculate confidence scores
- Detect language and sentiment

**Implementation Details:**
```python
class NLUEngine:
    def __init__(self):
        self.intent_classifier = load_model("intent_classifier")
        self.entity_extractor = spacy.load("en_core_web_md")
        
    def process(self, text: str) -> NLUResult:
        # Intent Classification
        intent, confidence = self.classify_intent(text)
        
        # Entity Extraction
        entities = self.extract_entities(text)
        
        # Sentiment Analysis
        sentiment = self.analyze_sentiment(text)
        
        return NLUResult(
            intent=intent,
            confidence=confidence,
            entities=entities,
            sentiment=sentiment
        )
    
    def extract_entities(self, text: str) -> List[Entity]:
        doc = self.entity_extractor(text)
        entities = []
        for ent in doc.ents:
            if ent.label_ in ["DATE", "TIME", "PERSON", "MEDICATION"]:
                entities.append({
                    "text": ent.text,
                    "type": ent.label_,
                    "start": ent.start_char,
                    "end": ent.end_char
                })
        return entities
```

**Dependencies:** spaCy, Transformers, Custom ML Models

---

### 1.3 Dialog Manager

**Responsibilities:**
- Orchestrate conversation flow
- Maintain dialog state machine
- Handle multi-turn conversations
- Determine next action based on context

**State Machine:**
```
INITIAL → INTENT_IDENTIFIED → COLLECTING_INFO → EXECUTING_ACTION → COMPLETED
                           ↓
                    NEED_CLARIFICATION → COLLECTING_INFO
                           ↓
                    ESCALATE_TO_HUMAN → HANDOFF
```

**Implementation:**
```python
class DialogManager:
    def process_turn(self, session: Session, nlu_result: NLUResult) -> DialogAction:
        current_state = session.context.get("dialog_state", "INITIAL")
        
        if nlu_result.confidence < 0.6:
            return DialogAction(
                type="CLARIFY",
                message="I'm not sure I understood. Could you rephrase?"
            )
        
        if nlu_result.intent == "appointment_booking":
            required_slots = ["date", "doctor_specialty", "patient_id"]
            filled_slots = session.context.get("slots", {})
            missing = [s for s in required_slots if s not in filled_slots]
            
            if missing:
                return DialogAction(
                    type="REQUEST_INFO",
                    slot=missing[0],
                    message=self.generate_slot_question(missing[0])
                )
            else:
                return DialogAction(
                    type="EXECUTE",
                    handler="AppointmentHandler",
                    params=filled_slots
                )
        
        return self.route_to_handler(nlu_result)
```

---

### 1.4 Action Handlers

#### Appointment Handler
```python
class AppointmentHandler:
    def __init__(self, scheduling_api: SchedulingAPI):
        self.api = scheduling_api
    
    async def handle(self, params: dict) -> ActionResult:
        # Validate parameters
        if not self.validate_params(params):
            return ActionResult(status="ERROR", message="Invalid parameters")
        
        # Check availability
        available_slots = await self.api.get_available_slots(
            specialty=params["doctor_specialty"],
            date=params["date"]
        )
        
        if not available_slots:
            return ActionResult(
                status="NO_AVAILABILITY",
                message="No available slots for that date",
                alternative_dates=self.suggest_alternatives(params["date"])
            )
        
        # Book appointment
        booking = await self.api.book_appointment(
            patient_id=params["patient_id"],
            slot_id=available_slots[0]["id"]
        )
        
        # Send confirmation
        await self.send_confirmation(booking)
        
        return ActionResult(
            status="SUCCESS",
            data=booking,
            message=f"Appointment booked for {booking.date} at {booking.time}"
        )
```

#### Prescription Handler
```python
class PrescriptionHandler:
    async def handle(self, params: dict) -> ActionResult:
        # Verify patient identity
        patient = await self.verify_patient(params["patient_id"])
        
        # Check prescription eligibility
        prescription = await self.pharmacy_api.get_prescription(
            patient_id=params["patient_id"],
            medication=params["medication"]
        )
        
        if not prescription.refillable:
            return ActionResult(
                status="REQUIRES_APPROVAL",
                message="This prescription requires doctor approval for refill"
            )
        
        # Process refill
        refill = await self.pharmacy_api.submit_refill_request(
            prescription_id=prescription.id
        )
        
        return ActionResult(
            status="SUCCESS",
            data=refill,
            message=f"Refill request submitted. Pickup available in 24-48 hours."
        )
```

---

### 1.5 Knowledge Retrieval System

**Implementation using RAG (Retrieval Augmented Generation):**
```python
class KnowledgeRetriever:
    def __init__(self):
        self.vector_db = PineconeClient()
        self.embedding_model = OpenAIEmbeddings()
    
    def retrieve(self, query: str, top_k: int = 3) -> List[Document]:
        # Generate embedding
        query_embedding = self.embedding_model.embed_query(query)
        
        # Search vector database
        results = self.vector_db.similarity_search(
            embedding=query_embedding,
            top_k=top_k,
            filter={"category": "medical_information"}
        )
        
        return [
            Document(
                content=r.metadata["content"],
                source=r.metadata["source"],
                confidence=r.score
            )
            for r in results
        ]
    
    def generate_response(self, query: str, context: List[Document]) -> str:
        prompt = f"""
        Context: {self.format_context(context)}
        
        Patient Question: {query}
        
        Provide a clear, accurate response based on the context above.
        If the context doesn't contain enough information, say so.
        """
        
        response = llm.generate(prompt, max_tokens=300)
        return response
```

---

### 1.6 Escalation Manager

**Responsibilities:**
- Detect when escalation is needed
- Route to appropriate human agent queue
- Transfer conversation context
- Monitor handoff completion

**Escalation Triggers:**
```python
class EscalationManager:
    ESCALATION_RULES = {
        "low_confidence": lambda nlu: nlu.confidence < 0.5,
        "emergency_keywords": lambda msg: any(k in msg.lower() 
            for k in ["emergency", "chest pain", "suicide", "bleeding"]),
        "user_request": lambda msg: "speak to human" in msg.lower(),
        "failed_attempts": lambda session: session.context.get("failed_turns", 0) > 3,
        "sensitive_topic": lambda nlu: nlu.intent in ["complaint", "billing_dispute"]
    }
    
    def should_escalate(self, message: str, nlu: NLUResult, session: Session) -> bool:
        for rule_name, rule_func in self.ESCALATION_RULES.items():
            if rule_func(message) or rule_func(nlu) or rule_func(session):
                logger.info(f"Escalation triggered: {rule_name}")
                return True
        return False
    
    async def escalate(self, session: Session, reason: str) -> EscalationResult:
        # Create escalation ticket
        ticket = await self.ticketing_system.create_ticket(
            session_id=session.session_id,
            patient_id=session.user_id,
            priority=self.calculate_priority(reason),
            reason=reason,
            context=session.context,
            history=session.history
        )
        
        # Route to appropriate queue
        queue = self.determine_queue(reason)
        await self.queue_manager.enqueue(ticket, queue)
        
        # Notify patient
        return EscalationResult(
            ticket_id=ticket.id,
            estimated_wait_time=queue.avg_wait_time,
            message="Connecting you with a support representative..."
        )
```

---

## 2. Detailed Data Flow Diagrams

### 2.1 End-to-End Message Processing Flow

```
┌─────────────┐
│   Patient   │ Sends: "I need to refill my blood pressure medication"
└──────┬──────┘
       │ 1. User Input
       ▼
┌─────────────────────┐
│   API Gateway       │ → Authentication → Rate Limiting → Routing
└──────┬──────────────┘
       │ 2. Authenticated Request
       ▼
┌─────────────────────┐
│ Session Manager     │ → Load/Create Session → Attach History
└──────┬──────────────┘
       │ 3. Session + Context
       ▼
┌─────────────────────┐
│   NLU Engine        │ → Intent: "prescription_refill"
└──────┬──────────────┘   → Entities: {"medication_type": "blood_pressure"}
       │                   → Confidence: 0.92
       │ 4. NLU Result
       ▼
┌─────────────────────┐
│  Dialog Manager     │ → Check Required Slots: [patient_id ✓, medication ✓]
└──────┬──────────────┘ → State: READY_TO_EXECUTE
       │ 5. Execution Command
       ▼
┌─────────────────────┐
│ Prescription Handler│ → Validate Patient → Check Eligibility → Submit Refill
└──────┬──────────────┘
       │ 6. Call External API
       ▼
┌─────────────────────┐
│  Pharmacy System    │ → Process Request → Return Confirmation
└──────┬──────────────┘
       │ 7. Refill Confirmation
       ▼
┌─────────────────────┐
│ Response Generator  │ → Format Response → Add Context
└──────┬──────────────┘ → "Your prescription refill has been submitted..."
       │ 8. Natural Language Response
       ▼
┌─────────────────────┐
│  Audit Logger       │ → Log Transaction → PHI Compliance Check
└──────┬──────────────┘
       │ 9. Final Response
       ▼
┌─────────────┐
│   Patient   │ Receives: "Your prescription refill has been submitted. 
└─────────────┘           Pickup available at CVS on Main St in 24-48 hours."
```

---

## 3. Sequence Diagrams for Key Use Cases

### 3.1 Use Case 1: Schedule Appointment Inquiry

```
Patient    Gateway    Session    NLU    Dialog    Appointment    Scheduling    Response
  │           │         │         │     Manager      Handler        System      Generator
  │           │         │         │        │            │             │            │
  ├──"Book appt"──────▶│         │        │            │             │            │
  │           ├─────────┼────────▶│        │            │             │            │
  │           │         ├────────▶│        │            │             │            │
  │           │         │    Intent:       │            │             │            │
  │           │         │    "book_appt"   │            │             │            │
  │           │         │         ├───────▶│            │             │            │
  │           │         │         │  Check Required    │             │            │
  │           │         │         │  Slots: [date,     │             │            │
  │           │         │         │  specialty]        │             │            │
  │           │         │         │        ├───Missing ─┤            │            │
  │           │         │         │        │    "date"  │            │            │
  │◀──────────┴─────────┴─────────┴────────┴────────────┘            │            │
  │  "What date would you like?"  │        │            │             │            │
  │           │         │         │        │            │             │            │
  ├──"Next Monday"─────▶│         │        │            │             │            │
  │           ├─────────┼────────▶│        │            │             │            │
  │           │         │    Extract:      │            │             │            │
  │           │         │    date="2026-02-23"          │             │            │
  │           │         │         ├───────▶│            │             │            │
  │           │         │         │  Check Required    │             │            │
  │           │         │         │  Slots: [specialty]│             │            │
  │◀──────────┴─────────┴─────────┴────────┴────────────┘            │            │
  │  "Which type of doctor?"      │        │            │             │            │
  │           │         │         │        │            │             │            │
  ├──"Cardiologist"────▶│         │        │            │             │            │
  │           ├─────────┼────────▶│        │            │             │            │
  │           │         │         ├───────▶│            │             │            │
  │           │         │         │  All Slots         │             │            │
  │           │         │         │  Filled!           │             │            │
  │           │         │         │        ├───────────▶│             │            │
  │           │         │         │        │   Execute  │             │            │
  │           │         │         │        │            ├────────────▶│            │
  │           │         │         │        │            │ Get Available            │
  │           │         │         │        │            │ Slots       │            │
  │           │         │         │        │            ◀─────────────┤            │
  │           │         │         │        │            │ [10am, 2pm] │            │
  │           │         │         │        │            ├────────────▶│            │
  │           │         │         │        │            │ Book Slot   │            │
  │           │         │         │        │            ◀─────────────┤            │
  │           │         │         │        │            │ Confirmation│            │
  │           │         │         │        │            ├─────────────┼───────────▶│
  │           │         │         │        │            │             │  Generate  │
  │◀──────────┴─────────┴─────────┴────────┴────────────┴─────────────┴────────────┤
  │  "Appointment confirmed for Monday, Feb 23 at 10:00 AM with Dr. Smith (Cardiology)"│
  │                                                                                │
```

---

### 3.2 Use Case 2: Prescription Refill Request

```
Patient    Gateway    NLU    Dialog    Prescription    Pharmacy    Notification
  │           │        │     Manager     Handler        System       Service
  │           │        │        │           │             │            │
  ├──"Refill my medication"──▶│            │             │            │
  │           ├───────▶│       │            │             │            │
  │           │   Intent:      │            │             │            │
  │           │   "refill"     │            │             │            │
  │           │        ├──────▶│            │             │            │
  │           │        │  Missing:          │             │            │
  │           │        │  medication_name   │             │            │
  │◀──────────┴────────┴───────┴────────────┘             │            │
  │  "Which medication?"       │            │             │            │
  │           │        │        │            │             │            │
  ├──"Lisinopril"─────▶│        │            │             │            │
  │           ├───────▶│        │            │             │            │
  │           │   Entity:       │            │             │            │
  │           │   "Lisinopril"  │            │             │            │
  │           │        ├───────▶│            │             │            │
  │           │        │   All Slots         │             │            │
  │           │        │   Complete          │             │            │
  │           │        │        ├───────────▶│             │            │
  │           │        │        │   Execute  │             │            │
  │           │        │        │            ├────────────▶│            │
  │           │        │        │            │ Verify      │            │
  │           │        │        │            │ Prescription│            │
  │           │        │        │            ◀─────────────┤            │
  │           │        │        │            │ Active Rx   │            │
  │           │        │        │            │ Refills: 2  │            │
  │           │        │        │            ├────────────▶│            │
  │           │        │        │            │ Submit      │            │
  │           │        │        │            │ Refill      │            │
  │           │        │        │            ◀─────────────┤            │
  │           │        │        │            │ Confirmed   │            │
  │           │        │        │            ├─────────────┼───────────▶│
  │           │        │        │            │             │ Send SMS   │
  │◀──────────┴────────┴────────┴────────────┴─────────────┴────────────┘
  │  "Refill approved! Pickup at CVS Main St in 24-48 hours. Confirmation sent via SMS"│
  │                                                                     │
```

---

### 3.3 Use Case 3: General Medical Advice Query

```
Patient    Gateway    NLU    Dialog    Knowledge    Vector    LLM      Response
  │           │        │     Manager    Retriever     DB    Service   Generator
  │           │        │        │           │          │       │         │
  ├──"What are symptoms of flu?"──────────▶│           │       │         │
  │           ├───────▶│        │           │          │       │         │
  │           │   Intent:       │           │          │       │         │
  │           │   "medical_info"│           │          │       │         │
  │           │        ├───────▶│           │          │       │         │
  │           │        │   No Action        │          │       │         │
  │           │        │   Route to         │          │       │         │
  │           │        │   Knowledge        │          │       │         │
  │           │        │        ├──────────▶│          │       │         │
  │           │        │        │   Retrieve│          │       │         │
  │           │        │        │   Context │          │       │         │
  │           │        │        │           ├─────────▶│       │         │
  │           │        │        │           │ Similarity│       │         │
  │           │        │        │           │ Search    │       │         │
  │           │        │        │           ◀──────────┤       │         │
  │           │        │        │           │ Top 3 Docs│       │         │
  │           │        │        │           ├──────────┼──────▶│         │
  │           │        │        │           │          │ Generate        │
  │           │        │        │           │          │ Response        │
  │           │        │        │           │          │ with Context│   │
  │           │        │        │           │          ◀───────┤         │
  │           │        │        │           │          │ Answer │         │
  │           │        │        │           ├──────────┼────────┼────────▶│
  │           │        │        │           │          │        │ Format  │
  │◀──────────┴────────┴────────┴───────────┴──────────┴────────┴─────────┤
  │  "Common flu symptoms include: fever, cough, sore throat, body aches, │
  │   fatigue, and headaches. If symptoms worsen or persist beyond 7 days, │
  │   consult a physician. Seek immediate care for difficulty breathing."  │
  │                                                                        │
```

---

## 4. Database Schema and Data Models

### 4.1 PostgreSQL Schema

#### Users Table
```sql
CREATE TABLE users (
    user_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    patient_id VARCHAR(50) UNIQUE NOT NULL,
    email VARCHAR(255) UNIQUE NOT NULL,
    phone VARCHAR(20),
    first_name VARCHAR(100),
    last_name VARCHAR(100),
    date_of_birth DATE,
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW(),
    status VARCHAR(20) DEFAULT 'active',
    consent_given BOOLEAN DEFAULT FALSE,
    INDEX idx_patient_id (patient_id),
    INDEX idx_email (email)
);
```

#### Conversations Table
```sql
CREATE TABLE conversations (
    conversation_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID REFERENCES users(user_id),
    session_id VARCHAR(100) NOT NULL,
    channel VARCHAR(50) NOT NULL, -- 'web', 'mobile', 'sms'
    started_at TIMESTAMP DEFAULT NOW(),
    ended_at TIMESTAMP,
    status VARCHAR(20) DEFAULT 'active', -- 'active', 'completed', 'escalated'
    escalated BOOLEAN DEFAULT FALSE,
    escalation_reason TEXT,
    agent_id UUID, -- If escalated to human
    total_messages INT DEFAULT 0,
    sentiment_score FLOAT,
    INDEX idx_user_id (user_id),
    INDEX idx_session_id (session_id),
    INDEX idx_status (status)
);
```

#### Messages Table
```sql
CREATE TABLE messages (
    message_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    conversation_id UUID REFERENCES conversations(conversation_id),
    message_type VARCHAR(20) NOT NULL, -- 'user', 'agent', 'system'
    message_text TEXT NOT NULL,
    intent VARCHAR(100),
    entities JSONB,
    confidence_score FLOAT,
    timestamp TIMESTAMP DEFAULT NOW(),
    was_encrypted BOOLEAN DEFAULT TRUE,
    INDEX idx_conversation_id (conversation_id),
    INDEX idx_timestamp (timestamp)
);
```

#### Actions Table
```sql
CREATE TABLE actions (
    action_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    conversation_id UUID REFERENCES conversations(conversation_id),
    action_type VARCHAR(100) NOT NULL, -- 'appointment_booking', 'prescription_refill'
    action_params JSONB,
    action_result JSONB,
    status VARCHAR(20), -- 'pending', 'success', 'failed'
    executed_at TIMESTAMP DEFAULT NOW(),
    error_message TEXT,
    INDEX idx_conversation_id (conversation_id),
    INDEX idx_action_type (action_type)
);
```

#### Audit_Logs Table
```sql
CREATE TABLE audit_logs (
    log_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID REFERENCES users(user_id),
    action VARCHAR(100) NOT NULL,
    resource_type VARCHAR(50),
    resource_id VARCHAR(100),
    ip_address INET,
    user_agent TEXT,
    timestamp TIMESTAMP DEFAULT NOW(),
    details JSONB,
    INDEX idx_user_id (user_id),
    INDEX idx_timestamp (timestamp),
    INDEX idx_action (action)
);
```

#### Knowledge_Documents Table
```sql
CREATE TABLE knowledge_documents (
    doc_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    title VARCHAR(500),
    content TEXT NOT NULL,
    category VARCHAR(100),
    source VARCHAR(255),
    version INT DEFAULT 1,
    embedding_id VARCHAR(100), -- Reference to vector DB
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW(),
    reviewed_by VARCHAR(100),
    status VARCHAR(20) DEFAULT 'active',
    INDEX idx_category (category),
    INDEX idx_status (status)
);
```

### 4.2 Redis Data Models (Session Cache)

```python
# Session Object Structure
session:{session_id} = {
    "session_id": "uuid",
    "user_id": "uuid",
    "patient_id": "P12345",
    "channel": "web",
    "created_at": 1708300800,
    "last_activity": 1708304400,
    "context": {
        "dialog_state": "COLLECTING_INFO",
        "current_intent": "appointment_booking",
        "slots": {
            "date": "2026-02-23",
            "specialty": "cardiology"
        },
        "failed_turns": 0,
        "sentiment": "neutral"
    },
    "history": [
        {
            "role": "user",
            "message": "I need to book an appointment",
            "timestamp": 1708304000
        },
        {
            "role": "agent",
            "message": "What date works for you?",
            "timestamp": 1708304005
        }
    ]
}
TTL: 3600 seconds
```

### 4.3 Vector Database Schema (Pinecone)

```python
# Document Embedding Structure
{
    "id": "doc_uuid",
    "values": [0.023, -0.156, ...], # 1536-dimensional embedding
    "metadata": {
        "title": "Common Cold vs Flu",
        "content": "Full text content...",
        "category": "symptoms",
        "source": "CDC Guidelines",
        "last_updated": "2026-01-15",
        "confidence": 0.95
    }
}

# Index Configuration
index_config = {
    "dimension": 1536,
    "metric": "cosine",
    "pods": 2,
    "replicas": 2,
    "pod_type": "p1.x1"
}
```

---

## 5. API Interface Definitions

### 5.1 Message API

**Endpoint:** `POST /api/v1/messages`

**Request:**
```json
{
    "session_id": "uuid-string",
    "user_id": "uuid-string",
    "message": "I need to schedule an appointment",
    "channel": "web",
    "metadata": {
        "client_version": "1.2.0",
        "device_type": "desktop"
    }
}
```

**Response:**
```json
{
    "message_id": "uuid",
    "response": {
        "text": "I'd be happy to help you schedule an appointment. What date works best for you?",
        "suggestions": [
            "Tomorrow",
            "Next week",
            "Specific date"
        ],
        "type": "text"
    },
    "context": {
        "intent": "appointment_booking",
        "confidence": 0.94,
        "next_expected": "date"
    },
    "session_id": "uuid-string",
    "timestamp": "2026-02-18T10:30:00Z"
}
```

### 5.2 Session Management API

**Endpoint:** `POST /api/v1/sessions`

**Request:**
```json
{
    "user_id": "uuid-string",
    "channel": "mobile",
    "device_info": {
        "platform": "iOS",
        "version": "15.0"
    }
}
```

**Response:**
```json
{
    "session_id": "uuid-string",
    "expires_at": "2026-02-18T11:30:00Z",
    "websocket_url": "wss://api.healthcare.com/ws/session-id"
}
```

### 5.3 Appointment Booking API

**Endpoint:** `POST /api/v1/actions/appointments`

**Request:**
```json
{
    "patient_id": "P12345",
    "specialty": "cardiology",
    "preferred_date": "2026-02-23",
    "preferred_time": "morning",
    "doctor_id": "optional-doctor-id",
    "reason": "Follow-up consultation"
}
```

**Response:**
```json
{
    "action_id": "uuid",
    "status": "success",
    "appointment": {
        "appointment_id": "A67890",
        "patient_id": "P12345",
        "doctor_name": "Dr. Sarah Smith",
        "specialty": "Cardiology",
        "date": "2026-02-23",
        "time": "10:00 AM",
        "location": "Main Medical Center, Room 302",
        "confirmation_code": "ABC123"
    },
    "notifications": {
        "email_sent": true,
        "sms_sent": true
    }
}
```

### 5.4 Knowledge Query API

**Endpoint:** `POST /api/v1/knowledge/query`

**Request:**
```json
{
    "query": "What are the side effects of ibuprofen?",
    "category": "medication",
    "max_results": 3
}
```

**Response:**
```json
{
    "results": [
        {
            "title": "Ibuprofen - Common Side Effects",
            "content": "Common side effects include stomach upset, nausea...",
            "source": "FDA Drug Information",
            "confidence": 0.92
        }
    ],
    "generated_response": "Based on FDA guidelines, common side effects of ibuprofen include...",
    "sources": ["FDA Drug Information", "Mayo Clinic"]
}
```

### 5.5 Escalation API

**Endpoint:** `POST /api/v1/escalations`

**Request:**
```json
{
    "session_id": "uuid-string",
    "conversation_id": "uuid-string",
    "reason": "complex_medical_question",
    "priority": "medium",
    "context": {
        "summary": "Patient asking about medication interactions",
        "messages": [...]
    }
}
```

**Response:**
```json
{
    "escalation_id": "uuid",
    "ticket_number": "ESC-12345",
    "queue": "medical_specialists",
    "estimated_wait_time": 180,
    "status": "queued",
    "agent_assigned": null
}
```

---

## 6. Error Handling & Fallback Strategy

### 6.1 Error Handling Hierarchy

```python
class ErrorHandler:
    def handle_error(self, error: Exception, context: dict) -> Response:
        # Level 1: Graceful Degradation
        if isinstance(error, ServiceUnavailableError):
            return self.fallback_response(context)
        
        # Level 2: Retry with Exponential Backoff
        if isinstance(error, TransientError):
            return self.retry_with_backoff(error, context)
        
        # Level 3: Route to Alternative Service
        if isinstance(error, PrimaryServiceError):
            return self.use_backup_service(context)
        
        # Level 4: Escalate to Human
        if isinstance(error, CriticalError):
            return self.escalate_to_human(context, error)
        
        # Level 5: Generic Error Response
        return self.generic_error_response()
```

### 6.2 Fallback Strategies

| Scenario | Fallback Strategy |
|----------|------------------|
| **LLM API Down** | Use cached responses for common queries; Escalate complex queries |
| **Database Unavailable** | Serve from cache; Queue writes for later processing |
| **Low Confidence Response** | Ask clarifying questions; Offer menu of options |
| **Intent Classification Fails** | Present category menu; Enable keyword search |
| **External API Timeout** | Return "Processing..." message; Async notification when complete |
| **Knowledge Base Miss** | Use general LLM knowledge; Add disclaimer; Suggest human support |

### 6.3 Error Response Templates

```python
ERROR_RESPONSES = {
    "low_confidence": "I'm not quite sure I understood that correctly. Could you rephrase your question?",
    
    "service_unavailable": "I'm experiencing technical difficulties right now. Would you like me to connect you with a support representative?",
    
    "missing_information": "I need a bit more information to help you with that. Can you provide [missing_field]?",
    
    "authorization_failed": "I don't have permission to access that information. Please verify your identity or contact support.",
    
    "not_found": "I couldn't find information about that. Would you like me to search our knowledge base or connect you with a specialist?",
    
    "timeout": "This is taking longer than expected. I've noted your request and will send you a notification when it's processed."
}
```

---

## 7. Security & Access Control Considerations

### 7.1 Authentication & Authorization

**Multi-Factor Authentication:**
```python
class AuthService:
    def authenticate(self, credentials: dict) -> AuthResult:
        # Step 1: Verify username/password
        user = self.verify_credentials(credentials)
        
        # Step 2: Check if MFA required
        if user.requires_mfa:
            mfa_token = self.generate_mfa_token(user)
            return AuthResult(
                status="MFA_REQUIRED",
                mfa_token=mfa_token,
                mfa_methods=["sms", "email", "authenticator"]
            )
        
        # Step 3: Generate JWT
        token = self.generate_jwt(user)
        return AuthResult(status="SUCCESS", token=token)
    
    def verify_mfa(self, mfa_token: str, code: str) -> bool:
        stored_code = redis.get(f"mfa:{mfa_token}")
        return stored_code == code
```

**Role-Based Access Control:**
```python
RBAC_POLICIES = {
    "patient": {
        "permissions": [
            "read:own_appointments",
            "create:appointments",
            "read:own_prescriptions",
            "request:prescription_refill"
        ],
        "restrictions": {
            "data_access": "own_records_only",
            "rate_limit": "100_requests_per_hour"
        }
    },
    "support_agent": {
        "permissions": [
            "read:patient_records",
            "create:appointments",
            "update:appointments",
            "read:conversations",
            "escalate:cases"
        ],
        "restrictions": {
            "data_access": "assigned_patients_only",
            "audit": "all_actions_logged"
        }
    },
    "medical_staff": {
        "permissions": [
            "read:patient_records",
            "write:prescriptions",
            "read:medical_history",
            "override:ai_decisions"
        ],
        "restrictions": {
            "data_access": "authorized_patients_only",
            "audit": "hipaa_compliant_logging"
        }
    }
}
```

### 7.2 Data Encryption

**Encryption at Rest:**
```python
class EncryptionService:
    def encrypt_phi(self, data: str) -> tuple:
        # Use AES-256-GCM
        key = self.get_encryption_key()
        iv = os.urandom(16)
        cipher = Cipher(
            algorithms.AES(key),
            modes.GCM(iv)
        )
        encrypted_data = cipher.encrypt(data.encode())
        return encrypted_data, iv
    
    def decrypt_phi(self, encrypted_data: bytes, iv: bytes) -> str:
        key = self.get_encryption_key()
        cipher = Cipher(
            algorithms.AES(key),
            modes.GCM(iv)
        )
        decrypted = cipher.decrypt(encrypted_data)
        return decrypted.decode()
```

**Encryption in Transit:**
- TLS 1.3 for all API communications
- Certificate pinning for mobile apps
- mTLS for service-to-service communication

### 7.3 PHI Protection

```python
class PHIProtection:
    PHI_FIELDS = [
        "ssn", "patient_id", "medical_record_number",
        "date_of_birth", "address", "phone", "email"
    ]
    
    def mask_phi_in_logs(self, log_entry: dict) -> dict:
        masked = log_entry.copy()
        for field in self.PHI_FIELDS:
            if field in masked:
                masked[field] = self.mask_value(masked[field])
        return masked
    
    def mask_value(self, value: str) -> str:
        if len(value) <= 4:
            return "***"
        return value[:2] + "*" * (len(value) - 4) + value[-2:]
    
    def tokenize_phi(self, phi_data: dict) -> dict:
        # Replace actual PHI with tokens
        tokens = {}
        for field, value in phi_data.items():
            if field in self.PHI_FIELDS:
                token = self.generate_token()
                self.store_mapping(token, value)
                tokens[field] = token
            else:
                tokens[field] = value
        return tokens
```

### 7.4 Audit Logging

```python
class AuditLogger:
    def log_access(self, event: AuditEvent):
        log_entry = {
            "timestamp": datetime.utcnow(),
            "user_id": event.user_id,
            "action": event.action,
            "resource_type": event.resource_type,
            "resource_id": self.mask_if_phi(event.resource_id),
            "ip_address": event.ip_address,
            "user_agent": event.user_agent,
            "result": event.result,
            "metadata": event.metadata
        }
        
        # Write to immutable audit log
        self.write_to_audit_store(log_entry)
        
        # Alert on suspicious activity
        if self.is_suspicious(event):
            self.trigger_security_alert(event)
```

---

## 8. Performance and Scalability Considerations

### 8.1 Performance Targets

| Metric | Target | Measurement |
|--------|--------|-------------|
| **API Response Time** | < 200ms (p95) | Time from request to response |
| **LLM Response Time** | < 2s (p95) | Time to generate AI response |
| **Database Query** | < 50ms (p95) | Query execution time |
| **Cache Hit Rate** | > 80% | Percentage of requests served from cache |
| **Concurrent Users** | 10,000+ | Simultaneous active sessions |
| **Throughput** | 5,000 req/s | Requests processed per second |

### 8.2 Scaling Strategies

**Horizontal Scaling:**
```yaml
# Kubernetes HPA Configuration
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: ai-agent-api
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: ai-agent-api
  minReplicas: 3
  maxReplicas: 50
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70
  - type: Resource
    resource:
      name: memory
      target:
        type: Utilization
        averageUtilization: 80
  - type: Pods
    pods:
      metric:
        name: http_requests_per_second
      target:
        type: AverageValue
        averageValue: "1000"
```

**Caching Strategy:**
```python
class CacheManager:
    # Three-tier caching
    def get_data(self, key: str):
        # L1: In-memory cache (local to instance)
        if key in self.local_cache:
            return self.local_cache[key]
        
        # L2: Redis (distributed cache)
        data = redis.get(key)
        if data:
            self.local_cache[key] = data
            return data
        
        # L3: Database
        data = db.query(key)
        if data:
            redis.setex(key, 3600, data)
            self.local_cache[key] = data
        return data

# Cache common queries
CACHE_PATTERNS = {
    "knowledge_queries": {"ttl": 3600, "strategy": "LRU"},
    "user_sessions": {"ttl": 1800, "strategy": "TTL"},
    "appointment_slots": {"ttl": 60, "strategy": "INVALIDATE_ON_WRITE"},
    "prescription_status": {"ttl": 300, "strategy": "TTL"}
}
```

### 8.3 Database Optimization

**Partitioning Strategy:**
```sql
-- Partition messages table by date
CREATE TABLE messages (
    message_id UUID,
    conversation_id UUID,
    message_text TEXT,
    timestamp TIMESTAMP NOT NULL
) PARTITION BY RANGE (timestamp);

CREATE TABLE messages_2026_02 PARTITION OF messages
    FOR VALUES FROM ('2026-02-01') TO ('2026-03-01');

CREATE TABLE messages_2026_03 PARTITION OF messages
    FOR VALUES FROM ('2026-03-01') TO ('2026-04-01');

-- Index optimization
CREATE INDEX CONCURRENTLY idx_messages_conversation_timestamp 
    ON messages (conversation_id, timestamp DESC);
```

**Read Replicas:**
```python
# Database routing
class DatabaseRouter:
    def route_query(self, query_type: str):
        if query_type == "READ":
            # Load balance across read replicas
            return self.get_read_replica()
        else:
            # Write to primary
            return self.get_primary()
    
    def get_read_replica(self):
        return random.choice(self.read_replicas)
```

### 8.4 LLM Optimization

**Prompt Caching:**
```python
class LLMOptimizer:
    def get_cached_response(self, prompt: str) -> Optional[str]:
        # Cache identical prompts
        prompt_hash = hashlib.sha256(prompt.encode()).hexdigest()
        return redis.get(f"llm_cache:{prompt_hash}")
    
    def batch_requests(self, prompts: List[str]) -> List[str]:
        # Batch multiple requests to LLM API
        return llm_client.batch_generate(prompts)
    
    def use_smaller_model(self, complexity: str):
        # Route simple queries to faster, smaller models
        if complexity == "simple":
            return "gpt-3.5-turbo"  # Faster
        else:
            return "gpt-4"  # More capable
```

### 8.5 Rate Limiting

```python
class RateLimiter:
    LIMITS = {
        "patient": {"requests_per_minute": 60, "burst": 10},
        "support_agent": {"requests_per_minute": 300, "burst": 50},
        "api_integration": {"requests_per_minute": 1000, "burst": 200}
    }
    
    def check_rate_limit(self, user_id: str, role: str) -> bool:
        key = f"rate_limit:{user_id}:{int(time.time() / 60)}"
        current = redis.incr(key)
        redis.expire(key, 60)
        
        limit = self.LIMITS[role]["requests_per_minute"]
        return current <= limit
```

### 8.6 Load Testing Results

```python
# Expected Performance Under Load
PERFORMANCE_BENCHMARKS = {
    "1000_concurrent_users": {
        "avg_response_time": "180ms",
        "p95_response_time": "320ms",
        "p99_response_time": "580ms",
        "error_rate": "0.1%"
    },
    "5000_concurrent_users": {
        "avg_response_time": "250ms",
        "p95_response_time": "450ms",
        "p99_response_time": "820ms",
        "error_rate": "0.3%"
    },
    "10000_concurrent_users": {
        "avg_response_time": "380ms",
        "p95_response_time": "720ms",
        "p99_response_time": "1200ms",
        "error_rate": "0.5%"
    }
}
```

---

## 9. Monitoring and Observability

### 9.1 Key Metrics

```python
# Prometheus Metrics
metrics = {
    "api_request_duration": Histogram(
        "api_request_duration_seconds",
        "API request duration",
        ["endpoint", "method", "status"]
    ),
    "llm_response_time": Histogram(
        "llm_response_time_seconds",
        "LLM generation time",
        ["model", "prompt_type"]
    ),
    "conversation_length": Histogram(
        "conversation_turns",
        "Number of turns in conversation",
        ["intent_category"]
    ),
    "escalation_rate": Counter(
        "escalations_total",
        "Total escalations to human agents",
        ["reason"]
    ),
    "cache_hit_rate": Gauge(
        "cache_hit_rate",
        "Cache hit percentage",
        ["cache_type"]
    )
}
```

### 9.2 Alerting Rules

```yaml
# Alert Configuration
alerts:
  - name: HighErrorRate
    condition: error_rate > 0.05
    duration: 5m
    severity: critical
    action: page_oncall
  
  - name: SlowResponseTime
    condition: p95_latency > 2000ms
    duration: 10m
    severity: warning
    action: notify_team
  
  - name: HighEscalationRate
    condition: escalation_rate > 0.3
    duration: 15m
    severity: warning
    action: review_ai_performance
```

---

## Summary

This Low-Level Design provides detailed implementation specifications for the AI Healthcare Support Agent, including component-level architecture, data models, API interfaces, security controls, and performance optimization strategies. The design ensures HIPAA compliance, scalability, and reliability while maintaining high-quality patient interactions.

---

*Document End - Low-Level Design (LDD)*
