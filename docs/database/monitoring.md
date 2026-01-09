# Database Health Monitoring

## Overview

This document defines the comprehensive database monitoring strategy for EvoClinic LIMS, enabling proactive detection and resolution of performance issues.

**Requirement Reference:** 32.1-32.5

## Monitoring Architecture

### Metrics Collection
```
┌─────────────────────────────────────────────────────────────────────────┐
│                    MONITORING STACK                                     │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  Data Sources                                                           │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐   │
│  │ PostgreSQL  │  │ PgBouncer   │  │ Redis       │  │ Application │   │
│  │ Exporter    │  │ Exporter    │  │ Exporter    │  │ Metrics     │   │
│  └──────┬──────┘  └──────┬──────┘  └──────┬──────┘  └──────┬──────┘   │
│         │                │                │                │           │
│         └────────────────┴────────┬───────┴────────────────┘           │
│                                   │                                    │
│                                   ▼                                    │
│                    ┌─────────────────────────┐                         │
│                    │      Prometheus         │                         │
│                    │   (Metrics Storage)     │                         │
│                    └───────────┬─────────────┘                         │
│                                │                                       │
│              ┌─────────────────┼─────────────────┐                     │
│              │                 │                 │                     │
│              ▼                 ▼                 ▼                     │
│  ┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐        │
│  │    Grafana      │  │   Alertmanager  │  │   PagerDuty     │        │
│  │  (Dashboards)   │  │    (Alerts)     │  │  (On-Call)      │        │
│  └─────────────────┘  └─────────────────┘  └─────────────────┘        │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

## Key Metrics

### Connection Metrics
| Metric | Source | Description | Alert Threshold |
|--------|--------|-------------|-----------------|
| pg_stat_activity_count | PostgreSQL | Active connections | >80% max_connections |
| pgbouncer_pools_cl_active | PgBouncer | Active client connections | >90% max_client_conn |
| pgbouncer_pools_cl_waiting | PgBouncer | Waiting clients | >0 for >30s |
| pgbouncer_pools_sv_active | PgBouncer | Active server connections | >90% pool_size |

### Query Performance Metrics
| Metric | Source | Description | Alert Threshold |
|--------|--------|-------------|-----------------|
| pg_stat_statements_mean_time | pg_stat_statements | Avg query time | >100ms |
| pg_stat_statements_calls | pg_stat_statements | Query count | Baseline deviation |
| pg_stat_activity_max_tx_duration | PostgreSQL | Longest transaction | >60s |
| pg_locks_count | PostgreSQL | Lock count by mode | >100 exclusive |

### Replication Metrics
| Metric | Source | Description | Alert Threshold |
|--------|--------|-------------|-----------------|
| pg_replication_lag_bytes | PostgreSQL | Replication lag in bytes | >10MB |
| pg_replication_lag_seconds | Calculated | Replication lag in time | >5s |
| pg_stat_replication_state | PostgreSQL | Replication state | Not 'streaming' |

### Resource Metrics
| Metric | Source | Description | Alert Threshold |
|--------|--------|-------------|-----------------|
| pg_database_size_bytes | PostgreSQL | Database size | >80% disk |
| pg_stat_bgwriter_buffers_checkpoint | PostgreSQL | Checkpoint buffers | Spike detection |
| pg_stat_database_deadlocks | PostgreSQL | Deadlock count | >0 |
| pg_stat_database_conflicts | PostgreSQL | Replication conflicts | >0 |

## Prometheus Configuration

### PostgreSQL Exporter
```yaml
# postgres_exporter queries

pg_stat_activity:
  query: |
    SELECT 
      datname,
      state,
      COUNT(*) as count,
      MAX(EXTRACT(EPOCH FROM (now() - xact_start))) as max_tx_duration
    FROM pg_stat_activity
    WHERE datname IS NOT NULL
    GROUP BY datname, state
  metrics:
    - datname:
        usage: "LABEL"
        description: "Database name"
    - state:
        usage: "LABEL"
        description: "Connection state"
    - count:
        usage: "GAUGE"
        description: "Number of connections"
    - max_tx_duration:
        usage: "GAUGE"
        description: "Max transaction duration in seconds"

pg_replication_lag:
  query: |
    SELECT 
      client_addr,
      application_name,
      pg_wal_lsn_diff(sent_lsn, replay_lsn) as lag_bytes,
      EXTRACT(EPOCH FROM (now() - pg_last_xact_replay_timestamp())) as lag_seconds
    FROM pg_stat_replication
  metrics:
    - client_addr:
        usage: "LABEL"
        description: "Replica address"
    - application_name:
        usage: "LABEL"
        description: "Replica name"
    - lag_bytes:
        usage: "GAUGE"
        description: "Replication lag in bytes"
    - lag_seconds:
        usage: "GAUGE"
        description: "Replication lag in seconds"
```

### Alert Rules
```yaml
# prometheus_alerts.yml

groups:
  - name: postgresql
    rules:
      # Connection alerts
      - alert: PostgreSQLHighConnections
        expr: pg_stat_activity_count / pg_settings_max_connections > 0.8
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "PostgreSQL connection usage high"
          description: "Connection usage is {{ $value | humanizePercentage }}"
      
      - alert: PostgreSQLConnectionExhaustion
        expr: pg_stat_activity_count / pg_settings_max_connections > 0.95
        for: 1m
        labels:
          severity: critical
        annotations:
          summary: "PostgreSQL connections nearly exhausted"
      
      # Replication alerts
      - alert: PostgreSQLReplicationLag
        expr: pg_replication_lag_seconds > 5
        for: 2m
        labels:
          severity: warning
        annotations:
          summary: "PostgreSQL replication lag detected"
          description: "Replica {{ $labels.application_name }} is {{ $value }}s behind"
      
      - alert: PostgreSQLReplicationDown
        expr: pg_replication_is_replica == 1 and pg_replication_lag_seconds > 30
        for: 1m
        labels:
          severity: critical
        annotations:
          summary: "PostgreSQL replication critically behind"
      
      # Performance alerts
      - alert: PostgreSQLSlowQueries
        expr: rate(pg_stat_statements_seconds_total[5m]) / rate(pg_stat_statements_calls_total[5m]) > 0.1
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "PostgreSQL queries running slow"
      
      - alert: PostgreSQLDeadlocks
        expr: increase(pg_stat_database_deadlocks[5m]) > 0
        labels:
          severity: warning
        annotations:
          summary: "PostgreSQL deadlocks detected"
      
      # Lock alerts
      - alert: PostgreSQLLongRunningTransaction
        expr: pg_stat_activity_max_tx_duration > 60
        for: 1m
        labels:
          severity: warning
        annotations:
          summary: "Long-running transaction detected"
          description: "Transaction running for {{ $value }}s"
      
      - alert: PostgreSQLLockWaits
        expr: pg_locks_count{mode="ExclusiveLock"} > 10
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "High number of exclusive locks"
```

## Grafana Dashboards

### PostgreSQL Overview Dashboard
```json
{
  "title": "PostgreSQL Overview",
  "panels": [
    {
      "title": "Active Connections",
      "type": "gauge",
      "targets": [
        {
          "expr": "pg_stat_activity_count{state='active'}"
        }
      ],
      "thresholds": {
        "steps": [
          {"color": "green", "value": 0},
          {"color": "yellow", "value": 80},
          {"color": "red", "value": 95}
        ]
      }
    },
    {
      "title": "Query Latency (P95)",
      "type": "timeseries",
      "targets": [
        {
          "expr": "histogram_quantile(0.95, rate(pg_stat_statements_seconds_bucket[5m]))"
        }
      ]
    },
    {
      "title": "Replication Lag",
      "type": "timeseries",
      "targets": [
        {
          "expr": "pg_replication_lag_seconds",
          "legendFormat": "{{ application_name }}"
        }
      ]
    },
    {
      "title": "Transactions per Second",
      "type": "timeseries",
      "targets": [
        {
          "expr": "rate(pg_stat_database_xact_commit[5m]) + rate(pg_stat_database_xact_rollback[5m])"
        }
      ]
    }
  ]
}
```

### Query Performance Dashboard
```json
{
  "title": "Query Performance",
  "panels": [
    {
      "title": "Top 10 Slowest Queries",
      "type": "table",
      "targets": [
        {
          "expr": "topk(10, pg_stat_statements_mean_time_seconds)",
          "format": "table"
        }
      ]
    },
    {
      "title": "Query Calls per Second",
      "type": "timeseries",
      "targets": [
        {
          "expr": "rate(pg_stat_statements_calls_total[5m])"
        }
      ]
    },
    {
      "title": "Cache Hit Ratio",
      "type": "gauge",
      "targets": [
        {
          "expr": "pg_stat_database_blks_hit / (pg_stat_database_blks_hit + pg_stat_database_blks_read)"
        }
      ]
    }
  ]
}
```

## pg_stat_statements Analysis

### Enable Extension
```sql
-- Enable pg_stat_statements
CREATE EXTENSION IF NOT EXISTS pg_stat_statements;

-- Configure in postgresql.conf
-- shared_preload_libraries = 'pg_stat_statements'
-- pg_stat_statements.track = all
-- pg_stat_statements.max = 10000
```

### Analysis Queries
```sql
-- Top queries by total time
SELECT 
    LEFT(query, 80) AS query_preview,
    calls,
    ROUND(total_exec_time::numeric, 2) AS total_ms,
    ROUND(mean_exec_time::numeric, 2) AS mean_ms,
    ROUND((100 * total_exec_time / SUM(total_exec_time) OVER())::numeric, 2) AS percent_total
FROM pg_stat_statements
ORDER BY total_exec_time DESC
LIMIT 20;

-- Queries with high variance (inconsistent performance)
SELECT 
    LEFT(query, 80) AS query_preview,
    calls,
    ROUND(mean_exec_time::numeric, 2) AS mean_ms,
    ROUND(stddev_exec_time::numeric, 2) AS stddev_ms,
    ROUND((stddev_exec_time / NULLIF(mean_exec_time, 0) * 100)::numeric, 2) AS cv_percent
FROM pg_stat_statements
WHERE calls > 100
  AND mean_exec_time > 10
ORDER BY stddev_exec_time DESC
LIMIT 20;

-- Queries with poor cache hit ratio
SELECT 
    LEFT(query, 80) AS query_preview,
    calls,
    shared_blks_hit,
    shared_blks_read,
    ROUND((shared_blks_hit::numeric / NULLIF(shared_blks_hit + shared_blks_read, 0) * 100)::numeric, 2) AS hit_ratio
FROM pg_stat_statements
WHERE shared_blks_hit + shared_blks_read > 1000
ORDER BY hit_ratio ASC
LIMIT 20;
```

## Circuit Breaker Pattern

### Implementation
```python
# Circuit breaker for database connections

from enum import Enum
from datetime import datetime, timedelta
import threading

class CircuitState(Enum):
    CLOSED = "closed"      # Normal operation
    OPEN = "open"          # Failing, reject requests
    HALF_OPEN = "half_open"  # Testing recovery

class DatabaseCircuitBreaker:
    def __init__(
        self,
        failure_threshold: int = 5,
        recovery_timeout: int = 30,
        half_open_requests: int = 3
    ):
        self.failure_threshold = failure_threshold
        self.recovery_timeout = recovery_timeout
        self.half_open_requests = half_open_requests
        
        self.state = CircuitState.CLOSED
        self.failure_count = 0
        self.last_failure_time = None
        self.half_open_successes = 0
        self.lock = threading.Lock()
    
    def can_execute(self) -> bool:
        with self.lock:
            if self.state == CircuitState.CLOSED:
                return True
            
            if self.state == CircuitState.OPEN:
                if self._should_attempt_reset():
                    self.state = CircuitState.HALF_OPEN
                    self.half_open_successes = 0
                    return True
                return False
            
            if self.state == CircuitState.HALF_OPEN:
                return True
            
            return False
    
    def record_success(self):
        with self.lock:
            if self.state == CircuitState.HALF_OPEN:
                self.half_open_successes += 1
                if self.half_open_successes >= self.half_open_requests:
                    self.state = CircuitState.CLOSED
                    self.failure_count = 0
            else:
                self.failure_count = 0
    
    def record_failure(self):
        with self.lock:
            self.failure_count += 1
            self.last_failure_time = datetime.utcnow()
            
            if self.state == CircuitState.HALF_OPEN:
                self.state = CircuitState.OPEN
            elif self.failure_count >= self.failure_threshold:
                self.state = CircuitState.OPEN
    
    def _should_attempt_reset(self) -> bool:
        if self.last_failure_time is None:
            return True
        return datetime.utcnow() - self.last_failure_time > timedelta(seconds=self.recovery_timeout)

# Usage
circuit_breaker = DatabaseCircuitBreaker()

def execute_query(query: str):
    if not circuit_breaker.can_execute():
        raise CircuitOpenError("Database circuit breaker is open")
    
    try:
        result = db.execute(query)
        circuit_breaker.record_success()
        return result
    except DatabaseError as e:
        circuit_breaker.record_failure()
        raise
```

## Troubleshooting Procedures

### High Connection Usage
```
Troubleshooting: High Connections

┌─────────────────────────────────────────────────────────────────────────┐
│  1. Identify connection sources                                         │
│     SELECT client_addr, usename, application_name, COUNT(*)            │
│     FROM pg_stat_activity GROUP BY 1, 2, 3 ORDER BY 4 DESC;            │
│                                                                         │
│  2. Check for idle connections                                          │
│     SELECT * FROM pg_stat_activity                                     │
│     WHERE state = 'idle' AND query_start < NOW() - INTERVAL '10 min';  │
│                                                                         │
│  3. Terminate idle connections if needed                                │
│     SELECT pg_terminate_backend(pid) FROM pg_stat_activity             │
│     WHERE state = 'idle' AND query_start < NOW() - INTERVAL '30 min';  │
│                                                                         │
│  4. Review PgBouncer pool settings                                      │
│     SHOW POOLS; SHOW CLIENTS; SHOW SERVERS;                            │
│                                                                         │
│  5. Scale PgBouncer or increase pool size                              │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### Slow Query Investigation
```
Troubleshooting: Slow Queries

┌─────────────────────────────────────────────────────────────────────────┐
│  1. Identify slow queries                                               │
│     SELECT * FROM pg_stat_statements                                   │
│     WHERE mean_exec_time > 100 ORDER BY total_exec_time DESC;          │
│                                                                         │
│  2. Analyze query plan                                                  │
│     EXPLAIN (ANALYZE, BUFFERS, FORMAT TEXT) <query>;                   │
│                                                                         │
│  3. Check for missing indexes                                           │
│     Look for Seq Scan on large tables                                  │
│     Check index usage with pg_stat_user_indexes                        │
│                                                                         │
│  4. Check for lock contention                                           │
│     SELECT * FROM pg_locks WHERE NOT granted;                          │
│                                                                         │
│  5. Review table statistics                                             │
│     ANALYZE <table_name>;                                              │
│     Check pg_stat_user_tables for dead tuples                          │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### Replication Issues
```
Troubleshooting: Replication Lag

┌─────────────────────────────────────────────────────────────────────────┐
│  1. Check replication status on primary                                 │
│     SELECT * FROM pg_stat_replication;                                 │
│                                                                         │
│  2. Check WAL sender processes                                          │
│     SELECT * FROM pg_stat_activity WHERE backend_type = 'walsender';   │
│                                                                         │
│  3. Check replica recovery status                                       │
│     SELECT pg_is_in_recovery(), pg_last_wal_receive_lsn(),            │
│            pg_last_wal_replay_lsn(), pg_last_xact_replay_timestamp();  │
│                                                                         │
│  4. Check for replication conflicts                                     │
│     SELECT * FROM pg_stat_database_conflicts;                          │
│                                                                         │
│  5. Review network connectivity                                         │
│     Check latency between primary and replica                          │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

## References

- PostgreSQL Monitoring Documentation
- Prometheus PostgreSQL Exporter
- Grafana Dashboard Best Practices
- pg_stat_statements Documentation
