# NABL ISO 15189:2022 Compliance Guide

## Overview

This document defines EvoClinic LIMS compliance requirements for National Accreditation Board for Testing and Calibration Laboratories (NABL) accreditation under ISO 15189:2022 - Medical Laboratories: Requirements for Quality and Competence.

**Requirement Reference:** 33.1-33.5

## Accreditation Scope

### Applicable Laboratory Types
- Clinical Biochemistry
- Clinical Pathology / Hematology
- Microbiology and Serology
- Histopathology and Cytology
- Molecular Diagnostics / Genetics
- Radiology and Imaging (where applicable)

### NABL Recognition
- NABL is a signatory to ILAC MRA (International Laboratory Accreditation Cooperation Mutual Recognition Arrangement)
- NABL accreditation is recognized by CDSCO for regulatory compliance
- Accreditation validity: 2 years with annual surveillance

## Document Control Requirements

### Version Control System
```
Document Lifecycle:
┌─────────────┐    ┌─────────────┐    ┌─────────────┐    ┌─────────────┐
│   Draft     │───▶│   Review    │───▶│  Approved   │───▶│  Released   │
└─────────────┘    └─────────────┘    └─────────────┘    └─────────────┘
                          │                                      │
                          ▼                                      ▼
                   ┌─────────────┐                        ┌─────────────┐
                   │  Rejected   │                        │  Obsolete   │
                   └─────────────┘                        └─────────────┘
```

### Mandatory Document Fields
| Field | Description | NABL Clause |
|-------|-------------|-------------|
| Document ID | Unique identifier | 8.3.2.1 |
| Version Number | Sequential version | 8.3.2.1 |
| Effective Date | Date of implementation | 8.3.2.1 |
| Review Date | Next review due date | 8.3.2.1 |
| Author | Document creator | 8.3.2.1 |
| Reviewer | Technical reviewer | 8.3.2.1 |
| Approver | Authorized signatory | 8.3.2.1 |
| Distribution List | Controlled copy holders | 8.3.2.2 |

### EvoClinic Implementation
- Automated version tracking with audit trail
- Electronic approval workflows with digital signatures
- Controlled distribution via role-based access
- Automatic obsolete document archival
- Change history with reason documentation

## Quality Management System Requirements

### QMS Structure (ISO 15189:2022 Clause 8)

```
Quality Management System
├── Quality Manual
│   ├── Quality Policy
│   ├── Quality Objectives
│   └── Scope of Accreditation
├── Standard Operating Procedures (SOPs)
│   ├── Pre-analytical SOPs
│   ├── Analytical SOPs
│   └── Post-analytical SOPs
├── Work Instructions
├── Forms and Templates
└── Records
    ├── Quality Records
    ├── Technical Records
    └── Administrative Records
```

### Quality Objectives Tracking
EvoClinic tracks NABL-mandated quality indicators:
- Sample rejection rate (target: <2%)
- Turnaround time compliance (target: >95%)
- Critical value notification time (target: <30 minutes)
- Proficiency testing performance (target: 100% acceptable)
- Customer complaint resolution time (target: <7 days)
- Internal audit finding closure rate (target: 100% within timeline)

## Test Result Recording Requirements

### Mandatory Result Fields (Clause 7.3)
| Field | Description | Capture Method |
|-------|-------------|----------------|
| Patient ID | Unique patient identifier | Auto-generated |
| Sample ID | Unique sample identifier | Barcode scan |
| Sample Type | Specimen type | Selection list |
| Sample Condition | Acceptability status | Checklist |
| Collection Date/Time | When sample was collected | Date-time picker |
| Receipt Date/Time | When sample was received | Auto-timestamp |
| Analyst ID | Performing technician | Login credentials |
| Equipment ID | Analyzer/instrument used | Auto-captured |
| Reagent Lot | Reagent batch number | Barcode scan |
| Environmental Conditions | Temperature, humidity | IoT sensors |
| Test Method | SOP reference | Auto-linked |
| Result Value | Measured value | Instrument interface |
| Units | Measurement units | Auto-populated |
| Reference Range | Normal range | Auto-populated |
| Flags | Abnormal indicators | Auto-calculated |

### Traceability Chain
```
Sample Collection ──▶ Transport ──▶ Receipt ──▶ Processing ──▶ Analysis ──▶ Validation ──▶ Reporting
      │                  │            │            │              │             │              │
      ▼                  ▼            ▼            ▼              ▼             ▼              ▼
  Collector ID      Courier ID    Receiver ID  Tech ID      Analyst ID   Validator ID   Signatory ID
  Location          Chain of      Condition    Aliquot      Equipment    QC Status      Report ID
  Date/Time         Custody       Check        Tracking     Calibration  Delta Check    Delivery
```

## Report Format Requirements

### NABL-Compliant Report Elements (Clause 7.4)

#### Header Section
- Laboratory name and address
- NABL accreditation number and symbol
- Scope of accreditation statement
- Report unique identifier
- Page numbering (Page X of Y)

#### Patient Information
- Patient name and unique identifier
- Age, gender, date of birth
- Referring physician name and contact
- Clinical information (if provided)

#### Sample Information
- Sample type and collection site
- Collection date and time
- Receipt date and time
- Sample condition on receipt

#### Result Section
- Test name and method
- Result value with units
- Reference range (age/gender specific)
- Interpretive comments
- Measurement uncertainty (where applicable)

#### Footer Section
- Analyst name and signature
- Validation date and time
- Authorized signatory with qualifications
- Report generation timestamp
- Disclaimer statements

### Measurement Uncertainty Reporting
For quantitative tests, NABL requires:
- Uncertainty estimation methodology documented
- Uncertainty values available on request
- Critical results include uncertainty where clinically relevant

```
Example Format:
Glucose (Fasting): 126 mg/dL ± 5.2 mg/dL (k=2, 95% confidence)
Reference Range: 70-100 mg/dL
```

## Internal Quality Control Requirements

### IQC Frequency (Clause 7.2.6)
| Test Category | Minimum Frequency | EvoClinic Implementation |
|---------------|-------------------|--------------------------|
| Clinical Chemistry | Each run/shift | Per batch + every 8 hours |
| Hematology | Each run/shift | Per batch + every 8 hours |
| Coagulation | Each run | Per batch |
| Immunoassay | Each run | Per batch |
| Microbiology | Per batch | Per batch + weekly |
| Molecular | Per run | Per run |

### Westgard Rules Implementation
EvoClinic implements multi-rule QC evaluation:
- 1:2s - Warning rule
- 1:3s - Rejection rule
- 2:2s - Rejection rule (systematic error)
- R:4s - Rejection rule (random error)
- 4:1s - Rejection rule (systematic error)
- 10x - Rejection rule (bias)

### QC Documentation
- Levey-Jennings charts with control limits
- QC lot information and target values
- Out-of-control actions and corrective measures
- Monthly QC summary reports

## External Quality Assessment (EQA/PT)

### EQAS Participation Requirements
- Mandatory participation in NABL-recognized EQA schemes
- Minimum 2 cycles per year per parameter
- All accredited parameters must be covered

### Supported EQA Providers
- EQAS (CMC Vellore)
- AIIMS EQAS
- BIORAD EQAS
- CAP Proficiency Testing
- RIQAS

### EQA Performance Tracking
```
EQA Evaluation Workflow:
┌─────────────┐    ┌─────────────┐    ┌─────────────┐    ┌─────────────┐
│  Receive    │───▶│  Analyze    │───▶│  Submit     │───▶│  Evaluate   │
│  Sample     │    │  Sample     │    │  Results    │    │  Report     │
└─────────────┘    └─────────────┘    └─────────────┘    └─────────────┘
                                                                │
                                              ┌─────────────────┴─────────────────┐
                                              ▼                                   ▼
                                       ┌─────────────┐                     ┌─────────────┐
                                       │ Acceptable  │                     │Unacceptable │
                                       │   Close     │                     │   CAPA      │
                                       └─────────────┘                     └─────────────┘
```

### Performance Criteria
- Acceptable: Within ±2 SD or peer group consensus
- Unacceptable: Requires root cause analysis and CAPA
- Persistent failures: May affect accreditation status

## Non-Conformance and CAPA Management

### Non-Conformance Categories
| Category | Examples | Response Time |
|----------|----------|---------------|
| Critical | Patient safety impact | Immediate |
| Major | Process deviation | 24 hours |
| Minor | Documentation gaps | 7 days |
| Observation | Improvement opportunity | 30 days |

### CAPA Workflow
```
NC Detection ──▶ Investigation ──▶ Root Cause ──▶ Corrective Action ──▶ Verification ──▶ Closure
      │               │                │                │                    │              │
      ▼               ▼                ▼                ▼                    ▼              ▼
  NC Report      Evidence         5-Why/Fishbone    Action Plan        Effectiveness    Sign-off
  NC Number      Collection       Analysis          Implementation     Check            Archive
```

### EvoClinic CAPA Features
- Automated NC detection from QC failures
- Root cause analysis templates (5-Why, Fishbone)
- Action assignment with due dates
- Escalation for overdue actions
- Effectiveness verification tracking
- Trend analysis for recurring issues

## Management Review Requirements

### Review Frequency
- Minimum annually (NABL requirement)
- Recommended quarterly for continuous improvement

### Mandatory Review Inputs
1. Follow-up from previous reviews
2. Quality objectives achievement
3. Internal audit results
4. External assessment results
5. EQA/PT performance
6. Customer feedback and complaints
7. Non-conformances and CAPA status
8. Process performance indicators
9. Risk assessment outcomes
10. Resource adequacy
11. Supplier performance
12. Improvement opportunities

### EvoClinic Management Review Dashboard
- Automated data aggregation from all modules
- Trend visualization for key indicators
- Comparison against targets
- Action item tracking from reviews
- Meeting minutes documentation

## Audit Readiness Features

### Pre-Assessment Checklist
EvoClinic generates NABL assessment readiness reports:
- Document control compliance status
- QC performance summary
- EQA participation and results
- CAPA closure status
- Training records completeness
- Equipment calibration status
- Competency assessment records

### Assessment Support
- Real-time document retrieval
- Audit trail generation
- Historical data access
- Report generation on demand
- Evidence compilation tools

## Compliance Monitoring

### Automated Compliance Checks
| Check | Frequency | Alert Threshold |
|-------|-----------|-----------------|
| Document review due | Daily | 30 days before due |
| QC performance | Real-time | Rule violation |
| EQA submission | Per cycle | 7 days before deadline |
| CAPA overdue | Daily | Past due date |
| Calibration due | Daily | 14 days before due |
| Training expiry | Weekly | 30 days before expiry |

### Compliance Dashboard
- Overall compliance score
- Module-wise compliance status
- Trend analysis
- Upcoming deadlines
- Action items

## References

- ISO 15189:2022 - Medical laboratories: Requirements for quality and competence
- NABL 112 - Specific Criteria for Accreditation of Medical Laboratories
- NABL 113 - Policy on Proficiency Testing
- NABL 120 - Guidelines for Classification of Non-Conformities
- ILAC-G26 - Guidance for the Implementation of a Medical Laboratory Accreditation System
