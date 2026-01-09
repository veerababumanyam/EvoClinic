# CDSCO Medical Device Compliance

## Overview

This document defines EvoClinic LIMS compliance with Central Drugs Standard Control Organisation (CDSCO) requirements under the Medical Device Rules 2017, applicable to laboratory information management systems as medical device software.

**Requirement Reference:** 36.1-36.5

## Medical Device Classification

### Software as Medical Device (SaMD)

#### CDSCO Classification Framework
| Class | Risk Level | Examples | Regulatory Path |
|-------|------------|----------|-----------------|
| Class A | Low | General wellness apps | Self-declaration |
| Class B | Low-Moderate | LIMS, diagnostic aids | Registration |
| Class C | Moderate-High | AI diagnostic software | Conformity assessment |
| Class D | High | Life-critical software | Full technical review |

### EvoClinic Classification
```
EvoClinic LIMS Classification Analysis:

┌─────────────────────────────────────────────────────────────────────────┐
│  INTENDED USE: Laboratory Information Management                         │
│  - Sample tracking and workflow management                              │
│  - Result recording and reporting                                       │
│  - Quality control management                                           │
│  - Instrument interfacing                                               │
└─────────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────────┐
│  CLASSIFICATION: Class B Medical Device Software                         │
│  - Provides information for diagnosis (not direct diagnosis)            │
│  - Does not directly control medical devices                            │
│  - Supports clinical decision-making                                    │
└─────────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────────┐
│  AI/ML COMPONENTS: May elevate to Class C                               │
│  - AI triage features                                                   │
│  - Predictive analytics                                                 │
│  - Auto-validation algorithms                                           │
└─────────────────────────────────────────────────────────────────────────┘
```

## Device Registration Requirements

### Registration Process
```
CDSCO Registration Workflow:

┌─────────────────┐
│  Prepare        │
│  Documentation  │
└─────────────────┘
         │
         ▼
┌─────────────────┐
│  Apply on       │
│  SUGAM Portal   │
└─────────────────┘
         │
         ▼
┌─────────────────┐
│  Document       │
│  Review         │
└─────────────────┘
         │
         ▼
┌─────────────────┐
│  Technical      │
│  Evaluation     │
└─────────────────┘
         │
         ▼
┌─────────────────┐
│  Registration   │
│  Certificate    │
└─────────────────┘
         │
         ▼
┌─────────────────┐
│  Validity:      │
│  5 Years        │
└─────────────────┘
```

### Required Documentation
| Document | Description |
|----------|-------------|
| Form MD-14 | Application for registration |
| Device Master File | Technical documentation |
| Risk Analysis | ISO 14971 compliant |
| Software Documentation | IEC 62304 compliant |
| Clinical Evidence | Performance data |
| QMS Certificate | ISO 13485 |
| Declaration of Conformity | Manufacturer declaration |
| Labeling | As per MDR 2017 |

### EvoClinic Registration Tracking
- Registration number management
- Validity period tracking
- Renewal reminders (6 months advance)
- Document version control
- Regulatory submission history

## Integrated Analyzer Registration

### Analyzer Device Tracking
```
┌─────────────────────────────────────────────────────────────────────────┐
│                    ANALYZER REGISTRATION DATABASE                        │
├─────────────────────────────────────────────────────────────────────────┤
│  Analyzer ID    │ Model        │ CDSCO Reg No  │ Valid Until │ Status  │
├─────────────────┼──────────────┼───────────────┼─────────────┼─────────┤
│  CHEM-001       │ Beckman AU   │ MD/2024/001   │ 2029-03-15  │ Active  │
│  HEMA-001       │ Sysmex XN    │ MD/2024/002   │ 2029-03-15  │ Active  │
│  IMMU-001       │ Roche Cobas  │ MD/2024/003   │ 2028-12-01  │ Active  │
│  COAG-001       │ Stago STA-R  │ MD/2023/045   │ 2028-06-30  │ Renewal │
└─────────────────────────────────────────────────────────────────────────┘
```

### Registration Compliance Features
- Automatic expiry alerts
- Renewal workflow initiation
- Document repository per device
- Audit trail for changes
- Compliance dashboard

## Change Control Procedures

### CDSCO Change Notification Requirements

#### Change Categories
| Category | Description | Notification |
|----------|-------------|--------------|
| Major | Affects safety/performance | Prior approval required |
| Moderate | Significant but not safety-critical | Notification within 30 days |
| Minor | Administrative/editorial | Annual summary |

### Change Types Requiring Notification
```
Major Changes (Prior Approval):
├── Intended use modification
├── New clinical indication
├── Algorithm changes affecting diagnosis
├── Safety-critical bug fixes
└── New AI/ML model deployment

Moderate Changes (30-day Notification):
├── User interface changes
├── New report formats
├── Integration with new analyzers
├── Performance improvements
└── Non-critical bug fixes

Minor Changes (Annual Summary):
├── Documentation updates
├── Cosmetic UI changes
├── Internal code refactoring
└── Administrative updates
```

### EvoClinic Change Control Workflow
```
Change Request
       │
       ▼
┌─────────────────────────┐
│  Impact Assessment      │
│  - Safety impact        │
│  - Performance impact   │
│  - Regulatory impact    │
└─────────────────────────┘
       │
       ▼
┌─────────────────────────┐
│  Classification         │
│  Major/Moderate/Minor   │
└─────────────────────────┘
       │
   ┌───┴───────────────────────┐
   │           │               │
Major      Moderate         Minor
   │           │               │
   ▼           ▼               ▼
Prior      30-day          Annual
Approval   Notification    Summary
   │           │               │
   ▼           ▼               ▼
┌─────────────────────────────────┐
│  Implementation with            │
│  Documentation Update           │
└─────────────────────────────────┘
```

## Quality Management System

### ISO 13485 Alignment

#### QMS Requirements for Medical Device Software
| Clause | Requirement | EvoClinic Implementation |
|--------|-------------|--------------------------|
| 4.1 | QMS Documentation | Quality Manual, SOPs |
| 4.2 | Document Control | Version-controlled docs |
| 5.1 | Management Commitment | Quality policy, reviews |
| 6.1 | Resource Management | Training, infrastructure |
| 7.1 | Product Realization | Development lifecycle |
| 7.3 | Design Control | IEC 62304 compliance |
| 7.5 | Production Control | Release management |
| 8.2 | Monitoring | Performance metrics |
| 8.3 | Nonconformity Control | CAPA system |

### Software Development Lifecycle (IEC 62304)

```
Software Development Process:

┌─────────────────┐
│  Requirements   │──── User needs, regulatory requirements
└─────────────────┘
         │
         ▼
┌─────────────────┐
│  Architecture   │──── System design, safety classification
└─────────────────┘
         │
         ▼
┌─────────────────┐
│  Detailed       │──── Module design, interfaces
│  Design         │
└─────────────────┘
         │
         ▼
┌─────────────────┐
│  Implementation │──── Coding, unit testing
└─────────────────┘
         │
         ▼
┌─────────────────┐
│  Integration    │──── System testing, validation
│  Testing        │
└─────────────────┘
         │
         ▼
┌─────────────────┐
│  Release        │──── Deployment, documentation
└─────────────────┘
         │
         ▼
┌─────────────────┐
│  Maintenance    │──── Updates, patches, monitoring
└─────────────────┘
```

### Risk Management (ISO 14971)

#### Risk Analysis Process
```
Hazard Identification
       │
       ▼
┌─────────────────────────┐
│  Risk Estimation        │
│  Severity × Probability │
└─────────────────────────┘
       │
       ▼
┌─────────────────────────┐
│  Risk Evaluation        │
│  Acceptable/Unacceptable│
└─────────────────────────┘
       │
       ▼
┌─────────────────────────┐
│  Risk Control           │
│  - Inherent safety      │
│  - Protective measures  │
│  - Information          │
└─────────────────────────┘
       │
       ▼
┌─────────────────────────┐
│  Residual Risk          │
│  Evaluation             │
└─────────────────────────┘
```

#### Software Hazards Addressed
| Hazard | Severity | Mitigation |
|--------|----------|------------|
| Incorrect result display | High | Validation, checksums |
| Patient misidentification | High | Two-identifier verification |
| Data loss | High | Backup, redundancy |
| Unauthorized access | Medium | Authentication, RBAC |
| System unavailability | Medium | HA architecture |
| Delayed results | Medium | TAT monitoring, alerts |

## Adverse Event Reporting

### Medical Device Adverse Event (MDAE) Reporting

#### Reportable Events
- Death or serious injury
- Malfunction that could cause harm
- Near-miss events with potential for harm

#### Reporting Timeline
| Event Type | Timeline |
|------------|----------|
| Death | Within 10 days |
| Serious injury | Within 10 days |
| Malfunction | Within 30 days |

### MDAE Reporting Workflow
```
Adverse Event Detection
       │
       ▼
┌─────────────────────────┐
│  Initial Assessment     │
│  - Event description    │
│  - Patient impact       │
│  - Device involvement   │
└─────────────────────────┘
       │
       ▼
┌─────────────────────────┐
│  Reportability          │
│  Determination          │
└─────────────────────────┘
       │
   ┌───┴───────────────┐
   │                   │
Reportable        Not Reportable
   │                   │
   ▼                   ▼
┌─────────────────┐   Document
│ CDSCO MDAE      │   Internally
│ Form Submission │
└─────────────────┘
       │
       ▼
┌─────────────────┐
│ Investigation   │
│ & CAPA          │
└─────────────────┘
       │
       ▼
┌─────────────────┐
│ Follow-up       │
│ Report          │
└─────────────────┘
```

### EvoClinic MDAE Features
- Incident reporting module
- Automatic severity classification
- CDSCO form generation
- Investigation tracking
- CAPA linkage
- Regulatory submission log

## Labeling Requirements

### Software Labeling (MDR 2017)
| Element | Requirement |
|----------|-------------|
| Product Name | EvoClinic LIMS |
| Manufacturer | Company name and address |
| Registration Number | CDSCO registration number |
| Intended Use | Clear statement of purpose |
| Warnings | Safety-related warnings |
| Version | Software version number |
| Instructions | User manual reference |

### Electronic Labeling
- About screen with regulatory information
- Help documentation with intended use
- Version information accessible
- Manufacturer contact details

## Post-Market Surveillance

### PMS Requirements
- Customer feedback collection
- Complaint handling
- Performance monitoring
- Periodic safety update reports

### EvoClinic PMS Features
```
Post-Market Surveillance System:

┌─────────────────────────────────────────────────────────────────────────┐
│                         PMS DATA SOURCES                                │
├─────────────────────────────────────────────────────────────────────────┤
│  Customer      │  Complaint    │  Performance  │  Literature  │ CDSCO  │
│  Feedback      │  Reports      │  Metrics      │  Review      │ Alerts │
└────────┬───────┴───────┬───────┴───────┬───────┴───────┬──────┴────┬───┘
         │               │               │               │           │
         └───────────────┴───────────────┴───────────────┴───────────┘
                                         │
                                         ▼
                              ┌─────────────────────┐
                              │  PMS Analysis       │
                              │  - Trend detection  │
                              │  - Risk assessment  │
                              │  - Action planning  │
                              └─────────────────────┘
                                         │
                                         ▼
                              ┌─────────────────────┐
                              │  Periodic Reports   │
                              │  - PSUR             │
                              │  - Trend reports    │
                              └─────────────────────┘
```

## Compliance Dashboard

### CDSCO Compliance Monitoring
| Metric | Target | Frequency |
|--------|--------|-----------|
| Registration validity | >6 months remaining | Monthly |
| Change notifications | 100% on time | Per change |
| MDAE reports | 100% within timeline | Per event |
| PMS reviews | Quarterly | Quarterly |
| QMS audits | Annual | Annual |

## References

- Medical Device Rules 2017 (India)
- CDSCO Guidance on Software as Medical Device
- ISO 13485:2016 - Medical devices QMS
- IEC 62304:2006 - Medical device software lifecycle
- ISO 14971:2019 - Medical devices risk management
- CDSCO SUGAM Portal Guidelines
