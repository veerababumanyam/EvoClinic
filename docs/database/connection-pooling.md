# PostgreSQL Connection Pooling with PgBouncer

## Overview

This document defines the PgBouncer connection pooling architecture for EvoClinic LIMS, enabling efficient database connection management under high load.

**Requirement Reference:** 26.1-26.5

## Architecture

### Connection Flow
```
Application Services
         │
         ▼
┌─────────────────────────┐
│      PgBouncer          │
│   Connection Pooler     │
│                         │
│  ┌─────────────────┐    │
│  │  Pool Manager   │    │
│  └─────────────────┘    │
│           │             │
│  ┌────────┴────────┐    │
│  │                 │    │
│  ▼                 ▼    │
│ ┌───┐ ┌───┐ ┌───┐ ┌───┐│
│ │C1 │ │C2 │ │C3 │ │Cn ││  Connection Pool
│ └───┘ └───┘ └───┘ └───┘│
└─────────────────────────┘
         │
         ▼
┌─────────────────────────┐
│   PostgreSQL Primary    │
│   (or Read Replica)     │
└─────────────────────────┘
```

### Deployment Topology
```
┌─────────────────────────────────────────────────────────────────────────┐
│                    PRODUCTION DEPLOYMENT                                │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  Kubernetes Cluster                                                     │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐        │   │
│  │  │ Service  │  │ Service  │  │ Service  │  │ Service  │        │   │
│  │  │  Pod 1   │  │  Pod 2   │  │  Pod 3   │  │  Pod N   │        │   │
│  │  └────┬─────┘  └────┬─────┘  └────┬─────┘  └────┬─────┘        │   │
│  │       │             │             │             │               │   │
│  │       └─────────────┴──────┬──────┴─────────────┘               │   │
│  │                            │                                    │   │
│  │                            ▼                                    │   │
│  │              ┌─────────────────────────┐                        │   │
│  │              │   PgBouncer Service     │                        │   │
│  │              │   (ClusterIP)           │                        │   │
│  │              └───────────┬─────────────┘                        │   │
│  │                          │                                      │   │
│  │         ┌────────────────┼────────────────┐                     │   │
│  │         │                │                │                     │   │
│  │         ▼                ▼                ▼                     │   │
│  │  ┌──────────┐     ┌──────────┐     ┌──────────┐                │   │
│  │  │PgBouncer │     │PgBouncer │     │PgBouncer │                │   │
│  │  │ Pod 1    │     │ Pod 2    │     │ Pod 3    │                │   │
│  │  └────┬─────┘     └────┬─────┘     └────┬─────┘                │   │
│  │       │                │                │                       │   │
│  └───────┼────────────────┼────────────────┼───────────────────────┘   │
│          │                │                │                           │
│          └────────────────┼────────────────┘                           │
│                           │                                            │
│                           ▼                                            │
│              ┌─────────────────────────┐                               │
│              │   PostgreSQL Cluster    │                               │
│              │   (Primary + Replicas)  │                               │
│              └─────────────────────────┘                               │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

## Pool Modes

### Transaction Mode (Recommended)
```
Transaction Pooling:

┌─────────────────────────────────────────────────────────────────────────┐
│  Client Request                                                         │
│       │                                                                 │
│       ▼                                                                 │
│  ┌─────────────┐                                                        │
│  │ BEGIN       │ ◀── Connection assigned from pool                      │
│  │ SELECT ...  │                                                        │
│  │ UPDATE ...  │                                                        │
│  │ COMMIT      │ ◀── Connection returned to pool                        │
│  └─────────────┘                                                        │
│                                                                         │
│  Benefits:                                                              │
│  ├── Maximum connection reuse                                          │
│  ├── Supports many clients with few connections                        │
│  └── Best for web applications                                         │
│                                                                         │
│  Limitations:                                                           │
│  ├── No session-level features (SET, LISTEN/NOTIFY)                    │
│  ├── No prepared statements across transactions                        │
│  └── No advisory locks across transactions                             │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### Session Mode
```
Session Pooling:

┌─────────────────────────────────────────────────────────────────────────┐
│  Client Connection                                                      │
│       │                                                                 │
│       ▼                                                                 │
│  ┌─────────────┐                                                        │
│  │ Connect     │ ◀── Connection assigned for entire session             │
│  │ SET ...     │                                                        │
│  │ BEGIN       │                                                        │
│  │ SELECT ...  │                                                        │
│  │ COMMIT      │                                                        │
│  │ BEGIN       │                                                        │
│  │ UPDATE ...  │                                                        │
│  │ COMMIT      │                                                        │
│  │ Disconnect  │ ◀── Connection returned to pool                        │
│  └─────────────┘                                                        │
│                                                                         │
│  Use Cases:                                                             │
│  ├── Applications using session variables                              │
│  ├── Applications using prepared statements                            │
│  └── Long-running batch processes                                      │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### Statement Mode
```
Statement Pooling:

┌─────────────────────────────────────────────────────────────────────────┐
│  Most aggressive pooling - connection released after each statement     │
│                                                                         │
│  Limitations:                                                           │
│  ├── No multi-statement transactions                                   │
│  ├── No session features                                               │
│  └── Rarely used in practice                                           │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

## Configuration

### Pool Sizing Guidelines
| Workload Type | Pool Size Formula | Example |
|---------------|-------------------|---------|
| Web API | 2 × CPU cores | 16 cores → 32 connections |
| Background workers | 1 × worker count | 10 workers → 10 connections |
| Reporting | 0.5 × concurrent reports | 20 reports → 10 connections |

### Recommended Configuration
```ini
# pgbouncer.ini

[databases]
evoclinic = host=postgres-primary port=5432 dbname=evoclinic
evoclinic_ro = host=postgres-replica port=5432 dbname=evoclinic

[pgbouncer]
# Connection settings
listen_addr = 0.0.0.0
listen_port = 6432
auth_type = scram-sha-256
auth_file = /etc/pgbouncer/userlist.txt

# Pool mode
pool_mode = transaction

# Pool sizing
default_pool_size = 20
min_pool_size = 5
reserve_pool_size = 5
reserve_pool_timeout = 3

# Connection limits
max_client_conn = 1000
max_db_connections = 100

# Timeouts
server_connect_timeout = 3
server_idle_timeout = 600
server_lifetime = 3600
client_idle_timeout = 0
client_login_timeout = 60
query_timeout = 0
query_wait_timeout = 120

# Logging
log_connections = 1
log_disconnections = 1
log_pooler_errors = 1
stats_period = 60

# Admin
admin_users = pgbouncer_admin
stats_users = pgbouncer_stats
```

### Per-Database Configuration
```ini
[databases]
# Primary database - read/write
evoclinic = host=postgres-primary port=5432 dbname=evoclinic pool_size=50 pool_mode=transaction

# Read replica - read-only queries
evoclinic_ro = host=postgres-replica port=5432 dbname=evoclinic pool_size=30 pool_mode=transaction

# Reporting database - larger pool for long queries
evoclinic_reports = host=postgres-replica port=5432 dbname=evoclinic pool_size=20 pool_mode=session
```

## Failover Procedures

### Primary Failure Detection
```
Failover Workflow:

┌─────────────────────────────────────────────────────────────────────────┐
│                    FAILOVER DETECTION                                   │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  Health Check (every 5 seconds):                                        │
│  ├── TCP connection test                                               │
│  ├── Query execution test (SELECT 1)                                   │
│  └── Replication lag check                                             │
│                                                                         │
│  Failure Detection:                                                     │
│  ├── 3 consecutive failed health checks                                │
│  ├── Connection timeout exceeded                                       │
│  └── Query timeout exceeded                                            │
│                                                                         │
│  Failover Actions:                                                      │
│  1. Mark primary as down                                               │
│  2. Promote replica to primary (external orchestration)                │
│  3. Update PgBouncer configuration                                     │
│  4. Reload PgBouncer (SIGHUP)                                          │
│  5. Drain existing connections                                         │
│  6. Route new connections to new primary                               │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### Graceful Failover Script
```bash
#!/bin/bash
# failover.sh - PgBouncer failover script

NEW_PRIMARY=$1
PGBOUNCER_CONFIG="/etc/pgbouncer/pgbouncer.ini"

# Update configuration
sed -i "s/host=.* port=5432/host=$NEW_PRIMARY port=5432/" $PGBOUNCER_CONFIG

# Pause new connections
psql -h localhost -p 6432 -U pgbouncer_admin pgbouncer -c "PAUSE evoclinic"

# Wait for active transactions to complete (max 30 seconds)
sleep 30

# Reload configuration
psql -h localhost -p 6432 -U pgbouncer_admin pgbouncer -c "RELOAD"

# Resume connections
psql -h localhost -p 6432 -U pgbouncer_admin pgbouncer -c "RESUME evoclinic"

echo "Failover to $NEW_PRIMARY completed"
```

## Health Checks

### Connection Health Monitoring
```sql
-- PgBouncer admin commands

-- Show pool statistics
SHOW POOLS;

-- Show active connections
SHOW CLIENTS;

-- Show server connections
SHOW SERVERS;

-- Show database statistics
SHOW STATS;

-- Show configuration
SHOW CONFIG;
```

### Health Check Queries
| Metric | Query | Alert Threshold |
|--------|-------|-----------------|
| Active clients | `SHOW POOLS` → cl_active | >80% of max_client_conn |
| Waiting clients | `SHOW POOLS` → cl_waiting | >0 for >30 seconds |
| Server connections | `SHOW POOLS` → sv_active | >90% of pool_size |
| Average query time | `SHOW STATS` → avg_query_time | >100ms |

### Automatic Reconnection
```
Reconnection Logic:

┌─────────────────────────────────────────────────────────────────────────┐
│  Connection Error Detected                                              │
│       │                                                                 │
│       ▼                                                                 │
│  ┌─────────────────────────┐                                            │
│  │  Mark connection bad    │                                            │
│  │  Return to pool         │                                            │
│  └─────────────────────────┘                                            │
│       │                                                                 │
│       ▼                                                                 │
│  ┌─────────────────────────┐                                            │
│  │  Attempt reconnection   │                                            │
│  │  (server_connect_timeout)│                                           │
│  └─────────────────────────┘                                            │
│       │                                                                 │
│   ┌───┴───────────────┐                                                 │
│   │                   │                                                 │
│ Success            Failure                                              │
│   │                   │                                                 │
│   ▼                   ▼                                                 │
│ ┌─────────────┐ ┌─────────────┐                                         │
│ │ Add to pool │ │ Retry with  │                                         │
│ │             │ │ backoff     │                                         │
│ └─────────────┘ └─────────────┘                                         │
│                       │                                                 │
│                       ▼                                                 │
│              ┌─────────────────┐                                        │
│              │ Max retries?    │                                        │
│              │ Alert operators │                                        │
│              └─────────────────┘                                        │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

## Monitoring

### Prometheus Metrics
```yaml
# PgBouncer Exporter metrics

# Connection metrics
pgbouncer_pools_client_active_connections
pgbouncer_pools_client_waiting_connections
pgbouncer_pools_server_active_connections
pgbouncer_pools_server_idle_connections

# Query metrics
pgbouncer_stats_queries_total
pgbouncer_stats_queries_duration_seconds
pgbouncer_stats_received_bytes_total
pgbouncer_stats_sent_bytes_total

# Pool metrics
pgbouncer_pools_pool_size
pgbouncer_pools_reserve_pool_size
pgbouncer_pools_max_wait_seconds
```

### Grafana Dashboard Panels
| Panel | Metric | Purpose |
|-------|--------|---------|
| Active Connections | cl_active | Current load |
| Waiting Clients | cl_waiting | Pool saturation |
| Query Rate | queries/sec | Throughput |
| Avg Query Time | avg_query_time | Latency |
| Pool Utilization | sv_active/pool_size | Capacity |

### Alert Rules
```yaml
# Prometheus alerting rules

groups:
  - name: pgbouncer
    rules:
      - alert: PgBouncerHighWaitingClients
        expr: pgbouncer_pools_client_waiting_connections > 10
        for: 1m
        labels:
          severity: warning
        annotations:
          summary: "High number of waiting clients"
          
      - alert: PgBouncerPoolSaturation
        expr: pgbouncer_pools_server_active_connections / pgbouncer_pools_pool_size > 0.9
        for: 5m
        labels:
          severity: critical
        annotations:
          summary: "Connection pool near saturation"
          
      - alert: PgBouncerHighQueryTime
        expr: pgbouncer_stats_queries_duration_seconds > 0.1
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "High average query time"
```

## Troubleshooting

### Common Issues
| Issue | Symptom | Resolution |
|-------|---------|------------|
| Pool exhaustion | cl_waiting > 0 | Increase pool_size or optimize queries |
| Connection timeout | Login failures | Check network, increase timeout |
| Query timeout | Slow queries | Optimize queries, check indexes |
| Authentication failure | Auth errors | Verify userlist.txt, auth_type |

### Diagnostic Commands
```sql
-- Check for waiting clients
SHOW POOLS;

-- Check server connection states
SHOW SERVERS;

-- Check client connection states
SHOW CLIENTS;

-- Check for long-running queries
SHOW STATS;

-- Force disconnect idle servers
KILL evoclinic;

-- Reload configuration
RELOAD;
```

## References

- PgBouncer Documentation
- PostgreSQL Connection Pooling Best Practices
- Kubernetes PgBouncer Deployment Patterns
