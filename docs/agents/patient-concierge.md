# Patient Concierge Agent - EvoClinic LIMS

## Overview

The Patient Concierge Agent provides 24/7 natural language interface for patient engagement, consent management, and appointment scheduling. It handles patient queries, manages dynamic consent via blockchain, and negotiates home collection slots.

**Agent Type**: Patient Engagement & Communication

**Primary Responsibilities**:
- Natural language patient interface
- Consent management and blockchain integration
- Appointment scheduling and rescheduling
- Home collection coordination
- Patient communication and notifications

**Requirements**: 14.1-15.4

## Architecture

### Core Components

1. **NLP Engine**: Natural language processing for patient queries
2. **Consent Manager**: Manages patient consent with blockchain
3. **Appointment Scheduler**: Schedules and manages appointments
4. **Collection Coordinator**: Coordinates home sample collection
5. **Communication Manager**: Manages patient communications

### Patient Engagement Pipeline

```
1. Receive Patient Query
   ↓
2. Process Natural Language
   ↓
3. Identify Intent
   ↓
4. Extract Entities
   ↓
5. Route to Appropriate Handler
   ↓
6. Generate Response
   ↓
7. Log Interaction
```

## Natural Language Interface

### NLP Engine

The Patient Concierge uses advanced NLP to understand patient queries and provide appropriate responses.

#### Intent Recognition

```json
{
  "intents": [
    {
      "intent_id": "appointment_booking",
      "intent_name": "Book Appointment",
      "examples": [
        "I want to book an appointment",
        "Can I schedule a test?",
        "When can I come in?"
      ],
      "handler": "appointment_scheduler"
    },
    {
      "intent_id": "test_results",
      "intent_name": "Get Test Results",
      "examples": [
        "What are my test results?",
        "Can I see my lab results?",
        "Are my results ready?"
      ],
      "handler": "result_retriever"
    },
    {
      "intent_id": "home_collection",
      "intent_name": "Request Home Collection",
      "examples": [
        "Can you collect samples at home?",
        "I prefer home collection",
        "Can someone come to my house?"
      ],
      "handler": "collection_coordinator"
    },
    {
      "intent_id": "consent_management",
      "intent_name": "Manage Consent",
      "examples": [
        "I want to withdraw consent",
        "Can I change my privacy settings?",
        "What data do you have about me?"
      ],
      "handler": "consent_manager"
    }
  ]
}
```

#### Entity Extraction

```json
{
  "entities": [
    {
      "entity_type": "date",
      "examples": ["tomorrow", "next Monday", "January 15"]
    },
    {
      "entity_type": "time",
      "examples": ["9 AM", "14:30", "afternoon"]
    },
    {
      "entity_type": "test_type",
      "examples": ["blood test", "glucose test", "COVID test"]
    },
    {
      "entity_type": "location",
      "examples": ["home", "clinic", "hospital"]
    }
  ]
}
```

### Example Conversation

```
Patient: "I'd like to book an appointment for a blood test next week"

NLP Processing:
- Intent: appointment_booking
- Entities:
  - test_type: blood_test
  - date: next_week
  - location: clinic (default)

Agent Response:
"I'd be happy to help you book an appointment for a blood test. 
What day next week works best for you? We have availability on:
- Monday 9 AM, 2 PM
- Tuesday 10 AM, 3 PM
- Wednesday 9 AM, 1 PM
- Thursday 2 PM, 4 PM
- Friday 10 AM, 3 PM"

Patient: "Friday at 10 AM works for me"

Agent Response:
"Great! I've scheduled your blood test for Friday, January 12 at 10 AM 
at our Springfield Lab location. 
Please arrive 10 minutes early. 
You'll receive a confirmation SMS and email shortly."
```

## Consent Management

### Blockchain-Based Consent

The Patient Concierge manages patient consent using blockchain for immutability and transparency.

#### Consent Types

```json
{
  "consent_types": [
    {
      "consent_id": "CONS001",
      "consent_name": "Test Authorization",
      "description": "Authorization to perform requested tests",
      "required": true,
      "duration": "single_test"
    },
    {
      "consent_id": "CONS002",
      "consent_name": "Data Sharing",
      "description": "Authorization to share results with healthcare providers",
      "required": false,
      "duration": "indefinite"
    },
    {
      "consent_id": "CONS003",
      "consent_name": "Research Use",
      "description": "Authorization to use de-identified data for research",
      "required": false,
      "duration": "indefinite"
    },
    {
      "consent_id": "CONS004",
      "consent_name": "Genetic Testing",
      "description": "Authorization for genetic testing and variant reporting",
      "required": false,
      "duration": "indefinite"
    }
  ]
}
```

#### Consent Record

```json
{
  "consent_record_id": "CR001",
  "patient_id": "MRN123456",
  "consent_type": "CONS001",
  "consent_status": "active",
  "consent_date": "2024-01-08T10:30:00Z",
  "consent_expiry": "2024-01-08T23:59:59Z",
  "consent_text": "I authorize EvoClinic LIMS to perform the requested laboratory tests...",
  "patient_signature": "signature_hash",
  "blockchain_hash": "0x1234567890abcdef",
  "blockchain_transaction_id": "tx_001",
  "blockchain_timestamp": "2024-01-08T10:30:00Z",
  "withdrawal_date": null,
  "withdrawal_reason": null
}
```

#### Consent Withdrawal

```json
{
  "withdrawal_record_id": "WR001",
  "consent_record_id": "CR001",
  "patient_id": "MRN123456",
  "withdrawal_date": "2024-01-15T14:00:00Z",
  "withdrawal_reason": "Patient requested withdrawal",
  "blockchain_hash": "0xfedcba0987654321",
  "blockchain_transaction_id": "tx_002",
  "blockchain_timestamp": "2024-01-15T14:00:00Z"
}
```

### Consent Management API

#### Get Patient Consents

```
GET /api/patients/{patient_id}/consents
```

**Response** (200 OK):
```json
{
  "patient_id": "MRN123456",
  "consents": [
    {
      "consent_id": "CONS001",
      "consent_name": "Test Authorization",
      "status": "active",
      "consent_date": "2024-01-08T10:30:00Z",
      "expiry_date": "2024-01-08T23:59:59Z"
    }
  ]
}
```

#### Withdraw Consent

```
POST /api/patients/{patient_id}/consents/{consent_id}/withdraw
```

**Request Body**:
```json
{
  "withdrawal_reason": "Patient requested withdrawal"
}
```

**Response** (200 OK): Withdrawal confirmation

## Appointment Scheduling

### Appointment Booking

#### Available Slots

```json
{
  "facility_id": "FAC001",
  "facility_name": "Springfield Lab",
  "available_slots": [
    {
      "slot_id": "SLOT001",
      "date": "2024-01-12",
      "time": "09:00",
      "duration_minutes": 15,
      "test_type": "blood_test",
      "available": true
    },
    {
      "slot_id": "SLOT002",
      "date": "2024-01-12",
      "time": "14:00",
      "duration_minutes": 15,
      "test_type": "blood_test",
      "available": true
    }
  ]
}
```

#### Appointment Booking

```
POST /api/appointments
```

**Request Body**:
```json
{
  "patient_id": "MRN123456",
  "facility_id": "FAC001",
  "slot_id": "SLOT001",
  "test_type": "blood_test",
  "notes": "Fasting required"
}
```

**Response** (201 Created):
```json
{
  "appointment_id": "APT001",
  "patient_id": "MRN123456",
  "facility_id": "FAC001",
  "appointment_date": "2024-01-12",
  "appointment_time": "09:00",
  "test_type": "blood_test",
  "status": "confirmed",
  "confirmation_number": "APT-2024-001",
  "confirmation_sent": true
}
```

#### Appointment Rescheduling

```
PUT /api/appointments/{appointment_id}
```

**Request Body**:
```json
{
  "new_slot_id": "SLOT003",
  "reason": "Patient requested reschedule"
}
```

**Response** (200 OK): Updated appointment

#### Appointment Cancellation

```
DELETE /api/appointments/{appointment_id}
```

**Request Body**:
```json
{
  "cancellation_reason": "Patient cancelled"
}
```

**Response** (204 No Content)

## Home Collection Coordination

### Home Collection Request

```
POST /api/home-collection/request
```

**Request Body**:
```json
{
  "patient_id": "MRN123456",
  "patient_name": "Doe^John",
  "patient_phone": "+1-555-0123",
  "patient_address": "123 Main St, Springfield, IL 62701",
  "preferred_date": "2024-01-12",
  "preferred_time_window": "09:00-12:00",
  "test_type": "blood_test",
  "special_instructions": "Fasting required"
}
```

**Response** (201 Created):
```json
{
  "collection_request_id": "HC001",
  "patient_id": "MRN123456",
  "status": "pending",
  "estimated_collection_date": "2024-01-12",
  "estimated_collection_time": "10:00",
  "collector_id": "COL001",
  "collector_name": "Jane Smith",
  "collector_phone": "+1-555-0124",
  "confirmation_sent": true
}
```

### Collection Confirmation

```
POST /api/home-collection/{collection_request_id}/confirm
```

**Request Body**:
```json
{
  "collector_id": "COL001",
  "collection_date": "2024-01-12",
  "collection_time": "10:00",
  "specimen_collected": true,
  "specimen_id": "SPEC001"
}
```

**Response** (200 OK): Collection confirmation

## Patient Communication

### Notification Types

```json
{
  "notification_types": [
    {
      "notification_type": "appointment_confirmation",
      "channels": ["sms", "email"],
      "template": "Your appointment is confirmed for {date} at {time}"
    },
    {
      "notification_type": "appointment_reminder",
      "channels": ["sms", "email"],
      "template": "Reminder: Your appointment is tomorrow at {time}"
    },
    {
      "notification_type": "result_ready",
      "channels": ["sms", "email"],
      "template": "Your test results are ready. Log in to view them."
    },
    {
      "notification_type": "collection_scheduled",
      "channels": ["sms", "email"],
      "template": "Home collection scheduled for {date} at {time}"
    }
  ]
}
```

### Notification Preferences

```json
{
  "patient_id": "MRN123456",
  "notification_preferences": {
    "appointment_confirmation": {
      "enabled": true,
      "channels": ["sms", "email"]
    },
    "appointment_reminder": {
      "enabled": true,
      "channels": ["sms"],
      "reminder_hours_before": 24
    },
    "result_ready": {
      "enabled": true,
      "channels": ["email"]
    },
    "collection_scheduled": {
      "enabled": true,
      "channels": ["sms", "email"]
    }
  }
}
```

## Monitoring and Metrics

### Patient Engagement Metrics

1. **Query Response Time**: Average time to respond to patient query
2. **Appointment Booking Rate**: Percentage of patients who book appointments
3. **Home Collection Adoption**: Percentage of patients using home collection
4. **Consent Completion Rate**: Percentage of patients completing consent
5. **Patient Satisfaction**: Patient satisfaction score

### Performance Thresholds

- **Response Time Alert**: If average response time exceeds 30 seconds
- **Booking Rate Alert**: If booking rate falls below 80%
- **Consent Completion Alert**: If completion rate falls below 95%
- **Satisfaction Alert**: If satisfaction score falls below 4.0/5.0

## Configuration

### NLP Configuration

```json
{
  "nlp": {
    "language": "en",
    "supported_languages": ["en", "es", "fr", "de", "hi"],
    "intent_confidence_threshold": 0.80,
    "entity_extraction_enabled": true,
    "sentiment_analysis_enabled": true
  }
}
```

### Consent Configuration

```json
{
  "consent": {
    "blockchain_enabled": true,
    "blockchain_network": "ethereum",
    "consent_expiry_days": 365,
    "require_explicit_consent": true,
    "consent_audit_trail": true
  }
}
```

### Appointment Configuration

```json
{
  "appointments": {
    "slot_duration_minutes": 15,
    "advance_booking_days": 30,
    "cancellation_notice_hours": 24,
    "reminder_hours_before": 24,
    "auto_confirmation": true
  }
}
```

## Integration Points

### External Systems

1. **Appointment System**: Slot availability and booking
2. **Collection Coordination**: Home collection scheduling
3. **Notification System**: SMS, email, push notifications
4. **Blockchain Network**: Consent recording
5. **Patient Portal**: Patient access to results
6. **Electronic Health Record**: Patient data

### API Endpoints

- `POST /api/chat`: Send patient query
- `GET /api/appointments/available-slots`: Get available slots
- `POST /api/appointments`: Book appointment
- `PUT /api/appointments/{appointment_id}`: Reschedule appointment
- `DELETE /api/appointments/{appointment_id}`: Cancel appointment
- `POST /api/home-collection/request`: Request home collection
- `GET /api/patients/{patient_id}/consents`: Get patient consents
- `POST /api/patients/{patient_id}/consents/{consent_id}/withdraw`: Withdraw consent

## Compliance

Patient Concierge Agent complies with:
- NABH requirements for patient communication
- HIPAA requirements for PHI protection
- DPDP Act requirements for consent management
- IT Act requirements for electronic records
- Indian compliance standards
- German compliance standards (GDPR, BDSG)
