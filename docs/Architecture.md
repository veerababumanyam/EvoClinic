## EvoClinic Technical Architecture

This document summarizes a streamlined, event-driven microservices architecture for EvoClinic with a focus on scalable autoscaling (Kubernetes + KEDA), resilient eventing, edge integration, data separation for clinical and analytical workloads, and production-grade observability and security.

### Core principles
- Event-first microservices: services are small, autonomous, and communicate via an asynchronous event bus.
- Agentic Mesh: autonomous AI agents subscribe to domain events and act without blocking request paths.
- Hybrid deployment: cloud-hosted control plane with on-premise Edge Nodes for latency-sensitive and privacy-critical functions.
- Declarative infra and autoscaling: Kubernetes (K8s) with KEDA for event-driven pod autoscaling based on queue depth, Kafka, NATS or other scalers.

### High-level flow (textual)
1. Analyzer/EMR emits HL7/DICOM → Edge Node adapter ingests and anonymizes → publishes event to Event Bus.
2. Event Bus (NATS JetStream) persists and delivers events to subscribed microservices and agents.
3. KEDA monitors event queues/streams and scales the relevant K8s deployments (agent pods, workers) automatically.
4. Agents process events, write decisions to transactional stores, and emit follow-up events for downstream consumers.
5. Indexers and archival pipelines store artifacts (vectors, raw DICOMs, lakehouse tables) for analytics and search.

### 1. Event-driven microservices
- Event bus: NATS JetStream (primary), with adapters for Kafka or cloud pub/sub where needed.
- Service communication: prefer async events for core workflows; synchronous HTTP/gRPC for admin APIs and UI-driven requests.
- CQRS: Command services handle writes and emit events; query services maintain read-optimized caches (Redis, ElasticSearch).
- Idempotency: all event handlers must be idempotent and use deduplication tokens.

### 2. Autoscaling with KEDA & Kubernetes
- KEDA drives horizontal scaling of K8s deployments using external scalers (NATS, Kafka, Azure Service Bus, RabbitMQ, HTTP, Prometheus metrics).
- Scaling policy examples:
  - Scale Ops Conductor pods based on NATS JetStream backlog and CPU usage.
  - Scale Diagnostic Analyst GPU workers by GPU utilization and pending ML inference queue length.
- Use Kubernetes pod disruption budgets, liveness/readiness probes, and HPA fallbacks for safe scaling.

### 3. Agentic Mesh (AI agents)
- Agents are lightweight microservices (FastAPI/Node/Python) that subscribe to domain topics (e.g., order.created, result.received).
- Agent responsibilities: pre-validation, prioritization, routing, auto-validation, PO generation, triage.
- Runtime: vLLM or Triton for LLM/ML inference; Ray or Celery for distributed task orchestration when required.

### Agent-specific workflows (implementation details)
* **Logistics Agent (Ops Conductor):** Uses OR-Tools for route optimization and cost-aware routing; factors include lab load, courier capacity, and live traffic feeds to predict TAT and minimize transport cost.
* **Diagnostic Analyst (Clinical Agent):** Ingests DICOM using pydicom, applies pixel-level anonymization or scrubbers, and runs PyTorch-based inference models (e.g., ChestXRay_v4.pt) for ROI detection and preliminary triage.
* **Forecast Agent (Inventory Ledger):** Maintains predicted depletion dates using demand forecasting models and automatically generates POs with configurable lead times and supplier rules.

### Industry-standard features (compliance & lab logic)
* **Delta checks:** Automated comparison against prior patient results to detect large deviations and potential sample/identity errors.
* **Reflex testing & cascades:** Declarative If/Then rules that trigger confirmatory or reflex tests automatically when screening results meet configured criteria.
* **Host query vs pushed orders:** Support for both host-query (instrument requests instruction at scan time) and pushed order workflows depending on instrument capabilities.
* **Protocol support:** ASTM for legacy serial integrations and HL7/FHIR/DICOMweb for modern integrations.
* **Staff competency & PT tracking:** Track CLIA/CAP-required competency assessments, proficiency testing enrollments, and certification expirations.
* **Pathology workflows:** Slide/block tracking (QR/Barcode), grossing/cassette management, and chain-of-custody for histology specimens.

### 4. Edge & Integrations
- Edge Nodes (on-prem) run adapters and anonymizers close to analyzers and PACS to reduce latency and protect PHI.
- Protocol adapters: ASTM, RS-232, HL7, DICOM, FHIR. Adapters convert device streams into canonical event shapes and forward via mTLS.
- Safe harbor scrubber: configurable PII removal/replace rules for telemetry and training pipelines.

### 5. Data strategy (separation of concerns)
- Transactional store: PostgreSQL for orders, patients, and agent decisions (ACID required).
- Short-term cache/agent memory: Redis for session state, locks, and low-latency read caches.
- Vector DB: Milvus (or Pinecone) for semantic search over embeddings (images, reports, notes).
- Lakehouse / long-term analytics: Apache Iceberg on object storage for immutable, auditable histories and time-travel queries.
- Object storage: Cloudflare R2 / S3-compatible storage for raw DICOMs and artifacts; use lifecycle rules for hot/cold tiering.

### 5.1 Database Infrastructure Architecture

EvoClinic employs a high-availability PostgreSQL cluster with PgBouncer connection pooling and read replicas.

```mermaid
graph TB
    subgraph ApplicationLayer ["Application Layer"]
        direction LR
        AGENTS["Agents<br/>(1000+ connections)"]
        SERVICES["Services<br/>(500+ connections)"]
        WORKERS["Background Workers<br/>(200+ connections)"]
    end

    subgraph ConnectionPool ["PgBouncer Connection Pool"]
        PGB["PgBouncer<br/>Pool Mode: Transaction<br/>Max Clients: 1000<br/>Pool Size: 50"]
    end

    subgraph PostgresCluster ["PostgreSQL Cluster"]
        direction TB
        PRIMARY[("Primary<br/>(Writes)")]
        REPLICA1[("Replica 1<br/>(Reads)")]
        REPLICA2[("Replica 2<br/>(Reads)")]
        
        PRIMARY -->|Streaming<br/>Replication| REPLICA1
        PRIMARY -->|Streaming<br/>Replication| REPLICA2
    end

    subgraph QueryRouter ["Query Routing Layer"]
        ROUTER["Read/Write Splitter<br/>- Writes → Primary<br/>- Reads → Replicas<br/>- Lag Monitor"]
    end

    AGENTS --> PGB
    SERVICES --> PGB
    WORKERS --> PGB
    
    PGB --> ROUTER
    ROUTER -->|Writes| PRIMARY
    ROUTER -->|Reads| REPLICA1
    ROUTER -->|Reads| REPLICA2
```

**Key Configuration:**
- **PgBouncer**: Transaction pooling, 1000 max clients, 50 pool size per database
- **Replication**: Streaming replication with <5s lag threshold
- **Failover**: Automatic promotion within 30 seconds
- **Monitoring**: Pool utilization, replication lag, query latency exposed to Prometheus

### 5.2 Redis Cluster Architecture

```mermaid
graph TB
    subgraph RedisCluster ["Redis Cluster (6 nodes)"]
        direction TB
        subgraph Shard1 ["Shard 1 (Slots 0-5460)"]
            M1["Master 1"]
            R1["Replica 1"]
            M1 -.-> R1
        end
        subgraph Shard2 ["Shard 2 (Slots 5461-10922)"]
            M2["Master 2"]
            R2["Replica 2"]
            M2 -.-> R2
        end
        subgraph Shard3 ["Shard 3 (Slots 10923-16383)"]
            M3["Master 3"]
            R3["Replica 3"]
            M3 -.-> R3
        end
    end

    subgraph CachePatterns ["Cache Patterns"]
        PATIENT["patient:{id}<br/>TTL: 1h"]
        CATALOG["test_catalog:{lab}<br/>TTL: 24h"]
        SESSION["session:{id}<br/>TTL: 30m"]
        AGENT["agent_memory:{ctx}<br/>TTL: 5m"]
    end

    CachePatterns --> RedisCluster
```

### ASTM frame log (audit pipeline)

The `astm_frame_log` is a first-class audit artifact generated by edge adapters and the ASTM listener. Include the following for compliance and operational hygiene:

- Retention: configurable retention policy (default 90 days) with options to archive to the Iceberg lakehouse for long-term WORM retention when required by regulation.
- Indexes: create indexes on `(created_at DESC, direction, record_type)` and an index supporting queries by `order_number`/`patient_id` to speed investigations.
- Access controls: limit read/write access to the ASTM ingestion service and authorized SRE/QA roles; mask PII in queryable views and require justification/audit trail for full raw access.
- Storage cost control: rotate raw frames into compressed object storage and retain parsed/normalized metadata in Postgres for high-frequency queries.


### 6. Security, compliance & governance
- Zero-trust: mTLS service-to-service, short-lived certificates, Keycloak (OIDC) for RBAC.
- Auditability: Write-once logs (append-only) and WORM storage for agent decisions and key events to satisfy regulatory audits.
- Data encryption: AES-256 at rest, TLS 1.3 in transit, field-level encryption for PHI in analytical stores.
- Policy & consent: dynamic consent records stored immutably; agents must check consent state before using data for secondary purposes.

### 6.1 Compliance Module Architecture

EvoClinic implements a modular compliance architecture supporting Indian standards (mandatory) and German standards (optional).

```mermaid
graph TB
    subgraph ComplianceEngine ["Compliance Engine"]
        direction TB
        CORE["Core Compliance Service"]
        
        subgraph IndianStandards ["Indian Standards (Mandatory)"]
            NABL["NABL Module<br/>ISO 15189:2022"]
            NABH["NABH Module<br/>Hospital Accreditation"]
            ICMR["ICMR Module<br/>Testing Guidelines"]
            PCPNDT["PCPNDT Module<br/>Prenatal Compliance"]
            DPDP["DPDP Module<br/>Data Protection"]
            GST["GST Module<br/>Tax Compliance"]
            AERB["AERB Module<br/>Radiation Safety"]
        end

        subgraph GermanStandards ["German Standards (Optional)"]
            RILI["Rili-BÄK Module<br/>QC Guidelines"]
            DIGA["DiGA Module<br/>Digital Health"]
            MDR["MDR Module<br/>Medical Device"]
            KHZG["KHZG Module<br/>Hospital Future Act"]
        end
    end

    subgraph ComplianceData ["Compliance Data Stores"]
        AUDIT[("Audit Logs<br/>(Iceberg WORM)")]
        CONSENT[("Consent Records<br/>(Immutable)")]
        DOCS[("Document Control<br/>(Versioned)")]
        REPORTS[("Compliance Reports")]
    end

    subgraph Integrations ["External Integrations"]
        IDSP["IDSP<br/>(Disease Surveillance)"]
        NIC["NIC Portal<br/>(GST e-Invoice)"]
        GEMATIK["Gematik TI<br/>(German Health Network)"]
    end

    CORE --> IndianStandards
    CORE --> GermanStandards
    
    IndianStandards --> ComplianceData
    GermanStandards --> ComplianceData
    
    ICMR --> IDSP
    GST --> NIC
    DIGA --> GEMATIK
```

**Indian Compliance Flow:**

```mermaid
sequenceDiagram
    participant Order as Order Service
    participant Compliance as Compliance Engine
    participant PCPNDT as PCPNDT Module
    participant Audit as Audit Log
    participant Report as Report Service

    Order->>Compliance: New prenatal order
    Compliance->>PCPNDT: Validate PCPNDT requirements
    PCPNDT->>PCPNDT: Check Form F completion
    PCPNDT->>PCPNDT: Block sex determination fields
    PCPNDT->>Audit: Log compliance check
    
    alt Compliant
        PCPNDT->>Order: Allow order processing
    else Non-compliant
        PCPNDT->>Order: Block with violation details
        PCPNDT->>Audit: Log violation
    end

    Report->>Compliance: Generate report
    Compliance->>PCPNDT: Add PCPNDT declaration
    Compliance->>Report: Return compliant report
```

**Compliance Configuration:**
```yaml
compliance:
  indian_standards:
    enabled: true  # Always enabled for Indian deployments
    nabl:
      certificate_number: "MC-XXXX"
      accreditation_scope: ["Clinical Biochemistry", "Hematology"]
    nabh:
      critical_value_notification_minutes: 30
    pcpndt:
      form_f_required: true
      sex_determination_blocked: true
    gst:
      gstin: "XXXXXXXXXXXX"
      e_invoice_threshold: 500000000
      
  german_standards:
    enabled: false  # Optional, enable for German market
    rili_baek:
      ringversuch_participation: true
    diga:
      bfarm_registration: null
```

### 7. API & Integration Architecture

EvoClinic exposes comprehensive APIs for seamless integration with healthcare IT infrastructure.

```mermaid
graph TB
    subgraph ExternalSystems ["External Healthcare Systems"]
        EHR["EHR/EMR<br/>(Epic, Cerner)"]
        PACS["PACS<br/>(Radiology)"]
        ANALYZER["Analyzers<br/>(Sysmex, Roche)"]
        CLEARINGHOUSE["Clearinghouse<br/>(Emdeon, Availity)"]
    end

    subgraph APIGateway ["API Gateway (Kong)"]
        AUTH["Authentication<br/>(JWT/OAuth2)"]
        RATELIMIT["Rate Limiting<br/>(1000 req/min)"]
        ROUTING["Request Routing"]
    end

    subgraph APIEndpoints ["API Endpoints"]
        REST["REST API<br/>/v1/..."]
        FHIR["FHIR R4<br/>/fhir/r4/..."]
        DICOM["DICOMweb<br/>/dicom/web/..."]
        ASTM["ASTM Protocol<br/>Port 5000"]
        EDI["EDI Integration<br/>X12 837/835"]
    end

    subgraph CoreServices ["Core Services"]
        ORDERS["Order Service"]
        RESULTS["Result Service"]
        AGENTS["Agent Services"]
        BILLING["Billing Service"]
    end

    subgraph DataLayer ["Data Layer"]
        POSTGRES[("PostgreSQL<br/>(Transactional)")]
        REDIS[("Redis<br/>(Cache)")]
        MILVUS[("Milvus<br/>(Vector DB)")]
        ICEBERG[("Iceberg<br/>(Lakehouse)")]
    end

    EHR -->|FHIR| APIGateway
    PACS -->|DICOMweb| APIGateway
    ANALYZER -->|ASTM| APIGateway
    CLEARINGHOUSE -->|EDI X12| APIGateway

    APIGateway --> AUTH
    APIGateway --> RATELIMIT
    APIGateway --> ROUTING

    ROUTING --> REST
    ROUTING --> FHIR
    ROUTING --> DICOM
    ROUTING --> ASTM
    ROUTING --> EDI

    REST --> ORDERS
    FHIR --> ORDERS
    DICOM --> RESULTS
    ASTM --> RESULTS
    EDI --> BILLING

    ORDERS --> POSTGRES
    RESULTS --> POSTGRES
    AGENTS --> REDIS
    RESULTS --> MILVUS
    POSTGRES --> ICEBERG
```

**API Specifications:**

1. **REST API** (`docs/api/openapi-spec.md`)
   - Base URL: `https://api.evoclinic.local/v1`
   - Authentication: JWT Bearer tokens
   - Rate Limiting: 1,000 requests/minute per API key
   - Endpoints: Patients, Orders, Results, Reports, Inventory, Billing, QC, Audit

2. **FHIR R4** (`docs/api/fhir-integration.md`)
   - Base URL: `https://api.evoclinic.local/fhir/r4`
   - Resources: Patient, ServiceRequest, DiagnosticReport, Observation, Specimen
   - Operations: QIDO-RS, WADO-RS, STOW-RS, Bulk Data Export
   - Authentication: SMART on FHIR, OAuth2

3. **ASTM E1381/E1394** (`docs/api/astm-integration.md`)
   - Protocol: TCP/IP over Ethernet
   - Port: 5000 (configurable)
   - Frame Structure: STX/ETX with checksums
   - Error Handling: ACK/NAK handshake with retry logic

4. **DICOMweb** (`docs/api/dicom-integration.md`)
   - Base URL: `https://api.evoclinic.local/dicom/web`
   - Operations: QIDO-RS, WADO-RS, STOW-RS
   - Viewer: OHIF integration
   - Storage: Hot/cold tiering strategy

5. **EDI X12** (`docs/api/edi-integration.md`)
   - Standards: X12 837 (claims), X12 835 (remittance), X12 270/271 (eligibility)
   - Clearinghouses: Emdeon, Availity, Relay Health, Optum, Trizetto
   - Processing: Real-time and batch

**Agent APIs:**

All autonomous agents expose REST APIs:
- Ops Conductor: Sample routing, facility capacity, courier manifests
- Diagnostic Analyst: Result triage, validation, genomic analysis
- Safety Agents: Delta checks, hyponatremia detection, contamination detection
- Inventory Custodian: Demand forecasting, purchase orders, supplier management
- Patient Concierge: Appointment scheduling, consent management, home collection
- RCM Agent: Denial prediction, claim scrubbing, appeals orchestration

See `docs/agents/` for complete agent documentation.

---

### 7. Observability, tracing & SRE
- Metrics: Prometheus + Grafana for system and business metrics (TAT, queue depth, error rates).
- Tracing: OpenTelemetry + Jaeger for distributed traces across agents and microservices.
- Logging: structured logs (JSON) ingested to ELK/Opensearch for search and alerting.
- SLOs & alerts: define SLOs for critical flows (order ingestion latency, result validation time); configure alerting and runbooks.

### 8. CI/CD and infrastructure-as-code
- GitOps: ArgoCD / Flux for declarative K8s deployments.
- IaC: Terraform for cloud infra, Helm/Kustomize for application manifests, and policy enforcement (OPA/Gatekeeper).
- Model deployment: CI pipelines that validate and canary model updates, with rollback on metrics degradation.

### 9. Interoperability & APIs
- API Gateway: Kong (or AWS API Gateway) for authentication, rate limiting and global routing of HTTP/REST and FHIR endpoints.
- Standards: FHIR for EHR integration, DICOMweb for imaging, HL7 v2 for legacy EMR integrations.

### 10. Resilience, DR and operational notes
- Backup & DR: nightly DB backups, periodic Iceberg snapshots, cross-region object storage replication for disaster recovery.
- Graceful degradation: if cloud ML services are unavailable, fallback to cached rules-based validators to keep critical paths running.
- Cost control: autoscaling, spot instances for batch ML jobs, and lifecycle tiering for archival data.

## Example sequence (simplified)
1. Device → Edge Adapter → anonymize → publish order.received to NATS
2. KEDA scales Ops Conductor workers based on JetStream backlog
3. Ops Conductor routes order → emits order.routed
4. Diagnostic Analyst consumes image.store → runs inference → emits result.prelim
5. Result service persists final result in Postgres, emits result.final → downstream billing & notification services consume

---

This streamlined architecture document prioritizes the event-driven microservices model, KEDA autoscaling on Kubernetes, edge privacy controls, robust observability, and clear data separation for clinical vs analytic workloads.

## Cross-document alignment

Summary of key alignments discovered in other docs (AUTOXPERT 200, PRD, TDD, Features, Billing SOP, WhatMakesLIMS):

- ASTM / Analyzer integration: `AUTOXPERT 200 LIS Integration` provides concrete ASTM handshake, tables (`patient_labs`, `lab_orders`, `lab_results`, `astm_frame_log`) and retry/checksum rules — Architecture should reference `astm_frame_log` as part of the audit pipeline and include an adapter tier for serial/TCP analyzer transports.
- Billing & RCM: `billing-sop.md` requires events and fields to support claims (patient/payer mappings, CPT/ICD linkage, prior-auth). Emit structured billing events (claim.prepare, claim.submitted, remit.received) from the event bus and ensure RCM agents subscribe with guaranteed delivery.
- Vector/RAG & Archival: `Features.md` and the TDD specify Milvus (or Pinecone/pgvector), deterministic embedding pipelines, and Iceberg-based lakehouse archiving. Ensure indexing workers and retention/lifecycle rules are part of the data strategy.
- Agent behaviors & safety agents: PRD/TDD enumerate core agents (Ops Conductor, Diagnostic Analyst, Inventory Custodian, Patient Concierge) and safety agents (delta checks, Hyponatremia Watchdog). These map directly to the Agentic Mesh section and require explicit SLOs and audit logging per agent decision.
- Edge requirements and consent: multiple docs mandate edge anonymization, node-level consent checks, and that PHI never leaves edge nodes unencrypted for secondary use (RAG/training) without explicit consent.



## Mermaid architecture diagram

```mermaid
graph TB
    %% Direction: Top to Bottom for clearer hierarchical view
    
    subgraph EdgeSite ["🏥 Edge Site (Clinical Environment)"]
        direction TB
        EMR["Analyzer / EMR"]
        ADAPT["Edge Adapter / Anonymizer"]
        EMR --> ADAPT
    end

    subgraph CloudPlane ["☁️ Cloud Control Plane (Kubernetes Orchestrated)"]
        
        subgraph Messaging ["📡 Event & Scaling"]
            EB{{"NATS JetStream (Event Bus)"}}
            KD[[KEDA Auto-Scalers]]
        end

        subgraph Agents ["🤖 Agentic Mesh (Specialist Swarm)"]
            direction LR
            AC[Ops Conductor]
            DA[Diagnostic Analyst]
            IC[Inventory Custodian]
            PC[Patient Concierge]
        end

        subgraph Services ["⚙️ Core Business Services"]
            RS[Result Service]
            BI[Billing / RCM]
            API[API Gateway]
        end

        subgraph Stores ["🗄️ Storage & Vector Indexes"]
            PG[(Postgres - RDBMS)]
            RD[(Redis - Cache)]
            MV[(Milvus - Vector DB)]
            OBJ[(Cloudflare R2 - DICOM)]
            LB[(Iceberg Lakehouse)]
            AFL[(ASTM Frame Log)]
        end

        subgraph Obs ["🛡️ Security & Observability"]
            PROM[Prometheus + Grafana]
            JAE[OpenTelemetry + Jaeger]
            KEY[Keycloak / mTLS]
        end
    end

    %% Connectivity
    ADAPT -->|mTLS / Secure Publish| EB
    EB -.->|Triggers| KD
    KD --> Agents
    EB --> Agents
    
    Agents -->|Query/Search| MV
    Agents -->|State Management| RD
    Agents -->|Clinical Logic| RS
    
    RS --> PG
    RS --> OBJ
    RS --> AFL
    
    OBJ -->|Schema Evolution| LB
    BI --> PG
    
    %% Observability links
    EB ---> PROM
    Agents ---> JAE
    Services --- KEY

```


