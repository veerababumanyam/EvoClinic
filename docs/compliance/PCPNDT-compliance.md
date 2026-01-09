# PCPNDT Act Compliance

## Overview

This document defines EvoClinic LIMS compliance with the Pre-Conception and Pre-Natal Diagnostic Techniques (Prohibition of Sex Selection) Act, 1994 and Rules, 2014, which regulate prenatal diagnostic procedures in India.

**Requirement Reference:** 37.1-37.5

## Legal Framework

### PCPNDT Act Objectives
- Prohibition of sex selection before or after conception
- Regulation of prenatal diagnostic techniques
- Prevention of misuse of technology for sex determination
- Punishment for violations

### Applicable Facilities
- Genetic counseling centers
- Genetic laboratories
- Genetic clinics
- Ultrasound clinics
- Imaging centers

## Registration Requirements

### Facility Registration
```
PCPNDT Registration Process:

┌─────────────────────────┐
│  Application to         │
│  Appropriate Authority  │
└─────────────────────────┘
         │
         ▼
┌─────────────────────────┐
│  Document Submission    │
│  - Qualification proof  │
│  - Equipment details    │
│  - Infrastructure       │
└─────────────────────────┘
         │
         ▼
┌─────────────────────────┐
│  Inspection by          │
│  Advisory Committee     │
└─────────────────────────┘
         │
         ▼
┌─────────────────────────┐
│  Registration           │
│  Certificate Issued     │
└─────────────────────────┘
         │
         ▼
┌─────────────────────────┐
│  Validity: 5 Years      │
│  Renewal Required       │
└─────────────────────────┘
```

### EvoClinic Registration Tracking
| Field | Description |
|-------|-------------|
| Registration Number | PCPNDT registration number |
| Issuing Authority | State/District authority |
| Issue Date | Date of registration |
| Expiry Date | Registration validity |
| Registered Tests | Approved prenatal tests |
| Authorized Personnel | Qualified staff list |

## Mandatory Form F Requirements

### Form F Structure
Form F is the mandatory consent and declaration form required for all prenatal diagnostic procedures.

```
FORM F - CONSENT FOR PRENATAL DIAGNOSTICS

┌─────────────────────────────────────────────────────────────────────────┐
│  PART A: PATIENT INFORMATION                                            │
├─────────────────────────────────────────────────────────────────────────┤
│  Name of Pregnant Woman: _____________________________________________  │
│  Age: _______ years                                                     │
│  Husband's Name: ____________________________________________________  │
│  Full Address: ______________________________________________________  │
│  Referred by Dr.: ___________________________________________________  │
│  Registration No. of Referring Doctor: ______________________________  │
│  Self-referral: Yes / No                                               │
└─────────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────────┐
│  PART B: INDICATION FOR PRENATAL DIAGNOSIS                              │
├─────────────────────────────────────────────────────────────────────────┤
│  □ Chromosomal abnormalities                                            │
│  □ Metabolic disorders                                                  │
│  □ Congenital anomalies                                                 │
│  □ Haemoglobinopathies                                                  │
│  □ Sex-linked disorders                                                 │
│  □ Single gene disorders                                                │
│  □ Any other (specify): ____________________________________________   │
│                                                                         │
│  History of genetic/medical condition: _______________________________  │
└─────────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────────┐
│  PART C: DECLARATION BY PREGNANT WOMAN                                  │
├─────────────────────────────────────────────────────────────────────────┤
│  I, _________________________, declare that:                            │
│  1. I have been explained the procedure in a language I understand      │
│  2. I understand that the test is NOT for sex determination             │
│  3. I will not seek sex determination from any person                   │
│  4. I consent to the procedure for the indication mentioned above       │
│                                                                         │
│  Signature: _________________ Date: _________________                   │
└─────────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────────┐
│  PART D: DECLARATION BY PERSON CONDUCTING PROCEDURE                     │
├─────────────────────────────────────────────────────────────────────────┤
│  I, Dr. _________________________, declare that:                        │
│  1. I have explained the procedure to the patient                       │
│  2. I will NOT communicate the sex of the foetus                        │
│  3. The procedure is being done for the indication mentioned            │
│                                                                         │
│  Signature: _________________ Date: _________________                   │
│  Registration No.: _________________                                    │
└─────────────────────────────────────────────────────────────────────────┘
```

### EvoClinic Form F Implementation
- Mandatory Form F completion before test registration
- All fields required - system blocks incomplete forms
- Digital signature capture
- Automatic Form F number generation
- Linkage to test order
- Tamper-proof storage

## Sex Determination Blocking

### Technical Controls
```
Sex Determination Prevention:

┌─────────────────────────────────────────────────────────────────────────┐
│                    MULTI-LAYER BLOCKING SYSTEM                          │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  Layer 1: Data Entry Blocking                                           │
│  ├── No sex/gender field in prenatal test results                      │
│  ├── Blocked keywords: male, female, boy, girl, XY, XX                 │
│  └── Free-text scanning for sex-related terms                          │
│                                                                         │
│  Layer 2: Report Generation Blocking                                    │
│  ├── Sex information excluded from prenatal reports                    │
│  ├── Template validation for prohibited content                        │
│  └── Automatic redaction of sex-related findings                       │
│                                                                         │
│  Layer 3: Communication Blocking                                        │
│  ├── Verbal communication prohibition notice                           │
│  ├── Staff acknowledgment requirement                                  │
│  └── Audit trail for all result access                                 │
│                                                                         │
│  Layer 4: Audit and Monitoring                                          │
│  ├── All prenatal test access logged                                   │
│  ├── Unusual access pattern alerts                                     │
│  └── Regular compliance audits                                         │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### Blocked Content Detection
| Category | Blocked Terms | Action |
|----------|---------------|--------|
| Direct | Male, Female, Boy, Girl | Block entry |
| Chromosomal | XY, XX (in sex context) | Block entry |
| Indirect | He, She, Son, Daughter | Warning + Review |
| Coded | Any coded references | Investigation |

### Exception Handling
Sex-linked genetic disorders require special handling:
```
Sex-Linked Disorder Workflow:

Indication: Sex-linked disorder
         │
         ▼
┌─────────────────────────┐
│  Verify Indication      │
│  - Family history       │
│  - Genetic counseling   │
│  - Documentation        │
└─────────────────────────┘
         │
         ▼
┌─────────────────────────┐
│  Appropriate Authority  │
│  Approval Required      │
└─────────────────────────┘
         │
         ▼
┌─────────────────────────┐
│  Restricted Access      │
│  - Only to geneticist   │
│  - Documented need      │
│  - Audit trail          │
└─────────────────────────┘
         │
         ▼
┌─────────────────────────┐
│  Report to Patient      │
│  - Disease status only  │
│  - Not sex information  │
└─────────────────────────┘
```

## Record Retention Requirements

### Mandatory Retention Period
- All PCPNDT records: Minimum 2 years
- Form F: 2 years from date of procedure
- Ultrasound images: 2 years
- Referral records: 2 years

### Record Security
```
PCPNDT Record Security:

┌─────────────────────────────────────────────────────────────────────────┐
│                         SECURITY MEASURES                               │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  Access Control                                                         │
│  ├── Role-based access to PCPNDT records                               │
│  ├── Separate permission for prenatal tests                            │
│  └── Audit logging for all access                                      │
│                                                                         │
│  Data Integrity                                                         │
│  ├── Tamper-proof storage (WORM)                                       │
│  ├── Digital signatures on records                                     │
│  └── Hash verification for integrity                                   │
│                                                                         │
│  Backup and Recovery                                                    │
│  ├── Encrypted backups                                                 │
│  ├── Offsite storage                                                   │
│  └── Recovery testing                                                  │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### EvoClinic Retention Features
- Automatic retention period enforcement
- Deletion blocking for PCPNDT records
- Archive management after retention period
- Legal hold capability
- Audit trail preservation

## Report Requirements

### PCPNDT-Compliant Report Elements
```
Prenatal Diagnostic Report:

┌─────────────────────────────────────────────────────────────────────────┐
│  PRENATAL DIAGNOSTIC REPORT                                             │
│  [PCPNDT Registration No: XXXX]                                         │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  Patient Details:                                                       │
│  Name: _________________________ Age: _______                           │
│  Form F No.: __________________ Date: _______                           │
│  Indication: _________________________________________________         │
│                                                                         │
│  Test Performed: ________________________________________________      │
│  Date of Test: __________________________________________________      │
│                                                                         │
│  Findings:                                                              │
│  _________________________________________________________________     │
│  _________________________________________________________________     │
│  [NO SEX DETERMINATION INFORMATION]                                     │
│                                                                         │
│  Interpretation:                                                        │
│  _________________________________________________________________     │
│                                                                         │
├─────────────────────────────────────────────────────────────────────────┤
│  MANDATORY DECLARATION:                                                 │
│  "I hereby declare that while conducting the above procedure,           │
│  I have neither detected nor disclosed the sex of the foetus           │
│  to anyone including the pregnant woman and her relatives."            │
│                                                                         │
│  Signature: _________________ Date: _________________                   │
│  Name: ______________________ Reg. No.: _____________                   │
└─────────────────────────────────────────────────────────────────────────┘
```

### Prohibited Report Content
- Sex of foetus
- Gender-related terminology
- Chromosomal sex markers (unless for sex-linked disorders)
- Any coded or indirect sex references

## Compliance Reporting

### Monthly Returns
Facilities must submit monthly reports to Appropriate Authority:
- Number of prenatal procedures performed
- Indication-wise breakdown
- Referral source details
- Complications if any

### EvoClinic Compliance Reports
```
PCPNDT Monthly Compliance Report:

┌─────────────────────────────────────────────────────────────────────────┐
│  MONTHLY PCPNDT COMPLIANCE REPORT                                       │
│  Facility: _________________ Month: _________ Year: _______             │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  1. Total Prenatal Procedures: _______                                  │
│                                                                         │
│  2. Indication-wise Breakdown:                                          │
│     Chromosomal abnormalities: _______                                  │
│     Metabolic disorders: _______                                        │
│     Congenital anomalies: _______                                       │
│     Haemoglobinopathies: _______                                        │
│     Sex-linked disorders: _______                                       │
│     Single gene disorders: _______                                      │
│     Others: _______                                                     │
│                                                                         │
│  3. Referral Sources:                                                   │
│     Self-referral: _______                                              │
│     Referred by registered practitioners: _______                       │
│                                                                         │
│  4. Form F Compliance: 100% (All forms complete)                        │
│                                                                         │
│  5. Complications: _______                                              │
│                                                                         │
│  6. Sex Determination Attempts Blocked: _______                         │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

## Audit Support

### Inspection Readiness
EvoClinic provides instant access to:
- Form F register (chronological)
- Referral register
- Procedure register
- Consent records
- Staff qualification records
- Equipment maintenance records

### Audit Trail Features
- Complete access history
- Modification tracking
- User identification
- Timestamp precision
- Export capability for authorities

## Penalties and Consequences

### Violation Categories
| Violation | Penalty |
|-----------|---------|
| Sex determination | 3-5 years imprisonment + ₹10,000-50,000 fine |
| Sex selection | 3-5 years imprisonment + ₹50,000-1,00,000 fine |
| Advertisement | Up to 3 years imprisonment + ₹10,000 fine |
| Non-maintenance of records | Up to 3 months imprisonment + ₹1,000 fine |
| Repeat offense | Double penalty |

### Compliance Monitoring
| Check | Frequency | Alert |
|-------|-----------|-------|
| Form F completion | Per procedure | Immediate |
| Sex-related content | Real-time | Immediate |
| Record retention | Daily | 30 days before expiry |
| Registration validity | Monthly | 6 months before expiry |
| Monthly returns | Monthly | 5 days before due |

## Staff Training Requirements

### Mandatory Training Topics
- PCPNDT Act provisions
- Form F requirements
- Sex determination prohibition
- Record maintenance
- Penalty provisions
- Reporting requirements

### Training Documentation
- Training attendance records
- Acknowledgment of understanding
- Annual refresher training
- New staff orientation

## References

- Pre-Conception and Pre-Natal Diagnostic Techniques Act, 1994
- PCPNDT Rules, 2014
- PCPNDT (Amendment) Rules, 2014
- Supreme Court Guidelines on PCPNDT Implementation
- State-specific PCPNDT Guidelines
