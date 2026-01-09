# ICMR Guidelines Compliance

## Overview

This document defines EvoClinic LIMS compliance with Indian Council of Medical Research (ICMR) guidelines for diagnostic laboratories, including testing algorithms, disease surveillance, and antimicrobial resistance monitoring.

**Requirement Reference:** 35.1-35.5

## ICMR Testing Algorithms

### HIV Testing Algorithm (NACO/ICMR)

```
HIV Testing Strategy III (High Prevalence):

Sample Collection
       │
       ▼
┌─────────────────┐
│  Test 1 (A1)    │──── Rapid/ELISA (High Sensitivity)
└─────────────────┘
       │
   ┌───┴───┐
   │       │
Reactive  Non-Reactive ──▶ Report Negative
   │
   ▼
┌─────────────────┐
│  Test 2 (A2)    │──── Different Antigen/Principle
└─────────────────┘
       │
   ┌───┴───┐
   │       │
Reactive  Non-Reactive
   │           │
   │           ▼
   │    ┌─────────────────┐
   │    │  Test 3 (A3)    │──── Tie-breaker
   │    └─────────────────┘
   │           │
   │       ┌───┴───┐
   │       │       │
   │   Reactive  Non-Reactive
   │       │           │
   ▼       ▼           ▼
Report   Report    Report
Positive Positive  Indeterminate
                   (Repeat after 2 weeks)
```

### EvoClinic HIV Testing Features
- Automated algorithm enforcement
- Kit lot tracking per test
- Reflex test auto-ordering
- Indeterminate result flagging
- Counseling workflow integration
- NACO reporting format generation

### Tuberculosis Testing Algorithm (RNTCP/ICMR)

```
TB Diagnostic Algorithm:

Presumptive TB Case
       │
       ▼
┌─────────────────────────┐
│  Upfront NAAT (CBNAAT)  │──── GeneXpert MTB/RIF
└─────────────────────────┘
       │
   ┌───┴───────────────┐
   │                   │
MTB Detected      MTB Not Detected
   │                   │
   ├── Rif Sensitive   ├── High Clinical Suspicion?
   │        │          │         │
   │        ▼          │    Yes  │  No
   │   Start ATT       │     │   │   │
   │                   │     ▼   │   ▼
   ├── Rif Resistant   │  Culture│ Clinical
   │        │          │  & DST  │ Follow-up
   │        ▼          │         │
   │   Second-line     │         │
   │   DST + LPA       │         │
   │                   │         │
   └── Rif Indeterminate        │
            │                    │
            ▼                    │
       Repeat CBNAAT            │
       or Culture               │
```

### COVID-19 Testing Algorithm (ICMR)

```
COVID-19 Testing Workflow:

Symptomatic/Contact/Travel History
       │
       ▼
┌─────────────────────────┐
│  RT-PCR (Gold Standard) │
└─────────────────────────┘
       │
   ┌───┴───────────────┐
   │                   │
Positive           Negative
   │                   │
   ▼                   ├── High Clinical Suspicion?
Report Positive        │         │
Notify IDSP           Yes       No
                       │         │
                       ▼         ▼
                   Repeat RT-PCR Clinical
                   after 24-48h  Management

Rapid Antigen Test (RAT) - Point of Care:
┌─────────────────────────┐
│  RAT (Symptomatic only) │
└─────────────────────────┘
       │
   ┌───┴───────────────┐
   │                   │
Positive           Negative
   │                   │
   ▼                   ▼
Report Positive    Confirm with RT-PCR
(No confirmation   (if symptomatic)
needed)
```

## Notifiable Disease Reporting

### IDSP Integration (Integrated Disease Surveillance Programme)

#### Notifiable Diseases List
| Category | Diseases |
|----------|----------|
| Immediate (P form) | Cholera, Plague, Yellow Fever, Viral Hemorrhagic Fevers, Polio, Diphtheria, Meningococcal Disease |
| Weekly (L form) | Malaria, Dengue, Chikungunya, Typhoid, Viral Hepatitis, Leptospirosis, Acute Encephalitis Syndrome |
| Syndromic (S form) | Acute Diarrheal Disease, Acute Respiratory Infection, Fever with Rash |

### Reporting Workflow
```
Positive Result Detected
       │
       ▼
┌─────────────────────────┐
│  Check Notifiable List  │
└─────────────────────────┘
       │
   ┌───┴───────────────┐
   │                   │
Notifiable        Not Notifiable
   │                   │
   ▼                   ▼
┌─────────────────┐   Normal
│ Generate Report │   Workflow
│ (P/L/S Form)    │
└─────────────────┘
       │
       ▼
┌─────────────────┐
│ Auto-submit to  │
│ IDSP Portal     │
└─────────────────┘
       │
       ▼
┌─────────────────┐
│ Notify District │
│ Surveillance    │
│ Officer         │
└─────────────────┘
```

### EvoClinic IDSP Features
- Automatic disease detection from results
- P, L, S form auto-generation
- IDSP portal integration (API)
- District-wise reporting
- Outbreak alert generation
- Weekly/Monthly summary reports

## Antimicrobial Resistance Surveillance

### ICMR AMR Surveillance Network

#### Participating Requirements
- Standardized AST methodology (CLSI/EUCAST)
- Quality-assured culture and identification
- Data submission to ICMR AMR portal
- Participation in EQAS for AST

### AMR Data Collection
```
Culture Positive Sample
       │
       ▼
┌─────────────────────────┐
│  Organism Identification│
└─────────────────────────┘
       │
       ▼
┌─────────────────────────┐
│  Antimicrobial          │
│  Susceptibility Testing │
└─────────────────────────┘
       │
       ▼
┌─────────────────────────┐
│  ICMR AMR Data Fields   │
│  - Patient demographics │
│  - Sample type          │
│  - Organism             │
│  - AST results          │
│  - MIC values           │
│  - Resistance markers   │
└─────────────────────────┘
       │
       ▼
┌─────────────────────────┐
│  Submit to ICMR AMR     │
│  Surveillance Portal    │
└─────────────────────────┘
```

### Priority Pathogens Tracking
| Priority | Organism | Key Resistance |
|----------|----------|----------------|
| Critical | Carbapenem-resistant Enterobacteriaceae | CRE |
| Critical | Carbapenem-resistant Acinetobacter | CRAB |
| Critical | Carbapenem-resistant Pseudomonas | CRPA |
| High | MRSA | Methicillin resistance |
| High | VRE | Vancomycin resistance |
| High | ESBL Enterobacteriaceae | Extended-spectrum β-lactamase |
| Medium | Fluoroquinolone-resistant Salmonella | FQ resistance |

### EvoClinic AMR Features
- CLSI/EUCAST breakpoint database
- Automatic resistance pattern detection
- MDR/XDR/PDR classification
- ICMR format data export
- Antibiogram generation
- Resistance trend analysis

## Molecular Diagnostics Quality Assurance

### ICMR Guidelines for Molecular Testing

#### Infrastructure Requirements
| Area | Requirement |
|------|-------------|
| Pre-PCR Room | Separate, positive pressure |
| PCR Room | Separate, negative pressure |
| Post-PCR Room | Separate, negative pressure |
| Unidirectional Flow | Mandatory |
| UV Decontamination | Required |

#### Quality Control Requirements
- Internal controls in every run
- External positive and negative controls
- No-template controls (NTC)
- Extraction controls
- Inhibition controls

### Molecular Testing Workflow
```
Sample Receipt
       │
       ▼
┌─────────────────────────┐
│  Pre-PCR Room           │
│  - Sample processing    │
│  - Nucleic acid         │
│    extraction           │
└─────────────────────────┘
       │
       ▼
┌─────────────────────────┐
│  PCR Room               │
│  - Master mix prep      │
│  - Template addition    │
│  - Amplification        │
└─────────────────────────┘
       │
       ▼
┌─────────────────────────┐
│  Post-PCR Room          │
│  - Detection            │
│  - Analysis             │
│  - Reporting            │
└─────────────────────────┘
```

### EvoClinic Molecular QA Features
- Room-wise workflow enforcement
- Contamination tracking
- Control result monitoring
- Run validity checks
- Ct value trending
- Lot-to-lot comparison

## Bioethics and Research Compliance

### ICMR National Ethical Guidelines

#### Informed Consent Requirements
| Sample Use | Consent Type |
|------------|--------------|
| Diagnostic | Implied/Verbal |
| Research | Written, Specific |
| Biobanking | Written, Broad |
| Genetic Testing | Written, Genetic Counseling |

#### Institutional Ethics Committee (IEC)
- IEC approval for research use
- Annual renewal of approvals
- Adverse event reporting
- Protocol deviation reporting

### EvoClinic Research Compliance
```
Research Sample Request
       │
       ▼
┌─────────────────────────┐
│  Check Consent Status   │
└─────────────────────────┘
       │
   ┌───┴───────────────┐
   │                   │
Consent Present    No Consent
   │                   │
   ▼                   ▼
┌─────────────────┐   Reject
│ Check IEC       │   Request
│ Approval        │
└─────────────────┘
       │
   ┌───┴───────────────┐
   │                   │
Approved          Not Approved
   │                   │
   ▼                   ▼
┌─────────────────┐   Reject
│ De-identify     │   Request
│ Sample Data     │
└─────────────────┘
       │
       ▼
┌─────────────────┐
│ Release for     │
│ Research        │
└─────────────────┘
```

## Quality Assurance Program

### ICMR QA Requirements

#### Internal Quality Assessment
- Daily QC for all tests
- Calibration verification
- Method validation/verification
- Competency assessment

#### External Quality Assessment
- Participation in ICMR-recognized EQAS
- Minimum 2 cycles per year
- Corrective action for failures

### EvoClinic QA Dashboard
- QC performance trends
- EQAS participation tracking
- Calibration schedules
- Competency records
- Non-conformance tracking

## Reporting and Documentation

### ICMR-Compliant Report Elements
- Laboratory registration number
- NABL accreditation number (if applicable)
- Test methodology reference
- Reference ranges with source
- Interpretive comments
- Authorized signatory

### Data Retention Requirements
| Record Type | Retention Period |
|-------------|------------------|
| Patient records | 3 years minimum |
| QC records | 5 years |
| Equipment records | Life of equipment + 3 years |
| Training records | Employment + 3 years |
| Research records | As per IEC approval |

## References

- ICMR National Ethical Guidelines for Biomedical and Health Research (2017)
- ICMR Guidelines for COVID-19 Testing
- NACO HIV Testing Guidelines
- RNTCP Technical and Operational Guidelines for TB Control
- ICMR AMR Surveillance Network Guidelines
- IDSP Surveillance Guidelines
