# Database Indexing Strategy

## Overview

This document defines the strategic indexing approach for EvoClinic LIMS, ensuring optimal query performance across all high-traffic tables.

**Requirement Reference:** 28.1-28.6

## Index Design Principles

### Index Selection Criteria
```
Index Decision Framework:

┌─────────────────────────────────────────────────────────────────────────┐
│                    WHEN TO CREATE AN INDEX                              │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  Create Index When:                                                     │
│  ├── Column frequently used in WHERE clauses                           │
│  ├── Column used in JOIN conditions                                    │
│  ├── Column used in ORDER BY clauses                                   │
│  ├── Column has high selectivity (many unique values)                  │
│  └── Query frequency justifies index maintenance cost                  │
│                                                                         │
│  Avoid Index When:                                                      │
│  ├── Table is small (<1000 rows)                                       │
│  ├── Column has low selectivity (few unique values)                    │
│  ├── Table has heavy write load with few reads                         │
│  └── Column rarely used in queries                                     │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

## Orders Table Indexes

### Primary Indexes
```sql
-- Orders table index strategy

-- Composite index for order status queries (most common)
CREATE INDEX idx_orders_status_created 
ON orders (status, created_at DESC);

-- Patient order history
CREATE INDEX idx_orders_patient_created 
ON orders (patient_id, created_at DESC);

-- Lab assignment and workload queries
CREATE INDEX idx_orders_lab_status 
ON orders (assigned_lab_id, status);

-- Order lookup by external reference
CREATE INDEX idx_orders_external_ref 
ON orders (external_reference_id) 
WHERE external_reference_id IS NOT NULL;

-- Urgent/STAT order prioritization
CREATE INDEX idx_orders_priority_created 
ON orders (priority, created_at DESC) 
WHERE status IN ('pending', 'in_progress');
```

### Query Patterns Supported
| Query Pattern | Index Used | Expected Performance |
|---------------|------------|---------------------|
| Orders by status | idx_orders_status_created | <10ms |
| Patient order history | idx_orders_patient_created | <10ms |
| Lab workload | idx_orders_lab_status | <10ms |
| External reference lookup | idx_orders_external_ref | <5ms |
| Priority queue | idx_orders_priority_created | <10ms |

## Lab Results Table Indexes

### Primary Indexes
```sql
-- Lab results table index strategy

-- Result lookup by order
CREATE INDEX idx_results_order 
ON lab_results (lab_order_id);

-- Test code analysis and reporting
CREATE INDEX idx_results_test_date 
ON lab_results (test_code, result_date_time DESC);

-- Delta check queries (patient history by test)
CREATE INDEX idx_results_patient_test_date 
ON lab_results (patient_id, test_code, result_date_time DESC);

-- Abnormal result flagging
CREATE INDEX idx_results_abnormal 
ON lab_results (result_date_time DESC) 
WHERE abnormal_flag = true;

-- Critical value monitoring
CREATE INDEX idx_results_critical 
ON lab_results (result_date_time DESC) 
WHERE critical_flag = true;

-- Auto-validation candidates
CREATE INDEX idx_results_pending_validation 
ON lab_results (created_at DESC) 
WHERE validation_status = 'pending';
```

### Delta Check Optimization
```sql
-- Optimized delta check query using index
SELECT 
    result_value,
    result_date_time,
    reference_range_low,
    reference_range_high
FROM lab_results
WHERE patient_id = $1
  AND test_code = $2
  AND result_date_time > NOW() - INTERVAL '90 days'
ORDER BY result_date_time DESC
LIMIT 5;

-- Index scan on idx_results_patient_test_date
-- Expected: <5ms for typical patient history
```

## ASTM Frame Log Indexes

### Primary Indexes
```sql
-- ASTM frame log index strategy

-- Chronological frame retrieval
CREATE INDEX idx_astm_created_direction 
ON astm_frame_log (created_at DESC, direction, record_type);

-- Order-specific frame lookup
CREATE INDEX idx_astm_order 
ON astm_frame_log (order_number) 
WHERE order_number IS NOT NULL;

-- Error analysis
CREATE INDEX idx_astm_errors 
ON astm_frame_log (created_at DESC) 
WHERE error_code IS NOT NULL;

-- Analyzer-specific logs
CREATE INDEX idx_astm_analyzer_created 
ON astm_frame_log (analyzer_id, created_at DESC);
```

### Partition-Aware Indexing
```sql
-- For partitioned astm_frame_log table
-- Indexes are created per partition automatically

-- Ensure partition key is included in queries
-- for partition pruning
SELECT * FROM astm_frame_log
WHERE created_at >= '2024-01-01' 
  AND created_at < '2024-01-08'
  AND order_number = 'ORD-12345';
```

## Audit Log Indexes

### Primary Indexes
```sql
-- Audit log index strategy

-- Entity-specific audit trail
CREATE INDEX idx_audit_entity 
ON audit_log (entity_type, entity_id);

-- User activity tracking
CREATE INDEX idx_audit_user_created 
ON audit_log (user_id, created_at DESC);

-- Chronological audit retrieval
CREATE INDEX idx_audit_created 
ON audit_log (created_at DESC);

-- Action type analysis
CREATE INDEX idx_audit_action_created 
ON audit_log (action_type, created_at DESC);

-- Compliance reporting (specific entity types)
CREATE INDEX idx_audit_compliance 
ON audit_log (created_at DESC, entity_type) 
WHERE entity_type IN ('patient', 'lab_result', 'order');
```

## Vector Embeddings Indexes

### HNSW Index for Similarity Search
```sql
-- Vector similarity search index (pgvector)

-- HNSW index for fast approximate nearest neighbor
CREATE INDEX idx_embeddings_hnsw 
ON vector_embeddings 
USING hnsw (embedding vector_cosine_ops)
WITH (m = 16, ef_construction = 64);

-- Alternative: IVFFlat for larger datasets
CREATE INDEX idx_embeddings_ivfflat 
ON vector_embeddings 
USING ivfflat (embedding vector_cosine_ops)
WITH (lists = 100);
```

### Vector Search Configuration
| Index Type | Build Time | Query Speed | Memory | Use Case |
|------------|------------|-------------|--------|----------|
| HNSW | Slower | Faster | Higher | <1M vectors |
| IVFFlat | Faster | Slower | Lower | >1M vectors |

### Similarity Query
```sql
-- Find similar cases using vector similarity
SELECT 
    id,
    case_id,
    1 - (embedding <=> $1) AS similarity
FROM vector_embeddings
WHERE embedding_type = 'case_report'
ORDER BY embedding <=> $1
LIMIT 5;

-- Uses HNSW index for approximate nearest neighbor
-- Expected: <100ms for 100K vectors
```

## Partial Indexes

### Active Records Only
```sql
-- Partial indexes for frequently filtered conditions

-- Active patients only
CREATE INDEX idx_patients_active_name 
ON patients (last_name, first_name) 
WHERE status = 'active';

-- Pending orders only
CREATE INDEX idx_orders_pending 
ON orders (created_at DESC) 
WHERE status = 'pending';

-- Unacknowledged critical values
CREATE INDEX idx_results_unacked_critical 
ON lab_results (created_at DESC) 
WHERE critical_flag = true 
  AND acknowledged_at IS NULL;

-- Open QC violations
CREATE INDEX idx_qc_open_violations 
ON qc_results (created_at DESC) 
WHERE violation_status = 'open';
```

### Benefits of Partial Indexes
| Benefit | Description |
|---------|-------------|
| Smaller size | Only indexes matching rows |
| Faster updates | Less index maintenance |
| Better cache | More index fits in memory |
| Targeted queries | Optimized for specific patterns |

## Composite Index Guidelines

### Column Order Matters
```
Composite Index Column Order:

┌─────────────────────────────────────────────────────────────────────────┐
│  Rule: Order columns by selectivity and query patterns                  │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  Example: idx_orders_status_created (status, created_at DESC)           │
│                                                                         │
│  Query 1: WHERE status = 'pending'                                      │
│  → Uses index (equality on first column)                               │
│                                                                         │
│  Query 2: WHERE status = 'pending' AND created_at > '2024-01-01'       │
│  → Uses index (equality + range on second column)                      │
│                                                                         │
│  Query 3: WHERE created_at > '2024-01-01'                              │
│  → Cannot use index efficiently (skips first column)                   │
│                                                                         │
│  Best Practice:                                                         │
│  1. Equality conditions first                                          │
│  2. Range conditions last                                              │
│  3. Most selective columns first (when equal selectivity)              │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

## Index Maintenance

### Regular Maintenance Tasks
```sql
-- Reindex to reduce bloat (schedule during low traffic)
REINDEX INDEX CONCURRENTLY idx_orders_status_created;

-- Update statistics for query planner
ANALYZE orders;

-- Check index usage
SELECT 
    schemaname,
    tablename,
    indexname,
    idx_scan,
    idx_tup_read,
    idx_tup_fetch
FROM pg_stat_user_indexes
WHERE schemaname = 'public'
ORDER BY idx_scan DESC;

-- Find unused indexes
SELECT 
    schemaname,
    tablename,
    indexname,
    pg_size_pretty(pg_relation_size(indexrelid)) AS index_size
FROM pg_stat_user_indexes
WHERE idx_scan = 0
  AND schemaname = 'public';
```

### Index Health Monitoring
| Metric | Query | Alert Threshold |
|--------|-------|-----------------|
| Index bloat | pg_stat_user_indexes | >30% bloat |
| Unused indexes | idx_scan = 0 | After 30 days |
| Index size | pg_relation_size | >1GB per index |
| Scan efficiency | idx_tup_fetch/idx_scan | <10 rows/scan |

## Query Plan Verification

### EXPLAIN ANALYZE Usage
```sql
-- Verify index usage
EXPLAIN (ANALYZE, BUFFERS, FORMAT TEXT)
SELECT * FROM orders
WHERE status = 'pending'
  AND created_at > NOW() - INTERVAL '7 days'
ORDER BY created_at DESC
LIMIT 100;

-- Expected output should show:
-- Index Scan using idx_orders_status_created
-- Actual rows close to estimated rows
-- Low buffer hits (good cache usage)
```

### Common Plan Issues
| Issue | Symptom | Resolution |
|-------|---------|------------|
| Seq Scan | Full table scan | Add/fix index |
| High rows | Estimate mismatch | Run ANALYZE |
| Sort | Separate sort step | Add ORDER BY to index |
| Filter | Post-index filtering | Adjust index columns |

## Index Creation Guidelines

### Online Index Creation
```sql
-- Create index without blocking writes
CREATE INDEX CONCURRENTLY idx_new_index 
ON table_name (column_name);

-- Note: CONCURRENTLY takes longer but doesn't lock table
-- Always use for production indexes
```

### Index Naming Convention
```
Pattern: idx_{table}_{columns}_{suffix}

Examples:
- idx_orders_status_created
- idx_results_patient_test_date
- idx_audit_entity
- idx_orders_pending (partial)
- idx_embeddings_hnsw (special type)
```

## References

- PostgreSQL Index Types Documentation
- pgvector HNSW Index Documentation
- Index Maintenance Best Practices
- Query Plan Analysis Guide
