# Database Table Partitioning

## Overview

This document defines the table partitioning strategy for EvoClinic LIMS, enabling efficient management of large time-series tables.

**Requirement Reference:** 30.1-30.5

## Partitioning Strategy

### Tables to Partition
| Table | Partition Key | Partition Interval | Retention |
|-------|---------------|-------------------|-----------|
| audit_log | created_at | Monthly | 7 years |
| astm_frame_log | created_at | Weekly | 90 days |
| lab_results | result_date_time | Monthly | 10 years |
| qc_results | run_date | Monthly | 5 years |
| event_log | event_time | Daily | 30 days |

### Benefits
```
Partitioning Benefits:

┌─────────────────────────────────────────────────────────────────────────┐
│  Performance                                                            │
│  ├── Partition pruning reduces scan scope                              │
│  ├── Smaller indexes per partition                                     │
│  ├── Parallel query across partitions                                  │
│  └── Better cache utilization                                          │
│                                                                         │
│  Maintenance                                                            │
│  ├── Drop old partitions instantly                                     │
│  ├── VACUUM/ANALYZE per partition                                      │
│  ├── Backup individual partitions                                      │
│  └── Move partitions to different storage                              │
│                                                                         │
│  Operations                                                             │
│  ├── Archive without affecting active data                             │
│  ├── Restore specific time ranges                                      │
│  └── Different storage tiers per partition                             │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

## Audit Log Partitioning

### Table Definition
```sql
-- Create partitioned audit_log table
CREATE TABLE audit_log (
    id BIGSERIAL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    entity_type VARCHAR(50) NOT NULL,
    entity_id BIGINT NOT NULL,
    action_type VARCHAR(50) NOT NULL,
    user_id BIGINT,
    old_values JSONB,
    new_values JSONB,
    ip_address INET,
    user_agent TEXT,
    PRIMARY KEY (id, created_at)
) PARTITION BY RANGE (created_at);

-- Create monthly partitions
CREATE TABLE audit_log_2024_01 PARTITION OF audit_log
    FOR VALUES FROM ('2024-01-01') TO ('2024-02-01');

CREATE TABLE audit_log_2024_02 PARTITION OF audit_log
    FOR VALUES FROM ('2024-02-01') TO ('2024-03-01');

-- Continue for each month...
```

### Automatic Partition Creation
```sql
-- Function to create future partitions
CREATE OR REPLACE FUNCTION create_audit_log_partition(
    partition_date DATE
) RETURNS VOID AS $$
DECLARE
    partition_name TEXT;
    start_date DATE;
    end_date DATE;
BEGIN
    partition_name := 'audit_log_' || TO_CHAR(partition_date, 'YYYY_MM');
    start_date := DATE_TRUNC('month', partition_date);
    end_date := start_date + INTERVAL '1 month';
    
    EXECUTE format(
        'CREATE TABLE IF NOT EXISTS %I PARTITION OF audit_log
         FOR VALUES FROM (%L) TO (%L)',
        partition_name, start_date, end_date
    );
    
    -- Create indexes on new partition
    EXECUTE format(
        'CREATE INDEX IF NOT EXISTS %I ON %I (entity_type, entity_id)',
        partition_name || '_entity_idx', partition_name
    );
    
    EXECUTE format(
        'CREATE INDEX IF NOT EXISTS %I ON %I (user_id, created_at DESC)',
        partition_name || '_user_idx', partition_name
    );
END;
$$ LANGUAGE plpgsql;

-- Create partitions 3 months in advance
SELECT create_audit_log_partition(DATE_TRUNC('month', NOW()) + (n || ' months')::INTERVAL)
FROM generate_series(0, 3) n;
```

## ASTM Frame Log Partitioning

### Weekly Partitions
```sql
-- Create partitioned astm_frame_log table
CREATE TABLE astm_frame_log (
    id BIGSERIAL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    analyzer_id VARCHAR(50) NOT NULL,
    direction VARCHAR(10) NOT NULL,  -- 'inbound' or 'outbound'
    record_type VARCHAR(10),
    frame_data BYTEA,
    order_number VARCHAR(50),
    checksum_valid BOOLEAN,
    error_code VARCHAR(20),
    PRIMARY KEY (id, created_at)
) PARTITION BY RANGE (created_at);

-- Create weekly partitions
CREATE TABLE astm_frame_log_2024_w01 PARTITION OF astm_frame_log
    FOR VALUES FROM ('2024-01-01') TO ('2024-01-08');

CREATE TABLE astm_frame_log_2024_w02 PARTITION OF astm_frame_log
    FOR VALUES FROM ('2024-01-08') TO ('2024-01-15');
```

### Automatic Weekly Partition Creation
```sql
-- Function for weekly partitions
CREATE OR REPLACE FUNCTION create_astm_log_partition(
    partition_date DATE
) RETURNS VOID AS $$
DECLARE
    partition_name TEXT;
    week_num INT;
    start_date DATE;
    end_date DATE;
BEGIN
    week_num := EXTRACT(WEEK FROM partition_date);
    partition_name := 'astm_frame_log_' || 
                      TO_CHAR(partition_date, 'YYYY') || 
                      '_w' || LPAD(week_num::TEXT, 2, '0');
    
    start_date := DATE_TRUNC('week', partition_date);
    end_date := start_date + INTERVAL '1 week';
    
    EXECUTE format(
        'CREATE TABLE IF NOT EXISTS %I PARTITION OF astm_frame_log
         FOR VALUES FROM (%L) TO (%L)',
        partition_name, start_date, end_date
    );
    
    -- Create indexes
    EXECUTE format(
        'CREATE INDEX IF NOT EXISTS %I ON %I (analyzer_id, created_at DESC)',
        partition_name || '_analyzer_idx', partition_name
    );
    
    EXECUTE format(
        'CREATE INDEX IF NOT EXISTS %I ON %I (order_number)',
        partition_name || '_order_idx', partition_name
    );
END;
$$ LANGUAGE plpgsql;
```

## Lab Results Partitioning

### Monthly Partitions
```sql
-- Create partitioned lab_results table
CREATE TABLE lab_results (
    id BIGSERIAL,
    lab_order_id BIGINT NOT NULL,
    patient_id BIGINT NOT NULL,
    test_code VARCHAR(50) NOT NULL,
    result_value NUMERIC,
    result_text TEXT,
    result_date_time TIMESTAMPTZ NOT NULL,
    reference_range_low NUMERIC,
    reference_range_high NUMERIC,
    units VARCHAR(50),
    abnormal_flag BOOLEAN DEFAULT FALSE,
    critical_flag BOOLEAN DEFAULT FALSE,
    validation_status VARCHAR(20) DEFAULT 'pending',
    validated_by BIGINT,
    validated_at TIMESTAMPTZ,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    PRIMARY KEY (id, result_date_time)
) PARTITION BY RANGE (result_date_time);

-- Create monthly partitions
CREATE TABLE lab_results_2024_01 PARTITION OF lab_results
    FOR VALUES FROM ('2024-01-01') TO ('2024-02-01');
```

## Partition Management

### Partition Maintenance Schedule
```
Partition Maintenance:

┌─────────────────────────────────────────────────────────────────────────┐
│  Daily Tasks (via cron/scheduler):                                      │
│  ├── Check partition existence for next 3 months                       │
│  ├── Create missing partitions                                         │
│  └── Alert if partition creation fails                                 │
│                                                                         │
│  Weekly Tasks:                                                          │
│  ├── ANALYZE recent partitions                                         │
│  ├── Check partition sizes                                             │
│  └── Verify index health                                               │
│                                                                         │
│  Monthly Tasks:                                                         │
│  ├── Archive old partitions                                            │
│  ├── Drop expired partitions                                           │
│  ├── Review partition strategy                                         │
│  └── Update retention policies                                         │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### Partition Monitoring
```sql
-- Check partition sizes
SELECT 
    parent.relname AS parent_table,
    child.relname AS partition_name,
    pg_size_pretty(pg_relation_size(child.oid)) AS size,
    pg_stat_get_live_tuples(child.oid) AS row_count
FROM pg_inherits
JOIN pg_class parent ON pg_inherits.inhparent = parent.oid
JOIN pg_class child ON pg_inherits.inhrelid = child.oid
WHERE parent.relname = 'audit_log'
ORDER BY child.relname DESC;

-- Check for missing partitions
WITH expected_partitions AS (
    SELECT 
        'audit_log_' || TO_CHAR(d, 'YYYY_MM') AS expected_name
    FROM generate_series(
        DATE_TRUNC('month', NOW() - INTERVAL '12 months'),
        DATE_TRUNC('month', NOW() + INTERVAL '3 months'),
        '1 month'::INTERVAL
    ) d
)
SELECT expected_name
FROM expected_partitions
WHERE NOT EXISTS (
    SELECT 1 FROM pg_class 
    WHERE relname = expected_name
);
```

## Archival Procedures

### Detach and Archive
```sql
-- Detach partition for archival
ALTER TABLE audit_log 
DETACH PARTITION audit_log_2023_01;

-- Export to compressed file
COPY audit_log_2023_01 TO PROGRAM 
'gzip > /archive/audit_log_2023_01.csv.gz' 
WITH (FORMAT CSV, HEADER);

-- Move to cold storage (S3, etc.)
-- Then drop the table
DROP TABLE audit_log_2023_01;
```

### Archive Workflow
```
Archival Process:

┌─────────────────────────────────────────────────────────────────────────┐
│  1. Identify partitions past retention                                  │
│     SELECT partition_name FROM partitions                              │
│     WHERE end_date < NOW() - retention_period                          │
│                                                                         │
│  2. Verify no active queries                                            │
│     Check pg_stat_activity for partition access                        │
│                                                                         │
│  3. Detach partition                                                    │
│     ALTER TABLE parent DETACH PARTITION partition_name                 │
│                                                                         │
│  4. Export data                                                         │
│     COPY partition_name TO compressed file                             │
│                                                                         │
│  5. Upload to cold storage                                              │
│     S3, Azure Blob, GCS, etc.                                          │
│                                                                         │
│  6. Verify upload                                                       │
│     Checksum validation                                                │
│                                                                         │
│  7. Drop partition                                                      │
│     DROP TABLE partition_name                                          │
│                                                                         │
│  8. Update catalog                                                      │
│     Record archive location and metadata                               │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### Restore from Archive
```sql
-- Create partition structure
CREATE TABLE audit_log_2023_01 (
    LIKE audit_log INCLUDING ALL
);

-- Import from archive
COPY audit_log_2023_01 FROM PROGRAM 
'gunzip -c /archive/audit_log_2023_01.csv.gz' 
WITH (FORMAT CSV, HEADER);

-- Attach as partition
ALTER TABLE audit_log 
ATTACH PARTITION audit_log_2023_01
FOR VALUES FROM ('2023-01-01') TO ('2023-02-01');
```

## Query Optimization with Partitions

### Partition Pruning
```sql
-- Query with partition pruning
EXPLAIN (ANALYZE)
SELECT * FROM audit_log
WHERE created_at >= '2024-01-01' 
  AND created_at < '2024-02-01'
  AND entity_type = 'order';

-- Should show: "Partitions selected: 1"
-- Only audit_log_2024_01 is scanned
```

### Cross-Partition Queries
```sql
-- Efficient cross-partition aggregation
SELECT 
    DATE_TRUNC('month', created_at) AS month,
    entity_type,
    COUNT(*) AS event_count
FROM audit_log
WHERE created_at >= NOW() - INTERVAL '6 months'
GROUP BY 1, 2
ORDER BY 1, 2;

-- Parallel workers scan partitions concurrently
```

## Partition Automation Script

### Cron Job for Partition Management
```bash
#!/bin/bash
# partition_manager.sh

DB_NAME="evoclinic"
DB_USER="postgres"

# Create future partitions
psql -U $DB_USER -d $DB_NAME << EOF
-- Create audit_log partitions for next 3 months
SELECT create_audit_log_partition(
    DATE_TRUNC('month', NOW()) + (n || ' months')::INTERVAL
)
FROM generate_series(0, 3) n;

-- Create astm_frame_log partitions for next 4 weeks
SELECT create_astm_log_partition(
    DATE_TRUNC('week', NOW()) + (n || ' weeks')::INTERVAL
)
FROM generate_series(0, 4) n;

-- Create lab_results partitions for next 3 months
SELECT create_lab_results_partition(
    DATE_TRUNC('month', NOW()) + (n || ' months')::INTERVAL
)
FROM generate_series(0, 3) n;
EOF

# Archive old partitions
psql -U $DB_USER -d $DB_NAME << EOF
-- Archive ASTM logs older than 90 days
SELECT archive_old_partitions('astm_frame_log', INTERVAL '90 days');

-- Archive audit logs older than 7 years
SELECT archive_old_partitions('audit_log', INTERVAL '7 years');
EOF

echo "Partition management completed at $(date)"
```

## References

- PostgreSQL Table Partitioning Documentation
- Partition Pruning Optimization
- Time-Series Data Management Best Practices
