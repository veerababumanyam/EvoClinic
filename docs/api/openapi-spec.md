# OpenAPI Specification - EvoClinic LIMS REST API

## Overview

The EvoClinic LIMS REST API provides comprehensive endpoints for laboratory operations, sample management, result reporting, inventory control, and billing. All endpoints follow RESTful conventions and return JSON responses.

**Base URL**: `https://api.evoclinic.local/v1`

**Authentication**: Bearer token (JWT) via Authorization header

**Rate Limiting**: 1000 requests/minute per API key

## Authentication

All API requests require a valid JWT token in the Authorization header:

```
Authorization: Bearer <jwt_token>
```

Tokens are obtained via the `/auth/login` endpoint and expire after 24 hours. Refresh tokens are valid for 30 days.

### Authentication Endpoints

#### POST /auth/login
Authenticate user and obtain JWT token.

**Request Body**:
```json
{
  "username": "string",
  "password": "string",
  "mfa_code": "string (optional)"
}
```

**Response** (200 OK):
```json
{
  "access_token": "string",
  "refresh_token": "string",
  "expires_in": 86400,
  "token_type": "Bearer"
}
```

#### POST /auth/refresh
Refresh an expired access token.

**Request Body**:
```json
{
  "refresh_token": "string"
}
```

**Response** (200 OK):
```json
{
  "access_token": "string",
  "expires_in": 86400
}
```

#### POST /auth/logout
Invalidate current session.

**Response** (204 No Content)

## Core Domain Endpoints

### Patient Management

#### POST /patients
Create a new patient record.

**Request Body**:
```json
{
  "mrn": "string (unique)",
  "first_name": "string",
  "last_name": "string",
  "date_of_birth": "date (YYYY-MM-DD)",
  "gender": "M|F|O",
  "phone": "string",
  "email": "string",
  "address": {
    "street": "string",
    "city": "string",
    "state": "string",
    "postal_code": "string",
    "country": "string"
  },
  "insurance": {
    "provider": "string",
    "member_id": "string",
    "group_id": "string"
  }
}
```

**Response** (201 Created):
```json
{
  "patient_id": "uuid",
  "mrn": "string",
  "first_name": "string",
  "last_name": "string",
  "created_at": "timestamp",
  "updated_at": "timestamp"
}
```

#### GET /patients/{patient_id}
Retrieve patient details.

**Response** (200 OK):
```json
{
  "patient_id": "uuid",
  "mrn": "string",
  "first_name": "string",
  "last_name": "string",
  "date_of_birth": "date",
  "gender": "string",
  "phone": "string",
  "email": "string",
  "address": {...},
  "insurance": {...},
  "created_at": "timestamp",
  "updated_at": "timestamp"
}
```

#### PUT /patients/{patient_id}
Update patient information.

**Request Body**: Same as POST /patients

**Response** (200 OK): Updated patient object

#### GET /patients
List patients with pagination and filtering.

**Query Parameters**:
- `mrn`: Filter by MRN
- `last_name`: Filter by last name
- `page`: Page number (default: 1)
- `limit`: Results per page (default: 50, max: 500)
- `sort`: Sort field (default: created_at)
- `order`: asc|desc (default: desc)

**Response** (200 OK):
```json
{
  "data": [...],
  "pagination": {
    "page": 1,
    "limit": 50,
    "total": 1000,
    "pages": 20
  }
}
```

### Order Management

#### POST /orders
Create a new test order.

**Request Body**:
```json
{
  "patient_id": "uuid",
  "order_type": "routine|stat|reflex",
  "tests": [
    {
      "test_code": "string",
      "test_name": "string",
      "priority": "routine|stat"
    }
  ],
  "clinical_indication": "string",
  "ordering_provider": "string",
  "facility_id": "uuid",
  "specimen_type": "string",
  "collection_date": "timestamp",
  "special_instructions": "string"
}
```

**Response** (201 Created):
```json
{
  "order_id": "uuid",
  "patient_id": "uuid",
  "order_number": "string",
  "status": "pending|collected|processing|completed|cancelled",
  "created_at": "timestamp",
  "updated_at": "timestamp"
}
```

#### GET /orders/{order_id}
Retrieve order details.

**Response** (200 OK):
```json
{
  "order_id": "uuid",
  "patient_id": "uuid",
  "order_number": "string",
  "status": "string",
  "tests": [...],
  "results": [...],
  "created_at": "timestamp",
  "updated_at": "timestamp"
}
```

#### PUT /orders/{order_id}
Update order status or details.

**Request Body**:
```json
{
  "status": "string",
  "notes": "string"
}
```

**Response** (200 OK): Updated order object

#### GET /orders
List orders with filtering and pagination.

**Query Parameters**:
- `patient_id`: Filter by patient
- `status`: Filter by status
- `facility_id`: Filter by facility
- `date_from`: Filter by date range start
- `date_to`: Filter by date range end
- `page`: Page number
- `limit`: Results per page

**Response** (200 OK): Paginated order list

### Result Management

#### POST /results
Submit test results.

**Request Body**:
```json
{
  "order_id": "uuid",
  "test_code": "string",
  "result_value": "string|number",
  "result_unit": "string",
  "reference_range": {
    "low": "number",
    "high": "number"
  },
  "status": "pending|validated|reported",
  "flags": ["string"],
  "comments": "string",
  "instrument_id": "string",
  "analyzed_at": "timestamp"
}
```

**Response** (201 Created):
```json
{
  "result_id": "uuid",
  "order_id": "uuid",
  "test_code": "string",
  "result_value": "string",
  "status": "string",
  "created_at": "timestamp"
}
```

#### GET /results/{result_id}
Retrieve result details.

**Response** (200 OK): Result object with full details

#### PUT /results/{result_id}
Update result (for corrections).

**Request Body**:
```json
{
  "result_value": "string|number",
  "status": "string",
  "comments": "string",
  "corrected_by": "string"
}
```

**Response** (200 OK): Updated result object

#### GET /orders/{order_id}/results
List all results for an order.

**Response** (200 OK):
```json
{
  "order_id": "uuid",
  "results": [...]
}
```

### Report Generation

#### POST /reports
Generate a test report.

**Request Body**:
```json
{
  "order_id": "uuid",
  "format": "pdf|html|hl7",
  "include_comments": "boolean",
  "include_reference_ranges": "boolean"
}
```

**Response** (201 Created):
```json
{
  "report_id": "uuid",
  "order_id": "uuid",
  "format": "string",
  "status": "generating|ready|failed",
  "created_at": "timestamp"
}
```

#### GET /reports/{report_id}
Retrieve generated report.

**Response** (200 OK):
```json
{
  "report_id": "uuid",
  "order_id": "uuid",
  "format": "string",
  "content": "string (base64 for binary formats)",
  "created_at": "timestamp"
}
```

#### GET /reports/{report_id}/download
Download report file.

**Response** (200 OK): Binary file content with appropriate Content-Type header

## Inventory Management Endpoints

### Stock Management

#### GET /inventory/stock
List current stock levels.

**Query Parameters**:
- `facility_id`: Filter by facility
- `category`: Filter by reagent category
- `low_stock`: Show only low-stock items (boolean)

**Response** (200 OK):
```json
{
  "items": [
    {
      "item_id": "uuid",
      "name": "string",
      "quantity": "number",
      "unit": "string",
      "reorder_level": "number",
      "expiry_date": "date",
      "location": "string"
    }
  ]
}
```

#### POST /inventory/stock-adjustment
Record stock adjustment (receipt, usage, loss).

**Request Body**:
```json
{
  "item_id": "uuid",
  "adjustment_type": "receipt|usage|loss|correction",
  "quantity": "number",
  "reason": "string",
  "reference_id": "string (optional)"
}
```

**Response** (201 Created):
```json
{
  "adjustment_id": "uuid",
  "item_id": "uuid",
  "new_quantity": "number",
  "created_at": "timestamp"
}
```

### Purchase Orders

#### POST /inventory/purchase-orders
Create a purchase order.

**Request Body**:
```json
{
  "vendor_id": "uuid",
  "facility_id": "uuid",
  "items": [
    {
      "item_id": "uuid",
      "quantity": "number",
      "unit_price": "number"
    }
  ],
  "delivery_date": "date",
  "notes": "string"
}
```

**Response** (201 Created):
```json
{
  "po_id": "uuid",
  "po_number": "string",
  "status": "draft|submitted|confirmed|received",
  "total_amount": "number",
  "created_at": "timestamp"
}
```

#### GET /inventory/purchase-orders/{po_id}
Retrieve purchase order details.

**Response** (200 OK): PO object with line items

#### PUT /inventory/purchase-orders/{po_id}
Update purchase order status.

**Request Body**:
```json
{
  "status": "string",
  "notes": "string"
}
```

**Response** (200 OK): Updated PO object

## Billing and Claims Endpoints

### Claims Management

#### POST /billing/claims
Submit a claim for processing.

**Request Body**:
```json
{
  "order_id": "uuid",
  "patient_id": "uuid",
  "insurance_id": "uuid",
  "claim_type": "professional|facility",
  "service_date": "date",
  "diagnosis_codes": ["string"],
  "procedure_codes": ["string"],
  "amount": "number",
  "notes": "string"
}
```

**Response** (201 Created):
```json
{
  "claim_id": "uuid",
  "claim_number": "string",
  "status": "draft|submitted|accepted|denied|appealed",
  "created_at": "timestamp"
}
```

#### GET /billing/claims/{claim_id}
Retrieve claim details.

**Response** (200 OK):
```json
{
  "claim_id": "uuid",
  "claim_number": "string",
  "status": "string",
  "order_id": "uuid",
  "amount": "number",
  "denial_reason": "string (if denied)",
  "created_at": "timestamp",
  "updated_at": "timestamp"
}
```

#### GET /billing/claims
List claims with filtering.

**Query Parameters**:
- `status`: Filter by status
- `date_from`: Filter by date range
- `date_to`: Filter by date range
- `patient_id`: Filter by patient
- `page`: Page number
- `limit`: Results per page

**Response** (200 OK): Paginated claims list

### Appeals Management

#### POST /billing/appeals
Submit a claim appeal.

**Request Body**:
```json
{
  "claim_id": "uuid",
  "appeal_reason": "string",
  "supporting_documents": ["string (base64)"],
  "appeal_type": "standard|expedited"
}
```

**Response** (201 Created):
```json
{
  "appeal_id": "uuid",
  "claim_id": "uuid",
  "status": "submitted|in_review|approved|denied",
  "created_at": "timestamp"
}
```

#### GET /billing/appeals/{appeal_id}
Retrieve appeal details.

**Response** (200 OK): Appeal object with status and history

## Quality Control Endpoints

### QC Rules and Monitoring

#### GET /qc/westgard-rules
List configured Westgard rules.

**Response** (200 OK):
```json
{
  "rules": [
    {
      "rule_id": "uuid",
      "rule_name": "string",
      "rule_type": "1-2s|1-3s|2-2s|R-4s|4-1s|10x",
      "enabled": "boolean"
    }
  ]
}
```

#### POST /qc/control-results
Submit QC control results.

**Request Body**:
```json
{
  "instrument_id": "uuid",
  "test_code": "string",
  "control_level": "1|2|3",
  "result_value": "number",
  "result_unit": "string",
  "analyzed_at": "timestamp"
}
```

**Response** (201 Created):
```json
{
  "qc_result_id": "uuid",
  "instrument_id": "uuid",
  "violations": ["string"],
  "status": "pass|fail",
  "created_at": "timestamp"
}
```

#### GET /qc/violations
List QC rule violations.

**Query Parameters**:
- `instrument_id`: Filter by instrument
- `date_from`: Filter by date
- `date_to`: Filter by date
- `status`: Filter by status (open|resolved)

**Response** (200 OK): List of violations with details

## Audit and Compliance Endpoints

### Audit Trail

#### GET /audit/events
Retrieve audit trail events.

**Query Parameters**:
- `entity_type`: Filter by entity type (patient|order|result|claim)
- `entity_id`: Filter by entity ID
- `action`: Filter by action (create|update|delete|view)
- `user_id`: Filter by user
- `date_from`: Filter by date range
- `date_to`: Filter by date range
- `page`: Page number
- `limit`: Results per page

**Response** (200 OK):
```json
{
  "events": [
    {
      "event_id": "uuid",
      "timestamp": "timestamp",
      "user_id": "uuid",
      "action": "string",
      "entity_type": "string",
      "entity_id": "uuid",
      "changes": {...},
      "ip_address": "string"
    }
  ],
  "pagination": {...}
}
```

### Compliance Reports

#### GET /compliance/audit-report
Generate compliance audit report.

**Query Parameters**:
- `standard`: Filter by standard (NABL|NABH|CDSCO|PCPNDT|DPDP|IT-Act|AERB|GST)
- `date_from`: Report period start
- `date_to`: Report period end
- `format`: pdf|csv|json

**Response** (200 OK):
```json
{
  "report_id": "uuid",
  "standard": "string",
  "period": {
    "start_date": "date",
    "end_date": "date"
  },
  "findings": [...],
  "status": "compliant|non_compliant|partial",
  "generated_at": "timestamp"
}
```

## Error Handling

All error responses follow this format:

```json
{
  "error": {
    "code": "string",
    "message": "string",
    "details": {...}
  }
}
```

### Common HTTP Status Codes

- **200 OK**: Request successful
- **201 Created**: Resource created successfully
- **204 No Content**: Request successful, no content to return
- **400 Bad Request**: Invalid request parameters
- **401 Unauthorized**: Missing or invalid authentication
- **403 Forbidden**: Insufficient permissions
- **404 Not Found**: Resource not found
- **409 Conflict**: Resource conflict (e.g., duplicate MRN)
- **422 Unprocessable Entity**: Validation error
- **429 Too Many Requests**: Rate limit exceeded
- **500 Internal Server Error**: Server error
- **503 Service Unavailable**: Service temporarily unavailable

### Error Codes

- `INVALID_REQUEST`: Request validation failed
- `AUTHENTICATION_FAILED`: Authentication error
- `AUTHORIZATION_FAILED`: Insufficient permissions
- `RESOURCE_NOT_FOUND`: Resource does not exist
- `DUPLICATE_RESOURCE`: Resource already exists
- `VALIDATION_ERROR`: Data validation failed
- `RATE_LIMIT_EXCEEDED`: Too many requests
- `INTERNAL_ERROR`: Server error

## Pagination

List endpoints support cursor-based pagination using keyset pagination for efficiency:

**Query Parameters**:
- `page`: Page number (default: 1)
- `limit`: Results per page (default: 50, max: 500)
- `cursor`: Cursor for next page (returned in response)

**Response**:
```json
{
  "data": [...],
  "pagination": {
    "page": 1,
    "limit": 50,
    "total": 1000,
    "pages": 20,
    "next_cursor": "string"
  }
}
```

## Rate Limiting

API requests are rate-limited to 1000 requests per minute per API key. Rate limit headers are included in all responses:

- `X-RateLimit-Limit`: 1000
- `X-RateLimit-Remaining`: Remaining requests
- `X-RateLimit-Reset`: Unix timestamp when limit resets

## Versioning

The API uses URL versioning. Current version is `/v1`. Breaking changes will result in a new version (e.g., `/v2`).

## Webhooks

The API supports webhooks for asynchronous event notifications. Webhook events include:

- `order.created`: New order created
- `order.completed`: Order processing completed
- `result.reported`: Result reported
- `claim.denied`: Claim denied
- `qc.violation`: QC rule violation detected

Webhook payloads are signed with HMAC-SHA256 using the webhook secret.
