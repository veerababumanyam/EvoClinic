# EDI Integration - EvoClinic LIMS

## Overview

EvoClinic LIMS integrates with healthcare EDI (Electronic Data Interchange) systems for automated claim submission, eligibility verification, and payment processing. The platform supports X12 standards for healthcare transactions.

**Supported Standards**:
- X12 837 (Professional Claims)
- X12 835 (Remittance Advice)
- X12 270 (Eligibility Inquiry)
- X12 271 (Eligibility Response)
- X12 997 (Functional Acknowledgment)

**Supported Clearinghouses**:
- Emdeon
- Availity
- Relay Health
- Optum
- Trizetto

## EDI Architecture

### Components

1. **EDI Translator**: Converts internal claim data to X12 format
2. **EDI Validator**: Validates X12 messages against standards
3. **Clearinghouse Interface**: Communicates with clearinghouse
4. **EDI Parser**: Parses incoming EDI messages
5. **EDI Mapper**: Maps EDI data to internal data model

### Data Flow

```
Internal Claim Data
    ↓
EDI Translator (X12 837)
    ↓
EDI Validator
    ↓
Clearinghouse Interface
    ↓
Clearinghouse
    ↓
Insurance Company
    ↓
Remittance Advice (X12 835)
    ↓
Clearinghouse Interface
    ↓
EDI Parser
    ↓
EDI Mapper
    ↓
Internal Payment Data
```

## X12 837 (Professional Claims)

### Claim Submission

#### Endpoint

```
POST /edi/claims/submit
```

#### Request Body

```json
{
  "claim_id": "CLM001",
  "claim_number": "CLM-2024-001",
  "patient_id": "MRN123456",
  "patient_name": "Doe^John",
  "patient_dob": "19800115",
  "patient_gender": "M",
  "insurance_id": "INS123456",
  "insurance_group": "GRP001",
  "insurance_subscriber": "Doe^John",
  "insurance_relationship": "self",
  "provider_id": "PROV001",
  "provider_name": "Springfield Medical Center",
  "provider_npi": "1234567890",
  "facility_id": "FAC001",
  "facility_name": "Springfield Lab",
  "facility_npi": "0987654321",
  "service_date": "20240108",
  "claim_date": "20240108",
  "diagnosis_codes": [
    {
      "code": "E11.9",
      "description": "Type 2 diabetes mellitus without complications",
      "primary": true
    }
  ],
  "procedure_codes": [
    {
      "code": "80053",
      "description": "Comprehensive metabolic panel",
      "quantity": 1,
      "unit_price": 150.00,
      "total_price": 150.00,
      "modifiers": []
    }
  ],
  "total_charge": 150.00,
  "patient_responsibility": 0.00,
  "insurance_responsibility": 150.00,
  "notes": "Routine lab work"
}
```

#### Response (202 Accepted)

```json
{
  "submission_id": "SUB001",
  "claim_id": "CLM001",
  "status": "submitted",
  "submission_date": "2024-01-08T10:30:00Z",
  "clearinghouse": "Emdeon",
  "tracking_number": "TRK123456",
  "expected_response": "2024-01-09T10:30:00Z"
}
```

### X12 837 Structure

#### ISA Segment (Interchange Control Header)

```
ISA*00*          *00*          *01*PROVIDER ID    *01*CLEARINGHOUSE ID*240108*1030*U*00401*000000001*0*P*:
```

Fields:
- ISA01: Authorization Information Qualifier
- ISA02: Authorization Information
- ISA03: Security Information Qualifier
- ISA04: Security Information
- ISA05: Interchange ID Qualifier (01=DUNS)
- ISA06: Interchange Sender ID
- ISA07: Interchange ID Qualifier (01=DUNS)
- ISA08: Interchange Receiver ID
- ISA09: Interchange Date
- ISA10: Interchange Time
- ISA11: Interchange Control Standards ID
- ISA12: Interchange Control Version Number
- ISA13: Interchange Control Number
- ISA14: Acknowledgment Requested
- ISA15: Usage Indicator
- ISA16: Component Element Separator

#### GS Segment (Functional Group Header)

```
GS*HC*PROVIDER*CLEARINGHOUSE*20240108*1030*1*X*004010X098A1
```

Fields:
- GS01: Functional Identifier Code (HC=Health Care Claim)
- GS02: Application Sender's Code
- GS03: Application Receiver's Code
- GS04: Date
- GS05: Time
- GS06: Group Control Number
- GS07: Responsible Agency Code
- GS08: Version/Release/Industry Identifier Code

#### ST Segment (Transaction Set Header)

```
ST*837*0001*005010X222A1
```

Fields:
- ST01: Transaction Set Identifier Code (837=Claim)
- ST02: Transaction Set Control Number
- ST03: Implementation Convention Reference

#### BHT Segment (Beginning of Hierarchical Transaction)

```
BHT*0019*00*0123*20240108*1030*CH
```

Fields:
- BHT01: Hierarchical Structure Code
- BHT02: Claim Submission Reason Code
- BHT03: Claim Identification Number
- BHT04: Claim Submission Date
- BHT05: Claim Submission Time
- BHT06: Claim Document Type Code

#### NM1 Segment (Name)

```
NM1*IL*1*DOE*JOHN*M***MI*INS123456
```

Fields:
- NM101: Entity Identifier Code (IL=Insured or Subscriber)
- NM102: Entity Type Qualifier (1=Person)
- NM103: Name Last or Organization Name
- NM104: Name First
- NM105: Name Middle
- NM106: Name Prefix
- NM107: Name Suffix
- NM108: Identification Code Qualifier
- NM109: Identification Code

#### CLM Segment (Claim Information)

```
CLM*CLM001*150.00***11*B*1*Y*A*Y*Y
```

Fields:
- CLM01: Claim Submission Identifier
- CLM02: Total Claim Charge Amount
- CLM03: Claim Filing Indicator Code
- CLM04: Non-Institutional Claim Type Code
- CLM05: Claim Frequency Type Code
- CLM06: Provider or Supplier Signature Indicator
- CLM07: Provider Accept Assignment Code
- CLM08: Beneficiary Assignment of Benefits Indicator
- CLM09: Beneficiary Signature Source Code
- CLM10: Claim Note Indicator
- CLM11: Claim Submission Reason Code

#### DTP Segment (Date or Time Period)

```
DTP*431*D8*20240108
```

Fields:
- DTP01: Date/Time Qualifier (431=Service Date)
- DTP02: Date/Time Period Format Qualifier (D8=CCYYMMDD)
- DTP03: Date/Time Period

#### SVC Segment (Service Line Item)

```
SVC*HC*80053*150.00*150.00***1
```

Fields:
- SVC01: Product/Service ID Qualifier
- SVC02: Procedure Code
- SVC03: Line Item Charge Amount
- SVC04: Line Item Provider Payment Amount
- SVC05: Revenue Code
- SVC06: Units of Service Count
- SVC07: Composite Medical Procedure Identifier

#### SE Segment (Transaction Set Trailer)

```
SE*10*0001
```

Fields:
- SE01: Number of Included Segments
- SE02: Transaction Set Control Number

#### GE Segment (Functional Group Trailer)

```
GE*1*1
```

Fields:
- GE01: Number of Included Functional Groups
- GE02: Group Control Number

#### IEA Segment (Interchange Control Trailer)

```
IEA*1*000000001
```

Fields:
- IEA01: Number of Included Functional Groups
- IEA02: Interchange Control Number

## X12 270/271 (Eligibility Verification)

### Eligibility Inquiry

#### Endpoint

```
POST /edi/eligibility/inquire
```

#### Request Body

```json
{
  "inquiry_id": "ELI001",
  "patient_id": "MRN123456",
  "patient_name": "Doe^John",
  "patient_dob": "19800115",
  "insurance_id": "INS123456",
  "insurance_group": "GRP001",
  "provider_id": "PROV001",
  "service_type": "30",
  "service_date": "20240108"
}
```

#### Response (202 Accepted)

```json
{
  "inquiry_id": "ELI001",
  "status": "submitted",
  "submission_date": "2024-01-08T10:30:00Z",
  "expected_response": "2024-01-08T11:00:00Z"
}
```

### Eligibility Response

#### Endpoint

```
GET /edi/eligibility/response/{inquiry_id}
```

#### Response (200 OK)

```json
{
  "inquiry_id": "ELI001",
  "patient_id": "MRN123456",
  "insurance_id": "INS123456",
  "eligibility_status": "active",
  "coverage_effective_date": "20240101",
  "coverage_termination_date": "20241231",
  "plan_name": "Blue Cross Blue Shield PPO",
  "group_number": "GRP001",
  "subscriber_id": "SUB001",
  "relationship": "self",
  "deductible": {
    "individual": 1500.00,
    "family": 3000.00,
    "individual_met": 500.00,
    "family_met": 1000.00
  },
  "copay": {
    "office_visit": 25.00,
    "specialist": 50.00,
    "emergency": 250.00,
    "lab": 0.00
  },
  "coinsurance": 20,
  "out_of_pocket_max": {
    "individual": 5000.00,
    "family": 10000.00,
    "individual_met": 1000.00,
    "family_met": 2000.00
  },
  "response_date": "2024-01-08T10:45:00Z"
}
```

## X12 835 (Remittance Advice)

### Payment Processing

#### Endpoint

```
POST /edi/payments/process
```

#### Request Body (Parsed from X12 835)

```json
{
  "remittance_id": "REM001",
  "payer_id": "PAYER001",
  "payer_name": "Blue Cross Blue Shield",
  "provider_id": "PROV001",
  "payment_date": "20240115",
  "payment_amount": 150.00,
  "claims": [
    {
      "claim_id": "CLM001",
      "claim_number": "CLM-2024-001",
      "patient_id": "MRN123456",
      "service_date": "20240108",
      "charge_amount": 150.00,
      "allowed_amount": 150.00,
      "deductible": 0.00,
      "copay": 0.00,
      "coinsurance": 0.00,
      "paid_amount": 150.00,
      "status": "paid",
      "status_code": "1",
      "status_description": "Claim paid in full"
    }
  ]
}
```

#### Response (201 Created)

```json
{
  "payment_id": "PAY001",
  "remittance_id": "REM001",
  "status": "processed",
  "payment_date": "2024-01-15",
  "payment_amount": 150.00,
  "claims_processed": 1,
  "claims_paid": 1,
  "claims_denied": 0,
  "claims_pending": 0
}
```

## Clearinghouse Configuration

### Emdeon Configuration

```json
{
  "clearinghouse": "Emdeon",
  "connection_type": "sftp",
  "host": "sftp.emdeon.com",
  "port": 22,
  "username": "provider_id",
  "password": "encrypted_password",
  "submission_path": "/outbound",
  "response_path": "/inbound",
  "submission_schedule": "daily",
  "submission_time": "23:00",
  "batch_size": 100,
  "timeout": 300,
  "retry_count": 3,
  "retry_interval": 300
}
```

### Availity Configuration

```json
{
  "clearinghouse": "Availity",
  "connection_type": "api",
  "api_url": "https://api.availity.com",
  "api_key": "encrypted_api_key",
  "api_secret": "encrypted_api_secret",
  "submission_schedule": "real-time",
  "batch_size": 1,
  "timeout": 30,
  "retry_count": 3,
  "retry_interval": 60
}
```

## EDI Validation

### Validation Rules

1. **Format Validation**: Verify X12 message structure
2. **Segment Validation**: Verify required segments are present
3. **Field Validation**: Verify field data types and lengths
4. **Code Validation**: Verify codes are valid (diagnosis, procedure, etc.)
5. **Relationship Validation**: Verify segment relationships
6. **Business Rule Validation**: Verify business rules are met

### Validation Response

```json
{
  "validation_id": "VAL001",
  "message_id": "MSG001",
  "status": "valid",
  "errors": [],
  "warnings": [],
  "validation_date": "2024-01-08T10:30:00Z"
}
```

## EDI Monitoring

### Metrics

- **Submission Rate**: Claims submitted per day
- **Acceptance Rate**: Claims accepted by clearinghouse
- **Rejection Rate**: Claims rejected by clearinghouse
- **Payment Rate**: Claims paid by insurance
- **Denial Rate**: Claims denied by insurance
- **Average Processing Time**: Time from submission to payment
- **Clearinghouse Uptime**: Percentage of time clearinghouse is available

### Alerts

- Clearinghouse connection failure
- High rejection rate (> 5%)
- High denial rate (> 10%)
- Payment delay (> 30 days)
- Unusual payment amount
- Duplicate claim submission

## Compliance

EDI integration complies with:
- X12 837 standard (Professional Claims)
- X12 835 standard (Remittance Advice)
- X12 270/271 standards (Eligibility)
- HIPAA EDI requirements
- HIPAA Security Rule for data transmission
- Indian compliance standards (DPDP Act, IT Act)
- German compliance standards (GDPR, BDSG)
