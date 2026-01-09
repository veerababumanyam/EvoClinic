# Safety Agents - EvoClinic LIMS

## Overview

Safety Agents are specialized AI agents designed to detect and prevent patient safety issues through continuous monitoring of laboratory results. They implement clinical decision support rules to identify dangerous patterns and alert clinicians.

**Agent Type**: Patient Safety & Quality Control

**Primary Responsibilities**:
- Delta check monitoring for result anomalies
- Hyponatremia watchdog for critical electrolyte abnormalities
- IV contamination detection
- Critical value alerting
- Patient safety incident prevention

**Requirements**: 7.1-9.4

## Architecture

### Core Components

1. **Delta Check Engine**: Monitors result changes over time
2. **Hyponatremia Watchdog**: Detects dangerous sodium levels
3. **Contamination Detector**: Identifies specimen contamination
4. **Alert Manager**: Generates and routes safety alerts
5. **Audit Logger**: Logs all safety events

### Safety Monitoring Pipeline

```
1. Receive Result
   ↓
2. Extract Patient History
   ↓
3. Run Safety Checks
   ↓
4. Evaluate Thresholds
   ↓
5. Generate Alerts
   ↓
6. Route to Clinician
   ↓
7. Log Event
```

## Delta Check Agent

### Overview

The Delta Check Agent monitors changes in laboratory results over time to detect anomalies that may indicate specimen problems, patient deterioration, or analytical errors.

### Delta Check Algorithm

#### Time-Adjusted Delta Check (CLSI EP33)

```
Delta = |Current Result - Previous Result|

Time Factor = (Days Since Previous Test + 1) ^ 0.5

Adjusted Delta = Delta / Time Factor

IF Adjusted Delta > Delta Threshold:
  THEN flag_for_review()
```

#### Delta Thresholds

```json
{
  "delta_thresholds": [
    {
      "test_code": "2345-7",
      "test_name": "Glucose",
      "delta_threshold": 30,
      "unit": "mg/dL",
      "time_window": 7,
      "severity": "high"
    },
    {
      "test_code": "2951-2",
      "test_name": "Sodium",
      "delta_threshold": 5,
      "unit": "mEq/L",
      "time_window": 7,
      "severity": "critical"
    },
    {
      "test_code": "2823-3",
      "test_name": "Potassium",
      "delta_threshold": 1.0,
      "unit": "mEq/L",
      "time_window": 7,
      "severity": "critical"
    },
    {
      "test_code": "3094-1",
      "test_name": "Urea Nitrogen",
      "delta_threshold": 10,
      "unit": "mg/dL",
      "time_window": 7,
      "severity": "high"
    },
    {
      "test_code": "2160-0",
      "test_name": "Creatinine",
      "delta_threshold": 0.5,
      "unit": "mg/dL",
      "time_window": 7,
      "severity": "high"
    }
  ]
}
```

### Delta Check Alert

```json
{
  "alert_id": "ALT001",
  "alert_type": "delta_check",
  "severity": "high",
  "result_id": "RES001",
  "test_code": "2345-7",
  "test_name": "Glucose",
  "current_result": 150,
  "previous_result": 95,
  "delta": 55,
  "delta_threshold": 30,
  "time_since_previous": 3,
  "adjusted_delta": 31.8,
  "patient_id": "MRN123456",
  "patient_name": "Doe^John",
  "alert_time": "2024-01-08T10:30:00Z",
  "recommendation": "Verify specimen integrity and retest if necessary",
  "notification_status": "sent"
}
```

### Delta Check Configuration

```json
{
  "delta_check": {
    "enabled": true,
    "algorithm": "clsi_ep33",
    "time_window_days": 7,
    "min_previous_results": 1,
    "alert_threshold": 1.5,
    "auto_retest": false,
    "retest_threshold": 2.0
  }
}
```

## Hyponatremia Watchdog Agent

### Overview

The Hyponatremia Watchdog Agent continuously monitors sodium levels to detect dangerous hyponatremia (low sodium) that can lead to seizures, coma, or death.

### Hyponatremia Detection

#### Severity Classification

```
Severe Hyponatremia: Na < 120 mEq/L
  - Risk: Seizures, coma, death
  - Action: Immediate alert to clinician
  - Recommendation: Urgent intervention required

Moderate Hyponatremia: Na 120-130 mEq/L
  - Risk: Confusion, headache, nausea
  - Action: Alert to clinician
  - Recommendation: Fluid restriction or hypertonic saline

Mild Hyponatremia: Na 130-135 mEq/L
  - Risk: Asymptomatic or mild symptoms
  - Action: Monitor and alert
  - Recommendation: Investigate cause
```

#### Risk Factors

```json
{
  "risk_factors": [
    {
      "factor": "SIADH",
      "description": "Syndrome of Inappropriate Antidiuretic Hormone",
      "risk_level": "high"
    },
    {
      "factor": "diuretic_use",
      "description": "Use of diuretic medications",
      "risk_level": "high"
    },
    {
      "factor": "heart_failure",
      "description": "Congestive heart failure",
      "risk_level": "high"
    },
    {
      "factor": "liver_disease",
      "description": "Cirrhosis or liver disease",
      "risk_level": "high"
    },
    {
      "factor": "kidney_disease",
      "description": "Chronic kidney disease",
      "risk_level": "medium"
    },
    {
      "factor": "psychogenic_polydipsia",
      "description": "Excessive water drinking",
      "risk_level": "medium"
    }
  ]
}
```

### Hyponatremia Alert

```json
{
  "alert_id": "ALT002",
  "alert_type": "hyponatremia",
  "severity": "critical",
  "result_id": "RES002",
  "test_code": "2951-2",
  "test_name": "Sodium",
  "result_value": 118,
  "critical_threshold": 120,
  "severity_classification": "severe",
  "patient_id": "MRN123456",
  "patient_name": "Doe^John",
  "patient_age": 65,
  "patient_gender": "M",
  "risk_factors": [
    "SIADH",
    "diuretic_use"
  ],
  "previous_sodium": 125,
  "sodium_trend": "decreasing",
  "alert_time": "2024-01-08T10:30:00Z",
  "recommendations": [
    "Immediate physician notification required",
    "Consider fluid restriction",
    "Consider hypertonic saline (3%) if symptomatic",
    "Investigate underlying cause (SIADH, diuretics, etc.)",
    "Repeat sodium level in 2-4 hours"
  ],
  "notification_status": "sent",
  "recipients": [
    {
      "recipient_id": "USR001",
      "recipient_name": "Dr. Smith",
      "recipient_role": "attending_physician",
      "notification_method": "sms|phone"
    }
  ]
}
```

### Hyponatremia Monitoring

```json
{
  "hyponatremia_monitoring": {
    "enabled": true,
    "severe_threshold": 120,
    "moderate_threshold": 130,
    "mild_threshold": 135,
    "alert_on_severe": true,
    "alert_on_moderate": true,
    "alert_on_mild": false,
    "trend_analysis": true,
    "risk_factor_assessment": true,
    "recommendation_engine": true
  }
}
```

## IV Contamination Detection Agent

### Overview

The IV Contamination Detection Agent identifies specimens that may be contaminated from intravenous lines, which can lead to erroneous results.

### Contamination Indicators

#### Hemolysis Detection

```json
{
  "hemolysis_indicators": [
    {
      "test_code": "2345-7",
      "test_name": "Glucose",
      "hemolysis_threshold": 200,
      "unit": "mg/dL",
      "reason": "Hemolysis releases glucose from RBCs"
    },
    {
      "test_code": "2951-2",
      "test_name": "Sodium",
      "hemolysis_threshold": 150,
      "unit": "mEq/L",
      "reason": "Hemolysis releases sodium from RBCs"
    },
    {
      "test_code": "2823-3",
      "test_name": "Potassium",
      "hemolysis_threshold": 6.5,
      "unit": "mEq/L",
      "reason": "Hemolysis releases potassium from RBCs"
    }
  ]
}
```

#### Lipemia Detection

```json
{
  "lipemia_indicators": [
    {
      "test_code": "2345-7",
      "test_name": "Glucose",
      "lipemia_threshold": 500,
      "unit": "mg/dL",
      "reason": "Lipemia interferes with glucose measurement"
    },
    {
      "test_code": "2951-2",
      "test_name": "Sodium",
      "lipemia_threshold": 160,
      "unit": "mEq/L",
      "reason": "Lipemia interferes with sodium measurement"
    }
  ]
}
```

#### Icterus Detection

```json
{
  "icterus_indicators": [
    {
      "test_code": "2345-7",
      "test_name": "Glucose",
      "icterus_threshold": 300,
      "unit": "mg/dL",
      "reason": "Icterus interferes with glucose measurement"
    }
  ]
}
```

### Contamination Alert

```json
{
  "alert_id": "ALT003",
  "alert_type": "specimen_contamination",
  "severity": "high",
  "result_id": "RES003",
  "specimen_id": "SPEC001",
  "contamination_type": "hemolysis",
  "contamination_indicators": [
    {
      "test_code": "2823-3",
      "test_name": "Potassium",
      "result_value": 7.2,
      "hemolysis_threshold": 6.5,
      "status": "abnormal"
    }
  ],
  "patient_id": "MRN123456",
  "patient_name": "Doe^John",
  "alert_time": "2024-01-08T10:30:00Z",
  "recommendations": [
    "Specimen appears hemolyzed",
    "Recommend recollection",
    "Avoid prolonged tourniquet application",
    "Use proper collection technique",
    "Do not shake specimen vigorously"
  ],
  "notification_status": "sent"
}
```

### Contamination Detection Configuration

```json
{
  "contamination_detection": {
    "enabled": true,
    "hemolysis_detection": true,
    "lipemia_detection": true,
    "icterus_detection": true,
    "alert_on_detection": true,
    "auto_recollection": false,
    "recollection_threshold": 2
  }
}
```

## Critical Value Alerting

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
    },
    {
      "test_code": "3094-1",
      "test_name": "Urea Nitrogen",
      "critical_low": 0,
      "critical_high": 100,
      "unit": "mg/dL"
    },
    {
      "test_code": "2160-0",
      "test_name": "Creatinine",
      "critical_low": 0,
      "critical_high": 10,
      "unit": "mg/dL"
    }
  ]
}
```

### Critical Value Alert Workflow

```
1. Receive Result
   ↓
2. Check Against Critical Thresholds
   ↓
3. IF critical value detected:
   ↓
4. Generate Alert
   ↓
5. Notify Clinician (SMS, Phone, System)
   ↓
6. Log Alert
   ↓
7. Track Acknowledgment
   ↓
8. Escalate if Not Acknowledged
```

## Monitoring and Metrics

### Safety Metrics

1. **Alert Sensitivity**: Percentage of true safety issues detected
2. **Alert Specificity**: Percentage of alerts that are true positives
3. **Alert Response Time**: Average time from alert to clinician acknowledgment
4. **False Positive Rate**: Percentage of false alerts
5. **Patient Safety Incidents**: Number of incidents prevented

### Monitoring Thresholds

- **Sensitivity Alert**: If sensitivity falls below 95%
- **Specificity Alert**: If specificity falls below 90%
- **Response Time Alert**: If average response time exceeds 30 minutes
- **False Positive Alert**: If false positive rate exceeds 5%

## Integration Points

### External Systems

1. **Laboratory Information System**: Result data
2. **Electronic Health Record**: Patient history and medications
3. **Notification System**: SMS, email, phone alerts
4. **Audit System**: Compliance logging
5. **Clinical Decision Support**: Integration with other safety systems

### API Endpoints

- `POST /api/safety/delta-check`: Run delta check
- `POST /api/safety/hyponatremia-check`: Check for hyponatremia
- `POST /api/safety/contamination-check`: Check for contamination
- `GET /api/safety/alerts`: Get safety alerts
- `POST /api/safety/alerts/{alert_id}/acknowledge`: Acknowledge alert

## Compliance

Safety Agents comply with:
- NABL requirements for quality control
- NABH requirements for patient safety
- ICMR guidelines for testing standards
- HIPAA requirements for PHI protection
- Indian compliance standards (DPDP Act, IT Act)
- German compliance standards (GDPR, BDSG)
