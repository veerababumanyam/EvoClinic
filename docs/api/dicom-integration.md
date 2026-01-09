# DICOM Integration - EvoClinic LIMS

## Overview

EvoClinic LIMS integrates with DICOM (Digital Imaging and Communications in Medicine) systems for radiology and pathology imaging. The platform supports DICOMweb standards for modern cloud-native integration and legacy DICOM protocols for existing PACS systems.

**Supported Standards**:
- DICOM Part 18 (DICOMweb)
- DICOM Part 10 (File Format)
- DICOM Part 11 (Media Storage)

**Supported Modalities**:
- CT (Computed Tomography)
- MR (Magnetic Resonance)
- US (Ultrasound)
- XC (External Camera Images)
- PT (Positron Emission Tomography)
- NM (Nuclear Medicine)
- CR (Computed Radiography)
- DX (Digital Radiography)
- PA (Pathology Whole Slide Imaging)

## DICOMweb API

### Base URL

```
https://api.evoclinic.local/dicom/web
```

### Authentication

DICOMweb endpoints use JWT authentication with DICOM-specific scopes:

- `dicom/studies.read`: Read DICOM studies
- `dicom/studies.write`: Create/update DICOM studies
- `dicom/series.read`: Read DICOM series
- `dicom/instances.read`: Read DICOM instances

### QIDO-RS (Query/Retrieve Information Objects)

Query DICOM studies, series, and instances.

#### GET /dicom/web/studies

Search for studies.

**Query Parameters**:
- `PatientName`: Patient name (wildcard supported)
- `PatientID`: Patient ID
- `StudyDate`: Study date range (YYYYMMDD-YYYYMMDD)
- `StudyTime`: Study time range (HHMMSS-HHMMSS)
- `StudyDescription`: Study description
- `Modality`: Modality code (CT, MR, US, etc.)
- `StudyInstanceUID`: Study Instance UID
- `limit`: Results per page (default: 100)
- `offset`: Pagination offset

**Response** (200 OK):
```json
{
  "00081110": [
    {
      "00081150": {
        "Value": ["1.2.840.10008.5.1.4.1.1.2"]
      },
      "00081155": {
        "Value": ["1.2.3.4.5.6.7.8.9"]
      }
    }
  ],
  "00081190": {
    "Value": ["https://api.evoclinic.local/dicom/web/studies/1.2.3.4.5.6.7.8.9"]
  },
  "00200010": {
    "Value": ["STU001"]
  },
  "00200011": {
    "Value": ["1"]
  },
  "00080020": {
    "Value": ["20240108"]
  },
  "00080030": {
    "Value": ["100000"]
  },
  "00080050": {
    "Value": ["ACC001"]
  },
  "00080060": {
    "Value": ["CT"]
  },
  "00080070": {
    "Value": ["GE Healthcare"]
  },
  "00080090": {
    "Value": ["DR001"]
  },
  "00081030": {
    "Value": ["Head CT"]
  },
  "00081080": {
    "Value": ["Routine"]
  },
  "00081110": {
    "Value": ["1.2.3.4.5.6.7.8.9"]
  },
  "00200013": {
    "Value": ["1"]
  },
  "00081120": {
    "Value": ["1.2.3.4.5.6.7.8.9"]
  }
}
```

#### GET /dicom/web/studies/{StudyInstanceUID}/series

Search for series within a study.

**Query Parameters**:
- `SeriesNumber`: Series number
- `SeriesDescription`: Series description
- `Modality`: Modality code
- `SeriesInstanceUID`: Series Instance UID
- `limit`: Results per page
- `offset`: Pagination offset

**Response** (200 OK): Array of series objects

#### GET /dicom/web/studies/{StudyInstanceUID}/series/{SeriesInstanceUID}/instances

Search for instances within a series.

**Query Parameters**:
- `SOPInstanceUID`: SOP Instance UID
- `InstanceNumber`: Instance number
- `limit`: Results per page
- `offset`: Pagination offset

**Response** (200 OK): Array of instance objects

### WADO-RS (Web Access to DICOM Objects)

Retrieve DICOM objects.

#### GET /dicom/web/studies/{StudyInstanceUID}

Retrieve all instances in a study.

**Query Parameters**:
- `accept`: Response format (application/dicom, application/octet-stream)

**Response** (200 OK): DICOM instances (multipart/related)

#### GET /dicom/web/studies/{StudyInstanceUID}/series/{SeriesInstanceUID}

Retrieve all instances in a series.

**Response** (200 OK): DICOM instances (multipart/related)

#### GET /dicom/web/studies/{StudyInstanceUID}/series/{SeriesInstanceUID}/instances/{SOPInstanceUID}

Retrieve a specific instance.

**Query Parameters**:
- `accept`: Response format

**Response** (200 OK): DICOM instance

#### GET /dicom/web/studies/{StudyInstanceUID}/series/{SeriesInstanceUID}/instances/{SOPInstanceUID}/frames/{FrameNumber}

Retrieve a specific frame from a multi-frame instance.

**Query Parameters**:
- `accept`: Response format (image/jpeg, image/png, image/jp2)

**Response** (200 OK): Frame image

### STOW-RS (Store DICOM Objects)

Upload DICOM objects.

#### POST /dicom/web/studies

Upload DICOM instances.

**Request Headers**:
- `Content-Type: multipart/related; type="application/dicom"`

**Request Body**: Multipart DICOM instances

**Response** (200 OK):
```json
{
  "00081190": {
    "Value": ["https://api.evoclinic.local/dicom/web/studies/1.2.3.4.5.6.7.8.9"]
  }
}
```

#### POST /dicom/web/studies/{StudyInstanceUID}

Upload instances to existing study.

**Request Headers**:
- `Content-Type: multipart/related; type="application/dicom"`

**Request Body**: Multipart DICOM instances

**Response** (200 OK): Upload confirmation

## DICOM Metadata

### Study Metadata

```json
{
  "StudyInstanceUID": "1.2.3.4.5.6.7.8.9",
  "StudyID": "STU001",
  "StudyDate": "20240108",
  "StudyTime": "100000",
  "StudyDescription": "Head CT",
  "AccessionNumber": "ACC001",
  "ReferringPhysicianName": "DR001",
  "PatientName": "Doe^John",
  "PatientID": "MRN123456",
  "PatientBirthDate": "19800115",
  "PatientSex": "M",
  "PatientAge": "043Y",
  "PatientWeight": "75",
  "PatientSize": "180",
  "Modality": "CT",
  "Manufacturer": "GE Healthcare",
  "ManufacturerModelName": "LightSpeed VCT",
  "InstitutionName": "Springfield Medical Center",
  "InstitutionAddress": "123 Main St, Springfield, IL 62701",
  "StationName": "CT-01",
  "SeriesCount": 3,
  "InstanceCount": 150
}
```

### Series Metadata

```json
{
  "SeriesInstanceUID": "1.2.3.4.5.6.7.8.9.1",
  "SeriesNumber": "1",
  "SeriesDescription": "Head CT Axial",
  "Modality": "CT",
  "SeriesDate": "20240108",
  "SeriesTime": "100000",
  "BodyPartExamined": "HEAD",
  "SeriesProtocolName": "Head CT Routine",
  "ReferencedImageSequence": [],
  "InstanceCount": 50
}
```

### Instance Metadata

```json
{
  "SOPInstanceUID": "1.2.3.4.5.6.7.8.9.1.1",
  "SOPClassUID": "1.2.840.10008.5.1.4.1.1.2",
  "InstanceNumber": "1",
  "InstanceCreationDate": "20240108",
  "InstanceCreationTime": "100000",
  "ContentDate": "20240108",
  "ContentTime": "100000",
  "AcquisitionDate": "20240108",
  "AcquisitionTime": "100000",
  "AcquisitionNumber": "1",
  "ReferencedImageSequence": [],
  "ImagePositionPatient": ["-100.0", "-100.0", "0.0"],
  "ImageOrientationPatient": ["1.0", "0.0", "0.0", "0.0", "1.0", "0.0"],
  "SliceLocation": "0.0",
  "SliceThickness": "5.0",
  "SpacingBetweenSlices": "5.0",
  "SamplesPerPixel": "1",
  "PhotometricInterpretation": "MONOCHROME2",
  "Rows": "512",
  "Columns": "512",
  "BitsAllocated": "16",
  "BitsStored": "12",
  "HighBit": "11",
  "PixelRepresentation": "0",
  "WindowCenter": "40",
  "WindowWidth": "400",
  "RescaleIntercept": "-1024",
  "RescaleSlope": "1"
}
```

## Storage Tiering Strategy

EvoClinic implements intelligent storage tiering for DICOM data:

### Tier 1: Hot Storage (SSD)

- **Duration**: Last 30 days
- **Access**: Immediate (< 100ms)
- **Use Case**: Active studies, recent cases
- **Storage**: Local SSD or NVMe

### Tier 2: Warm Storage (HDD)

- **Duration**: 31-365 days
- **Access**: Fast (< 1 second)
- **Use Case**: Recent archives, occasional access
- **Storage**: Network-attached storage (NAS)

### Tier 3: Cold Storage (Object Storage)

- **Duration**: > 365 days
- **Access**: Slow (minutes to hours)
- **Use Case**: Long-term archives, compliance
- **Storage**: S3-compatible object storage (AWS S3, MinIO)

### Tier 4: Compliance Archive (WORM)

- **Duration**: Indefinite
- **Access**: Restricted
- **Use Case**: Legal holds, regulatory compliance
- **Storage**: Write-Once-Read-Many (WORM) storage

### Automatic Tiering Policy

```json
{
  "tiering_policy": {
    "hot_to_warm": {
      "days": 30,
      "condition": "study_age > 30 days AND no_access_in_7_days"
    },
    "warm_to_cold": {
      "days": 365,
      "condition": "study_age > 365 days AND no_access_in_30_days"
    },
    "cold_to_compliance": {
      "days": 2555,
      "condition": "study_age > 7 years AND compliance_hold = true"
    }
  }
}
```

## OHIF Viewer Integration

EvoClinic integrates with OHIF (Open Health Imaging Foundation) viewer for web-based image viewing.

### Viewer URL

```
https://viewer.evoclinic.local/?studyInstanceUIDs=1.2.3.4.5.6.7.8.9
```

### Viewer Configuration

```json
{
  "viewer": {
    "url": "https://viewer.evoclinic.local",
    "dicom_web_url": "https://api.evoclinic.local/dicom/web",
    "auth_token": "jwt_token",
    "tools": [
      "Zoom",
      "Pan",
      "WindowLevel",
      "Probe",
      "Length",
      "Angle",
      "EllipticalRoi",
      "RectangleRoi",
      "FreehandRoi",
      "Magnify",
      "StackScroll",
      "Invert",
      "Flip",
      "Rotate",
      "Reset"
    ],
    "annotations": true,
    "measurements": true,
    "export": true
  }
}
```

## AI-Powered Analysis

EvoClinic integrates AI models for automated image analysis:

### Supported AI Models

- **Radiology AI**: Detects abnormalities in CT, MR, and X-ray images
- **Pathology AI**: Analyzes whole slide images for cancer detection
- **Segmentation AI**: Segments organs and lesions
- **Quantification AI**: Measures lesion size and volume

### AI Analysis Workflow

1. **Image Upload**: DICOM instances uploaded to system
2. **Preprocessing**: Images normalized and prepared for analysis
3. **Model Inference**: AI model processes images
4. **Result Generation**: Analysis results generated
5. **Annotation**: Results annotated on images
6. **Report Generation**: AI findings included in diagnostic report

### Example AI Result

```json
{
  "analysis_id": "ai-001",
  "study_id": "1.2.3.4.5.6.7.8.9",
  "model_name": "Radiology AI v2.1",
  "model_version": "2.1.0",
  "analysis_date": "2024-01-08T10:30:00Z",
  "findings": [
    {
      "finding_id": "finding-001",
      "finding_type": "nodule",
      "location": "right_upper_lobe",
      "size_mm": 8.5,
      "confidence": 0.92,
      "malignancy_risk": 0.45,
      "recommendation": "Follow-up CT in 3 months",
      "coordinates": {
        "x": 256,
        "y": 256,
        "z": 25
      }
    }
  ],
  "summary": "Small nodule detected in right upper lobe with low malignancy risk. Follow-up imaging recommended.",
  "status": "completed"
}
```

## DICOM Anonymization

EvoClinic supports DICOM anonymization for privacy protection:

### Anonymization Profile

```json
{
  "anonymization_profile": {
    "remove_identifiers": true,
    "remove_dates": false,
    "date_offset_days": 0,
    "remove_descriptors": false,
    "remove_device_identifiers": false,
    "remove_institution_identifiers": false,
    "remove_comments": true,
    "keep_safe_private_tags": true,
    "replace_uids": true,
    "uid_mapping": {}
  }
}
```

### Anonymization Process

1. **Identify PHI**: Scan DICOM tags for protected health information
2. **Apply Rules**: Apply anonymization rules based on profile
3. **Replace UIDs**: Replace Study/Series/Instance UIDs with new values
4. **Store Mapping**: Store UID mapping for re-identification if needed
5. **Verify**: Verify anonymization was successful

## Compliance

DICOM integration complies with:
- DICOM Part 18 (DICOMweb) standard
- DICOM Part 10 (File Format) standard
- HIPAA requirements for PHI protection
- Indian compliance standards (DPDP Act, IT Act)
- German compliance standards (GDPR, BDSG)
- GDPR requirements for data minimization
- NIST Cybersecurity Framework for security
