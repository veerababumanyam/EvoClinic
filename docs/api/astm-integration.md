# ASTM E1381/E1394 Integration - EvoClinic LIMS

## Overview

EvoClinic LIMS implements ASTM E1381 (Standard Specification for Low-Level Protocol) and ASTM E1394 (Standard Specification for Transferring Information Between Clinical Instruments and Computer Systems) for direct instrument connectivity. This enables real-time bidirectional communication with laboratory analyzers.

**Protocol**: TCP/IP over Ethernet

**Default Port**: 5000 (configurable per instrument)

**Supported Instruments**:
- Hematology analyzers (Sysmex, Beckman Coulter)
- Chemistry analyzers (Roche, Abbott, Siemens)
- Immunoassay analyzers (Roche, Abbott, Siemens)
- Coagulation analyzers (Instrumentation Laboratory, Stago)
- Blood gas analyzers (Radiometer, Siemens)
- Urinalysis analyzers (Siemens, Roche)

## Protocol Overview

### Frame Structure

ASTM frames follow this structure:

```
<STX><Frame Number><Record Type><Data><ETX><Checksum><CR><LF>
```

Where:
- `<STX>`: Start of Text (0x02)
- `<Frame Number>`: Single digit (0-9), increments with each frame
- `<Record Type>`: Single character (H=Header, P=Patient, O=Order, R=Result, C=Comment, M=Manufacturer, L=Terminator)
- `<Data>`: Pipe-delimited fields
- `<ETX>`: End of Text (0x03)
- `<Checksum>`: Two-digit hex checksum
- `<CR><LF>`: Carriage return and line feed

### Example Frame

```
<STX>1H|\^&|||EvoClinic LIMS|||||2024-01-08||LIS||P||20240108100000<ETX>5E<CR><LF>
```

## Connection Handshake

### 1. Instrument Initiates Connection

Instrument connects to EvoClinic on configured port (default 5000).

### 2. EvoClinic Sends ENQ

```
<ENQ> (0x05)
```

### 3. Instrument Responds with ACK

```
<ACK> (0x06)
```

### 4. Instrument Sends Header Record

```
<STX>1H|\^&|||Analyzer Name|||||2024-01-08||LIS||P||20240108100000<ETX>XX<CR><LF>
```

### 5. EvoClinic Sends ACK

```
<ACK> (0x06)
```

Connection is now established and ready for data exchange.

## Record Types

### Header Record (H)

Sent by instrument at connection start and periodically.

**Format**:
```
H|\^&|||<Sender>|<Sender Address>|<Receiver>|<Receiver Address>|<Receiver Subsystem>|<Receiver Subsystem Address>|<Sender Subsystem>|<Sender Subsystem Address>|<Sender Subsystem Version>|<Receiver Subsystem Version>|<Timestamp>|<Security>|<Device ID>|<Alternate Device ID>|<Instrument Manufacturer>|<Instrument Model>|<Instrument Serial>|<Instrument Software Version>
```

**Example**:
```
H|\^&|||Sysmex XN-1000|Lab1|EvoClinic LIMS|Server1|LIS|Main|Analyzer|Hematology|1.0|1.0|20240108100000||SYS001|SYS001-ALT|Sysmex|XN-1000|SN12345|5.2.1
```

### Patient Record (P)

Sent before results for a patient.

**Format**:
```
P|<Sequence>|<Patient ID>|<Specimen ID>|<Patient Name>|<Patient DOB>|<Patient Gender>|<Patient Race>|<Patient Phone>|<Patient Address>|<Patient City>|<Patient State>|<Patient Zip>|<Patient Country>|<Patient Email>|<Patient Insurance>|<Patient Physician>|<Patient Physician Phone>|<Patient Physician Address>|<Patient Physician City>|<Patient Physician State>|<Patient Physician Zip>|<Patient Physician Country>|<Patient Physician Email>|<Patient Physician ID>|<Patient Physician Specialty>|<Patient Physician License>|<Patient Physician License State>|<Patient Physician License Expiry>|<Patient Physician License Type>|<Patient Physician License Number>|<Patient Physician License Issuing Authority>|<Patient Physician License Issuing Date>|<Patient Physician License Expiry Date>|<Patient Physician License Status>|<Patient Physician License Verification>|<Patient Physician License Verification Date>|<Patient Physician License Verification Status>|<Patient Physician License Verification Method>|<Patient Physician License Verification Result>
```

**Example**:
```
P|1|MRN123456|SPEC001|Doe^John|19800115|M|W|5550123|123 Main St|Springfield|IL|62701|USA|john@example.com|INS123456|DR001|5550124|456 Oak Ave|Springfield|IL|62702|USA|dr@example.com|DR001|Pathology
```

### Order Record (O)

Sent to request specific tests.

**Format**:
```
O|<Sequence>|<Specimen ID>|<Order ID>|<Test Code>|<Priority>|<Requested Date/Time>|<Specimen Collection Date/Time>|<Specimen Type>|<Specimen Volume>|<Specimen Volume Unit>|<Specimen Container>|<Specimen Additive>|<Specimen Preservative>|<Specimen Transport>|<Specimen Storage>|<Specimen Stability>|<Specimen Stability Unit>|<Specimen Stability Temperature>|<Specimen Stability Light>|<Specimen Stability Humidity>|<Specimen Stability Pressure>|<Specimen Stability Vibration>|<Specimen Stability Orientation>|<Specimen Stability Inversion>|<Specimen Stability Rotation>|<Specimen Stability Agitation>|<Specimen Stability Mixing>|<Specimen Stability Centrifugation>|<Specimen Stability Filtration>|<Specimen Stability Dilution>|<Specimen Stability Evaporation>|<Specimen Stability Oxidation>|<Specimen Stability Reduction>|<Specimen Stability Hydrolysis>|<Specimen Stability Precipitation>|<Specimen Stability Crystallization>|<Specimen Stability Polymerization>|<Specimen Stability Degradation>|<Specimen Stability Contamination>|<Specimen Stability Microbial Growth>|<Specimen Stability Enzyme Activity>|<Specimen Stability Protein Denaturation>|<Specimen Stability Hemolysis>|<Specimen Stability Lipemia>|<Specimen Stability Icterus>
```

**Example**:
```
O|1|SPEC001|ORD001|2345-7|R|20240108100000|20240108095000|SERUM|5|mL|SST|None|None|Room Temp|Room Temp|24|H|20|N|50|1|N|N|N|N|N|N|N|N|N|N|N|N|N|N|N|N|N|N|N|N|N|N|N|N|N
```

### Result Record (R)

Sent by instrument with test results.

**Format**:
```
R|<Sequence>|<Test Code>|<Result Value>|<Result Unit>|<Reference Range Low>|<Reference Range High>|<Result Status>|<Abnormal Flag>|<Result Type>|<Result Operator>|<Result Date/Time>|<Result Instrument ID>|<Result Instrument Name>|<Result Instrument Serial>|<Result Instrument Software>|<Result Instrument Calibration Date>|<Result Instrument Calibration Expiry>|<Result QC Status>|<Result QC Date>|<Result QC Lot>|<Result QC Expiry>|<Result Reagent Lot>|<Result Reagent Expiry>|<Result Reagent Manufacturer>|<Result Reagent Name>|<Result Reagent Code>|<Result Reagent Barcode>|<Result Reagent Temperature>|<Result Reagent Storage>|<Result Reagent Stability>|<Result Reagent Stability Unit>|<Result Reagent Stability Temperature>|<Result Reagent Stability Light>|<Result Reagent Stability Humidity>|<Result Reagent Stability Pressure>|<Result Reagent Stability Vibration>|<Result Reagent Stability Orientation>|<Result Reagent Stability Inversion>|<Result Reagent Stability Rotation>|<Result Reagent Stability Agitation>|<Result Reagent Stability Mixing>|<Result Reagent Stability Centrifugation>|<Result Reagent Stability Filtration>|<Result Reagent Stability Dilution>|<Result Reagent Stability Evaporation>|<Result Reagent Stability Oxidation>|<Result Reagent Stability Reduction>|<Result Reagent Stability Hydrolysis>|<Result Reagent Stability Precipitation>|<Result Reagent Stability Crystallization>|<Result Reagent Stability Polymerization>|<Result Reagent Stability Degradation>|<Result Reagent Stability Contamination>|<Result Reagent Stability Microbial Growth>|<Result Reagent Stability Enzyme Activity>|<Result Reagent Stability Protein Denaturation>|<Result Reagent Stability Hemolysis>|<Result Reagent Stability Lipemia>|<Result Reagent Stability Icterus>
```

**Example**:
```
R|1|2345-7|95|mg/dL|70|100|F|N|N|>|20240108100530|SYS001|Sysmex XN-1000|SN12345|5.2.1|20240101|20240401|P|20240108|QC001|20240401|LOT001|20240401|Sysmex|Glucose Reagent|GLU001|1234567890|20|2-8|24|H|20|N|50|1|N|N|N|N|N|N|N|N|N|N|N|N|N|N|N|N|N|N|N|N|N|N|N|N|N
```

### Comment Record (C)

Sent to provide additional information or warnings.

**Format**:
```
C|<Sequence>|<Comment Type>|<Comment Text>|<Comment Code>|<Comment Severity>|<Comment Date/Time>
```

**Example**:
```
C|1|I|Reagent low - reorder recommended|REA001|W|20240108100530
```

### Manufacturer Record (M)

Sent by instrument with manufacturer-specific data.

**Format**:
```
M|<Sequence>|<Manufacturer ID>|<Manufacturer Data>
```

### Terminator Record (L)

Sent at end of transmission.

**Format**:
```
L|<Sequence>|<Record Count>|<Checksum>
```

**Example**:
```
L|1|5|ABCD
```

## Checksum Calculation

ASTM uses a simple checksum algorithm:

1. XOR all bytes between STX and ETX (exclusive)
2. Convert result to two-digit hexadecimal
3. Append to frame before ETX

**Example**:
```
Frame: 1H|\^&|||EvoClinic LIMS|||||2024-01-08||LIS||P||20240108100000
XOR: 0x5E
Checksum: 5E
```

## Error Handling

### NAK (Negative Acknowledgment)

If EvoClinic detects an error, it sends NAK:

```
<NAK> (0x15)
```

Instrument should resend the frame.

### Retry Logic

- Maximum 3 retries per frame
- 5-second timeout between retries
- After 3 failed retries, connection is terminated

### Common Errors

- **Checksum Error**: Frame checksum doesn't match calculated value
- **Sequence Error**: Frame number out of sequence
- **Timeout**: No response from instrument within 30 seconds
- **Invalid Record Type**: Unknown record type received
- **Missing Required Field**: Required field is empty

## Data Validation

EvoClinic validates all incoming data:

1. **Format Validation**: Verify frame structure and delimiters
2. **Checksum Validation**: Verify frame checksum
3. **Sequence Validation**: Verify frame number sequence
4. **Data Type Validation**: Verify field data types
5. **Range Validation**: Verify numeric values are within expected ranges
6. **Reference Range Validation**: Verify reference ranges are valid
7. **Duplicate Detection**: Detect duplicate results
8. **Delta Check**: Compare results against patient history

## Result Processing

### 1. Frame Reception

EvoClinic receives result frame from instrument.

### 2. Validation

Frame is validated for format, checksum, and sequence.

### 3. Parsing

Frame is parsed into individual fields.

### 4. Data Extraction

Result data is extracted and mapped to EvoClinic data model.

### 5. Quality Checks

- Delta checks against patient history
- Reference range validation
- Critical value detection
- QC status verification

### 6. Storage

Result is stored in database with audit trail.

### 7. Notification

Relevant personnel are notified of result availability.

### 8. ACK Response

EvoClinic sends ACK to instrument.

## Configuration

### Instrument Configuration

Each instrument is configured with:

- **Instrument ID**: Unique identifier
- **Instrument Name**: Display name
- **Instrument Type**: Analyzer type (hematology, chemistry, etc.)
- **IP Address**: Instrument IP address
- **Port**: Connection port (default 5000)
- **Timeout**: Connection timeout in seconds (default 30)
- **Retry Count**: Maximum retries (default 3)
- **Test Code Mapping**: Mapping of instrument test codes to LOINC codes
- **Unit Mapping**: Mapping of instrument units to standard units
- **Reference Range Mapping**: Mapping of instrument reference ranges to standard ranges

### Example Configuration

```json
{
  "instrument_id": "SYS001",
  "instrument_name": "Sysmex XN-1000",
  "instrument_type": "hematology",
  "ip_address": "192.168.1.100",
  "port": 5000,
  "timeout": 30,
  "retry_count": 3,
  "test_code_mapping": {
    "WBC": "6690-2",
    "RBC": "789-8",
    "HGB": "718-7",
    "HCT": "4544-3"
  },
  "unit_mapping": {
    "K/uL": "10*3/uL",
    "M/uL": "10*6/uL",
    "g/dL": "g/dL"
  },
  "reference_range_mapping": {
    "WBC": {
      "low": 4.5,
      "high": 11.0
    },
    "RBC": {
      "low": 4.5,
      "high": 5.9
    }
  }
}
```

## Monitoring and Troubleshooting

### Connection Status

Monitor instrument connection status:

- **Connected**: Instrument is connected and responding
- **Disconnected**: Instrument is not connected
- **Timeout**: Instrument not responding within timeout period
- **Error**: Connection error occurred

### Metrics

Track ASTM integration metrics:

- **Frames Received**: Total frames received
- **Frames Sent**: Total frames sent
- **Frames Rejected**: Frames rejected due to errors
- **Checksum Errors**: Frames with checksum errors
- **Sequence Errors**: Frames with sequence errors
- **Average Response Time**: Average time to process frame
- **Connection Uptime**: Percentage of time connection is active

### Troubleshooting

**Connection Issues**:
- Verify instrument IP address and port
- Check network connectivity
- Verify firewall rules
- Check instrument network configuration

**Data Issues**:
- Verify test code mapping
- Verify unit mapping
- Verify reference range mapping
- Check instrument calibration status
- Verify QC status

**Performance Issues**:
- Monitor frame processing time
- Check database performance
- Monitor network bandwidth
- Check system resource usage

## Compliance

ASTM E1381/E1394 implementation complies with:
- ASTM E1381 standard specification
- ASTM E1394 standard specification
- HL7 v2 messaging standards
- HIPAA requirements for PHI protection
- Indian compliance standards (DPDP Act, IT Act)
- German compliance standards (GDPR, BDSG)
