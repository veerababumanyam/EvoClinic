---
# EvoClinic Technical Design Document (TDD) — Consolidated

**Version:** 1.0
**Status:** DRAFT
**Date:** January 2026
**Document Owner:** Engineering Lead

---

## 1. Introduction

### 1.1 Purpose
This document defines the technical architecture and operational patterns for EvoClinic, an AI-native Laboratory Information Management System (LIMS). EvoClinic targets "Active Autonomous Execution" by combining event-driven microservices with an Agentic Mesh of specialized agents to automate logistics, diagnostics, inventory, and patient interactions while keeping humans on the loop for exceptions.

### 1.2 Scope
This TDD covers:
- High-level architecture and operational patterns (event-first microservices, CQRS).
- Agentic Mesh behaviors and primary agents (Ops Conductor, Diagnostic Analyst, Inventory Custodian, Patient Concierge).
- Data strategy: transactional stores, vector/embedding stores, imaging and archival.
- Integration patterns for HL7/FHIR and DICOM, and the event/communication layer.
- Infrastructure, autoscaling (Kubernetes + KEDA), observability, security, and compliance.

---

## 2. System Architecture

### 2.1 Architectural Paradigm
EvoClinic follows a Hybrid Microservices Architecture with an Event-Driven Architecture (EDA) core and CQRS where appropriate. Asynchronous domain events enable high concurrency, resilient replay, and decoupled scaling.

Key runtime patterns:
- Event bus for domain events and work distribution.
- Small, single-purpose services (agents) that own their data and subscribe to relevant events.
- Idempotent consumers and deduplication tokens to ensure safe retries.

### 2.2 The Agentic Mesh (Logic Layer)
The Agentic Mesh comprises specialized agents that subscribe to domain events, enrich state, and take actions (commands). Agents are auditable, versioned, and can be rolled out via feature flags.

#### Ops Conductor (Logistics Agent)
- Role: real-time load balancing, sample routing, and dispatch orchestration.
- Inputs: incoming orders, analyzer telemetry, courier capacity, and geospatial data.
- Behavior: computes TAT and logistics cost, optimizes assignment, updates courier manifests, and triggers re-routing on failure.
- Tech: Python (FastAPI), OR-Tools, event triggers (NATS/Kafka).

#### Diagnostic Analyst (Clinical Agent)
- Role: pre-screening and auto-validation for routine results; triage for high-priority cases.
- Workflow: DICOM/HL7 ingest → edge anonymization → model inference → auto-validate or escalate.
- Tech: model serving (Triton/vLLM), GPU-backed inference clusters, edge preprocessing.

#### Inventory Custodian (Forecasting Agent)
- Role: demand forecasting and proactive procurement.
- Behavior: correlates bookings with consumption; issues POs or creates approval tasks when thresholds are met.

#### Patient Concierge (Interface Agent)
- Role: natural language patient interactions, consent workflows, and smart booking for home collections.

---

## 3. Data & Storage Strategy
EvoClinic uses polyglot persistence to match data semantics and scale characteristics.

Component map:
- PostgreSQL: transactional state (patients, orders, agent decisions).
- Redis: hot cache, session and short-term agent memory.
- Milvus/pgvector: vector/embedding index for RAG and similarity search.
- Apache Iceberg: analytical lakehouse for time-travel auditing and long-term retention.
- Object storage (Cloudflare R2 / S3): DICOM and binary artifacts with lifecycle policies and hot NVMe caches for recent studies.

### 3.1 PostgreSQL Cluster Architecture

EvoClinic employs a high-availability PostgreSQL cluster with connection pooling and read replicas for optimal performance.

#### Connection Pooling with PgBouncer
```
┌─────────────────────────────────────────────────────────────┐
│                    Application Layer                         │
│  (Agents, Services - 1000+ concurrent connections)          │
└─────────────────────┬───────────────────────────────────────┘
                      │
┌─────────────────────▼───────────────────────────────────────┐
│                    PgBouncer                                 │
│  Pool Mode: Transaction                                      │
│  Max Client Connections: 1000                               │
│  Default Pool Size: 50 per database                         │
│  Reserve Pool: 10 connections                               │
└─────────────────────┬───────────────────────────────────────┘
                      │
        ┌─────────────┴─────────────┐
        │                           │
┌───────▼───────┐           ┌───────▼───────┐
│   Primary     │           │  Read Replica │
│  (Writes)     │──────────▶│   (Reads)     │
│               │ Streaming │               │
│               │ Replication│              │
└───────────────┘           └───────────────┘
```

Configuration:
- **Pool Mode**: Transaction (connections returned to pool after each transaction)
- **Max Client Connections**: 1,000 (supports high concurrency)
- **Default Pool Size**: 50 connections per database
- **Reserve Pool**: 10 connections for burst handling
- **Server Idle Timeout**: 300 seconds
- **Query Timeout**: 60 seconds

#### Read Replica Configuration
- **Replication Type**: Streaming replication (synchronous for critical data)
- **Replication Lag Threshold**: 5 seconds (route to primary if exceeded)
- **Failover Time**: <30 seconds automatic promotion
- **Query Routing**: Read-only queries automatically routed to replicas

### 3.2 Table Partitioning Strategy

Large tables are partitioned to maintain query performance as data grows.

| Table | Partition Key | Partition Interval | Retention |
|-------|--------------|-------------------|-----------|
| `audit_logs` | `created_at` | Monthly | 7 years (regulatory) |
| `lab_results` | `result_datetime` | Monthly | 10 years |
| `astm_frame_log` | `created_at` | Weekly | 90 days hot, then archive |
| `qc_results` | `run_datetime` | Monthly | 5 years |

Partition management:
- Automatic creation of future partitions (3 months ahead)
- Detach and archive old partitions to Iceberg lakehouse
- Partition pruning for efficient queries

### 3.3 Strategic Indexing

#### Orders Table Indexes
```sql
-- Primary query patterns: status filtering, patient lookup, lab assignment
CREATE INDEX idx_orders_status_created ON orders(status, created_at DESC);
CREATE INDEX idx_orders_patient_created ON orders(patient_id, created_at DESC);
CREATE INDEX idx_orders_lab_status ON orders(assigned_lab_id, status);
CREATE INDEX idx_orders_priority_pending ON orders(priority, status) 
    WHERE status IN ('pending', 'routed');  -- Partial index
```

#### Lab Results Table Indexes
```sql
-- Delta check queries, result lookup, patient history
CREATE INDEX idx_results_order_test ON lab_results(order_test_id);
CREATE INDEX idx_results_test_datetime ON lab_results(test_code, result_datetime DESC);
CREATE INDEX idx_results_patient_test ON lab_results(patient_id, test_code, result_datetime DESC);
CREATE INDEX idx_results_pending_validation ON lab_results(validation_status) 
    WHERE validation_status = 'pending';  -- Partial index
```

#### Audit Log Indexes
```sql
-- Entity lookup, user activity, time-based queries
CREATE INDEX idx_audit_entity ON audit_logs(entity_type, entity_id);
CREATE INDEX idx_audit_user_created ON audit_logs(user_id, created_at DESC);
CREATE INDEX idx_audit_created ON audit_logs(created_at DESC);
CREATE INDEX idx_audit_agent ON audit_logs(agent_id, created_at DESC) 
    WHERE agent_id IS NOT NULL;
```

#### ASTM Frame Log Indexes
```sql
-- Troubleshooting, order correlation, direction filtering
CREATE INDEX idx_astm_created_direction ON astm_frame_log(created_at DESC, direction, record_type);
CREATE INDEX idx_astm_order ON astm_frame_log(order_number) WHERE order_number IS NOT NULL;
CREATE INDEX idx_astm_invalid ON astm_frame_log(created_at DESC) WHERE is_valid = false;
```

#### Vector Embedding Indexes (Milvus)
```python
# HNSW index for approximate nearest neighbor search
index_params = {
    "index_type": "HNSW",
    "metric_type": "COSINE",
    "params": {
        "M": 16,              # Max connections per layer
        "efConstruction": 256  # Build-time search width
    }
}
```

### 3.4 Redis Caching Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    Redis Cluster (6 nodes)                   │
│  ┌─────────┐  ┌─────────┐  ┌─────────┐                     │
│  │ Master 1│  │ Master 2│  │ Master 3│                     │
│  │ Slot 0- │  │ Slot    │  │ Slot    │                     │
│  │ 5460    │  │ 5461-   │  │ 10923-  │                     │
│  └────┬────┘  │ 10922   │  │ 16383   │                     │
│       │       └────┬────┘  └────┬────┘                     │
│  ┌────▼────┐  ┌────▼────┐  ┌────▼────┐                     │
│  │ Replica │  │ Replica │  │ Replica │                     │
│  └─────────┘  └─────────┘  └─────────┘                     │
└─────────────────────────────────────────────────────────────┘
```

Cache key patterns and TTLs:
| Key Pattern | Data Type | TTL | Invalidation |
|-------------|-----------|-----|--------------|
| `patient:{id}` | Patient record | 1 hour | On update |
| `test_catalog:{lab_id}` | Test menu | 24 hours | On config change |
| `ref_ranges:{test}:{lab}` | Reference ranges | 24 hours | On config change |
| `session:{id}` | User session | 30 minutes | On logout |
| `agent_memory:{agent}:{ctx}` | Agent context | 5 minutes | On completion |
| `rate_limit:{user}:{endpoint}` | Rate counter | 1 minute | Auto-expire |

Cache-aside pattern implementation:
1. Check cache for data
2. On miss: query database, populate cache
3. On update: invalidate cache, write to database
4. Background refresh for frequently accessed data

---

## 4. Event & Communication Layer

- Primary event bus: NATS JetStream for low-latency work queues and at-least-once delivery.
- API Gateway: Kong for authentication, routing, and rate-limiting of inbound HL7/FHIR and REST traffic.
- Real-time frontend updates: Centrifugo or WebSocket gateway for live status and notifications.

Operational notes:
- Build custom KEDA scalers for NATS backlog, vector indexing backlog, and GPU utilization.
- Provide durable DLQs and replay tooling for incident recovery.

---

## 5. API & Integration Layer

### 5.1 REST API Architecture

EvoClinic exposes a comprehensive REST API for all laboratory operations:

**Base URL**: `https://api.evoclinic.local/v1`

**Authentication**: JWT Bearer tokens with role-based access control (RBAC)

**Rate Limiting**: 1,000 requests/minute per API key

**Core API Endpoints**:
- `/patients`: Patient management (CRUD operations)
- `/orders`: Test order management and tracking
- `/results`: Test result submission and retrieval
- `/reports`: Report generation and delivery
- `/inventory`: Stock management and purchase orders
- `/billing/claims`: Claim submission and tracking
- `/billing/appeals`: Appeal management
- `/qc`: Quality control and Westgard rules
- `/audit`: Audit trail and compliance queries

**Response Format**: JSON with standardized error handling

**Pagination**: Keyset pagination for large result sets (no OFFSET)

See `docs/api/openapi-spec.md` for complete REST API specification.

### 5.2 FHIR R4 Integration

EvoClinic implements FHIR R4 for healthcare data exchange:

**FHIR Base URL**: `https://api.evoclinic.local/fhir/r4`

**Supported Resources**:
- Patient: Bi-directional patient data exchange
- ServiceRequest: Lab order submission and tracking
- DiagnosticReport: Result reporting and delivery
- Observation: Individual test result data
- Specimen: Specimen tracking and management
- Organization: Facility and provider information
- Practitioner: Healthcare provider information

**FHIR Operations**:
- QIDO-RS: Query for resources
- WADO-RS: Retrieve resources
- STOW-RS: Store resources
- Bulk Data Export: Large-scale data retrieval
- Subscriptions: Real-time event notifications

**SMART on FHIR**: EHR-integrated authentication and authorization

See `docs/api/fhir-integration.md` for complete FHIR specification.

### 5.3 ASTM E1381/E1394 Protocol

EvoClinic supports direct analyzer connectivity via ASTM protocols:

**Protocol**: TCP/IP over Ethernet

**Default Port**: 5000 (configurable per instrument)

**Frame Structure**:
```
<STX><Frame Number><Record Type><Data><ETX><Checksum><CR><LF>
```

**Record Types**:
- H (Header): Connection initialization
- P (Patient): Patient information
- O (Order): Test order
- R (Result): Test result
- C (Comment): Additional information
- M (Manufacturer): Manufacturer-specific data
- L (Terminator): End of transmission

**Error Handling**:
- ACK/NAK handshake for frame acknowledgment
- Checksum validation for data integrity
- Retry logic with exponential backoff
- Connection timeout and reconnection

**Supported Instruments**:
- Hematology analyzers (Sysmex, Beckman Coulter)
- Chemistry analyzers (Roche, Abbott, Siemens)
- Immunoassay analyzers
- Coagulation analyzers
- Blood gas analyzers
- Urinalysis analyzers

See `docs/api/astm-integration.md` for complete ASTM protocol specification.

### 5.4 DICOM Integration

EvoClinic integrates with radiology systems via DICOMweb:

**DICOM Base URL**: `https://api.evoclinic.local/dicom/web`

**DICOMweb Operations**:
- QIDO-RS: Query DICOM studies, series, and instances
- WADO-RS: Retrieve DICOM objects and frames
- STOW-RS: Store DICOM objects
- Bulk Data Export: Large-scale DICOM retrieval

**Storage Architecture**:
- Tier 1 (Hot): Last 30 days on SSD (<100ms access)
- Tier 2 (Warm): 31-365 days on NAS (<1 second access)
- Tier 3 (Cold): >365 days on object storage (minutes to hours)
- Tier 4 (Compliance): Indefinite WORM storage for legal holds

**Viewer Integration**:
- OHIF Viewer for web-based DICOM viewing
- Annotation and measurement tools
- Multi-frame image support
- Windowing and leveling controls

**AI Analysis**:
- Automated image analysis with ROI highlighting
- Confidence scoring for findings
- Integration with diagnostic reports

See `docs/api/dicom-integration.md` for complete DICOM specification.

### 5.5 EDI Integration

EvoClinic supports healthcare EDI for billing and claims:

**Supported Standards**:
- X12 837: Professional claims submission
- X12 835: Remittance advice processing
- X12 270/271: Eligibility verification
- X12 997: Functional acknowledgment

**Clearinghouse Integration**:
- Emdeon, Availity, Relay Health, Optum, Trizetto
- SFTP and API-based submission
- Real-time and batch processing

**Claim Processing**:
- Pre-submission denial prediction
- Automated claim scrubbing
- Appeals orchestration
- Payment posting and reconciliation

**Eligibility Verification**:
- Real-time eligibility inquiry
- Coverage verification
- Deductible and copay information

See `docs/api/edi-integration.md` for complete EDI specification.

### 5.6 Agent APIs

All autonomous agents expose REST APIs for integration:

**Ops Conductor Agent**:
- Sample routing and facility assignment
- Facility capacity monitoring
- Courier manifest management
- TAT prediction and optimization

**Diagnostic Analyst Agent**:
- Result triage and prioritization
- Auto-validation of normal results
- Genomic analysis and variant identification
- Case matching and similarity search

**Safety Agents**:
- Delta check monitoring
- Hyponatremia detection
- IV contamination detection
- Critical value alerting

**Inventory Custodian Agent**:
- Demand forecasting
- Purchase order generation
- Supplier management
- Cost optimization

**Patient Concierge Agent**:
- Appointment scheduling
- Consent management
- Home collection coordination
- Patient communication

**RCM Agent**:
- Denial prediction
- Claim scrubbing
- Appeals orchestration
- Payment processing

See `docs/agents/` for complete agent documentation.

---

## 5. Integration Specifications

### 5.1 HL7 / FHIR
- Use FHIR R4 for order and result exchange (ServiceRequest, DiagnosticReport).
- Implement a secure webhook ingress and transform layer; validate resources and map to internal domain models.

### 5.2 DICOM
- Support DICOMweb for ingest and retrieval; integrate OHIF viewer in the frontend.
- Storage lifecycle: NVMe Edge Cache (hot) → Cloud object storage (cold) with automated tiering.

---

## 6. Security, Compliance & Governance

- Zero-trust network model with mTLS between services; rotate keys and certificates regularly.
- Identity and RBAC via Keycloak (OIDC/OAuth2).
- Immutable, auditable logs (WORM) stored in Iceberg for regulatory queries and full reconstruction of agent decisions.
- Privacy: node-level anonymization and consent checks before using patient data in ML/RAG flows.

### 6.1 Indian Compliance Data Models

#### NABL Accreditation Records
```sql
CREATE TABLE nabl_documents (
    id UUID PRIMARY KEY,
    document_number VARCHAR(50) UNIQUE NOT NULL,
    title VARCHAR(255) NOT NULL,
    document_type VARCHAR(50) NOT NULL,  -- SOP, Policy, Form, Record
    version INTEGER NOT NULL DEFAULT 1,
    status VARCHAR(20) NOT NULL,  -- draft, pending_approval, approved, obsolete
    effective_date DATE,
    review_date DATE,
    approved_by UUID REFERENCES users(id),
    approved_at TIMESTAMP WITH TIME ZONE,
    file_path VARCHAR(500),
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

CREATE TABLE nabl_nonconformances (
    id UUID PRIMARY KEY,
    nc_number VARCHAR(50) UNIQUE NOT NULL,
    description TEXT NOT NULL,
    source VARCHAR(50) NOT NULL,  -- internal_audit, external_audit, complaint, observation
    severity VARCHAR(20) NOT NULL,  -- minor, major, critical
    root_cause TEXT,
    corrective_action TEXT,
    preventive_action TEXT,
    status VARCHAR(20) NOT NULL,  -- open, in_progress, closed, verified
    due_date DATE,
    closed_at TIMESTAMP WITH TIME ZONE,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);
```

#### NABH Quality Indicators
```sql
CREATE TABLE nabh_quality_indicators (
    id UUID PRIMARY KEY,
    lab_location_id UUID NOT NULL REFERENCES lab_locations(id),
    indicator_type VARCHAR(50) NOT NULL,  -- sample_rejection, tat_compliance, critical_value
    period_start DATE NOT NULL,
    period_end DATE NOT NULL,
    numerator INTEGER NOT NULL,
    denominator INTEGER NOT NULL,
    percentage DECIMAL(5,2) GENERATED ALWAYS AS (
        CASE WHEN denominator > 0 THEN (numerator::DECIMAL / denominator * 100) ELSE 0 END
    ) STORED,
    benchmark DECIMAL(5,2),
    status VARCHAR(20),  -- met, not_met, improving
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

CREATE TABLE critical_value_notifications (
    id UUID PRIMARY KEY,
    result_id UUID NOT NULL REFERENCES lab_results(id),
    patient_id UUID NOT NULL REFERENCES patients(id),
    test_code VARCHAR(50) NOT NULL,
    critical_value TEXT NOT NULL,
    notified_to VARCHAR(255) NOT NULL,  -- clinician name/ID
    notification_method VARCHAR(20) NOT NULL,  -- phone, sms, app
    notified_at TIMESTAMP WITH TIME ZONE NOT NULL,
    acknowledged_at TIMESTAMP WITH TIME ZONE,
    acknowledged_by VARCHAR(255),
    time_to_notify_minutes INTEGER GENERATED ALWAYS AS (
        EXTRACT(EPOCH FROM (notified_at - result_finalized_at)) / 60
    ) STORED,
    result_finalized_at TIMESTAMP WITH TIME ZONE NOT NULL,
    nabh_compliant BOOLEAN GENERATED ALWAYS AS (
        EXTRACT(EPOCH FROM (acknowledged_at - result_finalized_at)) / 60 <= 30
    ) STORED
);
```

#### PCPNDT Act Compliance
```sql
CREATE TABLE pcpndt_records (
    id UUID PRIMARY KEY,
    order_id UUID NOT NULL REFERENCES orders(id),
    form_f_number VARCHAR(50) UNIQUE NOT NULL,
    patient_name VARCHAR(255) NOT NULL,
    patient_age INTEGER NOT NULL,
    patient_address TEXT NOT NULL,
    husband_name VARCHAR(255),
    referring_physician_id UUID NOT NULL REFERENCES providers(id),
    referring_physician_name VARCHAR(255) NOT NULL,
    referring_physician_registration VARCHAR(100) NOT NULL,
    indication_for_test TEXT NOT NULL,  -- Must be valid medical indication
    lmp_date DATE,
    gestational_age_weeks INTEGER,
    procedure_type VARCHAR(100) NOT NULL,
    declaration_signed BOOLEAN NOT NULL DEFAULT false,
    declaration_signed_at TIMESTAMP WITH TIME ZONE,
    -- Sex determination is BLOCKED - no field for fetal sex
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    created_by UUID NOT NULL REFERENCES users(id),
    
    CONSTRAINT valid_indication CHECK (
        indication_for_test NOT ILIKE '%sex%' AND
        indication_for_test NOT ILIKE '%gender%' AND
        indication_for_test NOT ILIKE '%boy%' AND
        indication_for_test NOT ILIKE '%girl%'
    )
);

-- Trigger to block any sex determination content
CREATE OR REPLACE FUNCTION block_sex_determination()
RETURNS TRIGGER AS $$
BEGIN
    IF NEW.indication_for_test ~* '(sex|gender|male|female|boy|girl)' THEN
        RAISE EXCEPTION 'PCPNDT Violation: Sex determination content is prohibited';
    END IF;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;
```

#### DPDP Act Consent Management
```sql
CREATE TABLE patient_consents (
    id UUID PRIMARY KEY,
    patient_id UUID NOT NULL REFERENCES patients(id),
    consent_type VARCHAR(50) NOT NULL,  -- treatment, research, ai_training, data_sharing
    purpose TEXT NOT NULL,
    granted BOOLEAN NOT NULL,
    granted_at TIMESTAMP WITH TIME ZONE,
    revoked_at TIMESTAMP WITH TIME ZONE,
    consent_method VARCHAR(50) NOT NULL,  -- written, electronic, verbal_recorded
    consent_document_path VARCHAR(500),
    data_categories TEXT[],  -- specific data types covered
    retention_period_days INTEGER,
    cross_border_transfer_allowed BOOLEAN DEFAULT false,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    
    -- Immutable audit - consent changes create new records
    CONSTRAINT consent_immutable CHECK (
        (granted = true AND granted_at IS NOT NULL) OR
        (granted = false)
    )
);

-- Consent audit log (append-only)
CREATE TABLE consent_audit_log (
    id UUID PRIMARY KEY,
    consent_id UUID NOT NULL REFERENCES patient_consents(id),
    action VARCHAR(20) NOT NULL,  -- granted, revoked, modified
    old_value JSONB,
    new_value JSONB,
    performed_by UUID,
    performed_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    ip_address INET,
    user_agent TEXT
);
```

#### GST Compliance
```sql
CREATE TABLE gst_invoices (
    id UUID PRIMARY KEY,
    invoice_number VARCHAR(50) UNIQUE NOT NULL,
    invoice_date DATE NOT NULL,
    patient_id UUID REFERENCES patients(id),
    organization_id UUID REFERENCES organizations(id),
    gstin_supplier VARCHAR(15) NOT NULL,
    gstin_recipient VARCHAR(15),
    place_of_supply VARCHAR(50) NOT NULL,
    hsn_sac_code VARCHAR(10) NOT NULL DEFAULT '9993',  -- Diagnostic services
    taxable_value DECIMAL(12,2) NOT NULL,
    cgst_rate DECIMAL(4,2) DEFAULT 0,
    cgst_amount DECIMAL(12,2) DEFAULT 0,
    sgst_rate DECIMAL(4,2) DEFAULT 0,
    sgst_amount DECIMAL(12,2) DEFAULT 0,
    igst_rate DECIMAL(4,2) DEFAULT 0,
    igst_amount DECIMAL(12,2) DEFAULT 0,
    total_amount DECIMAL(12,2) NOT NULL,
    is_exempt BOOLEAN DEFAULT false,
    exemption_reason VARCHAR(255),
    irn VARCHAR(64),  -- Invoice Reference Number for e-invoicing
    irn_generated_at TIMESTAMP WITH TIME ZONE,
    qr_code TEXT,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);
```

### 6.2 German Compliance Data Models (Optional Module)

#### Rili-BÄK QC Records
```sql
CREATE TABLE rilibak_qc_records (
    id UUID PRIMARY KEY,
    analyzer_id UUID NOT NULL REFERENCES analyzers(id),
    analyte VARCHAR(100) NOT NULL,
    control_level VARCHAR(20) NOT NULL,  -- level1, level2, level3
    measured_value DECIMAL(18,6) NOT NULL,
    target_value DECIMAL(18,6) NOT NULL,
    target_sd DECIMAL(18,6) NOT NULL,
    deviation_percent DECIMAL(8,4),
    measurement_uncertainty DECIMAL(18,6),
    rilibak_compliant BOOLEAN,
    run_datetime TIMESTAMP WITH TIME ZONE NOT NULL,
    reviewed_by UUID REFERENCES users(id),
    reviewed_at TIMESTAMP WITH TIME ZONE,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

CREATE TABLE ringversuch_results (
    id UUID PRIMARY KEY,
    lab_location_id UUID NOT NULL REFERENCES lab_locations(id),
    provider VARCHAR(100) NOT NULL,  -- INSTAND, RfB, etc.
    survey_id VARCHAR(50) NOT NULL,
    analyte VARCHAR(100) NOT NULL,
    submitted_value DECIMAL(18,6) NOT NULL,
    target_value DECIMAL(18,6),
    deviation_index DECIMAL(8,4),
    evaluation VARCHAR(20),  -- bestanden, nicht_bestanden
    certificate_path VARCHAR(500),
    survey_date DATE NOT NULL,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);
```

---

## 7. Infrastructure & DevOps

- Kubernetes orchestration (EKS/GKE/AKS) with GitOps deployment (ArgoCD/Flux).
- KEDA-driven autoscaling for event-driven workloads; custom scalers for NATS and vector indexing.
- GPU pools for inference with node selectors and eviction policies.
- Monitoring: Prometheus + Grafana; Tracing: OpenTelemetry + Jaeger; Logging: ELK/Opensearch.

---

## 8. Database Schema (Partial)

### `orders` table
| Column | Type | Description |
| :--- | :--- | :--- |
| `id` | UUID | Primary Key |
| `patient_id` | UUID | FK to `patients` |
| `test_code` | VARCHAR | LOINC Code |
| `priority` | ENUM | ROUTINE, URGENT, STAT |
| `status` | ENUM | PENDING, ROUTED, PROCESSING, COMPLETED |
| `assigned_lab_id` | UUID | The lab selected by Ops Agent |

### `inventory_ledger` table
| Column | Type | Description |
| :--- | :--- | :--- |
| `id` | UUID | Primary Key |
| `item_id` | UUID | Reagent/Kit ID |
| `quantity_change` | INT | +/- Amount |
| `triggered_by` | VARCHAR | "Agent_Inventory" or "User_Manual" |
| `predicted_depletion_date` | TIMESTAMP | Forecasted run-out date used by Agent |

---

## 9. Enhanced Capabilities

### Vector DB, RAG & Clinical Case Matching
- Persist multi-modal embeddings (text, image, structured metadata) and power RAG flows to present concise context and semantically similar cases to clinicians.

### Advanced Delta Checks & Safety Agents
- Time-adjusted delta checks (CLSI EP33-style) and rate-based safety monitors (e.g., Hyponatremia Watchdog, IV Guard) to quarantine suspect samples and trigger clinical review.

### Ambient AI & Ambient Scribes
- Privacy-filtered ambient transcription agents to extract structured metadata from spoken interactions (consent, grossing notes) with explicit consent and audit trails.

### AI-driven RCM
- Pre-submission denial predictors, ERA/835 reconciliation, automated appeals orchestration, and workflows to route high-risk claims for human review.

### Smart Archival & Iceberg Lakehouse
- Hot-edge NVMe caches for active work; automated archival to Iceberg on object storage for cost-efficient, auditable retention and time-travel queries.

---

## 10. Observability & SRE

- Metrics: Prometheus + Grafana for both system and business metrics (TAT, queue depth, claim denial rates).
- Tracing: OpenTelemetry + Jaeger for distributed traces across agents and services.
- Logging: structured logs to ELK/Opensearch; define SLOs and runbooks for critical flows.

---

## 11. Roadmap Alignment

- Phase 1 — Intelligence Overlay: connectors, Patient Concierge, Inventory Custodian.
- Phase 2 — Operational Takeover: Ops Conductor, Predictive Diagnostics, vector search pilots.
- Phase 3 — Full Stack: integrated RCM, full PACS, and Zero-Touch regulatory readiness.

---

## 12. Appendix: Common Patterns

- Idempotency and deduplication tokens for event handlers.
- Model versioning, CI validation, and canary deployments for ML models.
- Feature flags for controlled agent behavior rollout.

---

If you'd like, I can produce a Mermaid architecture diagram, add KEDA ScaledObject YAML examples for NATS and GPU workers, or run a workspace-wide scan for any remaining vendor mentions.
