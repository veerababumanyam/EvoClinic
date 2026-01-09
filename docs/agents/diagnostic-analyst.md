# Diagnostic Analyst Agent - EvoClinic LIMS

## Overview

The Diagnostic Analyst Agent provides AI-powered pre-screening and triage for laboratory results. It analyzes test results, identifies patterns, performs auto-validation, and flags cases requiring human review.

**Agent Type**: Clinical Decision Support

**Primary Responsibilities**:
- AI-powered result triage and prioritization
- Automated result validation
- Genomic pre-analysis and variant identification
- Case matching and similar case identification
- Critical value detection and alerting

**Requirements**: 4.1-6.4

## Architecture

### Core Components

1. **Triage Engine**: Analyzes results and assigns priority
2. **Validation Engine**: Validates results against rules
3. **Genomic Analyzer**: Processes genomic data and variants
4. **Case Matcher**: Identifies similar historical cases
5. **Alert Manager**: Generates alerts for critical findings

### AI Models

1. **Result Classification Model**: Classifies results as normal/abnormal
2. **Genomic Variant Classifier**: Classifies variants as pathogenic/benign
3. **Case Similarity Model**: Identifies similar cases using embeddings
4. **Critical Value Detector**: Detects critical values
5. **Pattern Recognition Model**: Identifies unusual patterns

## Result Triage Workflow

### Triage Process

```
1. Receive Result
   ↓
2. Extract Result Data
   ↓
3. Analyze Result Value
   ↓
4. Check Reference Ranges
   ↓
5. Detect Critical Values
   ↓
6. Identify Patterns
   ↓
7. Assign Priority
   ↓
8. Generate Alerts
   ↓
9. Route to Pathologist
```

### Triage Score Calculation

```
Triage Score = (w1 × Abnormality) + (w2 × Criticality) + (w3 × Complexity) + (w4 × Risk)

Where:
- Abnormality: Deviation from reference range (0-100)
- Criticality: Severity of abnormality (0-100)
- Complexity: Complexity of case (0-100)
- Risk: Patient risk factors (0-100)

Weights:
- w1 = 0.40 (Abnormality importance)
- w2 = 0.35 (Criticality importance)
- w3 = 0.15 (Complexity importance)
- w4 = 0.10 (Risk importance)
```

### Priority Assignment

- **Critical (Score > 80)**: Immediate review required
- **High (Score 60-80)**: Priority review within 1 hour
- **Medium (Score 40-60)**: Standard review within 4 hours
- **Low (Score < 40)**: Routine review within 24 hours

## Result Validation

### Validation Rules

#### 1. Reference Range Validation

```
IF result_value < reference_range_low OR result_value > reference_range_high
THEN flag_as_abnormal()
```

#### 2. Delta Check Validation

```
IF |current_result - previous_result| > delta_threshold
THEN flag_for_review()
```

#### 3. Critical Value Detection

```
IF result_value < critical_low OR result_value > critical_high
THEN generate_critical_alert()
```

#### 4. Duplicate Detection

```
IF result_value == previous_result AND timestamp_difference < 1_hour
THEN flag_as_duplicate()
```

#### 5. Instrument Validation

```
IF instrument_status != "operational" OR qc_status != "pass"
THEN flag_result_as_invalid()
```

### Validation Response

```json
{
  "result_id": "RES001",
  "validation_status": "valid|invalid|review_required",
  "validations": [
    {
      "validation_type": "reference_range",
      "status": "pass",
      "message": "Result within reference range"
    },
    {
      "validation_type": "delta_check",
      "status": "fail",
      "message": "Result differs significantly from previous value",
      "previous_value": 95,
      "current_value": 150,
      "delta": 55,
      "threshold": 30
    }
  ],
  "flags": ["abnormal", "delta_check_fail"],
  "priority": "high",
  "recommended_action": "review_required"
}
```

## Genomic Pre-Analysis

### Variant Identification

#### Workflow

```
1. Receive Genomic Data
   ↓
2. Quality Control
   ↓
3. Variant Calling
   ↓
4. Variant Annotation
   ↓
5. Pathogenicity Assessment
   ↓
6. Report Generation
```

#### Variant Annotation

```json
{
  "variant_id": "VAR001",
  "chromosome": "17",
  "position": 41244394,
  "reference_allele": "A",
  "alternate_allele": "G",
  "variant_type": "SNV",
  "gene": "BRCA1",
  "transcript": "NM_007294.3",
  "hgvs_nomenclature": "c.68_69delAG",
  "protein_change": "p.Glu23fs",
  "consequence": "frameshift_variant",
  "gnomad_frequency": 0.00001,
  "clinvar_significance": "pathogenic",
  "pathogenicity_score": 0.95,
  "inheritance_pattern": "autosomal_dominant",
  "clinical_significance": "pathogenic",
  "disease_association": "Hereditary breast and ovarian cancer syndrome",
  "recommendation": "Report to clinician"
}
```

### Pathogenicity Assessment

```
Pathogenicity Score = (w1 × Conservation) + (w2 × Frequency) + (w3 × Prediction) + (w4 × ClinVar)

Where:
- Conservation: Evolutionary conservation score (0-100)
- Frequency: Population frequency (0-100, inverted)
- Prediction: In silico prediction score (0-100)
- ClinVar: ClinVar significance (0-100)

Weights:
- w1 = 0.25
- w2 = 0.25
- w3 = 0.25
- w4 = 0.25
```

### Variant Classification

- **Pathogenic (Score > 0.8)**: Likely disease-causing
- **Likely Pathogenic (Score 0.6-0.8)**: Probably disease-causing
- **Uncertain Significance (Score 0.4-0.6)**: Unknown significance
- **Likely Benign (Score 0.2-0.4)**: Probably not disease-causing
- **Benign (Score < 0.2)**: Not disease-causing

## Case Matching

### Similar Case Identification

#### Workflow

```
1. Extract Case Features
   ↓
2. Generate Case Embedding
   ↓
3. Search Vector Database
   ↓
4. Calculate Similarity Scores
   ↓
5. Rank Similar Cases
   ↓
6. Return Top Matches
```

#### Case Features

```json
{
  "case_id": "CASE001",
  "patient_age": 45,
  "patient_gender": "F",
  "diagnosis": "E11.9",
  "test_results": {
    "glucose": 150,
    "hba1c": 7.5,
    "creatinine": 1.2
  },
  "clinical_history": "Type 2 diabetes, hypertension",
  "medications": ["metformin", "lisinopril"],
  "comorbidities": ["hypertension", "obesity"]
}
```

#### Similarity Calculation

```
Similarity = cosine_similarity(current_case_embedding, historical_case_embedding)

Where:
- Similarity ranges from 0 (completely different) to 1 (identical)
- Cases with similarity > 0.8 are considered highly similar
```

#### Similar Cases Response

```json
{
  "current_case_id": "CASE001",
  "similar_cases": [
    {
      "case_id": "CASE002",
      "similarity_score": 0.92,
      "patient_age": 44,
      "patient_gender": "F",
      "diagnosis": "E11.9",
      "outcome": "well_controlled",
      "treatment": "metformin + lisinopril",
      "follow_up": "3_months"
    },
    {
      "case_id": "CASE003",
      "similarity_score": 0.87,
      "patient_age": 46,
      "patient_gender": "F",
      "diagnosis": "E11.9",
      "outcome": "poorly_controlled",
      "treatment": "metformin + insulin",
      "follow_up": "1_month"
    }
  ]
}
```

## Critical Value Detection

### Critical Value Thresholds

```json
{
  "critical_values": [
    {
      "test_code": "2345-7",
      "test_name": "Glucose",
      "critical_low": 40,
      "critical_high": 500,
      "unit": "mg/dL"
    },
    {
      "test_code": "2951-2",
      "test_name": "Sodium",
      "critical_low": 120,
      "critical_high": 160,
      "unit": "mEq/L"
    },
    {
      "test_code": "2823-3",
      "test_name": "Potassium",
      "critical_low": 2.5,
      "critical_high": 6.5,
      "unit": "mEq/L"
    }
  ]
}
```

### Critical Value Alert

```json
{
  "alert_id": "ALT001",
  "alert_type": "critical_value",
  "severity": "critical",
  "result_id": "RES001",
  "test_code": "2345-7",
  "test_name": "Glucose",
  "result_value": 35,
  "critical_threshold": 40,
  "patient_id": "MRN123456",
  "patient_name": "Doe^John",
  "ordering_provider": "DR001",
  "alert_time": "2024-01-08T10:30:00Z",
  "notification_status": "sent",
  "recipients": [
    {
      "recipient_id": "USR001",
      "recipient_name": "Dr. Smith",
      "recipient_role": "pathologist",
      "notification_method": "sms|email|system"
    }
  ]
}
```

## Auto-Validation Rules

### Rule Engine

```json
{
  "rules": [
    {
      "rule_id": "RULE001",
      "rule_name": "Glucose in normal range",
      "condition": "glucose >= 70 AND glucose <= 100",
      "action": "auto_validate",
      "confidence": 0.95
    },
    {
      "rule_id": "RULE002",
      "rule_name": "Hemoglobin A1C consistent with glucose",
      "condition": "hba1c_expected = glucose_average / 30; ABS(hba1c - hba1c_expected) < 1",
      "action": "auto_validate",
      "confidence": 0.90
    },
    {
      "rule_id": "RULE003",
      "rule_name": "Creatinine consistent with eGFR",
      "condition": "egfr_calculated = 186 * (creatinine ^ -1.154) * (age ^ -0.203); ABS(egfr - egfr_calculated) < 10",
      "action": "auto_validate",
      "confidence": 0.85
    }
  ]
}
```

### Rule Evaluation

```
FOR each rule in rules:
  IF condition is true:
    IF confidence > threshold (default 0.80):
      auto_validate_result()
    ELSE:
      flag_for_review()
```

## Configuration

### Triage Configuration

```json
{
  "triage": {
    "weights": {
      "abnormality": 0.40,
      "criticality": 0.35,
      "complexity": 0.15,
      "risk": 0.10
    },
    "priority_thresholds": {
      "critical": 80,
      "high": 60,
      "medium": 40,
      "low": 0
    },
    "auto_validation_confidence_threshold": 0.80
  }
}
```

### Genomic Configuration

```json
{
  "genomics": {
    "variant_calling": {
      "min_depth": 20,
      "min_quality": 30,
      "min_allele_frequency": 0.01
    },
    "pathogenicity_weights": {
      "conservation": 0.25,
      "frequency": 0.25,
      "prediction": 0.25,
      "clinvar": 0.25
    },
    "pathogenicity_thresholds": {
      "pathogenic": 0.80,
      "likely_pathogenic": 0.60,
      "uncertain": 0.40,
      "likely_benign": 0.20
    }
  }
}
```

### Case Matching Configuration

```json
{
  "case_matching": {
    "similarity_threshold": 0.80,
    "max_similar_cases": 10,
    "features": [
      "age",
      "gender",
      "diagnosis",
      "test_results",
      "clinical_history",
      "medications",
      "comorbidities"
    ]
  }
}
```

## Monitoring and Metrics

### Performance Metrics

1. **Validation Accuracy**: Percentage of auto-validated results that are correct
2. **Triage Accuracy**: Percentage of correctly prioritized cases
3. **Critical Value Detection Rate**: Percentage of critical values detected
4. **False Positive Rate**: Percentage of false alerts
5. **Case Matching Accuracy**: Percentage of correctly matched cases
6. **Processing Time**: Average time to process result

### Monitoring Thresholds

- **Validation Accuracy Alert**: If accuracy falls below 95%
- **Triage Accuracy Alert**: If accuracy falls below 90%
- **Critical Value Detection Alert**: If detection rate falls below 99%
- **False Positive Alert**: If false positive rate exceeds 5%
- **Processing Time Alert**: If average processing time exceeds 5 seconds

## Integration Points

### External Systems

1. **Laboratory Information System**: Result data
2. **Electronic Health Record**: Patient history and clinical data
3. **Genomic Database**: Variant annotation and pathogenicity data
4. **Vector Database**: Case embeddings and similarity search
5. **Notification System**: Alerts and notifications
6. **Audit System**: Compliance logging

### API Endpoints

- `POST /api/results/validate`: Validate result
- `POST /api/results/triage`: Triage result
- `POST /api/genomics/analyze`: Analyze genomic data
- `GET /api/cases/similar`: Find similar cases
- `GET /api/critical-values`: Get critical value thresholds
- `POST /api/alerts/critical-value`: Create critical value alert

## Compliance

Diagnostic Analyst Agent complies with:
- NABL requirements for result validation
- NABH requirements for clinical decision support
- ICMR guidelines for testing algorithms
- HIPAA requirements for PHI protection
- Indian compliance standards (DPDP Act, IT Act)
- German compliance standards (GDPR, BDSG)
