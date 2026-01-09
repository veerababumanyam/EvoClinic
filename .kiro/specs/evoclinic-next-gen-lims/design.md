# EvoClinic Next-Generation LIMS - Technical Design Document

## Overview

EvoClinic is an AI-native Laboratory Information Management System (LIMS) designed to transform diagnostic laboratory operations from manual oversight to autonomous execution. The platform leverages an "Agentic Mesh" architecture where specialized AI agents collaborate to manage the complete lifecycle of laboratory operations.

### Key Design Goals

1. **Autonomous Execution**: Replace reactive manual workflows with proactive AI-driven orchestration
2. **High Performance**: Support 500-50,000 samples/day with sub-second response times
3. **Regulatory Compliance**: Meet Indian (NABL, NABH, ICMR, CDSCO, PCPNDT, DPDP, IT Act, AERB, GST) and optional German (Rili-BÄK, DiGA, MDR, KHZG, BDSG) standards
4. **Scalability**: Event-driven microservices with KEDA autoscaling on Kubernetes
5. **Security**: Zero-trust architecture with mTLS, AES-256 encryption, and immutable audit trails

### Technology Stack

- **Backend**: Python (FastAPI) for high-performance async I/O
- **AI Engine**: LangChain for agent orchestration, fine-tuned LLMs, custom CNNs for imaging
- **Event Bus**: NATS JetStream for low-latency event streaming
- **Databases**: PostgreSQL (transactional), Redis (cache), Milvus (vector), Apache Iceberg (lakehouse)
- **Infrastructure**: Kubernetes with KEDA, PgBouncer, read replicas
- **Observability**: Prometheus, Grafana, OpenTelemetry, Jaeger


## Architecture

### High-Level Architecture Diagram

```mermaid
graph TB
    subgraph EdgeLayer["🏥 Edge Layer (On-Premise)"]
        direction TB
        ANALYZERS["Analyzers<br/>(ASTM/HL7)"]
        PACS_LOCAL["Local PACS"]
        EDGE_NODE["Edge Node<br/>(Anonymizer + Cache)"]
        AMBIENT["Ambient Scribe<br/>(Speech Processing)"]
        
        ANALYZERS --> EDGE_NODE
        PACS_LOCAL --> EDGE_NODE
        AMBIENT --> EDGE_NODE
    end

    subgraph CloudLayer["☁️ Cloud Control Plane (Kubernetes)"]
        subgraph EventMesh["📡 Event & Messaging"]
            NATS{{"NATS JetStream"}}
            KEDA[["KEDA Autoscaler"]]
            KONG["Kong API Gateway"]
        end

        subgraph AgenticMesh["🤖 Agentic Mesh"]
            OPS["Ops Conductor<br/>(Routing/Load Balance)"]
            DIAG["Diagnostic Analyst<br/>(AI Triage/Validation)"]
            INV["Inventory Custodian<br/>(Forecasting/PO)"]
            PATIENT["Patient Concierge<br/>(NLP Interface)"]
            SAFETY["Safety Agents<br/>(Delta/Hyponatremia/IV Guard)"]
            RCM["RCM Agent<br/>(Denial Prediction/Appeals)"]
        end

        subgraph CoreServices["⚙️ Core Services"]
            ORDER_SVC["Order Service"]
            RESULT_SVC["Result Service"]
            PATIENT_SVC["Patient Service"]
            BILLING_SVC["Billing Service"]
            QC_SVC["QC Service"]
            COMPLIANCE_SVC["Compliance Service"]
        end

        subgraph DataLayer["🗄️ Data Layer"]
            subgraph PostgresCluster["PostgreSQL Cluster"]
                PGBOUNCER["PgBouncer"]
                PG_PRIMARY[("Primary")]
                PG_REPLICA1[("Replica 1")]
                PG_REPLICA2[("Replica 2")]
            end
            REDIS[("Redis Cluster")]
            MILVUS[("Milvus Vector DB")]
            ICEBERG[("Iceberg Lakehouse")]
            S3[("Object Storage<br/>(DICOM/Artifacts)")]
        end

        subgraph Observability["🛡️ Observability"]
            PROMETHEUS["Prometheus"]
            GRAFANA["Grafana"]
            JAEGER["Jaeger"]
            KEYCLOAK["Keycloak"]
        end
    end

    subgraph ExternalIntegrations["🌐 External Systems"]
        EMR["EMR/EHR<br/>(FHIR R4)"]
        PAYERS["Insurance Payers<br/>(EDI X12)"]
        GOVT["Government Systems<br/>(ICMR/NABL)"]
        WHATSAPP["WhatsApp/SMS"]
    end

    %% Connections
    EDGE_NODE -->|mTLS| KONG
    KONG --> NATS
    NATS --> AgenticMesh
    NATS --> CoreServices
    KEDA -.->|Scale| AgenticMesh
    
    AgenticMesh --> PGBOUNCER
    CoreServices --> PGBOUNCER
    PGBOUNCER --> PG_PRIMARY
    PG_PRIMARY -.->|Replication| PG_REPLICA1
    PG_PRIMARY -.->|Replication| PG_REPLICA2
    
    AgenticMesh --> REDIS
    AgenticMesh --> MILVUS
    CoreServices --> S3
    S3 --> ICEBERG
    
    KONG --> EMR
    BILLING_SVC --> PAYERS
    COMPLIANCE_SVC --> GOVT
    PATIENT --> WHATSAPP
    
    CoreServices --> PROMETHEUS
    AgenticMesh --> JAEGER
```

### Deployment Architecture

```mermaid
graph LR
    subgraph K8sCluster["Kubernetes Cluster"]
        subgraph Namespace_Agents["namespace: evoclinic-agents"]
            OPS_POD["ops-conductor<br/>replicas: 3-10"]
            DIAG_POD["diagnostic-analyst<br/>replicas: 2-8<br/>(GPU)"]
            INV_POD["inventory-custodian<br/>replicas: 2-5"]
            PATIENT_POD["patient-concierge<br/>replicas: 3-15"]
        end
        
        subgraph Namespace_Services["namespace: evoclinic-services"]
            ORDER_POD["order-service<br/>replicas: 3-10"]
            RESULT_POD["result-service<br/>replicas: 3-10"]
            BILLING_POD["billing-service<br/>replicas: 2-5"]
        end
        
        subgraph Namespace_Data["namespace: evoclinic-data"]
            PGBOUNCER_POD["pgbouncer<br/>replicas: 3"]
            REDIS_POD["redis-cluster<br/>nodes: 6"]
            MILVUS_POD["milvus<br/>replicas: 3"]
        end
        
        subgraph Namespace_Infra["namespace: evoclinic-infra"]
            NATS_POD["nats-jetstream<br/>replicas: 3"]
            KONG_POD["kong<br/>replicas: 3"]
            KEDA_POD["keda-operator"]
        end
    end
    
    subgraph ManagedServices["Managed Services"]
        RDS["AWS RDS PostgreSQL<br/>(Multi-AZ)"]
        S3_BUCKET["S3 / R2<br/>(Object Storage)"]
    end
    
    PGBOUNCER_POD --> RDS
    Namespace_Services --> S3_BUCKET
```


## Components and Interfaces

### 1. Agentic Mesh Components

#### Ops Conductor Agent
- **Purpose**: Real-time sample routing, load balancing, and logistics optimization
- **Inputs**: Sample registrations, lab capacity metrics, courier availability, traffic data
- **Outputs**: Routing decisions, manifest updates, rerouting commands
- **Technology**: Python/FastAPI, OR-Tools for optimization, NATS consumer
- **Scaling**: KEDA scales based on NATS queue depth (2-10 replicas)

#### Diagnostic Analyst Agent
- **Purpose**: AI-powered triage, pre-analysis, and auto-validation
- **Inputs**: DICOM images, NGS data, lab results
- **Outputs**: ROI annotations, variant reports, validation decisions
- **Technology**: PyTorch models, Triton Inference Server, GPU nodes
- **Scaling**: KEDA scales based on GPU utilization and inference queue (2-8 replicas)

#### Inventory Custodian Agent
- **Purpose**: Demand forecasting and automated procurement
- **Inputs**: Appointment schedules, consumption history, stock levels
- **Outputs**: Purchase orders, batching recommendations, expiry alerts
- **Technology**: Prophet/ARIMA forecasting, Python/FastAPI
- **Scaling**: KEDA scales based on forecast job queue (2-5 replicas)

#### Patient Concierge Agent
- **Purpose**: Natural language patient interface and consent management
- **Inputs**: WhatsApp/SMS messages, consent requests, appointment queries
- **Outputs**: Conversational responses, appointment confirmations, consent records
- **Technology**: LangChain, fine-tuned LLM, WhatsApp Business API
- **Scaling**: KEDA scales based on message queue depth (3-15 replicas)

#### Safety Agents (Delta Check, Hyponatremia Watchdog, IV Guard)
- **Purpose**: Clinical safety monitoring and result validation
- **Inputs**: Lab results, patient history, multivariate patterns
- **Outputs**: Alerts, quarantine decisions, override requests
- **Technology**: Python, statistical models, rule engines
- **Scaling**: Embedded in result processing pipeline

#### RCM Agent (Denial Predictor, Appeals Orchestrator)
- **Purpose**: Revenue cycle optimization and claims management
- **Inputs**: Claims data, payer rules, denial history
- **Outputs**: Risk scores, appeal packages, remediation suggestions
- **Technology**: XGBoost/LightGBM for prediction, document assembly
- **Scaling**: KEDA scales based on claims queue (2-5 replicas)

### 2. Core Service Components

#### Order Service
- **Endpoints**: POST /orders, GET /orders/{id}, PUT /orders/{id}/status
- **Events Published**: order.created, order.routed, order.completed
- **Database**: orders, order_tests, order_routing_history

#### Result Service
- **Endpoints**: POST /results, GET /results/{id}, PUT /results/{id}/validate
- **Events Published**: result.received, result.validated, result.flagged
- **Database**: lab_results, result_validations, delta_check_history

#### Patient Service
- **Endpoints**: POST /patients, GET /patients/{id}, PUT /patients/{id}/consent
- **Events Published**: patient.registered, consent.updated
- **Database**: patients, patient_consents, patient_history

#### Billing Service
- **Endpoints**: POST /claims, GET /claims/{id}, POST /claims/{id}/appeal
- **Events Published**: claim.prepared, claim.submitted, claim.denied, appeal.submitted
- **Database**: claims, claim_items, appeals, remittances

#### QC Service
- **Endpoints**: POST /qc-results, GET /qc-runs/{id}, GET /qc-charts/{analyte}
- **Events Published**: qc.entered, qc.violation, qc.approved
- **Database**: qc_results, qc_rules, westgard_violations

#### Compliance Service
- **Endpoints**: GET /audit-logs, POST /compliance-reports, GET /consent-status
- **Events Published**: audit.logged, compliance.alert
- **Database**: audit_logs (Iceberg), compliance_reports, consent_records

### 3. Integration Interfaces

#### ASTM Integration Service
- **Protocol**: ASTM E1381/E1394 over TCP/IP or RS-232
- **Functions**: Frame parsing, checksum validation, NAK retry, order transmission
- **Database**: astm_frame_log (partitioned by week)

#### FHIR Integration Gateway
- **Standard**: FHIR R4
- **Resources**: ServiceRequest (orders), DiagnosticReport (results), Patient, Observation
- **Authentication**: OAuth2/SMART on FHIR

#### DICOM Integration
- **Protocol**: DICOMweb (WADO-RS, STOW-RS, QIDO-RS)
- **Viewer**: OHIF embedded viewer
- **Storage**: Hot (NVMe edge cache) → Cold (S3/Iceberg)

#### EDI Integration (Billing)
- **Standards**: X12 837 (claims), 835 (remittance), 270/271 (eligibility)
- **Gateway**: Clearinghouse integration or direct payer submission


## Data Models

### Core Domain Models

```mermaid
erDiagram
    PATIENT ||--o{ ORDER : places
    PATIENT ||--o{ CONSENT : grants
    ORDER ||--o{ ORDER_TEST : contains
    ORDER ||--o{ ROUTING_DECISION : has
    ORDER_TEST ||--o{ LAB_RESULT : produces
    LAB_RESULT ||--o{ DELTA_CHECK : triggers
    LAB_RESULT ||--o{ VALIDATION : undergoes
    ORDER ||--o{ CLAIM : generates
    CLAIM ||--o{ CLAIM_ITEM : contains
    CLAIM ||--o{ APPEAL : may_have
    
    PATIENT {
        uuid id PK
        string patient_id_external
        string first_name
        string last_name
        date date_of_birth
        enum sex
        string aadhaar_hash
        string phone
        string email
        jsonb address
        boolean is_active
        timestamp created_at
        timestamp updated_at
    }
    
    CONSENT {
        uuid id PK
        uuid patient_id FK
        enum consent_type
        enum scope
        boolean granted
        timestamp granted_at
        timestamp revoked_at
        string purpose
        jsonb metadata
    }
    
    ORDER {
        uuid id PK
        uuid patient_id FK
        uuid lab_location_id FK
        string order_number UK
        uuid ordering_provider_id
        enum priority
        enum status
        timestamp ordered_at
        timestamp received_at
        timestamp completed_at
        jsonb clinical_info
        integer risk_score
        string risk_factors
    }
    
    ORDER_TEST {
        uuid id PK
        uuid order_id FK
        string test_code
        string test_name
        string loinc_code
        enum status
        boolean is_reflex
        uuid parent_test_id
    }
    
    LAB_RESULT {
        uuid id PK
        uuid order_test_id FK
        string value
        string unit
        decimal numeric_value
        string reference_min
        string reference_max
        string flags
        enum validation_status
        uuid validated_by
        timestamp result_datetime
        string analyzer_id
        jsonb raw_data
    }
    
    DELTA_CHECK {
        uuid id PK
        uuid result_id FK
        uuid prior_result_id
        decimal delta_value
        decimal delta_percent
        interval elapsed_time
        decimal time_adjusted_delta
        boolean flagged
        string threshold_used
    }
    
    VALIDATION {
        uuid id PK
        uuid result_id FK
        enum validation_type
        enum decision
        string rule_applied
        string reasoning
        uuid validated_by
        timestamp validated_at
    }
    
    ROUTING_DECISION {
        uuid id PK
        uuid order_id FK
        uuid source_lab_id
        uuid destination_lab_id
        string reasoning
        jsonb factors_considered
        timestamp decided_at
        string agent_version
    }
    
    CLAIM {
        uuid id PK
        uuid order_id FK
        uuid patient_id FK
        string claim_number UK
        uuid payer_id
        decimal total_charge
        enum status
        decimal denial_risk_score
        jsonb risk_factors
        timestamp submitted_at
        timestamp adjudicated_at
    }
    
    CLAIM_ITEM {
        uuid id PK
        uuid claim_id FK
        string cpt_code
        string icd10_codes
        string modifiers
        decimal charge_amount
        integer units
    }
    
    APPEAL {
        uuid id PK
        uuid claim_id FK
        string denial_reason_code
        string denial_category
        enum status
        jsonb appeal_package
        timestamp created_at
        timestamp submitted_at
        timestamp resolved_at
    }
```

### Inventory Models

```mermaid
erDiagram
    INVENTORY_ITEM ||--o{ INVENTORY_LEDGER : tracks
    INVENTORY_ITEM ||--o{ PURCHASE_ORDER_LINE : ordered_in
    PURCHASE_ORDER ||--o{ PURCHASE_ORDER_LINE : contains
    SUPPLIER ||--o{ PURCHASE_ORDER : receives
    
    INVENTORY_ITEM {
        uuid id PK
        string item_code UK
        string name
        string category
        string unit_of_measure
        integer reorder_point
        integer lead_time_days
        decimal unit_cost
        uuid preferred_supplier_id
    }
    
    INVENTORY_LEDGER {
        uuid id PK
        uuid item_id FK
        uuid lab_location_id FK
        integer quantity_on_hand
        integer quantity_reserved
        string lot_number
        date expiry_date
        date predicted_depletion_date
        timestamp last_updated
    }
    
    PURCHASE_ORDER {
        uuid id PK
        string po_number UK
        uuid supplier_id FK
        uuid lab_location_id FK
        enum status
        enum triggered_by
        timestamp created_at
        timestamp expected_delivery
        timestamp received_at
    }
    
    PURCHASE_ORDER_LINE {
        uuid id PK
        uuid po_id FK
        uuid item_id FK
        integer quantity_ordered
        integer quantity_received
        decimal unit_price
    }
    
    SUPPLIER {
        uuid id PK
        string name
        string contact_email
        string api_endpoint
        jsonb contract_terms
    }
```

### QC Models

```mermaid
erDiagram
    ANALYZER ||--o{ QC_RESULT : produces
    QC_CONTROL ||--o{ QC_RESULT : uses
    QC_RESULT ||--o{ WESTGARD_VIOLATION : may_trigger
    
    ANALYZER {
        uuid id PK
        string serial_number UK
        string model
        string manufacturer
        uuid lab_location_id FK
        enum status
        timestamp last_maintenance
        timestamp next_maintenance
        jsonb telemetry_config
    }
    
    QC_CONTROL {
        uuid id PK
        string control_name
        string lot_number
        string analyte
        decimal target_mean
        decimal target_sd
        date expiry_date
    }
    
    QC_RESULT {
        uuid id PK
        uuid analyzer_id FK
        uuid control_id FK
        string analyte
        decimal value
        decimal z_score
        timestamp run_datetime
        enum status
    }
    
    WESTGARD_VIOLATION {
        uuid id PK
        uuid qc_result_id FK
        string rule_violated
        string action_taken
        uuid reviewed_by
        timestamp reviewed_at
    }
```

### Compliance Models

```mermaid
erDiagram
    AUDIT_LOG {
        uuid id PK
        string entity_type
        uuid entity_id
        string action
        uuid user_id
        string agent_id
        jsonb old_value
        jsonb new_value
        string reasoning
        string ip_address
        timestamp created_at
    }
    
    COMPLIANCE_REPORT {
        uuid id PK
        enum report_type
        uuid lab_location_id
        date period_start
        date period_end
        jsonb metrics
        enum status
        timestamp generated_at
    }
    
    NABL_DOCUMENT {
        uuid id PK
        string document_number
        string title
        integer version
        enum status
        uuid approved_by
        timestamp approved_at
        string file_path
    }
    
    PCPNDT_RECORD {
        uuid id PK
        uuid order_id FK
        string form_f_number
        string indication
        uuid referring_physician_id
        boolean declaration_signed
        timestamp created_at
    }
```


### Database Schema - Key Tables

#### PostgreSQL Primary Tables

```sql
-- Orders table with strategic indexes
CREATE TABLE orders (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    patient_id UUID NOT NULL REFERENCES patients(id),
    lab_location_id UUID NOT NULL REFERENCES lab_locations(id),
    order_number VARCHAR(50) UNIQUE NOT NULL,
    ordering_provider_id UUID REFERENCES providers(id),
    priority VARCHAR(20) DEFAULT 'routine' CHECK (priority IN ('routine', 'urgent', 'stat')),
    status VARCHAR(30) DEFAULT 'pending' CHECK (status IN ('pending', 'routed', 'received', 'processing', 'completed', 'cancelled')),
    ordered_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    received_at TIMESTAMP WITH TIME ZONE,
    completed_at TIMESTAMP WITH TIME ZONE,
    clinical_info JSONB,
    risk_score INTEGER,
    risk_factors TEXT[],
    created_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW()
);

-- Strategic indexes for orders
CREATE INDEX idx_orders_status_created ON orders(status, created_at DESC);
CREATE INDEX idx_orders_patient_created ON orders(patient_id, created_at DESC);
CREATE INDEX idx_orders_lab_status ON orders(lab_location_id, status);
CREATE INDEX idx_orders_priority_status ON orders(priority, status) WHERE status IN ('pending', 'routed');

-- Lab results table with partitioning
CREATE TABLE lab_results (
    id UUID NOT NULL DEFAULT gen_random_uuid(),
    order_test_id UUID NOT NULL,
    value TEXT NOT NULL,
    unit VARCHAR(50),
    numeric_value DECIMAL(18,6),
    reference_min VARCHAR(50),
    reference_max VARCHAR(50),
    flags VARCHAR(20),
    validation_status VARCHAR(30) DEFAULT 'pending',
    validated_by UUID,
    result_datetime TIMESTAMP WITH TIME ZONE NOT NULL,
    analyzer_id VARCHAR(100),
    raw_data JSONB,
    created_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    PRIMARY KEY (id, result_datetime)
) PARTITION BY RANGE (result_datetime);

-- Create monthly partitions
CREATE TABLE lab_results_2026_01 PARTITION OF lab_results
    FOR VALUES FROM ('2026-01-01') TO ('2026-02-01');

-- Indexes for lab_results
CREATE INDEX idx_results_order_test ON lab_results(order_test_id);
CREATE INDEX idx_results_test_datetime ON lab_results(order_test_id, result_datetime DESC);
CREATE INDEX idx_results_patient_test_datetime ON lab_results(order_test_id, result_datetime DESC);

-- ASTM frame log with weekly partitioning
CREATE TABLE astm_frame_log (
    id UUID NOT NULL DEFAULT gen_random_uuid(),
    frame_type VARCHAR(20) NOT NULL,
    record_type VARCHAR(5),
    raw_data TEXT NOT NULL,
    parsed_data JSONB,
    direction VARCHAR(10) NOT NULL CHECK (direction IN ('inbound', 'outbound')),
    checksum VARCHAR(10),
    is_valid BOOLEAN NOT NULL,
    error_message TEXT,
    order_number VARCHAR(50),
    created_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    PRIMARY KEY (id, created_at)
) PARTITION BY RANGE (created_at);

-- Indexes for ASTM log
CREATE INDEX idx_astm_created_direction ON astm_frame_log(created_at DESC, direction, record_type);
CREATE INDEX idx_astm_order ON astm_frame_log(order_number) WHERE order_number IS NOT NULL;

-- Audit log table (also stored in Iceberg for long-term)
CREATE TABLE audit_logs (
    id UUID NOT NULL DEFAULT gen_random_uuid(),
    entity_type VARCHAR(100) NOT NULL,
    entity_id UUID NOT NULL,
    action VARCHAR(100) NOT NULL,
    user_id UUID,
    agent_id VARCHAR(100),
    old_value JSONB,
    new_value JSONB,
    reasoning TEXT,
    ip_address INET,
    created_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    PRIMARY KEY (id, created_at)
) PARTITION BY RANGE (created_at);

-- Indexes for audit logs
CREATE INDEX idx_audit_entity ON audit_logs(entity_type, entity_id);
CREATE INDEX idx_audit_user_created ON audit_logs(user_id, created_at DESC);
CREATE INDEX idx_audit_created ON audit_logs(created_at DESC);
```

#### PgBouncer Configuration

```ini
[databases]
evoclinic = host=primary.postgres.internal port=5432 dbname=evoclinic
evoclinic_ro = host=replica.postgres.internal port=5432 dbname=evoclinic

[pgbouncer]
listen_addr = 0.0.0.0
listen_port = 6432
auth_type = scram-sha-256
auth_file = /etc/pgbouncer/userlist.txt

; Transaction pooling for most workloads
pool_mode = transaction
default_pool_size = 50
min_pool_size = 10
reserve_pool_size = 10
reserve_pool_timeout = 3

; Connection limits
max_client_conn = 1000
max_db_connections = 100

; Timeouts
server_connect_timeout = 5
server_idle_timeout = 300
query_timeout = 60

; Logging
log_connections = 1
log_disconnections = 1
log_pooler_errors = 1
stats_period = 60
```

#### Redis Cache Schema

```
# Patient cache (TTL: 1 hour)
patient:{patient_id} -> JSON patient object

# Test catalog cache (TTL: 24 hours)
test_catalog:{lab_id} -> JSON array of tests

# Reference ranges cache (TTL: 24 hours)
ref_ranges:{test_code}:{lab_id} -> JSON reference range object

# Session cache (TTL: 30 minutes)
session:{session_id} -> JSON session data

# Rate limiting
rate_limit:{user_id}:{endpoint} -> counter with TTL

# Agent memory (short-term)
agent_memory:{agent_id}:{context_id} -> JSON context
```

#### Vector Database Schema (Milvus)

```python
# Collection: clinical_embeddings
{
    "collection_name": "clinical_embeddings",
    "fields": [
        {"name": "id", "type": "VARCHAR", "max_length": 36, "is_primary": True},
        {"name": "entity_type", "type": "VARCHAR", "max_length": 50},  # report, image, note
        {"name": "entity_id", "type": "VARCHAR", "max_length": 36},
        {"name": "embedding", "type": "FLOAT_VECTOR", "dim": 1536},
        {"name": "model_version", "type": "VARCHAR", "max_length": 50},
        {"name": "embedding_hash", "type": "VARCHAR", "max_length": 64},
        {"name": "metadata", "type": "JSON"},
        {"name": "created_at", "type": "INT64"}
    ],
    "index": {
        "field_name": "embedding",
        "index_type": "HNSW",
        "metric_type": "COSINE",
        "params": {"M": 16, "efConstruction": 256}
    }
}
```


## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system-essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

Based on the prework analysis of acceptance criteria, the following correctness properties have been identified for property-based testing:

### Property 1: Sample Routing Determinism
*For any* sample registration with identical lab states and input parameters, the Ops Conductor routing algorithm SHALL produce the same destination lab selection.
**Validates: Requirements 1.1, 1.5**

### Property 2: Capacity-Based Rerouting Invariant
*For any* lab location that exceeds 90% capacity, all pending samples assigned to that location SHALL be rerouted to alternative locations with available capacity.
**Validates: Requirements 1.2**

### Property 3: Routing Audit Completeness
*For any* routing decision made by the Ops Conductor, an audit log entry SHALL exist containing timestamp, reasoning, source, and destination.
**Validates: Requirements 1.4**

### Property 4: Risk Score Consistency
*For any* patient metadata input, the risk prioritization model SHALL produce a deterministic risk score within the valid range (0-100).
**Validates: Requirements 2.1, 2.3**

### Property 5: High-Risk Queue Elevation
*For any* sample with risk score above the configured threshold, the sample's queue position SHALL be elevated above all routine-priority samples.
**Validates: Requirements 2.2**

### Property 6: Maintenance Ticket Generation
*For any* predicted equipment failure, a maintenance ticket SHALL be created with failure type, urgency, and recommended actions.
**Validates: Requirements 3.3**

### Property 7: AI Triage Output Completeness
*For any* DICOM study processed by the Diagnostic Analyst, the output SHALL contain either ROI annotations with confidence scores OR a flag for human review.
**Validates: Requirements 4.2, 4.5**

### Property 8: Genomic Variant Classification Completeness
*For any* identified variant, the classification SHALL be one of: pathogenic, likely_pathogenic, VUS, likely_benign, or benign.
**Validates: Requirements 5.3**

### Property 9: Auto-Validation Decision Logging
*For any* auto-validated result, an audit entry SHALL exist with the rule applied, historical comparison data, and timestamp.
**Validates: Requirements 6.3**

### Property 10: Delta Check Flagging Completeness
*For any* flagged delta check, the flag SHALL contain: previous_value, current_value, elapsed_time, computed_rate, and threshold_used.
**Validates: Requirements 7.2**

### Property 11: Hyponatremia Alert Content
*For any* hyponatremia alert generated, the notification SHALL contain timestamps, sodium values, correction rate, and recommended follow-up.
**Validates: Requirements 8.2**

### Property 12: IV Contamination Quarantine Behavior
*For any* result with contamination score above threshold, the result status SHALL be 'quarantined' AND auto-validation SHALL be blocked.
**Validates: Requirements 9.2**

### Property 13: Purchase Order Generation on Depletion
*For any* inventory item with predicted depletion within lead time, a purchase order SHALL be generated with supplier, quantity, and delivery date.
**Validates: Requirements 10.2**

### Property 14: Case Matching Reproducibility
*For any* similarity search query executed twice within the same index snapshot, the top-5 results SHALL be identical.
**Validates: Requirements 12.3**

### Property 15: Consent Verification Before Data Access
*For any* request to access patient data for secondary use, the system SHALL verify consent state before returning data.
**Validates: Requirements 12.4, 15.3**

### Property 16: Embedding Pipeline Audit Trail
*For any* embedding generated, the pipeline SHALL log model_version and embedding_hash for reproducibility.
**Validates: Requirements 13.2**

### Property 17: Denial Prediction Explainability
*For any* claim denial prediction, the output SHALL include probability score, top-3 risk factors, and model version.
**Validates: Requirements 16.1, 16.3**

### Property 18: Appeal Package Completeness
*For any* appeal package generated, the package SHALL contain relevant results, physician notes, and required payer forms.
**Validates: Requirements 17.2**

### Property 19: ASTM Frame Round-Trip Integrity
*For any* valid ASTM frame, serializing then parsing SHALL produce an equivalent data structure.
**Validates: Requirements 19.2**

### Property 20: ASTM Checksum Validation
*For any* ASTM frame with invalid checksum, the system SHALL send NAK and log the error.
**Validates: Requirements 19.3**

### Property 21: ASTM Communication Audit
*For any* ASTM frame transmitted or received, an entry SHALL exist in astm_frame_log with direction, frame_type, and validity.
**Validates: Requirements 19.4**

### Property 22: mTLS Enforcement
*For any* service-to-service communication, the connection SHALL require mutual TLS authentication.
**Validates: Requirements 21.1**

### Property 23: Agent Decision Audit Immutability
*For any* agent decision logged, the audit entry SHALL be stored in WORM-compliant storage and be retrievable via time-travel query.
**Validates: Requirements 22.1, 22.2**

### Property 24: Multi-Location Routing Consideration
*For any* routing decision, the algorithm SHALL evaluate all configured lab locations before selecting destination.
**Validates: Requirements 23.2**

### Property 25: Westgard Violation Blocking
*For any* QC result that violates a Westgard rule, the associated run SHALL be flagged AND result release SHALL be blocked until reviewed.
**Validates: Requirements 24.2**

### Property 26: Reflex Test Linkage
*For any* automatically triggered reflex test, the reflex order SHALL be linked to the original order via parent_test_id.
**Validates: Requirements 25.2**

### Property 27: PgBouncer Connection Routing
*For any* database connection request, the connection SHALL be routed through PgBouncer.
**Validates: Requirements 26.1**

### Property 28: Read Replica Query Routing
*For any* read-only query, the query SHALL be routed to a read replica when replication lag is within threshold.
**Validates: Requirements 27.2**

### Property 29: NABL Report Field Completeness
*For any* NABL-compliant report generated, the report SHALL contain accreditation scope, measurement uncertainty, and authorized signatory.
**Validates: Requirements 33.3**

### Property 30: PCPNDT Sex Determination Blocking
*For any* prenatal diagnostic report, the system SHALL block entry of sex determination information.
**Validates: Requirements 37.2**

### Property 31: Consent Audit Immutability
*For any* consent modification, an immutable audit log entry SHALL be created with timestamp and consent scope.
**Validates: Requirements 15.2, 38.1**

### Property 32: GST Invoice Field Completeness
*For any* GST-compliant invoice, the invoice SHALL contain GSTIN, HSN/SAC codes, and CGST/SGST/IGST breakup.
**Validates: Requirements 41.1**


## Error Handling

### Error Categories and Handling Strategies

| Category | Examples | Strategy | Recovery |
|----------|----------|----------|----------|
| **Transient** | Network timeout, DB connection lost | Retry with exponential backoff | Auto-recover |
| **Validation** | Invalid input, schema mismatch | Reject with detailed error | User correction |
| **Business Rule** | Insufficient inventory, consent denied | Route to exception queue | Manual review |
| **System** | Out of memory, disk full | Alert + graceful degradation | Ops intervention |
| **Security** | Auth failure, permission denied | Log + block | Security review |

### Circuit Breaker Configuration

```python
# Circuit breaker for external services
CIRCUIT_BREAKER_CONFIG = {
    "database": {
        "failure_threshold": 5,
        "recovery_timeout": 30,
        "half_open_requests": 3
    },
    "analyzer_integration": {
        "failure_threshold": 3,
        "recovery_timeout": 60,
        "half_open_requests": 1
    },
    "external_api": {
        "failure_threshold": 10,
        "recovery_timeout": 120,
        "half_open_requests": 5
    }
}
```

### Dead Letter Queue (DLQ) Strategy

```yaml
# NATS JetStream DLQ configuration
streams:
  - name: ORDERS_DLQ
    subjects: ["orders.dlq.>"]
    retention: limits
    max_msgs: 100000
    max_age: 7d
    
  - name: RESULTS_DLQ
    subjects: ["results.dlq.>"]
    retention: limits
    max_msgs: 100000
    max_age: 7d

# DLQ processing rules
dlq_rules:
  - max_retries: 3
  - retry_delay: [1s, 5s, 30s]
  - alert_on_dlq: true
  - manual_review_required: true
```

### Graceful Degradation Modes

1. **AI Service Unavailable**: Fall back to rule-based validation
2. **Vector DB Unavailable**: Disable case matching, continue core operations
3. **Read Replica Lag**: Route reads to primary temporarily
4. **External API Down**: Queue requests for retry, use cached data

## Testing Strategy

### Dual Testing Approach

EvoClinic employs both unit testing and property-based testing to ensure comprehensive coverage:

- **Unit Tests**: Verify specific examples, edge cases, and integration points
- **Property-Based Tests**: Verify universal properties that should hold across all inputs

### Testing Framework

- **Unit Testing**: pytest with pytest-asyncio for async code
- **Property-Based Testing**: Hypothesis (Python) - minimum 100 iterations per property
- **Integration Testing**: pytest with testcontainers for database/Redis
- **E2E Testing**: Playwright for UI, custom harness for agent workflows

### Property-Based Testing Configuration

```python
# conftest.py
from hypothesis import settings, Verbosity

settings.register_profile("ci", max_examples=100, deadline=None)
settings.register_profile("dev", max_examples=20, deadline=5000)
settings.register_profile("thorough", max_examples=500, deadline=None)

# Each property test must be tagged with the property it validates
# Format: **Feature: evoclinic-next-gen-lims, Property {number}: {property_text}**
```

### Test Categories

| Category | Framework | Coverage Target | Run Frequency |
|----------|-----------|-----------------|---------------|
| Unit Tests | pytest | 80% line coverage | Every commit |
| Property Tests | Hypothesis | All 32 properties | Every commit |
| Integration Tests | pytest + testcontainers | Critical paths | PR merge |
| E2E Tests | Playwright | Happy paths | Nightly |
| Performance Tests | Locust | SLA validation | Weekly |
| Security Tests | OWASP ZAP | OWASP Top 10 | Weekly |

### Sample Property Test Structure

```python
from hypothesis import given, strategies as st, settings
import pytest

class TestSampleRouting:
    """
    **Feature: evoclinic-next-gen-lims, Property 1: Sample Routing Determinism**
    """
    
    @given(
        sample=st.builds(Sample, 
            patient_id=st.uuids(),
            test_codes=st.lists(st.sampled_from(TEST_CODES), min_size=1),
            priority=st.sampled_from(['routine', 'urgent', 'stat'])
        ),
        lab_state=st.builds(LabState,
            locations=st.lists(lab_location_strategy(), min_size=2, max_size=5)
        )
    )
    @settings(max_examples=100)
    def test_routing_determinism(self, sample, lab_state):
        """Same inputs should produce same routing decision"""
        result1 = ops_conductor.route_sample(sample, lab_state)
        result2 = ops_conductor.route_sample(sample, lab_state)
        
        assert result1.destination_lab_id == result2.destination_lab_id
        assert result1.reasoning == result2.reasoning
```

### Compliance Testing

```python
class TestNABLCompliance:
    """
    **Feature: evoclinic-next-gen-lims, Property 29: NABL Report Field Completeness**
    """
    
    @given(report=nabl_report_strategy())
    @settings(max_examples=100)
    def test_nabl_report_completeness(self, report):
        """NABL reports must contain required fields"""
        generated = report_service.generate_nabl_report(report)
        
        assert generated.accreditation_scope is not None
        assert generated.measurement_uncertainty is not None
        assert generated.authorized_signatory is not None
        assert generated.nabl_certificate_number is not None


class TestPCPNDTCompliance:
    """
    **Feature: evoclinic-next-gen-lims, Property 30: PCPNDT Sex Determination Blocking**
    """
    
    @given(
        report_content=st.text(min_size=10, max_size=1000),
        sex_terms=st.sampled_from(['male', 'female', 'boy', 'girl', 'sex of fetus'])
    )
    @settings(max_examples=100)
    def test_pcpndt_sex_blocking(self, report_content, sex_terms):
        """Prenatal reports must block sex determination content"""
        content_with_sex = f"{report_content} {sex_terms}"
        
        with pytest.raises(PCPNDTViolationError):
            prenatal_report_service.validate_content(content_with_sex)
```


## Infrastructure Configuration

### KEDA Autoscaling Configuration

```yaml
# keda-scalers.yaml
apiVersion: keda.sh/v1alpha1
kind: ScaledObject
metadata:
  name: ops-conductor-scaler
  namespace: evoclinic-agents
spec:
  scaleTargetRef:
    name: ops-conductor
  minReplicaCount: 2
  maxReplicaCount: 10
  pollingInterval: 15
  cooldownPeriod: 300
  triggers:
    - type: nats-jetstream
      metadata:
        natsServerMonitoringEndpoint: "nats.evoclinic-infra:8222"
        account: "$G"
        stream: "ORDERS"
        consumer: "ops-conductor"
        lagThreshold: "100"
    - type: cpu
      metadata:
        type: Utilization
        value: "70"
---
apiVersion: keda.sh/v1alpha1
kind: ScaledObject
metadata:
  name: diagnostic-analyst-scaler
  namespace: evoclinic-agents
spec:
  scaleTargetRef:
    name: diagnostic-analyst
  minReplicaCount: 2
  maxReplicaCount: 8
  pollingInterval: 30
  cooldownPeriod: 600
  triggers:
    - type: prometheus
      metadata:
        serverAddress: http://prometheus.evoclinic-infra:9090
        metricName: gpu_utilization
        threshold: "80"
        query: avg(DCGM_FI_DEV_GPU_UTIL{namespace="evoclinic-agents"})
    - type: nats-jetstream
      metadata:
        natsServerMonitoringEndpoint: "nats.evoclinic-infra:8222"
        stream: "IMAGING"
        consumer: "diagnostic-analyst"
        lagThreshold: "50"
```

### Kubernetes Resource Quotas

```yaml
# resource-quotas.yaml
apiVersion: v1
kind: ResourceQuota
metadata:
  name: evoclinic-agents-quota
  namespace: evoclinic-agents
spec:
  hard:
    requests.cpu: "50"
    requests.memory: "100Gi"
    limits.cpu: "100"
    limits.memory: "200Gi"
    requests.nvidia.com/gpu: "8"
    persistentvolumeclaims: "20"
---
apiVersion: v1
kind: LimitRange
metadata:
  name: evoclinic-agents-limits
  namespace: evoclinic-agents
spec:
  limits:
    - default:
        cpu: "2"
        memory: "4Gi"
      defaultRequest:
        cpu: "500m"
        memory: "1Gi"
      type: Container
```

### Observability Stack

```yaml
# prometheus-rules.yaml
apiVersion: monitoring.coreos.com/v1
kind: PrometheusRule
metadata:
  name: evoclinic-alerts
  namespace: evoclinic-infra
spec:
  groups:
    - name: evoclinic.rules
      rules:
        - alert: HighTATExceeded
          expr: histogram_quantile(0.95, rate(order_tat_seconds_bucket[5m])) > 3600
          for: 5m
          labels:
            severity: warning
          annotations:
            summary: "95th percentile TAT exceeds 1 hour"
            
        - alert: DatabaseReplicationLag
          expr: pg_replication_lag_seconds > 30
          for: 2m
          labels:
            severity: critical
          annotations:
            summary: "PostgreSQL replication lag exceeds 30 seconds"
            
        - alert: PgBouncerPoolSaturation
          expr: pgbouncer_pools_server_active / pgbouncer_pools_server_maxconn > 0.9
          for: 5m
          labels:
            severity: warning
          annotations:
            summary: "PgBouncer connection pool > 90% utilized"
            
        - alert: AgentErrorRate
          expr: rate(agent_errors_total[5m]) > 0.01
          for: 5m
          labels:
            severity: warning
          annotations:
            summary: "Agent error rate exceeds 1%"
```

### Grafana Dashboard Panels

```json
{
  "dashboard": {
    "title": "EvoClinic Operations",
    "panels": [
      {
        "title": "Sample TAT Distribution",
        "type": "histogram",
        "targets": [{"expr": "order_tat_seconds_bucket"}]
      },
      {
        "title": "Agent Processing Rate",
        "type": "graph",
        "targets": [{"expr": "rate(agent_processed_total[5m])"}]
      },
      {
        "title": "Database Connections",
        "type": "gauge",
        "targets": [{"expr": "pgbouncer_pools_server_active"}]
      },
      {
        "title": "Replication Lag",
        "type": "stat",
        "targets": [{"expr": "pg_replication_lag_seconds"}]
      },
      {
        "title": "Cache Hit Rate",
        "type": "gauge",
        "targets": [{"expr": "redis_keyspace_hits / (redis_keyspace_hits + redis_keyspace_misses)"}]
      },
      {
        "title": "Denial Prediction Accuracy",
        "type": "stat",
        "targets": [{"expr": "rcm_denial_prediction_accuracy"}]
      }
    ]
  }
}
```

## Security Architecture

### Zero-Trust Implementation

```yaml
# istio-authorization-policy.yaml
apiVersion: security.istio.io/v1beta1
kind: AuthorizationPolicy
metadata:
  name: evoclinic-mtls-strict
  namespace: evoclinic-agents
spec:
  action: ALLOW
  rules:
    - from:
        - source:
            principals: ["cluster.local/ns/evoclinic-services/sa/*"]
      to:
        - operation:
            methods: ["GET", "POST", "PUT"]
---
apiVersion: security.istio.io/v1beta1
kind: PeerAuthentication
metadata:
  name: default
  namespace: evoclinic-agents
spec:
  mtls:
    mode: STRICT
```

### Keycloak RBAC Configuration

```json
{
  "realm": "evoclinic",
  "roles": {
    "realm": [
      {"name": "lab_technician", "description": "Can enter results and QC"},
      {"name": "pathologist", "description": "Can validate and sign reports"},
      {"name": "lab_director", "description": "Full lab operations access"},
      {"name": "billing_clerk", "description": "Claims and billing access"},
      {"name": "compliance_officer", "description": "Audit and compliance access"},
      {"name": "system_admin", "description": "Full system access"}
    ]
  },
  "clients": [
    {
      "clientId": "evoclinic-api",
      "protocol": "openid-connect",
      "publicClient": false,
      "authorizationServicesEnabled": true
    }
  ]
}
```

## Compliance Module Configuration

### Indian Standards Configuration

```yaml
# compliance-config.yaml
indian_standards:
  nabl:
    enabled: true
    certificate_number: "MC-XXXX"
    accreditation_scope: ["Clinical Biochemistry", "Hematology", "Microbiology"]
    document_retention_years: 5
    
  nabh:
    enabled: true
    critical_value_notification_minutes: 30
    tat_benchmarks:
      routine: 24  # hours
      urgent: 4
      stat: 1
      
  icmr:
    enabled: true
    notifiable_diseases: ["COVID-19", "TB", "HIV", "Dengue", "Malaria"]
    amr_surveillance: true
    
  pcpndt:
    enabled: true
    form_f_required: true
    sex_determination_blocked: true
    record_retention_years: 2
    
  dpdp:
    enabled: true
    consent_required: true
    data_localization: true
    breach_notification_hours: 72
    
  gst:
    enabled: true
    gstin: "XXXXXXXXXXXX"
    hsn_codes:
      diagnostic_services: "9993"
    e_invoice_threshold: 500000000  # 50 crore

german_standards:
  enabled: false  # Optional
  rili_baek:
    enabled: false
    ringversuch_participation: true
  diga:
    enabled: false
    bfarm_registration: null
  mdr:
    enabled: false
    device_class: "IIa"
    notified_body: null
```

## API Specifications

### OpenAPI Summary

| Endpoint | Method | Description | Auth |
|----------|--------|-------------|------|
| `/api/v1/orders` | POST | Create new order | Bearer |
| `/api/v1/orders/{id}` | GET | Get order details | Bearer |
| `/api/v1/orders/{id}/route` | POST | Trigger routing | Bearer + Role |
| `/api/v1/results` | POST | Submit result | Bearer + Role |
| `/api/v1/results/{id}/validate` | PUT | Validate result | Bearer + Role |
| `/api/v1/claims` | POST | Create claim | Bearer + Role |
| `/api/v1/claims/{id}/predict` | GET | Get denial prediction | Bearer |
| `/api/v1/qc/results` | POST | Submit QC result | Bearer + Role |
| `/api/v1/qc/charts/{analyte}` | GET | Get LJ chart data | Bearer |
| `/api/v1/compliance/audit` | GET | Query audit logs | Bearer + Role |
| `/api/v1/patients/{id}/consent` | PUT | Update consent | Bearer |
| `/api/v1/case-match` | POST | Find similar cases | Bearer + Role |

### FHIR R4 Endpoints

| Resource | Operations | Profile |
|----------|------------|---------|
| ServiceRequest | Create, Read, Search | EvoClinic-LabOrder |
| DiagnosticReport | Create, Read, Search | EvoClinic-LabReport |
| Observation | Create, Read, Search | EvoClinic-LabResult |
| Patient | Read, Search | IN-Core-Patient |
| Consent | Create, Read, Update | EvoClinic-Consent |

