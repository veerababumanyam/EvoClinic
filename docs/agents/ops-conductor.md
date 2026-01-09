# Ops Conductor Agent - EvoClinic LIMS

## Overview

The Ops Conductor Agent is the central orchestrator for laboratory logistics and sample routing. It autonomously manages sample flow across multiple facilities, optimizes processing capacity, and ensures critical samples receive priority handling.

**Agent Type**: Logistics & Orchestration

**Primary Responsibilities**:
- Real-time sample routing and load balancing
- Facility capacity monitoring
- Courier manifest management
- Sample rerouting on demand
- Turnaround time optimization

**Requirements**: 1.1-1.5

## Architecture

### Core Components

1. **Routing Engine**: Calculates optimal routing decisions
2. **Capacity Monitor**: Tracks real-time facility capacity
3. **Traffic Analyzer**: Analyzes traffic patterns and predicts delays
4. **Manifest Manager**: Manages courier manifests and logistics
5. **Audit Logger**: Logs all routing decisions for compliance

### Data Inputs

- **Facility Status**: Current capacity, queue length, equipment status
- **Sample Metadata**: Test type, priority, specimen type, special handling
- **Geographic Data**: Facility locations, courier routes, traffic patterns
- **Historical Data**: Processing times, failure rates, seasonal patterns
- **Real-time Data**: Current traffic, weather, courier availability

## Routing Algorithm

### Decision Process

```
1. Receive Sample Registration
   ↓
2. Extract Sample Metadata
   ↓
3. Analyze Facility Capacity
   ↓
4. Calculate Routing Scores
   ↓
5. Select Optimal Facility
   ↓
6. Update Courier Manifest
   ↓
7. Log Decision
   ↓
8. Notify Personnel
```

### Routing Score Calculation

The routing score is calculated using a weighted formula:

```
Score = (w1 × Capacity) + (w2 × Distance) + (w3 × TAT) + (w4 × Specialization) + (w5 × Cost)

Where:
- Capacity: Available capacity (0-100)
- Distance: Geographic distance in km
- TAT: Predicted turnaround time in hours
- Specialization: Facility specialization match (0-100)
- Cost: Processing cost in currency units

Weights (configurable):
- w1 = 0.35 (Capacity importance)
- w2 = 0.20 (Distance importance)
- w3 = 0.25 (TAT importance)
- w4 = 0.15 (Specialization importance)
- w5 = 0.05 (Cost importance)
```

### Capacity Calculation

```
Available Capacity = Total Capacity - Current Queue - Reserved Capacity

Where:
- Total Capacity: Maximum samples per hour
- Current Queue: Samples waiting for processing
- Reserved Capacity: Samples reserved for STAT orders (10% of capacity)
```

### Distance Calculation

```
Distance = √((x2-x1)² + (y2-y1)²)

Estimated Travel Time = Distance / Average Speed + Traffic Delay
```

### TAT Prediction

```
Predicted TAT = Base TAT + Queue Wait Time + Traffic Delay

Where:
- Base TAT: Average processing time for test type
- Queue Wait Time: Current queue length / Processing rate
- Traffic Delay: Estimated courier travel delay
```

## Load Balancing Strategy

### Capacity Thresholds

- **Green (0-70%)**: Normal operations, accept all samples
- **Yellow (71-90%)**: Elevated capacity, consider rerouting non-critical samples
- **Red (>90%)**: High capacity, reroute all non-critical samples

### Rerouting Triggers

1. **Capacity Threshold**: Facility exceeds 90% capacity
2. **Equipment Failure**: Critical equipment offline
3. **Quality Issues**: QC failures or high error rates
4. **Staffing Issues**: Insufficient staff available
5. **Specimen Issues**: Specimen type not available at facility

### Rerouting Process

```
1. Identify Rerouting Trigger
   ↓
2. Identify Affected Samples
   ↓
3. Calculate Alternative Routes
   ↓
4. Select Best Alternative
   ↓
5. Update Sample Routing
   ↓
6. Update Courier Manifest
   ↓
7. Notify Affected Personnel
   ↓
8. Log Rerouting Decision
```

## Courier Manifest Management

### Manifest Structure

```json
{
  "manifest_id": "MAN001",
  "courier_id": "COU001",
  "courier_name": "John Smith",
  "vehicle_id": "VEH001",
  "vehicle_type": "van",
  "route_id": "RT001",
  "route_name": "Downtown Route",
  "scheduled_date": "2024-01-08",
  "scheduled_time": "09:00",
  "stops": [
    {
      "stop_number": 1,
      "facility_id": "FAC001",
      "facility_name": "Springfield Lab",
      "address": "123 Main St, Springfield, IL 62701",
      "latitude": 39.7817,
      "longitude": -89.6501,
      "arrival_time": "09:15",
      "departure_time": "09:30",
      "samples": [
        {
          "sample_id": "SPEC001",
          "patient_id": "MRN123456",
          "test_code": "2345-7",
          "priority": "routine",
          "specimen_type": "serum",
          "volume": "5 mL",
          "container": "SST"
        }
      ]
    }
  ],
  "total_samples": 25,
  "total_distance": 45.2,
  "estimated_duration": 120,
  "status": "active"
}
```

### Manifest Operations

#### Create Manifest

```
POST /api/manifests
```

**Request Body**:
```json
{
  "courier_id": "COU001",
  "vehicle_id": "VEH001",
  "route_id": "RT001",
  "scheduled_date": "2024-01-08",
  "scheduled_time": "09:00"
}
```

**Response** (201 Created): Created manifest with assigned ID

#### Update Manifest

```
PUT /api/manifests/{manifest_id}
```

**Request Body**:
```json
{
  "status": "active|completed|cancelled",
  "notes": "string"
}
```

**Response** (200 OK): Updated manifest

#### Add Sample to Manifest

```
POST /api/manifests/{manifest_id}/samples
```

**Request Body**:
```json
{
  "sample_id": "SPEC001",
  "stop_number": 1
}
```

**Response** (201 Created): Sample added to manifest

#### Remove Sample from Manifest

```
DELETE /api/manifests/{manifest_id}/samples/{sample_id}
```

**Response** (204 No Content)

## Real-time Monitoring

### Facility Status Dashboard

```json
{
  "facility_id": "FAC001",
  "facility_name": "Springfield Lab",
  "status": "operational",
  "capacity": {
    "total": 500,
    "current": 420,
    "available": 80,
    "percentage": 84
  },
  "queue": {
    "total": 45,
    "routine": 35,
    "stat": 10
  },
  "equipment": [
    {
      "equipment_id": "EQ001",
      "equipment_name": "Sysmex XN-1000",
      "status": "operational",
      "uptime": 99.8,
      "samples_processed": 1250
    }
  ],
  "staff": {
    "total": 12,
    "available": 10,
    "on_break": 2
  },
  "tat": {
    "average": 2.5,
    "min": 1.2,
    "max": 4.8
  },
  "last_updated": "2024-01-08T10:30:00Z"
}
```

### Courier Tracking

```json
{
  "manifest_id": "MAN001",
  "courier_id": "COU001",
  "current_location": {
    "latitude": 39.7850,
    "longitude": -89.6450,
    "address": "456 Oak Ave, Springfield, IL 62702"
  },
  "current_stop": 2,
  "samples_collected": 15,
  "samples_remaining": 10,
  "estimated_completion": "2024-01-08T11:30:00Z",
  "status": "in_transit"
}
```

## Performance Metrics

### Key Performance Indicators

1. **Average TAT**: Average turnaround time across all samples
2. **TAT Compliance**: Percentage of samples meeting TAT targets
3. **Capacity Utilization**: Average facility capacity utilization
4. **Rerouting Rate**: Percentage of samples rerouted
5. **Courier Efficiency**: Samples per courier per day
6. **Cost per Sample**: Average processing cost per sample
7. **Sample Loss Rate**: Percentage of samples lost or damaged

### Monitoring Thresholds

- **TAT Alert**: If average TAT exceeds target by 20%
- **Capacity Alert**: If facility capacity exceeds 90%
- **Equipment Alert**: If equipment uptime falls below 95%
- **Quality Alert**: If error rate exceeds 2%
- **Cost Alert**: If cost per sample exceeds budget by 10%

## Configuration

### Routing Configuration

```json
{
  "routing": {
    "algorithm": "weighted_scoring",
    "weights": {
      "capacity": 0.35,
      "distance": 0.20,
      "tat": 0.25,
      "specialization": 0.15,
      "cost": 0.05
    },
    "capacity_thresholds": {
      "green": 70,
      "yellow": 90,
      "red": 100
    },
    "rerouting_enabled": true,
    "rerouting_triggers": [
      "capacity_threshold",
      "equipment_failure",
      "quality_issues",
      "staffing_issues"
    ]
  }
}
```

### Facility Configuration

```json
{
  "facility_id": "FAC001",
  "facility_name": "Springfield Lab",
  "capacity": 500,
  "specializations": [
    "hematology",
    "chemistry",
    "immunoassay"
  ],
  "equipment": [
    {
      "equipment_id": "EQ001",
      "equipment_name": "Sysmex XN-1000",
      "equipment_type": "hematology",
      "capacity": 250
    }
  ],
  "hours": {
    "monday": "08:00-18:00",
    "tuesday": "08:00-18:00",
    "wednesday": "08:00-18:00",
    "thursday": "08:00-18:00",
    "friday": "08:00-18:00",
    "saturday": "09:00-14:00",
    "sunday": "closed"
  }
}
```

## Audit Trail

All routing decisions are logged for compliance and analysis:

```json
{
  "audit_id": "AUD001",
  "timestamp": "2024-01-08T10:30:00Z",
  "action": "sample_routed",
  "sample_id": "SPEC001",
  "source_facility": "FAC001",
  "destination_facility": "FAC002",
  "routing_score": 85.3,
  "reasoning": {
    "capacity_score": 90,
    "distance_score": 75,
    "tat_score": 85,
    "specialization_score": 95,
    "cost_score": 80
  },
  "user_id": "USR001",
  "ip_address": "192.168.1.100"
}
```

## Integration Points

### External Systems

1. **Facility Management System**: Facility capacity and equipment status
2. **Courier Management System**: Courier availability and location
3. **Traffic API**: Real-time traffic data
4. **Weather API**: Weather conditions affecting delivery
5. **Patient Management System**: Patient location and preferences
6. **Notification System**: Alerts and notifications

### API Endpoints

- `GET /api/facilities`: List all facilities
- `GET /api/facilities/{facility_id}`: Get facility details
- `GET /api/facilities/{facility_id}/capacity`: Get facility capacity
- `GET /api/couriers`: List all couriers
- `GET /api/couriers/{courier_id}/location`: Get courier location
- `POST /api/manifests`: Create manifest
- `GET /api/manifests/{manifest_id}`: Get manifest details
- `PUT /api/manifests/{manifest_id}`: Update manifest

## Error Handling

### Common Errors

1. **No Available Facility**: No facility has capacity for sample
   - **Action**: Queue sample for next available facility
   - **Notification**: Alert operations manager

2. **Equipment Failure**: Required equipment offline
   - **Action**: Reroute to facility with available equipment
   - **Notification**: Alert facility manager

3. **Courier Unavailable**: No courier available for pickup
   - **Action**: Schedule pickup for next available courier
   - **Notification**: Alert courier manager

4. **Invalid Sample**: Sample metadata invalid or incomplete
   - **Action**: Reject sample and request resubmission
   - **Notification**: Alert ordering provider

## Compliance

Ops Conductor Agent complies with:
- NABL requirements for sample handling and tracking
- NABH requirements for facility management
- HIPAA requirements for PHI protection
- Indian compliance standards (DPDP Act, IT Act)
- German compliance standards (GDPR, BDSG)
