# AUTOXPERT 200 LIS Integration - Implementation Guide

**Date**: January 7, 2026  
**Status**: Initial Implementation Complete  
**Framework**: React 19 + TanStack Start + Drizzle ORM + PostgreSQL

---

## Overview

This guide covers the complete implementation of bidirectional LIS (Laboratory Information System) integration between your EvoClinic CRM and the AUTOXPERT 200 analyzer using ASTM E1381/E1394 protocol standards.

---

## Architecture Overview

### Component Layers

```
┌─────────────────────────────────────────────────────────┐
│  React Components (UI)                                  │
│  - TestCodeMappingManager                               │
│  - AnalyzerHealthMonitor                                │
│  - Lab Order Forms                                      │
└──────────────────────┬──────────────────────────────────┘
                       │
┌──────────────────────▼──────────────────────────────────┐
│  Server Functions (src/fn/lab-orders.ts)                │
│  - createLabOrderFn                                     │
│  - sendOrdersToAnalyzerFn                               │
│  - receiveResultsFromAnalyzerFn                         │
│  - createTestCodeMappingFn                              │
└──────────────────────┬──────────────────────────────────┘
                       │
┌──────────────────────▼──────────────────────────────────┐
│  Data Access Layer (src/data-access/lab-orders.ts)      │
│  - CRUD operations for all lab domain tables            │
└──────────────────────┬──────────────────────────────────┘
                       │
┌──────────────────────▼──────────────────────────────────┐
│  Database Layer (PostgreSQL + Drizzle ORM)              │
│  - patient_labs                                         │
│  - lab_orders                                           │
│  - lab_results                                          │
│  - test_code_mapping                                    │
│  - astm_frame_log                                       │
└─────────────────────────────────────────────────────────┘
```

### ASTM Communication Layer

```
┌─────────────────────────────────────────────────────────┐
│  ASTM Listener Service (src/services/astm-listener.ts)  │
│  - TCP/IP Server for analyzer connection                │
│  - ASTM E1381 handshake (ENQ, ACK, NAK, EOT)            │
│  - Frame buffering and reassembly                       │
└──────────────────────┬──────────────────────────────────┘
                       │
┌──────────────────────▼──────────────────────────────────┐
│  ASTM Parser (src/services/astm-parser.ts)              │
│  - Frame parsing (checksum validation)                  │
│  - Record parsing (H, P, O, R, L types)                │
│  - Field extraction per ASTM E1394                      │
└──────────────────────┬──────────────────────────────────┘
                       │
┌──────────────────────▼──────────────────────────────────┐
│  Handshake State Machine (src/services/astm-handshake)  │
│  - ENQ→ACK→TRANSMIT→EOT sequence                        │
│  - NAK retry logic with exponential backoff             │
│  - Timeout and error handling                           │
└─────────────────────────────────────────────────────────┘
```

---

## Database Schema

### New Tables (Created in Migration 0017)

#### `patient_labs`
Stores patient records for lab testing.

```sql
CREATE TABLE patient_labs (
  id TEXT PRIMARY KEY,
  user_id TEXT NOT NULL REFERENCES user(id),
  patient_id_external TEXT NOT NULL,  -- Analyzer system ID
  first_name TEXT NOT NULL,
  last_name TEXT NOT NULL,
  date_of_birth TIMESTAMP,
  sex TEXT,  -- M, F, O
  patient_type TEXT DEFAULT 'outpatient',
  notes TEXT,
  is_active BOOLEAN DEFAULT true,
  created_at TIMESTAMP NOT NULL,
  updated_at TIMESTAMP NOT NULL
);
```

#### `lab_orders`
Test requisitions sent to analyzer.

```sql
CREATE TABLE lab_orders (
  id TEXT PRIMARY KEY,
  patient_lab_id TEXT NOT NULL REFERENCES patient_labs(id),
  ordered_by_user_id TEXT NOT NULL REFERENCES user(id),
  order_number TEXT UNIQUE NOT NULL,  -- YYYYMMDD-HHmmss-UUID
  test_codes TEXT[] NOT NULL,  -- ['GLU', 'CREAT', ...]
  priority TEXT DEFAULT 'routine',
  notes TEXT,
  sent_to_analyzer BOOLEAN DEFAULT false,
  sent_at TIMESTAMP,
  status TEXT DEFAULT 'pending',  -- pending, sent, completed, cancelled
  cancelled_at TIMESTAMP,
  cancelled_reason TEXT,
  created_at TIMESTAMP NOT NULL,
  updated_at TIMESTAMP NOT NULL
);
```

#### `lab_results`
Results received from analyzer.

```sql
CREATE TABLE lab_results (
  id TEXT PRIMARY KEY,
  lab_order_id TEXT NOT NULL REFERENCES lab_orders(id),
  test_code TEXT NOT NULL,  -- CRM test code
  test_name TEXT NOT NULL,
  value TEXT NOT NULL,
  unit TEXT,
  reference_min TEXT,
  reference_max TEXT,
  flags TEXT,  -- H (high), L (low), etc.
  analyzer_equipment_id TEXT,
  result_date_time TIMESTAMP NOT NULL,
  status TEXT DEFAULT 'final',
  notes TEXT,
  received_at TIMESTAMP NOT NULL,
  created_at TIMESTAMP NOT NULL,
  updated_at TIMESTAMP NOT NULL
);
```

#### `test_code_mapping`
Maps analyzer test codes to CRM test IDs.

```sql
CREATE TABLE test_code_mapping (
  id TEXT PRIMARY KEY,
  analyzer_code TEXT UNIQUE NOT NULL,  -- "1", "GLU", "CREAT"
  analyzer_name TEXT NOT NULL,
  crm_test_id TEXT NOT NULL,  -- "GLUCOSE", "CREATININE"
  crm_test_name TEXT NOT NULL,
  unit TEXT,
  decimal_places INTEGER DEFAULT 2,
  reference_min TEXT,
  reference_max TEXT,
  is_active BOOLEAN DEFAULT true,
  created_at TIMESTAMP NOT NULL,
  updated_at TIMESTAMP NOT NULL
);
```

#### `astm_frame_log`
Audit trail of all ASTM communication.

```sql
CREATE TABLE astm_frame_log (
  id TEXT PRIMARY KEY,
  frame_type TEXT NOT NULL,
  record_type TEXT,  -- H, P, O, R, L
  raw_data TEXT NOT NULL,
  parsed_data TEXT,
  direction TEXT NOT NULL,  -- inbound, outbound
  checksum TEXT,
  is_valid BOOLEAN NOT NULL,
  error_message TEXT,
  created_at TIMESTAMP NOT NULL
);
```

---

## Configuration

### Environment Variables

Copy `.env.astm.example` to `.env.local` and configure:

```env
# Connection Mode
VITE_ASTM_MODE=tcp                      # tcp or serial

# TCP Settings
VITE_ASTM_TCP_HOST=192.168.1.100       # Analyzer IP
VITE_ASTM_TCP_PORT=5000                # Analyzer port

# ASTM Protocol
VITE_ASTM_TIMEOUT=30000                # 30 seconds
VITE_ASTM_MAX_RETRIES=3
VITE_ASTM_LOG_FRAMES=true
VITE_ASTM_LOG_RETENTION_DAYS=90

# Analyzer Identification
VITE_ASTM_ANALYZER_NAME=AUTOXPERT-200
VITE_ASTM_RECEIVER_ID=CRM-System
VITE_ASTM_SENDER_ID=AUTOXPERT-200
```

---

## Usage Guide

### 1. Initialize ASTM Service (On Application Startup)

In your server initialization (e.g., `src/entry-server.tsx`):

```typescript
import { initializeAstmService } from "~/services/astm-init";

// During server startup
await initializeAstmService();

// On graceful shutdown
import { shutdownAstmService } from "~/services/astm-init";
process.on("SIGTERM", async () => {
  await shutdownAstmService();
  process.exit(0);
});
```

### 2. Set Up Test Code Mappings

**Via Admin UI:**
1. Navigate to Lab Admin → Test Code Mappings
2. Click "Add New Mapping"
3. Fill in:
   - **Analyzer Code**: `1` (or `GLU`, `CREAT`, etc.)
   - **Analyzer Name**: `Glucose`
   - **CRM Test ID**: `GLUCOSE`
   - **CRM Test Name**: `Glucose Test`
   - **Unit**: `mg/dL`
   - **Reference Min/Max**: `70` / `100`
4. Click "Create Mapping"

**Via API:**
```typescript
const mapping = await createTestCodeMappingFn({
  analyzerCode: "1",
  analyzerName: "Glucose",
  crmTestId: "GLUCOSE",
  crmTestName: "Glucose Test",
  unit: "mg/dL",
  referenceMin: "70",
  referenceMax: "100",
});
```

### 3. Create Patient Lab Record

```typescript
const patient = await createPatientLabFn({
  patientIdExternal: "P00123",  // Analyzer patient ID
  firstName: "John",
  lastName: "Doe",
  dateOfBirth: "1990-01-15",
  sex: "M",
  patientType: "outpatient",
});
```

### 4. Create Lab Order

```typescript
const order = await createLabOrderFn({
  patientLabId: patient.id,
  testCodes: ["GLUCOSE", "CREATININE"],
  priority: "routine",
  notes: "Routine screening",
});
```

### 5. Send Order to Analyzer

```typescript
const results = await sendOrdersToAnalyzerFn({
  orderIds: [order.id],  // or omit to send all pending
});

// Results: [{ orderId, success, error? }]
```

**What happens internally:**
1. Listener initiates ENQ → Analyzer responds with ACK
2. Sends ASTM H record (header)
3. Sends ASTM P record (patient data)
4. Sends ASTM O record (order/tests)
5. Sends ASTM L record (terminator)
6. Sends EOT
7. Marks order as "sent" in database

### 6. Analyzer Sends Results Back

When technician performs test and analyzer sends results:

1. Analyzer initiates ENQ → CRM sends ACK
2. Analyzer sends H, P, O, R, L records
3. CRM parses and logs each record
4. Results stored in `lab_results` table
5. Order status updated to "completed"

**Automatic result handling:**
- ASTM listener receives result records
- Triggered via `receiveResultsFromAnalyzerFn`
- Test codes automatically mapped via `test_code_mapping`
- Results stored with flags (H=high, L=low, etc.)

### 7. Query Results

```typescript
// Get order with all results
const { order, patient, results } = await getLabOrderFn({
  orderId: order.id,
});

// Get results for specific test
const glucoseResults = results.filter(
  (r) => r.testCode === "GLUCOSE"
);

// Get recent results across all orders
const recent = await getRecentResultsFn({ limit: 50 });
```

---

## Analyzer Hardware Configuration

### TCP/IP Mode (Recommended)

**On Analyzer Screen:**
1. Menu → Settings → LIS Settings
2. **LIS Active**: ON
3. **Mode**: TCP/IP or Network
4. **IP Address**: 192.168.1.100 (match your CRM server)
5. **Port**: 5000 (match VITE_ASTM_TCP_PORT)
6. **Timeout**: 30 seconds
7. **Baud Rate**: N/A (TCP doesn't use baud rate)
8. Save and reboot

**Verify connectivity:**
```bash
# From CRM server
nc -zv 192.168.1.100 5000
# Should print: Connection to 192.168.1.100 5000 port [tcp/*] succeeded!
```

### RS-232 Serial Mode (Legacy)

**Hardware Setup:**
- Null-modem cable (crossover) from analyzer DB-9 to your computer
- Or use RS-232 to TCP/IP converter (e.g., Moxa NPort):
  - Connect analyzer → Moxa NPort via serial cable
  - Moxa NPort bridges serial to TCP/IP on network

**On Analyzer Screen:**
1. Menu → Settings → LIS Settings
2. **LIS Active**: ON
3. **Mode**: Serial or RS-232
4. **Baud Rate**: 9600 (common, verify with manual)
5. **Data Bits**: 8
6. **Stop Bits**: 1
7. **Parity**: None
8. **Timeout**: 30 seconds
9. Save and reboot

**In .env.local:**
```env
VITE_ASTM_MODE=serial
VITE_ASTM_SERIAL_PORT=/dev/ttyUSB0    # Linux/Mac: /dev/tty.*, Windows: COM1
VITE_ASTM_SERIAL_BAUD_RATE=9600
VITE_ASTM_SERIAL_DATA_BITS=8
VITE_ASTM_SERIAL_STOP_BITS=1
VITE_ASTM_SERIAL_PARITY=none
```

---

## ASTM Protocol Details

### Handshake Sequence

```
CRM                                    Analyzer
 │                                        │
 ├─────────────── ENQ ──────────────────→ │ (CRM: "Can I send?")
 │                                        │
 │ ←─────────────── ACK ─────────────────┤ (Analyzer: "Yes, go ahead")
 │                                        │
 ├─ STX 01 H|sender|receiver│ ETX xx CR LF ┤
 │ ←─────────────── ACK ─────────────────┤
 │                                        │
 ├─ STX 02 P|id|name|dob|sex│ ETX xx CR LF ┤
 │ ←─────────────── ACK ─────────────────┤
 │                                        │
 ├─ STX 03 O|id|tests|priority│ ETX xx CR LF ┤
 │ ←─────────────── ACK ─────────────────┤
 │                                        │
 ├─ STX 04 L|0|success│ ETX xx CR LF ────┤
 │ ←─────────────── ACK ─────────────────┤
 │                                        │
 ├─────────────── EOT ──────────────────→ │
 │                                        │
```

### Frame Structure

```
<STX><SeqNum><Data><ETX><Checksum><CR><LF>

Example: \x02 01 H|\|&|Sender|Receiver|timestamp|\x03 2F\r\n

Where:
  STX (0x02)  = Start of text
  SeqNum      = 2-digit sequence number (01-99)
  Data        = Field-separated data (pipe-delimited)
  ETX (0x03)  = End of text
  Checksum    = 2-digit XOR of data between STX and ETX
  CR (0x0D)   = Carriage return
  LF (0x0A)   = Line feed
```

### Record Types (ASTM E1394)

| Type | Name | Purpose | Example |
|------|------|---------|---------|
| H | Header | Session start | `H\|\|^&\|Sender\|Receiver\|timestamp` |
| P | Patient | Patient demographics | `P\|1\|P00123\|Doe^John\|\|M` |
| O | Order | Test request | `O\|2\|P00123\|1^2\|routine` |
| R | Result | Test result | `R\|3\|1\|95\|mg/dL\|70-100` |
| L | Terminator | Session end | `L\|4\|0\|success` |

---

## Error Handling & Recovery

### NAK (Negative Acknowledge) Retry Logic

When analyzer rejects a frame with NAK:

```
Attempt 1: Send frame → NAK received
         ↓ Wait 1 second (exponential backoff)
Attempt 2: Send frame → NAK received
         ↓ Wait 2 seconds
Attempt 3: Send frame → NAK received
         ↓ Wait 4 seconds
Attempt 4: Send frame → NAK received
         ↓ Error: Max retries exceeded
```

**Configuration:**
- `VITE_ASTM_MAX_RETRIES=3`: Max 3 retries before failure
- Base delay: 1 second
- Max delay: 30 seconds

### Checksum Validation

Every frame must have valid XOR checksum. If checksum fails:

1. Frame is marked invalid in `astm_frame_log`
2. NAK is sent to analyzer
3. Analyzer retransmits frame
4. If 5+ consecutive failures: Connection marked unhealthy

### Timeout Handling

If no response within `VITE_ASTM_TIMEOUT` (default 30 seconds):

1. Handshake aborted
2. Error logged to database
3. Connection closed
4. Automatic reconnection on next order

---

## Debugging & Troubleshooting

### Check Connection Status

```typescript
// In your component
const status = await getAnalyzerHealthFn();
console.log(status);
// Output:
// {
//   isConnected: true,
//   sequenceNumber: 42,
//   lastActivityTime: 1704620400000,
//   ordersQueued: []
// }
```

### View ASTM Frame Logs

```sql
-- Most recent frames
SELECT * FROM astm_frame_log 
ORDER BY created_at DESC 
LIMIT 50;

-- Failed frames (invalid checksum)
SELECT * FROM astm_frame_log 
WHERE is_valid = false 
ORDER BY created_at DESC;

-- All inbound results
SELECT * FROM astm_frame_log 
WHERE direction = 'inbound' 
  AND record_type = 'R'
ORDER BY created_at DESC;

-- Errors and warnings
SELECT * FROM astm_frame_log 
WHERE error_message IS NOT NULL
ORDER BY created_at DESC;
```

### Common Issues

| Issue | Symptom | Solution |
|-------|---------|----------|
| **Connection refused** | `Error: ECONNREFUSED` | Check analyzer IP/port, network connectivity, firewall |
| **Checksum errors** | Many `is_valid=false` entries in log | Check baud rate, data bits, stop bits, parity match |
| **Timeout on send** | Orders stuck in "pending" | Increase `VITE_ASTM_TIMEOUT`, check network latency |
| **NAK loops** | Repeated NAK responses | Analyzer may be busy; add delay between orders |
| **Missing results** | Results don't appear in DB | Check test code mapping; verify test code name matches |
| **Framebuffer corruption** | Random parse errors | Reduce baud rate or check cable quality (RS-232) |

### Enable File Logging

For detailed debugging, enable file logging:

```env
VITE_ASTM_LOG_DIRECTORY=/var/log/astm-frames
```

Frames will be written to `astm-frames-YYYYMMDD.log` with raw hex data.

---

## Performance Considerations

### Throughput

- **TCP/IP**: ~50-100 orders/minute (limited by analyzer processing)
- **RS-232 @ 9600 baud**: ~5-10 orders/minute (limited by baud rate)

### Database Performance

- `astm_frame_log` grows quickly (1KB+ per frame)
- Set `VITE_ASTM_LOG_RETENTION_DAYS=90` to auto-clean old logs
- Create index on `(created_at, direction)` for faster queries

```sql
CREATE INDEX idx_astm_frame_log_created_at_direction 
ON astm_frame_log(created_at DESC, direction);
```

### Connection Management

- Reuses single TCP connection (pooling)
- No connection per transaction
- Graceful disconnect on app shutdown

---

## Testing

### Unit Tests for ASTM Parser

```typescript
import { 
  calculateChecksum, 
  parseAstmFrame, 
  buildAstmFrame 
} from "~/services/astm-parser";

describe("ASTM Parser", () => {
  it("should calculate correct checksum", () => {
    const checksum = calculateChecksum("01H|^&|SENDER|RECEIVER");
    expect(checksum).toBe("2F"); // Example
  });

  it("should parse valid frame", () => {
    const frame = buildAstmFrame(1, "H|^&|SENDER|RECEIVER");
    const parsed = parseAstmFrame(frame);
    expect(parsed?.isValid).toBe(true);
    expect(parsed?.sequenceNumber).toBe(1);
  });
});
```

### Integration Test Flow

1. **Create test patient**
   ```typescript
   const patient = await createPatientLabFn({...});
   ```

2. **Create test order**
   ```typescript
   const order = await createLabOrderFn({...});
   ```

3. **Send to analyzer (mock)**
   ```typescript
   // Simulate analyzer accepting the order
   const result = await sendOrdersToAnalyzerFn({orderIds: [order.id]});
   expect(result[0].success).toBe(true);
   ```

4. **Verify frame log**
   ```typescript
   const logs = await db.select().from(astmFrameLog);
   expect(logs.some(log => log.recordType === 'O')).toBe(true);
   ```

5. **Simulate result reception**
   ```typescript
   const results = await receiveResultsFromAnalyzerFn({
     orderNumber: order.orderNumber,
     results: [{testCode: "GLUCOSE", value: "95", ...}],
   });
   expect(results[0].value).toBe("95");
   ```

---

## Security Considerations

### Data Protection

- All ASTM frames logged to database (PII in patient records)
- Implement role-based access: only technicians/admins can trigger sends
- Encrypt sensitive environment variables (IP, port)
- Use TLS for TCP/IP communication (future enhancement)

### Compliance

- HIPAA: Audit logs (astm_frame_log) support compliance requirements
- CLIA: Frame retention per setting (default 90 days)
- GxP: Immutable frame log for FDA validation

### Authentication

- Server functions protected with `authenticatedMiddleware`
- Analyzer control functions require `adminMiddleware`
- Session-based auth via Better Auth

---

## Future Enhancements

- [ ] TLS encryption for TCP/IP connections
- [ ] Automatic result polling (vs. push from analyzer)
- [ ] Batch order transmission with compression
- [ ] Result anomaly detection (outliers flagged)
- [ ] Integration with LIS PACS systems
- [ ] Multi-analyzer support (load balancing)
- [ ] GraphQL subscriptions for real-time updates
- [ ] Mobile app for technician notifications

---

## References

- **ASTM E1381**: Standard Practice for the Application of the IEEE 1155 Standard
- **ASTM E1394**: Standard Practice for Specifying the Contents of Clinical Laboratory Analytic Data Exchange Messages
- **AUTOXPERT 200 Manual**: Consult device documentation for specific LIS settings
- **PostgreSQL Drizzle Docs**: https://orm.drizzle.team/docs/postgresql

---

## Support & Contact

For issues or questions:
1. Check ASTM frame logs: `SELECT * FROM astm_frame_log WHERE is_valid = false`
2. Review analyzer screen for error codes
3. Verify network connectivity: `nc -zv <analyzer-ip> <port>`
4. Check environment configuration: `.env.local`

