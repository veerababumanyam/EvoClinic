# GST Compliance for Laboratory Billing

## Overview

This document defines EvoClinic LIMS compliance with Goods and Services Tax (GST) requirements for diagnostic laboratory billing in India.

**Requirement Reference:** 41.1-41.5

## GST Framework for Healthcare

### Healthcare GST Exemptions
| Service | GST Status | HSN/SAC |
|---------|------------|---------|
| Healthcare services by clinical establishment | Exempt | 9993 |
| Diagnostic services (part of treatment) | Exempt | 999312 |
| Standalone diagnostic services | 18% (if not part of treatment) | 998312 |
| Room rent (>₹5000/day) | 5% without ITC | 996311 |
| Food in hospital | 5% without ITC | 996331 |

### Diagnostic Services Classification
```
GST Classification Decision:

Diagnostic Service Provided
         │
         ▼
┌─────────────────────────┐
│  Is service part of     │
│  clinical treatment?    │
└─────────────────────────┘
         │
     ┌───┴───────────────┐
     │                   │
    Yes                 No
     │                   │
     ▼                   ▼
┌─────────────┐   ┌─────────────┐
│ Exempt from │   │ 18% GST     │
│ GST         │   │ Applicable  │
└─────────────┘   └─────────────┘
```

## Invoice Requirements

### GST-Compliant Invoice Fields

#### Mandatory Fields
| Field | Description | Example |
|-------|-------------|---------|
| Invoice Number | Unique sequential number | INV/2024-25/00001 |
| Invoice Date | Date of issue | 15-Jan-2024 |
| Supplier GSTIN | Laboratory GST number | 27AABCU9603R1ZM |
| Supplier Name | Laboratory legal name | ABC Diagnostics Pvt Ltd |
| Supplier Address | Registered address | Full address |
| Recipient Name | Patient/Company name | John Doe |
| Recipient GSTIN | If B2B transaction | 27AABCU9603R1ZN |
| Place of Supply | State code | 27 (Maharashtra) |
| HSN/SAC Code | Service code | 998312 |
| Description | Service description | Blood Test - CBC |
| Quantity | Number of tests | 1 |
| Unit Price | Price per test | ₹500.00 |
| Taxable Value | Before tax amount | ₹500.00 |
| CGST Rate & Amount | Central GST | 9% - ₹45.00 |
| SGST Rate & Amount | State GST | 9% - ₹45.00 |
| IGST Rate & Amount | Interstate GST | 18% - ₹90.00 |
| Total Amount | Final invoice amount | ₹590.00 |

### Invoice Format
```
┌─────────────────────────────────────────────────────────────────────────┐
│                         TAX INVOICE                                      │
│                    Invoice No: INV/2024-25/00001                        │
│                    Date: 15-Jan-2024                                    │
├─────────────────────────────────────────────────────────────────────────┤
│  SUPPLIER DETAILS                    RECIPIENT DETAILS                  │
│  ABC Diagnostics Pvt Ltd             John Doe                           │
│  GSTIN: 27AABCU9603R1ZM              Address: [Address]                 │
│  Address: [Full Address]             GSTIN: [If applicable]             │
│  State: Maharashtra (27)             State: Maharashtra (27)            │
├─────────────────────────────────────────────────────────────────────────┤
│  Place of Supply: Maharashtra (27)                                      │
├─────────────────────────────────────────────────────────────────────────┤
│  SAC   │ Description      │ Qty │ Rate    │ Amount  │ CGST  │ SGST    │
│  Code  │                  │     │         │         │ 9%    │ 9%      │
├────────┼──────────────────┼─────┼─────────┼─────────┼───────┼─────────┤
│ 998312 │ Complete Blood   │  1  │ 500.00  │ 500.00  │ 45.00 │ 45.00   │
│        │ Count (CBC)      │     │         │         │       │         │
│ 998312 │ Lipid Profile    │  1  │ 800.00  │ 800.00  │ 72.00 │ 72.00   │
├────────┴──────────────────┴─────┴─────────┼─────────┼───────┼─────────┤
│                              Taxable Value │1,300.00 │       │         │
│                                       CGST │         │117.00 │         │
│                                       SGST │         │       │ 117.00  │
│                              TOTAL AMOUNT  │         │ ₹1,534.00       │
├─────────────────────────────────────────────────────────────────────────┤
│  Amount in Words: Rupees One Thousand Five Hundred Thirty Four Only    │
├─────────────────────────────────────────────────────────────────────────┤
│  Terms & Conditions:                                                    │
│  1. Payment due within 30 days                                         │
│  2. Subject to [City] jurisdiction                                     │
├─────────────────────────────────────────────────────────────────────────┤
│  Authorized Signatory: _________________                               │
└─────────────────────────────────────────────────────────────────────────┘
```

## HSN/SAC Codes for Diagnostics

### Common SAC Codes
| SAC Code | Description | GST Rate |
|----------|-------------|----------|
| 998312 | Medical and dental services | 18% (if taxable) |
| 999312 | Diagnostic services | Exempt/18% |
| 998313 | Paramedical services | 18% |
| 998314 | Nursing services | Exempt |
| 998315 | Physiotherapy services | 18% |
| 998319 | Other human health services | 18% |

### Test-wise SAC Mapping
```
SAC Code Assignment:

┌─────────────────────────────────────────────────────────────────────────┐
│                    TEST CATEGORY SAC MAPPING                            │
├─────────────────────────────────────────────────────────────────────────┤
│  Category              │ SAC Code │ GST Status                         │
├────────────────────────┼──────────┼────────────────────────────────────┤
│  Clinical Biochemistry │ 998312   │ Exempt (if part of treatment)      │
│  Hematology            │ 998312   │ Exempt (if part of treatment)      │
│  Microbiology          │ 998312   │ Exempt (if part of treatment)      │
│  Histopathology        │ 998312   │ Exempt (if part of treatment)      │
│  Radiology             │ 998312   │ Exempt (if part of treatment)      │
│  Molecular Diagnostics │ 998312   │ Exempt (if part of treatment)      │
│  Health Checkup        │ 998312   │ 18% (preventive, not treatment)    │
│  Pre-employment        │ 998312   │ 18% (not treatment)                │
│  Insurance Medical     │ 998312   │ 18% (not treatment)                │
└─────────────────────────────────────────────────────────────────────────┘
```

## GST Return Preparation

### GSTR-1 (Outward Supplies)

#### Filing Requirements
| Transaction Type | Reporting |
|-----------------|-----------|
| B2B (>₹2.5 lakh) | Invoice-wise |
| B2B (<₹2.5 lakh) | Consolidated |
| B2C (>₹2.5 lakh interstate) | Invoice-wise |
| B2C (other) | State-wise consolidated |
| Exempt supplies | Consolidated |
| Nil-rated supplies | Consolidated |

#### EvoClinic GSTR-1 Export
```
GSTR-1 Data Export:

┌─────────────────────────────────────────────────────────────────────────┐
│                    GSTR-1 EXPORT                                        │
│                    Period: January 2024                                 │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  B2B Invoices (>₹2.5 lakh):                                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │ GSTIN      │ Invoice No │ Date     │ Value    │ Tax    │ Total │   │
│  ├────────────┼────────────┼──────────┼──────────┼────────┼───────┤   │
│  │ 27AABCU... │ INV/001    │ 05-01-24 │ 3,00,000 │ 54,000 │3,54,000│  │
│  │ 27AABCU... │ INV/015    │ 12-01-24 │ 2,80,000 │ 50,400 │3,30,400│  │
│  └────────────┴────────────┴──────────┴──────────┴────────┴───────┘   │
│                                                                         │
│  B2C Large (Interstate >₹2.5 lakh):                                    │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │ Place of Supply │ Invoice No │ Value    │ IGST   │ Total       │   │
│  ├─────────────────┼────────────┼──────────┼────────┼─────────────┤   │
│  │ Gujarat (24)    │ INV/025    │ 2,75,000 │ 49,500 │ 3,24,500    │   │
│  └─────────────────┴────────────┴──────────┴────────┴─────────────┘   │
│                                                                         │
│  B2C Others (Consolidated):                                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │ State           │ Taxable Value │ CGST    │ SGST   │ Total     │   │
│  ├─────────────────┼───────────────┼─────────┼────────┼───────────┤   │
│  │ Maharashtra     │ 15,00,000     │ 1,35,000│1,35,000│ 17,70,000 │   │
│  └─────────────────┴───────────────┴─────────┴────────┴───────────┘   │
│                                                                         │
│  Exempt Supplies:                                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │ Description                              │ Value                │   │
│  ├──────────────────────────────────────────┼──────────────────────┤   │
│  │ Healthcare services (exempt)             │ 45,00,000            │   │
│  └──────────────────────────────────────────┴──────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### GSTR-3B (Summary Return)

#### Monthly Summary
```
GSTR-3B Summary:

┌─────────────────────────────────────────────────────────────────────────┐
│                    GSTR-3B SUMMARY                                      │
│                    Period: January 2024                                 │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  3.1 Outward Supplies:                                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │ Nature of Supply        │ Taxable  │ IGST   │ CGST   │ SGST    │   │
│  ├─────────────────────────┼──────────┼────────┼────────┼─────────┤   │
│  │ Taxable (other than     │          │        │        │         │   │
│  │ zero/nil/exempt)        │20,00,000 │ 50,400 │1,35,000│1,35,000 │   │
│  │ Zero rated              │        0 │      0 │      0 │       0 │   │
│  │ Nil rated               │        0 │      0 │      0 │       0 │   │
│  │ Exempt                  │45,00,000 │      0 │      0 │       0 │   │
│  └─────────────────────────┴──────────┴────────┴────────┴─────────┘   │
│                                                                         │
│  4. Eligible ITC:                                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │ Details                 │ IGST     │ CGST   │ SGST              │   │
│  ├─────────────────────────┼──────────┼────────┼───────────────────┤   │
│  │ ITC Available           │ 25,000   │ 45,000 │ 45,000            │   │
│  │ ITC Reversed            │      0   │      0 │      0            │   │
│  │ Net ITC                 │ 25,000   │ 45,000 │ 45,000            │   │
│  └─────────────────────────┴──────────┴────────┴───────────────────┘   │
│                                                                         │
│  6. Tax Payable:                                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │ Tax Head    │ Liability │ ITC Used │ Cash Payment │ Total Paid │   │
│  ├─────────────┼───────────┼──────────┼──────────────┼────────────┤   │
│  │ IGST        │    50,400 │   25,000 │       25,400 │     50,400 │   │
│  │ CGST        │  1,35,000 │   45,000 │       90,000 │   1,35,000 │   │
│  │ SGST        │  1,35,000 │   45,000 │       90,000 │   1,35,000 │   │
│  └─────────────┴───────────┴──────────┴──────────────┴────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

## E-Invoicing Requirements

### Applicability
| Turnover Threshold | E-Invoice Mandatory From |
|-------------------|--------------------------|
| >₹500 crore | October 1, 2020 |
| >₹100 crore | January 1, 2021 |
| >₹50 crore | April 1, 2021 |
| >₹20 crore | April 1, 2022 |
| >₹10 crore | October 1, 2022 |
| >₹5 crore | August 1, 2023 |

### E-Invoice Workflow
```
E-Invoice Generation:

Invoice Created in EvoClinic
         │
         ▼
┌─────────────────────────┐
│  Generate JSON          │
│  - Invoice details      │
│  - Item details         │
│  - Tax details          │
└─────────────────────────┘
         │
         ▼
┌─────────────────────────┐
│  Submit to IRP          │
│  (Invoice Registration  │
│   Portal)               │
└─────────────────────────┘
         │
         ▼
┌─────────────────────────┐
│  IRP Validation         │
│  - Schema validation    │
│  - GSTIN validation     │
│  - Duplicate check      │
└─────────────────────────┘
         │
     ┌───┴───────────────┐
     │                   │
  Success             Error
     │                   │
     ▼                   ▼
┌─────────────────┐ ┌─────────────────┐
│ Receive IRN     │ │ Error Response  │
│ & QR Code       │ │ Fix & Retry     │
└─────────────────┘ └─────────────────┘
         │
         ▼
┌─────────────────────────┐
│  Update Invoice         │
│  - Add IRN              │
│  - Add QR Code          │
│  - Mark as e-invoiced   │
└─────────────────────────┘
```

### E-Invoice Fields
| Field | Description |
|-------|-------------|
| IRN | Invoice Reference Number (64 char hash) |
| Ack No | Acknowledgment number from IRP |
| Ack Date | Acknowledgment date and time |
| QR Code | Contains IRN, GSTIN, invoice details |
| Signed Invoice | Digitally signed by IRP |

### EvoClinic E-Invoice Features
- Automatic JSON generation
- NIC portal integration
- IRN tracking
- QR code embedding
- Bulk e-invoice generation
- Error handling and retry
- E-invoice cancellation

## ITC Reconciliation

### GSTR-2A/2B Matching

#### Reconciliation Process
```
ITC Reconciliation:

┌─────────────────────────────────────────────────────────────────────────┐
│                    ITC RECONCILIATION                                   │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  Step 1: Download GSTR-2A/2B from GST Portal                           │
│                                                                         │
│  Step 2: Match with Purchase Register                                   │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │ Status      │ Count │ Value      │ ITC Amount │ Action         │   │
│  ├─────────────┼───────┼────────────┼────────────┼────────────────┤   │
│  │ Matched     │   145 │ 12,50,000  │   2,25,000 │ Claim ITC      │   │
│  │ Mismatched  │    12 │    85,000  │     15,300 │ Verify/Correct │   │
│  │ Not in 2A   │     8 │    45,000  │      8,100 │ Follow up      │   │
│  │ Not in Books│     3 │    22,000  │      3,960 │ Record entry   │   │
│  └─────────────┴───────┴────────────┴────────────┴────────────────┘   │
│                                                                         │
│  Step 3: Resolve Mismatches                                            │
│  - Contact supplier for corrections                                    │
│  - Amend purchase entries if needed                                    │
│  - Document unresolved differences                                     │
│                                                                         │
│  Step 4: Finalize ITC Claim                                            │
│  - Claim matched ITC                                                   │
│  - Reverse ineligible ITC                                              │
│  - Carry forward pending ITC                                           │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### EvoClinic Reconciliation Features
- GSTR-2A/2B import
- Automatic matching
- Mismatch highlighting
- Supplier communication
- ITC tracking
- Reconciliation reports

## Compliance Dashboard

### GST Compliance Monitoring
```
┌─────────────────────────────────────────────────────────────────────────┐
│                    GST COMPLIANCE DASHBOARD                             │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  Return Filing Status                E-Invoice Status                   │
│  ┌─────────────────────┐            ┌─────────────────────┐            │
│  │ GSTR-1: Filed ✓     │            │ Generated: 1,245    │            │
│  │ GSTR-3B: Filed ✓    │            │ Pending: 12         │            │
│  │ Next Due: 11-Feb    │            │ Errors: 3           │            │
│  └─────────────────────┘            └─────────────────────┘            │
│                                                                         │
│  ITC Reconciliation                  Tax Liability                      │
│  ┌─────────────────────┐            ┌─────────────────────┐            │
│  │ Matched: 95%        │            │ IGST: ₹50,400       │            │
│  │ Pending: 5%         │            │ CGST: ₹1,35,000     │            │
│  │ Value: ₹2,25,000    │            │ SGST: ₹1,35,000     │            │
│  └─────────────────────┘            └─────────────────────┘            │
│                                                                         │
│  Alerts:                                                                │
│  ⚠ 3 e-invoices pending generation                                     │
│  ⚠ 12 ITC mismatches to resolve                                        │
│  ⚠ GSTR-1 due in 5 days                                                │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

## References

- Central Goods and Services Tax Act, 2017
- Integrated Goods and Services Tax Act, 2017
- GST Rules and Notifications
- E-Invoice System Guidelines
- Healthcare GST Exemption Notifications
- CBIC Circulars on Healthcare Services
