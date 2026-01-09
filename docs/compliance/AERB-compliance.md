# AERB Compliance for Diagnostic Radiology

## Overview

This document defines EvoClinic LIMS compliance with Atomic Energy Regulatory Board (AERB) requirements for diagnostic radiology, ensuring radiation safety in imaging services.

**Requirement Reference:** 40.1-40.5

## AERB Regulatory Framework

### Applicable Regulations
| Regulation | Scope |
|------------|-------|
| AERB Safety Code SC/MED-2 | Diagnostic X-ray equipment |
| AERB Safety Code SC/MED-3 | Nuclear medicine |
| AERB Safety Code SC/MED-4 | Radiotherapy (if applicable) |
| AERB Safety Directive 01/2016 | CT dose optimization |
| Atomic Energy (Radiation Protection) Rules, 2004 | General radiation protection |

### License Requirements
```
AERB Licensing Structure:

┌─────────────────────────────────────────────────────────────────────────┐
│                    AERB LICENSE CATEGORIES                              │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  Type A License                                                         │
│  ├── CT scanners                                                       │
│  ├── Interventional radiology                                          │
│  ├── Cardiac catheterization                                           │
│  └── Fluoroscopy units                                                 │
│                                                                         │
│  Type B License                                                         │
│  ├── General radiography                                               │
│  ├── Dental X-ray                                                      │
│  ├── Mammography                                                       │
│  └── Mobile X-ray                                                      │
│                                                                         │
│  Type C License                                                         │
│  ├── Bone densitometry                                                 │
│  └── Low-dose screening                                                │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

## Radiation Dose Recording

### Mandatory Dose Parameters

#### Radiography
| Parameter | Unit | Recording |
|-----------|------|-----------|
| kVp | kilovolt peak | Per exposure |
| mAs | milliampere-seconds | Per exposure |
| DAP | Gy·cm² | Per examination |
| ESD | mGy | Calculated |

#### CT Scanning
| Parameter | Unit | Recording |
|-----------|------|-----------|
| CTDIvol | mGy | Per series |
| DLP | mGy·cm | Per examination |
| Effective Dose | mSv | Calculated |
| Scan Length | cm | Per series |

#### Fluoroscopy
| Parameter | Unit | Recording |
|-----------|------|-----------|
| Fluoroscopy Time | minutes | Per procedure |
| DAP | Gy·cm² | Per procedure |
| Reference Air Kerma | mGy | Per procedure |
| Number of Images | count | Per procedure |

### Dose Recording Workflow
```
Imaging Procedure
         │
         ▼
┌─────────────────────────┐
│  Modality Sends DICOM   │
│  - Dose structured      │
│    report (RDSR)        │
│  - DICOM headers        │
└─────────────────────────┘
         │
         ▼
┌─────────────────────────┐
│  EvoClinic Extracts     │
│  - CTDIvol, DLP         │
│  - DAP, kVp, mAs        │
│  - Fluoroscopy time     │
└─────────────────────────┘
         │
         ▼
┌─────────────────────────┐
│  Store in Dose Registry │
│  - Patient ID           │
│  - Procedure type       │
│  - Body region          │
│  - Dose values          │
└─────────────────────────┘
         │
         ▼
┌─────────────────────────┐
│  Compare with DRL       │
│  - Alert if exceeded    │
│  - Log for analysis     │
└─────────────────────────┘
```

### EvoClinic Dose Tracking Features
- Automatic DICOM dose extraction
- RDSR parsing
- Patient cumulative dose tracking
- Procedure-specific dose recording
- Body region categorization
- Dose trending and analytics

## Diagnostic Reference Levels (DRL)

### AERB DRL Values

#### Radiography DRLs
| Examination | ESD (mGy) | DAP (Gy·cm²) |
|-------------|-----------|--------------|
| Chest PA | 0.3 | 0.12 |
| Chest Lateral | 1.0 | 0.4 |
| Abdomen AP | 4.0 | 2.5 |
| Lumbar Spine AP | 5.0 | 2.0 |
| Lumbar Spine Lateral | 12.0 | 4.0 |
| Pelvis AP | 4.0 | 2.5 |
| Skull AP | 3.0 | 1.0 |

#### CT DRLs
| Examination | CTDIvol (mGy) | DLP (mGy·cm) |
|-------------|---------------|--------------|
| Head Routine | 60 | 1000 |
| Chest Routine | 15 | 500 |
| Abdomen Routine | 20 | 700 |
| Abdomen-Pelvis | 20 | 900 |
| Lumbar Spine | 35 | 500 |
| CT Angiography | 25 | 800 |

### DRL Monitoring System
```
DRL Compliance Monitoring:

┌─────────────────────────────────────────────────────────────────────────┐
│                    DRL MONITORING DASHBOARD                             │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  Examination: CT Abdomen                                                │
│  DRL: CTDIvol 20 mGy, DLP 700 mGy·cm                                   │
│                                                                         │
│  Last 100 Examinations:                                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Median CTDIvol: 15.2 mGy  ✓ Below DRL                          │   │
│  │  Median DLP: 580 mGy·cm    ✓ Below DRL                          │   │
│  │  Exceeding DRL: 8%                                               │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  Trend (Last 12 months):                                                │
│  CTDIvol: ▼ 5% improvement                                             │
│  DLP: ▼ 8% improvement                                                 │
│                                                                         │
│  Alerts:                                                                │
│  ⚠ 3 examinations exceeded DRL by >50% this week                       │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### Dose Optimization Alerts
| Alert Level | Threshold | Action |
|-------------|-----------|--------|
| Warning | >DRL | Review protocol |
| Alert | >1.5× DRL | Immediate review |
| Critical | >2× DRL | Investigation required |

## Equipment Management

### AERB License Tracking
```
Equipment License Database:

┌─────────────────────────────────────────────────────────────────────────┐
│                    AERB LICENSE REGISTRY                                │
├─────────────────────────────────────────────────────────────────────────┤
│  Equipment   │ Type  │ AERB License │ Valid Until │ Status   │ Action  │
├──────────────┼───────┼──────────────┼─────────────┼──────────┼─────────┤
│  CT-001      │ CT    │ MH/CT/2024/1 │ 2026-03-15  │ Active   │ -       │
│  XR-001      │ X-ray │ MH/XR/2024/2 │ 2025-12-01  │ Active   │ -       │
│  XR-002      │ X-ray │ MH/XR/2023/5 │ 2025-06-30  │ Renewal  │ Apply   │
│  FL-001      │ Fluoro│ MH/FL/2024/3 │ 2026-01-15  │ Active   │ -       │
│  MM-001      │ Mammo │ MH/MM/2024/4 │ 2026-06-30  │ Active   │ -       │
└─────────────────────────────────────────────────────────────────────────┘
```

### QA Test Schedule
| Test | Frequency | Standard |
|------|-----------|----------|
| Output consistency | Daily | ±5% |
| kVp accuracy | Monthly | ±5% |
| Timer accuracy | Monthly | ±5% |
| Beam alignment | Monthly | ±2° |
| AEC performance | Monthly | ±15% |
| Image quality | Monthly | Baseline |
| Radiation survey | Annual | AERB limits |

### QA Documentation
```
QA Test Recording:

Test Performed
         │
         ▼
┌─────────────────────────┐
│  Record Test Results    │
│  - Equipment ID         │
│  - Test type            │
│  - Measured values      │
│  - Pass/Fail status     │
└─────────────────────────┘
         │
         ▼
┌─────────────────────────┐
│  Compare with Baseline  │
│  - Tolerance check      │
│  - Trend analysis       │
└─────────────────────────┘
         │
     ┌───┴───────────────┐
     │                   │
   Pass               Fail
     │                   │
     ▼                   ▼
┌─────────────┐   ┌─────────────┐
│ Log Result  │   │ Generate    │
│ Schedule    │   │ Work Order  │
│ Next Test   │   │ Restrict    │
└─────────────┘   │ Equipment   │
                  └─────────────┘
```

## Personnel Dose Monitoring

### TLD Badge Integration

#### Monitoring Requirements
| Personnel Category | Monitoring | Frequency |
|-------------------|------------|-----------|
| Radiologists | Mandatory | Monthly |
| Radiographers | Mandatory | Monthly |
| Nurses (Interventional) | Mandatory | Monthly |
| Cardiologists (Cath Lab) | Mandatory | Monthly |
| Support Staff | Risk-based | Quarterly |

### Dose Limits (AERB)
| Limit Type | Occupational | Public |
|------------|--------------|--------|
| Effective Dose | 20 mSv/year (avg 5 years) | 1 mSv/year |
| Equivalent Dose (Lens) | 20 mSv/year | 15 mSv/year |
| Equivalent Dose (Skin) | 500 mSv/year | 50 mSv/year |
| Equivalent Dose (Extremities) | 500 mSv/year | - |

### Personnel Dose Tracking
```
TLD Badge Workflow:

┌─────────────────────────────────────────────────────────────────────────┐
│                    PERSONNEL DOSE MONITORING                            │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  Badge Issue                                                            │
│  ├── Assign badge to personnel                                         │
│  ├── Record badge number                                               │
│  └── Issue date                                                        │
│                                                                         │
│  Badge Collection                                                       │
│  ├── Monthly collection                                                │
│  ├── Send to AERB-approved lab                                         │
│  └── Issue replacement badge                                           │
│                                                                         │
│  Dose Recording                                                         │
│  ├── Receive dose report from lab                                      │
│  ├── Enter in EvoClinic                                                │
│  ├── Compare with limits                                               │
│  └── Alert if approaching limit                                        │
│                                                                         │
│  Annual Review                                                          │
│  ├── Cumulative dose calculation                                       │
│  ├── Trend analysis                                                    │
│  └── AERB reporting                                                    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### Dose Alert Thresholds
| Level | Threshold | Action |
|-------|-----------|--------|
| Investigation | >6 mSv/quarter | Review work practices |
| Warning | >15 mSv/year | Restrict high-dose procedures |
| Limit | >20 mSv/year | Remove from radiation work |

### EvoClinic Personnel Dose Features
- TLD badge tracking
- Dose entry and history
- Cumulative dose calculation
- Limit monitoring with alerts
- ALARA reports
- AERB format exports

## Regulatory Reporting

### AERB Report Requirements

#### Annual Reports
| Report | Content | Due Date |
|--------|---------|----------|
| Personnel Dose Summary | All monitored personnel doses | January 31 |
| Equipment Inventory | All radiation equipment | January 31 |
| QA Summary | Annual QA test results | January 31 |
| Incident Report | Any radiation incidents | Within 24 hours |

### Report Generation
```
AERB Annual Report:

┌─────────────────────────────────────────────────────────────────────────┐
│                    AERB ANNUAL REPORT                                   │
│                    Year: 2024                                           │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  1. FACILITY INFORMATION                                                │
│     License Number: MH/DIAG/2024/XXX                                   │
│     Facility Name: [Name]                                              │
│     Address: [Address]                                                 │
│     RSO: [Name, Qualification]                                         │
│                                                                         │
│  2. EQUIPMENT INVENTORY                                                 │
│     ┌──────────────┬────────────┬──────────────┬─────────────┐         │
│     │ Equipment    │ Make/Model │ AERB License │ Status      │         │
│     ├──────────────┼────────────┼──────────────┼─────────────┤         │
│     │ CT Scanner   │ GE Rev Evo │ MH/CT/2024/1 │ Operational │         │
│     │ X-ray Unit 1 │ Siemens    │ MH/XR/2024/2 │ Operational │         │
│     └──────────────┴────────────┴──────────────┴─────────────┘         │
│                                                                         │
│  3. PERSONNEL DOSE SUMMARY                                              │
│     Total Monitored: 25                                                │
│     Maximum Individual Dose: 8.5 mSv                                   │
│     Average Dose: 2.3 mSv                                              │
│     Personnel Exceeding Investigation Level: 0                         │
│                                                                         │
│  4. QA SUMMARY                                                          │
│     Tests Performed: 156                                               │
│     Pass Rate: 98%                                                     │
│     Corrective Actions: 3                                              │
│                                                                         │
│  5. INCIDENTS                                                           │
│     Radiation Incidents: 0                                             │
│     Near Misses: 1 (documented and resolved)                           │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

## Radiation Safety Officer (RSO) Support

### RSO Dashboard
```
┌─────────────────────────────────────────────────────────────────────────┐
│                    RSO DASHBOARD                                        │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  License Status              Equipment Status                           │
│  ┌─────────────────┐        ┌─────────────────┐                        │
│  │ Active: 5       │        │ Operational: 6  │                        │
│  │ Expiring: 1     │        │ Under QA: 1     │                        │
│  │ Expired: 0      │        │ Out of Service: 0│                       │
│  └─────────────────┘        └─────────────────┘                        │
│                                                                         │
│  Personnel Doses             DRL Compliance                             │
│  ┌─────────────────┐        ┌─────────────────┐                        │
│  │ Monitored: 25   │        │ Within DRL: 92% │                        │
│  │ Above Inv: 0    │        │ Exceeding: 8%   │                        │
│  │ Above Limit: 0  │        │ Trend: ▼        │                        │
│  └─────────────────┘        └─────────────────┘                        │
│                                                                         │
│  Upcoming Tasks:                                                        │
│  • License renewal for XR-002 (Due: 30 days)                           │
│  • Monthly QA for CT-001 (Due: 5 days)                                 │
│  • TLD badge collection (Due: 3 days)                                  │
│  • Annual AERB report (Due: 45 days)                                   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

## Compliance Monitoring

### AERB Compliance Checklist
| Requirement | Check | Frequency |
|-------------|-------|-----------|
| License validity | Expiry tracking | Monthly |
| Personnel monitoring | TLD compliance | Monthly |
| QA tests | Schedule adherence | Weekly |
| Dose recording | Completeness | Daily |
| DRL compliance | Median analysis | Monthly |
| Incident reporting | Timeliness | Per incident |

## References

- AERB Safety Code SC/MED-2 (Diagnostic X-ray)
- AERB Safety Code SC/MED-3 (Nuclear Medicine)
- AERB Safety Directive 01/2016 (CT Optimization)
- Atomic Energy (Radiation Protection) Rules, 2004
- ICRP Publication 103 (Radiation Protection)
- IAEA Safety Standards Series
