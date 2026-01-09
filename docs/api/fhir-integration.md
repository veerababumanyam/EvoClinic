# FHIR R4 Integration - EvoClinic LIMS

## Overview

EvoClinic LIMS implements FHIR R4 (Fast Healthcare Interoperability Resources Release 4) for healthcare data exchange with external systems including EHRs, HIEs, and other healthcare applications. The implementation focuses on laboratory-specific resources: Patient, ServiceRequest, DiagnosticReport, and Observation.

**FHIR Base URL**: `https://api.evoclinic.local/fhir/r4`

**Supported Resources**:
- Patient
- ServiceRequest (orders)
- DiagnosticReport (reports)
- Observation (results)
- Specimen
- Organization
- Practitioner

## Authentication

FHIR endpoints use the same JWT authentication as REST API. Additionally, SMART on FHIR authentication is supported for EHR integration.

### SMART on FHIR

EvoClinic supports SMART on FHIR for secure EHR integration:

1. EHR redirects user to: `https://auth.evoclinic.local/authorize?client_id=...&redirect_uri=...&scope=...&state=...`
2. User authenticates and grants permissions
3. Authorization server redirects to EHR with authorization code
4. EHR exchanges code for access token
5. EHR uses access token to access FHIR resources

**Supported Scopes**:
- `patient/Patient.read`: Read patient data
- `patient/ServiceRequest.write`: Create/update orders
- `patient/DiagnosticReport.read`: Read reports
- `patient/Observation.read`: Read results
- `user/Patient.read`: Read any patient
- `user/ServiceRequest.write`: Create/update any order
- `user/DiagnosticReport.read`: Read any report

## Patient Resource

### Patient Profile

EvoClinic implements a custom Patient profile extending FHIR R4 Patient resource with laboratory-specific extensions.

#### GET /fhir/r4/Patient/{id}

Retrieve patient by FHIR ID.

**Response** (200 OK):
```json
{
  "resourceType": "Patient",
  "id": "patient-123",
  "meta": {
    "profile": ["http://evoclinic.local/fhir/StructureDefinition/Patient"],
    "lastUpdated": "2024-01-08T10:30:00Z"
  },
  "identifier": [
    {
      "system": "http://evoclinic.local/mrn",
      "value": "MRN123456"
    },
    {
      "system": "http://evoclinic.local/patient-id",
      "value": "patient-123"
    }
  ],
  "name": [
    {
      "use": "official",
      "family": "Doe",
      "given": ["John"]
    }
  ],
  "gender": "male",
  "birthDate": "1980-01-15",
  "address": [
    {
      "use": "home",
      "line": ["123 Main St"],
      "city": "Springfield",
      "state": "IL",
      "postalCode": "62701",
      "country": "USA"
    }
  ],
  "telecom": [
    {
      "system": "phone",
      "value": "+1-555-0123",
      "use": "mobile"
    },
    {
      "system": "email",
      "value": "john.doe@example.com"
    }
  ],
  "contact": [
    {
      "relationship": [
        {
          "coding": [
            {
              "system": "http://terminology.hl7.org/CodeSystem/v2-0131",
              "code": "N",
              "display": "Next-of-kin"
            }
          ]
        }
      ],
      "name": {
        "family": "Doe",
        "given": ["Jane"]
      },
      "telecom": [
        {
          "system": "phone",
          "value": "+1-555-0124"
        }
      ]
    }
  ],
  "extension": [
    {
      "url": "http://evoclinic.local/fhir/StructureDefinition/insurance-id",
      "valueString": "INS123456"
    },
    {
      "url": "http://evoclinic.local/fhir/StructureDefinition/preferred-facility",
      "valueReference": {
        "reference": "Organization/facility-001"
      }
    }
  ]
}
```

#### POST /fhir/r4/Patient

Create a new patient.

**Request Body**: Patient resource (as above)

**Response** (201 Created): Created Patient resource with assigned ID

#### PUT /fhir/r4/Patient/{id}

Update patient information.

**Request Body**: Updated Patient resource

**Response** (200 OK): Updated Patient resource

#### GET /fhir/r4/Patient

Search for patients.

**Query Parameters**:
- `identifier`: Search by identifier (MRN, patient ID)
- `name`: Search by name
- `birthdate`: Search by birth date
- `gender`: Search by gender
- `address-city`: Search by city
- `_count`: Results per page (default: 50)
- `_offset`: Pagination offset

**Response** (200 OK):
```json
{
  "resourceType": "Bundle",
  "type": "searchset",
  "total": 100,
  "link": [
    {
      "relation": "self",
      "url": "https://api.evoclinic.local/fhir/r4/Patient?name=Doe&_count=50"
    },
    {
      "relation": "next",
      "url": "https://api.evoclinic.local/fhir/r4/Patient?name=Doe&_count=50&_offset=50"
    }
  ],
  "entry": [
    {
      "fullUrl": "https://api.evoclinic.local/fhir/r4/Patient/patient-123",
      "resource": {...}
    }
  ]
}
```

## ServiceRequest Resource (Orders)

### ServiceRequest Profile

EvoClinic implements a custom ServiceRequest profile for laboratory test orders.

#### POST /fhir/r4/ServiceRequest

Create a new test order via FHIR.

**Request Body**:
```json
{
  "resourceType": "ServiceRequest",
  "status": "active",
  "intent": "order",
  "category": [
    {
      "coding": [
        {
          "system": "http://snomed.info/sct",
          "code": "108252007",
          "display": "Laboratory procedure"
        }
      ]
    }
  ],
  "code": {
    "coding": [
      {
        "system": "http://loinc.org",
        "code": "2345-7",
        "display": "Glucose [Mass/volume] in Serum or Plasma"
      }
    ]
  },
  "subject": {
    "reference": "Patient/patient-123"
  },
  "encounter": {
    "reference": "Encounter/encounter-456"
  },
  "authoredOn": "2024-01-08T10:00:00Z",
  "requester": {
    "reference": "Practitioner/practitioner-789"
  },
  "performer": [
    {
      "reference": "Organization/facility-001"
    }
  ],
  "reasonCode": [
    {
      "coding": [
        {
          "system": "http://snomed.info/sct",
          "code": "44054006",
          "display": "Diabetes mellitus"
        }
      ]
    }
  ],
  "priority": "routine",
  "specimen": [
    {
      "reference": "Specimen/specimen-001"
    }
  ],
  "extension": [
    {
      "url": "http://evoclinic.local/fhir/StructureDefinition/clinical-indication",
      "valueString": "Routine diabetes monitoring"
    },
    {
      "url": "http://evoclinic.local/fhir/StructureDefinition/special-instructions",
      "valueString": "Fasting sample required"
    }
  ]
}
```

**Response** (201 Created): Created ServiceRequest with assigned ID

#### GET /fhir/r4/ServiceRequest/{id}

Retrieve order details.

**Response** (200 OK): ServiceRequest resource

#### PUT /fhir/r4/ServiceRequest/{id}

Update order status.

**Request Body**:
```json
{
  "resourceType": "ServiceRequest",
  "id": "sr-123",
  "status": "completed",
  ...
}
```

**Response** (200 OK): Updated ServiceRequest

#### GET /fhir/r4/ServiceRequest

Search for orders.

**Query Parameters**:
- `subject`: Filter by patient (reference)
- `status`: Filter by status (active|completed|cancelled)
- `authored`: Filter by date range
- `performer`: Filter by facility
- `_count`: Results per page
- `_offset`: Pagination offset

**Response** (200 OK): Bundle of ServiceRequest resources

## DiagnosticReport Resource (Reports)

### DiagnosticReport Profile

EvoClinic implements a custom DiagnosticReport profile for laboratory reports.

#### POST /fhir/r4/DiagnosticReport

Create a diagnostic report.

**Request Body**:
```json
{
  "resourceType": "DiagnosticReport",
  "status": "final",
  "category": [
    {
      "coding": [
        {
          "system": "http://terminology.hl7.org/CodeSystem/v2-0074",
          "code": "LAB",
          "display": "Laboratory"
        }
      ]
    }
  ],
  "code": {
    "coding": [
      {
        "system": "http://loinc.org",
        "code": "24357-6",
        "display": "Glucose [Mass/volume] in Serum or Plasma"
      }
    ]
  },
  "subject": {
    "reference": "Patient/patient-123"
  },
  "encounter": {
    "reference": "Encounter/encounter-456"
  },
  "effectiveDateTime": "2024-01-08T10:30:00Z",
  "issued": "2024-01-08T11:00:00Z",
  "performer": [
    {
      "reference": "Organization/facility-001"
    }
  ],
  "result": [
    {
      "reference": "Observation/obs-001"
    }
  ],
  "conclusion": "Glucose level within normal range",
  "conclusionCode": [
    {
      "coding": [
        {
          "system": "http://snomed.info/sct",
          "code": "165779002",
          "display": "Normal"
        }
      ]
    }
  ]
}
```

**Response** (201 Created): Created DiagnosticReport

#### GET /fhir/r4/DiagnosticReport/{id}

Retrieve report.

**Response** (200 OK): DiagnosticReport resource

#### GET /fhir/r4/DiagnosticReport

Search for reports.

**Query Parameters**:
- `subject`: Filter by patient
- `status`: Filter by status (preliminary|final|amended|cancelled)
- `date`: Filter by date range
- `performer`: Filter by facility
- `_count`: Results per page

**Response** (200 OK): Bundle of DiagnosticReport resources

## Observation Resource (Results)

### Observation Profile

EvoClinic implements a custom Observation profile for individual test results.

#### POST /fhir/r4/Observation

Submit a test result.

**Request Body**:
```json
{
  "resourceType": "Observation",
  "status": "final",
  "category": [
    {
      "coding": [
        {
          "system": "http://terminology.hl7.org/CodeSystem/observation-category",
          "code": "laboratory",
          "display": "Laboratory"
        }
      ]
    }
  ],
  "code": {
    "coding": [
      {
        "system": "http://loinc.org",
        "code": "2345-7",
        "display": "Glucose [Mass/volume] in Serum or Plasma"
      }
    ]
  },
  "subject": {
    "reference": "Patient/patient-123"
  },
  "encounter": {
    "reference": "Encounter/encounter-456"
  },
  "effectiveDateTime": "2024-01-08T10:30:00Z",
  "issued": "2024-01-08T11:00:00Z",
  "performer": [
    {
      "reference": "Organization/facility-001"
    }
  ],
  "valueQuantity": {
    "value": 95,
    "unit": "mg/dL",
    "system": "http://unitsofmeasure.org",
    "code": "mg/dL"
  },
  "referenceRange": [
    {
      "low": {
        "value": 70,
        "unit": "mg/dL"
      },
      "high": {
        "value": 100,
        "unit": "mg/dL"
      }
    }
  ],
  "interpretation": [
    {
      "coding": [
        {
          "system": "http://terminology.hl7.org/CodeSystem/v3-ObservationInterpretation",
          "code": "N",
          "display": "Normal"
        }
      ]
    }
  ],
  "specimen": {
    "reference": "Specimen/specimen-001"
  }
}
```

**Response** (201 Created): Created Observation

#### GET /fhir/r4/Observation/{id}

Retrieve result.

**Response** (200 OK): Observation resource

#### GET /fhir/r4/Observation

Search for results.

**Query Parameters**:
- `subject`: Filter by patient
- `code`: Filter by test code (LOINC)
- `date`: Filter by date range
- `status`: Filter by status
- `_count`: Results per page

**Response** (200 OK): Bundle of Observation resources

## Specimen Resource

#### POST /fhir/r4/Specimen

Create specimen record.

**Request Body**:
```json
{
  "resourceType": "Specimen",
  "status": "available",
  "type": {
    "coding": [
      {
        "system": "http://snomed.info/sct",
        "code": "119297000",
        "display": "Blood specimen"
      }
    ]
  },
  "subject": {
    "reference": "Patient/patient-123"
  },
  "collection": {
    "collectedDateTime": "2024-01-08T10:00:00Z",
    "method": {
      "coding": [
        {
          "system": "http://snomed.info/sct",
          "code": "29240004",
          "display": "Venipuncture"
        }
      ]
    }
  },
  "container": [
    {
      "type": {
        "text": "EDTA tube"
      },
      "capacity": {
        "value": 5,
        "unit": "mL"
      }
    }
  ]
}
```

**Response** (201 Created): Created Specimen

## Terminology Bindings

EvoClinic uses standard FHIR terminology systems:

- **LOINC** (http://loinc.org): Laboratory test codes
- **SNOMED CT** (http://snomed.info/sct): Clinical concepts
- **HL7 v2** (http://terminology.hl7.org): HL7 v2 codes
- **UCUM** (http://unitsofmeasure.org): Units of measure
- **ICD-10** (http://hl7.org/fhir/sid/icd-10): Diagnosis codes
- **CPT** (http://www.ama-assn.org/go/cpt): Procedure codes

## Bulk Data Export

EvoClinic supports FHIR Bulk Data Export for large-scale data retrieval.

#### GET /fhir/r4/$export

Initiate bulk export of all resources.

**Query Parameters**:
- `_type`: Comma-separated resource types to export
- `_since`: Export only resources modified since date
- `_outputFormat`: Output format (application/fhir+ndjson)

**Response** (202 Accepted):
```json
{
  "transactionTime": "2024-01-08T10:00:00Z",
  "request": "https://api.evoclinic.local/fhir/r4/$export?_type=Patient,Observation",
  "requiresAccessToken": true,
  "output": [
    {
      "type": "Patient",
      "url": "https://storage.evoclinic.local/export/patient-001.ndjson"
    },
    {
      "type": "Observation",
      "url": "https://storage.evoclinic.local/export/observation-001.ndjson"
    }
  ],
  "error": []
}
```

## Subscriptions

EvoClinic supports FHIR Subscriptions for real-time event notifications.

#### POST /fhir/r4/Subscription

Create a subscription.

**Request Body**:
```json
{
  "resourceType": "Subscription",
  "status": "active",
  "reason": "Monitor for new lab results",
  "criteria": "Observation?status=final",
  "channel": {
    "type": "rest-hook",
    "endpoint": "https://ehr.example.com/fhir/webhook",
    "payload": "application/fhir+json",
    "header": [
      "Authorization: Bearer token"
    ]
  }
}
```

**Response** (201 Created): Created Subscription

## Error Handling

FHIR error responses use OperationOutcome resource:

```json
{
  "resourceType": "OperationOutcome",
  "issue": [
    {
      "severity": "error",
      "code": "invalid",
      "details": {
        "coding": [
          {
            "system": "http://terminology.hl7.org/CodeSystem/operation-outcome",
            "code": "MSG_PARAM_INVALID",
            "display": "Parameter invalid"
          }
        ]
      },
      "diagnostics": "Patient identifier is required"
    }
  ]
}
```

## Compliance

FHIR implementation complies with:
- FHIR R4 specification
- HL7 FHIR Security and Privacy guidance
- HIPAA requirements for PHI protection
- Indian compliance standards (DPDP Act, IT Act)
- German compliance standards (GDPR, BDSG)
