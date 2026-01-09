# Query Performance Optimization

## Overview

This document defines query optimization strategies for EvoClinic LIMS, ensuring all queries meet performance SLAs.

**Requirement Reference:** 29.1-29.5

## Performance SLAs

### Query Latency Targets
| Query Type | P50 | P95 | P99 |
|------------|-----|-----|-----|
| Dashboard queries | 50ms | 200ms | 500ms |
| List/search queries | 100ms | 300ms | 1s |
| Detail views | 50ms | 150ms | 300ms |
| Reports | 1s | 5s | 30s |
| Analytics | 5s | 30s | 60s |

### Throughput Targets
| Operation | Target QPS | Peak QPS |
|-----------|------------|----------|
| Read queries | 10,000 | 50,000 |
| Write queries | 1,000 | 5,000 |
| Complex joins | 100 | 500 |

## Materialized Views

### Dashboard Aggregations
```sql
-- Order statistics materialized view
CREATE MATERIALIZED VIEW mv_order_statistics AS
SELECT 
    DATE_TRUNC('hour', created_at) AS hour,
    assigned_lab_id,
    status,
    priority,
    COUNT(*) AS order_count,
    AVG(EXTRACT(EPOCH FROM (completed_at - created_at))) AS avg_tat_seconds
FROM orders
WHERE created_at > NOW() - INTERVAL '30 days'
GROUP BY 1, 2, 3, 4;

CREATE UNIQUE INDEX idx_mv_order_stats 
ON mv_order_statistics (hour, assigned_lab_id, status, priority);

-- Refresh every 5 minutes
-- Schedule: */5 * * * * psql -c "REFRESH MATERIALIZED VIEW CONCURRENTLY mv_order_statistics"
```

### QC Performance Summary
```sql
-- QC performance materialized view
CREATE MATERIALIZED VIEW mv_qc_performance AS
SELECT 
    DATE_TRUNC('day', run_date) AS day,
    analyzer_id,
    test_code,
    control_level,
    COUNT(*) AS total_runs,
    SUM(CASE WHEN violation_flag THEN 1 ELSE 0 END) AS violations,
    AVG(result_value) AS mean_value,
    STDDEV(result_value) AS std_dev
FROM qc_results
WHERE run_date > NOW() - INTERVAL '90 days'
GROUP BY 1, 2, 3, 4;

CREATE UNIQUE INDEX idx_mv_qc_perf 
ON mv_qc_performance (day, analyzer_id, test_code, control_level);
```

### Refresh Strategy
| View | Refresh Interval | Method |
|------|------------------|--------|
| mv_order_statistics | 5 minutes | CONCURRENTLY |
| mv_qc_performance | 1 hour | CONCURRENTLY |
| mv_tat_summary | 15 minutes | CONCURRENTLY |
| mv_revenue_daily | 1 hour | CONCURRENTLY |

## Slow Query Analysis

### Slow Query Logging
```sql
-- Enable slow query logging
ALTER SYSTEM SET log_min_duration_statement = 100;  -- Log queries >100ms
ALTER SYSTEM SET log_statement = 'none';  -- Don't log all statements
ALTER SYSTEM SET log_duration = off;
SELECT pg_reload_conf();
```

### pg_stat_statements Analysis
```sql
-- Enable pg_stat_statements
CREATE EXTENSION IF NOT EXISTS pg_stat_statements;

-- Find slowest queries by total time
SELECT 
    LEFT(query, 100) AS query_preview,
    calls,
    ROUND(total_exec_time::numeric, 2) AS total_ms,
    ROUND(mean_exec_time::numeric, 2) AS mean_ms,
    ROUND(stddev_exec_time::numeric, 2) AS stddev_ms,
    rows
FROM pg_stat_statements
ORDER BY total_exec_time DESC
LIMIT 20;

-- Find queries with high variance
SELECT 
    LEFT(query, 100) AS query_preview,
    calls,
    ROUND(mean_exec_time::numeric, 2) AS mean_ms,
    ROUND(stddev_exec_time::numeric, 2) AS stddev_ms,
    ROUND(stddev_exec_time / NULLIF(mean_exec_time, 0) * 100, 2) AS cv_percent
FROM pg_stat_statements
WHERE calls > 100
ORDER BY stddev_exec_time DESC
LIMIT 20;
```

### Query Plan Analysis
```sql
-- Detailed query analysis
EXPLAIN (ANALYZE, BUFFERS, TIMING, FORMAT JSON)
SELECT 
    o.id,
    o.status,
    p.first_name,
    p.last_name,
    COUNT(r.id) AS result_count
FROM orders o
JOIN patients p ON o.patient_id = p.id
LEFT JOIN lab_results r ON o.id = r.lab_order_id
WHERE o.created_at > NOW() - INTERVAL '7 days'
GROUP BY o.id, o.status, p.first_name, p.last_name
ORDER BY o.created_at DESC
LIMIT 100;
```

## Keyset Pagination

### Problem with OFFSET
```sql
-- BAD: OFFSET pagination (slow for large offsets)
SELECT * FROM orders
ORDER BY created_at DESC
LIMIT 20 OFFSET 10000;  -- Scans 10,020 rows!

-- Query time increases linearly with offset
```

### Keyset Pagination Solution
```sql
-- GOOD: Keyset pagination (constant time)
-- First page
SELECT * FROM orders
ORDER BY created_at DESC, id DESC
LIMIT 20;

-- Next page (using last row's values)
SELECT * FROM orders
WHERE (created_at, id) < ($last_created_at, $last_id)
ORDER BY created_at DESC, id DESC
LIMIT 20;

-- Index to support this pattern
CREATE INDEX idx_orders_keyset 
ON orders (created_at DESC, id DESC);
```

### Keyset Implementation
```python
# Python example for keyset pagination

def get_orders_page(cursor=None, limit=20):
    if cursor:
        created_at, order_id = decode_cursor(cursor)
        query = """
            SELECT * FROM orders
            WHERE (created_at, id) < (%s, %s)
            ORDER BY created_at DESC, id DESC
            LIMIT %s
        """
        params = (created_at, order_id, limit + 1)
    else:
        query = """
            SELECT * FROM orders
            ORDER BY created_at DESC, id DESC
            LIMIT %s
        """
        params = (limit + 1,)
    
    results = execute(query, params)
    
    has_more = len(results) > limit
    if has_more:
        results = results[:limit]
    
    next_cursor = None
    if has_more and results:
        last = results[-1]
        next_cursor = encode_cursor(last.created_at, last.id)
    
    return {
        'data': results,
        'next_cursor': next_cursor,
        'has_more': has_more
    }
```

## Query Optimization Patterns

### N+1 Query Prevention
```sql
-- BAD: N+1 queries
-- 1 query for orders
SELECT * FROM orders WHERE status = 'pending';
-- N queries for results (one per order)
SELECT * FROM lab_results WHERE lab_order_id = $1;

-- GOOD: Single query with JOIN
SELECT 
    o.*,
    json_agg(r.*) AS results
FROM orders o
LEFT JOIN lab_results r ON o.id = r.lab_order_id
WHERE o.status = 'pending'
GROUP BY o.id;

-- Or use lateral join for complex cases
SELECT 
    o.*,
    r.results
FROM orders o
CROSS JOIN LATERAL (
    SELECT json_agg(lr.*) AS results
    FROM lab_results lr
    WHERE lr.lab_order_id = o.id
) r
WHERE o.status = 'pending';
```

### Batch Operations
```sql
-- BAD: Individual inserts
INSERT INTO audit_log (entity_type, entity_id, action) VALUES ('order', 1, 'create');
INSERT INTO audit_log (entity_type, entity_id, action) VALUES ('order', 2, 'create');
-- ... repeated N times

-- GOOD: Batch insert
INSERT INTO audit_log (entity_type, entity_id, action)
VALUES 
    ('order', 1, 'create'),
    ('order', 2, 'create'),
    ('order', 3, 'create');

-- Or use COPY for large batches
COPY audit_log (entity_type, entity_id, action) FROM STDIN;
```

### Conditional Aggregation
```sql
-- Efficient status counts in single query
SELECT 
    COUNT(*) FILTER (WHERE status = 'pending') AS pending_count,
    COUNT(*) FILTER (WHERE status = 'in_progress') AS in_progress_count,
    COUNT(*) FILTER (WHERE status = 'completed') AS completed_count,
    COUNT(*) FILTER (WHERE status = 'cancelled') AS cancelled_count
FROM orders
WHERE created_at > NOW() - INTERVAL '24 hours';
```

## Connection and Query Tuning

### Connection Settings
```sql
-- Per-connection settings for reporting queries
SET work_mem = '256MB';  -- More memory for sorts
SET statement_timeout = '60s';  -- Prevent runaway queries
SET lock_timeout = '10s';  -- Prevent lock waits

-- Reset after query
RESET work_mem;
RESET statement_timeout;
RESET lock_timeout;
```

### Query Hints
```sql
-- Force index usage (use sparingly)
SET enable_seqscan = off;
SELECT * FROM orders WHERE status = 'pending';
SET enable_seqscan = on;

-- Adjust join strategy
SET enable_hashjoin = off;
SET enable_mergejoin = on;
-- Run query
RESET enable_hashjoin;
RESET enable_mergejoin;
```

## Monitoring and Alerting

### Performance Metrics
```sql
-- Query performance summary
SELECT 
    'Total queries' AS metric,
    SUM(calls)::text AS value
FROM pg_stat_statements
UNION ALL
SELECT 
    'Avg query time (ms)',
    ROUND(AVG(mean_exec_time)::numeric, 2)::text
FROM pg_stat_statements
UNION ALL
SELECT 
    'Queries > 1s',
    COUNT(*)::text
FROM pg_stat_statements
WHERE mean_exec_time > 1000;
```

### Alert Thresholds
| Metric | Warning | Critical |
|--------|---------|----------|
| P95 latency | >500ms | >2s |
| Slow queries/min | >10 | >50 |
| Lock waits | >5s | >30s |
| Connection usage | >80% | >95% |

## References

- PostgreSQL Query Planning Documentation
- pg_stat_statements Documentation
- Query Optimization Best Practices
