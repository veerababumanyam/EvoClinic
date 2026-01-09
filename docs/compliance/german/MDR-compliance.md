# EU MDR Compliance for German Market (Optional)

## Overview

This document defines EvoClinic LIMS optional compliance with EU Medical Device Regulation (MDR) 2017/745 requirements, with specific focus on German market implementation.

**Requirement Reference:** 44.1-44.5
**Activation:** German compliance features must be enabled in system configuration

## MDR Classification

### Software as Medical Device Classification

#### Classification Rules (Annex VIII)
```
MDR Software Classification:

┌─────────────────────────────────────────────────────────────────────────┐
│                    CLASSIFICATION DECISION TREE                         │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  Rule 11 - Software Classification:                                     │
│                                                                         │
│  Software intended to provide information for:                          │
│  ├── Diagnosis or treatment decisions                                  │
│  │   ├── Death or irreversible deterioration → Class III               │
│  │   ├── Serious deterioration (not death) → Class IIb                 │
│  │   └── Other situations → Class IIa                                  │
│  │                                                                      │
│  └── Monitoring physiological processes                                │
│      ├── Vital parameters (variation = danger) → Class IIb             │
│      └── Other parameters → Class IIa                                  │
│                                                                         │
│  All other software → Class I                                          │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### EvoClinic Classification
| Component | Classification | Rationale |
|-----------|---------------|-----------|
| Core LIMS | Class IIa | Provides diagnostic information |
| AI Triage | Class IIb | Influences treatment decisions |
| Auto-validation | Class IIa | Supports diagnostic workflow |
| Patient Portal | Class I | Information display only |

## Quality Management System

### MDR Annex IX Requirements

#### QMS Elements
```
MDR QMS Structure:

┌─────────────────────────────────────────────────────────────────────────┐
│                    QUALITY MANAGEMENT SYSTEM                            │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  Management Responsibility:                                             │
│  ├── Quality policy and objectives                                     │
│  ├── Management review                                                 │
│  ├── Resource allocation                                               │
│  └── Regulatory compliance commitment                                  │
│                                                                         │
│  Design and Development:                                                │
│  ├── Design planning                                                   │
│  ├── Design inputs and outputs                                         │
│  ├── Design verification and validation                                │
│  ├── Design transfer                                                   │
│  └── Design changes                                                    │
│                                                                         │
│  Production and Service:                                                │
│  ├── Production planning                                               │
│  ├── Process validation                                                │
│  ├── Identification and traceability                                   │
│  └── Servicing activities                                              │
│                                                                         │
│  Measurement and Improvement:                                           │
│  ├── Monitoring and measurement                                        │
│  ├── Nonconformity control                                             │
│  ├── CAPA                                                              │
│  └── Internal audits                                                   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### ISO 13485 Alignment
| MDR Requirement | ISO 13485 Clause |
|-----------------|------------------|
| QMS documentation | 4.2 |
| Management responsibility | 5 |
| Resource management | 6 |
| Product realization | 7 |
| Measurement, analysis | 8 |

## Technical Documentation

### Technical File Requirements (Annex II)

#### Documentation Structure
```
Technical Documentation:

┌─────────────────────────────────────────────────────────────────────────┐
│                    TECHNICAL FILE CONTENTS                              │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  1. Device Description and Specification                                │
│     ├── Product name and identification                                │
│     ├── Intended purpose and users                                     │
│     ├── Indications and contraindications                              │
│     ├── Principles of operation                                        │
│     └── Software specifications                                        │
│                                                                         │
│  2. Design and Manufacturing Information                                │
│     ├── Design stages and outputs                                      │
│     ├── Manufacturing processes                                        │
│     ├── Suppliers and subcontractors                                   │
│     └── Quality control procedures                                     │
│                                                                         │
│  3. General Safety and Performance Requirements                         │
│     ├── GSPR checklist                                                 │
│     ├── Standards applied                                              │
│     └── Compliance evidence                                            │
│                                                                         │
│  4. Benefit-Risk Analysis                                               │
│     ├── Risk management file (ISO 14971)                               │
│     ├── Clinical benefit assessment                                    │
│     └── Benefit-risk determination                                     │
│                                                                         │
│  5. Product Verification and Validation                                 │
│     ├── Verification test reports                                      │
│     ├── Validation test reports                                        │
│     └── Software validation (IEC 62304)                                │
│                                                                         │
│  6. Clinical Evaluation                                                 │
│     ├── Clinical evaluation plan                                       │
│     ├── Clinical evaluation report                                     │
│     └── PMCF plan                                                      │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### Software Documentation (IEC 62304)
| Document | Content |
|----------|---------|
| Software Development Plan | Lifecycle model, activities, deliverables |
| Software Requirements | Functional and non-functional requirements |
| Software Architecture | System design, interfaces |
| Software Detailed Design | Module specifications |
| Software Unit Verification | Unit test results |
| Software Integration Testing | Integration test results |
| Software System Testing | System test results |
| Software Release | Release notes, known issues |

## Clinical Evaluation

### Clinical Evaluation Report (CER)

#### CER Structure
```
Clinical Evaluation Process:

┌─────────────────────────────────────────────────────────────────────────┐
│                    CLINICAL EVALUATION                                  │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  Stage 1: Scope Definition                                              │
│  ├── Device description                                                │
│  ├── Intended purpose                                                  │
│  ├── Claims to be supported                                            │
│  └── Clinical context                                                  │
│                                                                         │
│  Stage 2: Data Identification                                           │
│  ├── Literature search                                                 │
│  ├── Clinical investigation data                                       │
│  ├── Post-market data                                                  │
│  └── Equivalent device data                                            │
│                                                                         │
│  Stage 3: Data Appraisal                                                │
│  ├── Relevance assessment                                              │
│  ├── Quality assessment                                                │
│  └── Weighting of evidence                                             │
│                                                                         │
│  Stage 4: Data Analysis                                                 │
│  ├── Safety analysis                                                   │
│  ├── Performance analysis                                              │
│  └── Benefit-risk analysis                                             │
│                                                                         │
│  Stage 5: Conclusions                                                   │
│  ├── Conformity with GSPR                                              │
│  ├── Acceptability of benefit-risk                                     │
│  └── Identification of gaps                                            │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### MEDDEV 2.7/1 Rev 4 Compliance
- Literature search methodology
- Equivalence demonstration (if applicable)
- State of the art analysis
- Clinical data appraisal
- Benefit-risk determination

## Risk Management

### ISO 14971 Implementation

#### Risk Management Process
```
Risk Management:

┌─────────────────────────────────────────────────────────────────────────┐
│                    RISK MANAGEMENT PROCESS                              │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  Risk Analysis:                                                         │
│  ├── Intended use and misuse identification                            │
│  ├── Hazard identification                                             │
│  ├── Risk estimation (severity × probability)                          │
│  └── Risk evaluation against criteria                                  │
│                                                                         │
│  Risk Control:                                                          │
│  ├── Inherent safety by design                                         │
│  ├── Protective measures in device                                     │
│  ├── Information for safety                                            │
│  └── Verification of effectiveness                                     │
│                                                                         │
│  Residual Risk:                                                         │
│  ├── Overall residual risk evaluation                                  │
│  ├── Benefit-risk analysis                                             │
│  └── Acceptability determination                                       │
│                                                                         │
│  Production and Post-Production:                                        │
│  ├── Information collection                                            │
│  ├── Risk management file update                                       │
│  └── New hazard identification                                         │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### Software-Specific Hazards
| Hazard Category | Examples |
|-----------------|----------|
| Incorrect output | Wrong result display, calculation errors |
| Delayed output | TAT exceeded, critical value delay |
| Missing output | Lost results, incomplete reports |
| Unauthorized access | Data breach, privacy violation |
| System failure | Downtime, data loss |

## Post-Market Surveillance

### PMS System Requirements

#### PMS Activities
```
Post-Market Surveillance:

┌─────────────────────────────────────────────────────────────────────────┐
│                    PMS SYSTEM                                           │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  Data Sources:                                                          │
│  ├── Customer feedback and complaints                                  │
│  ├── Vigilance reports                                                 │
│  ├── Literature monitoring                                             │
│  ├── Regulatory authority communications                               │
│  └── Field safety corrective actions (competitors)                     │
│                                                                         │
│  Analysis:                                                              │
│  ├── Trend analysis                                                    │
│  ├── Signal detection                                                  │
│  ├── Risk reassessment                                                 │
│  └── Benefit-risk update                                               │
│                                                                         │
│  Outputs:                                                               │
│  ├── PMS report (Class I) / PSUR (Class IIa+)                         │
│  ├── Clinical evaluation update                                        │
│  ├── Risk management update                                            │
│  └── FSCA if required                                                  │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### PSUR Requirements (Class IIa and above)
| Element | Frequency |
|---------|-----------|
| PSUR submission | Every 2 years (Class IIa) |
| Clinical evaluation update | Continuous |
| Risk management update | As needed |
| Notified body review | Per PSUR cycle |

### Vigilance Reporting
| Event Type | Timeline |
|------------|----------|
| Serious incident | 15 days (2 days if death/serious) |
| Trend report | As soon as causal relationship established |
| FSCA | Without delay |

## Notified Body Engagement

### German Notified Bodies
| Notified Body | ID Number |
|---------------|-----------|
| TÜV SÜD | 0123 |
| TÜV Rheinland | 0197 |
| DEKRA | 0124 |
| TÜV NORD | 0044 |
| BSI | 2797 |

### Audit Preparation
```
Notified Body Audit Checklist:

┌─────────────────────────────────────────────────────────────────────────┐
│                    AUDIT PREPARATION                                    │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  QMS Documentation:                                                     │
│  □ Quality manual current                                              │
│  □ Procedures documented and implemented                               │
│  □ Records available and organized                                     │
│  □ Management review conducted                                         │
│                                                                         │
│  Technical Documentation:                                               │
│  □ Technical file complete                                             │
│  □ Risk management file current                                        │
│  □ Clinical evaluation report updated                                  │
│  □ Software documentation complete                                     │
│                                                                         │
│  Post-Market:                                                           │
│  □ PMS system operational                                              │
│  □ PSUR submitted (if applicable)                                      │
│  □ Vigilance reports filed                                             │
│  □ CAPA system effective                                               │
│                                                                         │
│  Regulatory:                                                            │
│  □ EU Declaration of Conformity current                                │
│  □ UDI registration complete                                           │
│  □ EUDAMED registration (when required)                                │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

## Compliance Monitoring

### MDR Compliance Dashboard
```
┌─────────────────────────────────────────────────────────────────────────┐
│                    MDR COMPLIANCE STATUS                                │
│                    (German Compliance Enabled)                          │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  CE Marking                          Technical Documentation            │
│  ┌─────────────────────┐            ┌─────────────────────┐            │
│  │ Status: Valid       │            │ Complete: 95%       │            │
│  │ Class: IIa          │            │ Review Due: 2       │            │
│  │ NB: TÜV SÜD         │            │ Last Update: 30d    │            │
│  └─────────────────────┘            └─────────────────────┘            │
│                                                                         │
│  Clinical Evaluation                 Post-Market                        │
│  ┌─────────────────────┐            ┌─────────────────────┐            │
│  │ CER: Current        │            │ PSUR Due: 180d      │            │
│  │ PMCF: Active        │            │ Incidents: 0        │            │
│  │ Literature: Monthly │            │ Complaints: 3       │            │
│  └─────────────────────┘            └─────────────────────┘            │
│                                                                         │
│  Next NB Audit: 2024-09-15                                             │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

## References

- EU MDR 2017/745
- MDCG Guidance Documents
- ISO 13485:2016
- ISO 14971:2019
- IEC 62304:2006+A1:2015
- MEDDEV 2.7/1 Rev 4
- German Medical Devices Implementation Act (MPDG)
