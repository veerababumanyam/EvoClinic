# PostgreSQL Read Replicas

## Overview

This document defines the read replica architecture for EvoClinic LIMS, enabling horizontal scaling of read-heavy workloads and high availability.

**Requirement Reference:** 27.1-27.5

## Replication Architecture

### Streaming Replication Setup
```
┌─────────────────────────────────────────────────────────────────────────┐
│                    STREAMING REPLICATION                                │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  ┌─────────────────────────┐                                            │
│  │   PostgreSQL Primary    │                                            │
│  │                         │                                            │
│  │  ┌─────────────────┐    │                                            │
│  │  │   WAL Sender    │────┼──────────────────────────────────┐         │
│  │  └─────────────────┘    │                                  │         │
│  │                         │                                  │         │
│  │  ┌─────────────────┐    │                                  │         │
│  │  │   Data Files    │    │                                  │         │
│  │  └─────────────────┘    │                                  │         │
│  └─────────────────────────┘                                  │         │
│                                                                │         │
│                    WAL Stream (Continuous)                     │         │
│                                                                │         │
│         ┌──────────────────────────────────────────────────────┘         │
│         │                                                               │
│         ▼                                                               │
│  ┌─────────────────────────┐     ┌─────────────────────────┐            │
│  │  PostgreSQL Replica 1   │     │  PostgreSQL Replica 2   │            │
│  │                         │     │                         │            │
│  │  ┌─────────────────┐    │     │  ┌─────────────────┐    │            │
│  │  │  WAL Receiver   │    │     │  │  WAL Receiver   │    │            │
│  │  └─────────────────┘    │     │  └─────────────────┘    │            │
│  │                         │     │                         │            │
│  │  ┌─────────────────┐    │     │  ┌─────────────────┐    │            │
│  │  │   Data Files    │    │     │  │   Data Files    │    │            │
│  │  │   (Read-Only)   │    │     │  │   (Read-Only)   │    │            │
│  │  └─────────────────┘    │     │  └─────────────────┘    │            │
│  └─────────────────────────┘     └─────────────────────────┘            │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### Synchronous vs Asynchronous
| Mode | Latency | Data Safety | Use Case |
|------|---------|-------------|----------|
| Asynchronous | Low | Potential data loss | General read scaling |
| Synchronous | Higher | Zero data loss | Critical transactions |
| Quorum | Balanced | Configurable | Production recommended |

## Query Routing Strategy

### Read/Write Splitting
```
Query Routing Architecture:

┌─────────────────────────────────────────────────────────────────────────┐
│                    APPLICATION LAYER                                    │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                    Query Router                                  │   │
│  │                                                                  │   │
│  │  ┌─────────────────┐    ┌─────────────────┐                     │   │
│  │  │  Write Queries  │    │  Read Queries   │                     │   │
│  │  │  INSERT/UPDATE  │    │  SELECT         │                     │   │
│  │  │  DELETE         │    │  (no transaction)│                    │   │
│  │  └────────┬────────┘    └────────┬────────┘                     │   │
│  │           │                      │                               │   │
│  └───────────┼──────────────────────┼───────────────────────────────┘   │
│              │                      │                                   │
│              ▼                      ▼                                   │
│  ┌─────────────────────┐   ┌─────────────────────┐                     │
│  │   PgBouncer         │   │   PgBouncer         │                     │
│  │   (Primary Pool)    │   │   (Replica Pool)    │                     │
│  └──────────┬──────────┘   └──────────┬──────────┘                     │
│             │                         │                                 │
│             ▼                         ▼                                 │
│  ┌─────────────────────┐   ┌─────────────────────────────────────┐     │
│  │   Primary           │   │   Read Replicas                     │     │
│  │   (Read/Write)      │   │   (Load Balanced)                   │     │
│  └─────────────────────┘   └─────────────────────────────────────┘     │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### Routing Rules
| Query Type | Target | Reason |
|------------|--------|--------|
| INSERT/UPDATE/DELETE | Primary | Write operations |
| SELECT in transaction | Primary | Consistency |
| SELECT (standalone) | Replica | Read scaling |
| Reporting queries | Replica | Offload primary |
| Real-time dashboards | Replica | Read scaling |

### Application-Level Routing
```python
# Example: SQLAlchemy read/write splitting

from sqlalchemy import create_engine
from sqlalchemy.orm import sessionmaker

# Primary for writes
primary_engine = create_engine('postgresql://primary:5432/evoclinic')

# Replica pool for reads
replica_engine = create_engine('postgresql://replica:5432/evoclinic')

class RoutingSession:
    def __init__(self):
        self.primary = sessionmaker(bind=primary_engine)()
        self.replica = sessionmaker(bind=replica_engine)()
    
    def execute_write(self, query):
        return self.primary.execute(query)
    
    def execute_read(self, query):
        return self.replica.execute(query)
```

## Replication Lag Management

### Lag Monitoring
```
Replication Lag Detection:

┌─────────────────────────────────────────────────────────────────────────┐
│                    LAG MONITORING                                       │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  Metrics Collected:                                                     │
│  ├── pg_stat_replication.sent_lsn                                      │
│  ├── pg_stat_replication.write_lsn                                     │
│  ├── pg_stat_replication.flush_lsn                                     │
│  ├── pg_stat_replication.replay_lsn                                    │
│  └── Calculated lag in bytes and seconds                               │
│                                                                         │
│  Lag Thresholds:                                                        │
│  ├── Normal: < 1 second                                                │
│  ├── Warning: 1-5 seconds                                              │
│  ├── Critical: > 5 seconds                                             │
│  └── Failover trigger: > 30 seconds                                    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### Lag-Aware Routing
```
Lag-Aware Query Routing:

Query Received
       │
       ▼
┌─────────────────────────┐
│  Check Query Type       │
└─────────────────────────┘
       │
   ┌───┴───────────────┐
   │                   │
 Write               Read
   │                   │
   ▼                   ▼
Primary         ┌─────────────────────────┐
                │  Check Replica Lag      │
                └─────────────────────────┘
                       │
                   ┌───┴───────────────┐
                   │                   │
              Lag < Threshold     Lag > Threshold
                   │                   │
                   ▼                   ▼
              Replica              Primary
              (Read)               (Fallback)
```

### Lag Query
```sql
-- Check replication lag on primary
SELECT 
    client_addr,
    state,
    sent_lsn,
    write_lsn,
    flush_lsn,
    replay_lsn,
    pg_wal_lsn_diff(sent_lsn, replay_lsn) AS lag_bytes,
    EXTRACT(EPOCH FROM (now() - pg_last_xact_replay_timestamp())) AS lag_seconds
FROM pg_stat_replication;

-- Check lag on replica
SELECT 
    pg_is_in_recovery() AS is_replica,
    pg_last_wal_receive_lsn() AS receive_lsn,
    pg_last_wal_replay_lsn() AS replay_lsn,
    pg_last_xact_replay_timestamp() AS last_replay_time,
    EXTRACT(EPOCH FROM (now() - pg_last_xact_replay_timestamp())) AS lag_seconds;
```

## Failover and Promotion

### Automatic Failover
```
Failover Workflow:

┌─────────────────────────────────────────────────────────────────────────┐
│                    AUTOMATIC FAILOVER                                   │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  1. Primary Failure Detection                                           │
│     ├── Health check failures (3 consecutive)                          │
│     ├── Network partition detected                                     │
│     └── Process crash detected                                         │
│                                                                         │
│  2. Failover Decision                                                   │
│     ├── Verify primary is truly down                                   │
│     ├── Select best replica (lowest lag)                               │
│     └── Acquire failover lock                                          │
│                                                                         │
│  3. Replica Promotion                                                   │
│     ├── Stop WAL receiver                                              │
│     ├── Promote to primary (pg_promote())                              │
│     └── Verify promotion success                                       │
│                                                                         │
│  4. Reconfiguration                                                     │
│     ├── Update DNS/service discovery                                   │
│     ├── Reconfigure other replicas                                     │
│     ├── Update PgBouncer configuration                                 │
│     └── Notify applications                                            │
│                                                                         │
│  5. Verification                                                        │
│     ├── Test write operations                                          │
│     ├── Verify replication to remaining replicas                       │
│     └── Alert operations team                                          │
│                                                                         │
│  Target: < 30 seconds total failover time                              │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### Manual Promotion
```bash
# On the replica to be promoted

# 1. Verify replica is caught up
psql -c "SELECT pg_last_wal_receive_lsn(), pg_last_wal_replay_lsn();"

# 2. Promote replica
pg_ctl promote -D /var/lib/postgresql/data

# Or using SQL (PostgreSQL 12+)
psql -c "SELECT pg_promote();"

# 3. Verify promotion
psql -c "SELECT pg_is_in_recovery();"  # Should return 'f' (false)

# 4. Update application configuration
# Update PgBouncer, DNS, etc.
```

### Failback Procedure
```
Failback to Original Primary:

┌─────────────────────────────────────────────────────────────────────────┐
│  1. Verify old primary is recovered                                     │
│  2. Rebuild old primary as replica (pg_basebackup)                     │
│  3. Start replication from new primary                                 │
│  4. Verify synchronization                                             │
│  5. (Optional) Switchover back to original primary                     │
│     ├── Planned maintenance window                                     │
│     ├── Graceful switchover                                            │
│     └── Minimal downtime                                               │
└─────────────────────────────────────────────────────────────────────────┘
```

## Adding Replicas

### New Replica Setup
```bash
# 1. Create base backup from primary
pg_basebackup -h primary -D /var/lib/postgresql/data -U replication -P -R

# 2. Configure replica
cat >> /var/lib/postgresql/data/postgresql.conf << EOF
hot_standby = on
primary_conninfo = 'host=primary port=5432 user=replication password=xxx'
EOF

# 3. Create standby signal file (PostgreSQL 12+)
touch /var/lib/postgresql/data/standby.signal

# 4. Start replica
pg_ctl start -D /var/lib/postgresql/data

# 5. Verify replication
psql -c "SELECT pg_is_in_recovery();"  # Should return 't' (true)
```

### Zero-Downtime Replica Addition
```
Adding Replica Without Downtime:

┌─────────────────────────────────────────────────────────────────────────┐
│  1. Provision new server                                                │
│  2. Take base backup (pg_basebackup with -R)                           │
│  3. Start replica in recovery mode                                     │
│  4. Wait for replica to catch up                                       │
│  5. Add to load balancer pool                                          │
│  6. Verify traffic distribution                                        │
│                                                                         │
│  No impact on existing primary or replicas                             │
└─────────────────────────────────────────────────────────────────────────┘
```

## Configuration

### Primary Configuration
```ini
# postgresql.conf on primary

# Replication settings
wal_level = replica
max_wal_senders = 10
max_replication_slots = 10
wal_keep_size = 1GB

# Synchronous replication (optional)
synchronous_commit = on
synchronous_standby_names = 'ANY 1 (replica1, replica2)'

# Connection settings
listen_addresses = '*'
```

### Replica Configuration
```ini
# postgresql.conf on replica

# Hot standby settings
hot_standby = on
hot_standby_feedback = on
max_standby_streaming_delay = 30s
max_standby_archive_delay = 30s

# Recovery settings
primary_conninfo = 'host=primary port=5432 user=replication password=xxx application_name=replica1'
primary_slot_name = 'replica1_slot'
recovery_target_timeline = 'latest'
```

## Monitoring

### Replication Metrics
| Metric | Source | Alert Threshold |
|--------|--------|-----------------|
| Replication lag (bytes) | pg_stat_replication | >10MB |
| Replication lag (seconds) | Calculated | >5 seconds |
| WAL sender state | pg_stat_replication | Not 'streaming' |
| Replica count | pg_stat_replication | <expected |

### Monitoring Queries
```sql
-- Replication status on primary
SELECT 
    application_name,
    client_addr,
    state,
    sync_state,
    pg_wal_lsn_diff(pg_current_wal_lsn(), replay_lsn) AS lag_bytes
FROM pg_stat_replication;

-- Replication slots
SELECT 
    slot_name,
    active,
    pg_wal_lsn_diff(pg_current_wal_lsn(), restart_lsn) AS retained_bytes
FROM pg_replication_slots;
```

## References

- PostgreSQL Streaming Replication Documentation
- High Availability and Load Balancing
- Patroni for PostgreSQL HA
