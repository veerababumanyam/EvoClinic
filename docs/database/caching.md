# Redis Caching Strategy

## Overview

This document defines the multi-tier caching strategy for EvoClinic LIMS using Redis, enabling low-latency access to frequently used data.

**Requirement Reference:** 31.1-31.5

## Caching Architecture

### Cache Topology
```
┌─────────────────────────────────────────────────────────────────────────┐
│                    CACHING ARCHITECTURE                                 │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  Application Layer                                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Service Pods                                                    │   │
│  │  ┌─────────┐  ┌─────────┐  ┌─────────┐  ┌─────────┐            │   │
│  │  │ Local   │  │ Local   │  │ Local   │  │ Local   │            │   │
│  │  │ Cache   │  │ Cache   │  │ Cache   │  │ Cache   │            │   │
│  │  │ (L1)    │  │ (L1)    │  │ (L1)    │  │ (L1)    │            │   │
│  │  └────┬────┘  └────┬────┘  └────┬────┘  └────┬────┘            │   │
│  └───────┼───────────┼───────────┼───────────┼────────────────────┘   │
│          │           │           │           │                         │
│          └───────────┴─────┬─────┴───────────┘                         │
│                            │                                           │
│                            ▼                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                    Redis Cluster (L2)                            │   │
│  │  ┌─────────┐  ┌─────────┐  ┌─────────┐  ┌─────────┐            │   │
│  │  │ Master  │  │ Master  │  │ Master  │  │ Replica │            │   │
│  │  │ Shard 1 │  │ Shard 2 │  │ Shard 3 │  │ Nodes   │            │   │
│  │  └─────────┘  └─────────┘  └─────────┘  └─────────┘            │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                            │                                           │
│                            ▼                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                    PostgreSQL (Source of Truth)                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

## Cache Categories

### Reference Data Cache
```
Reference Data (Long TTL):

┌─────────────────────────────────────────────────────────────────────────┐
│  Data Type              │ Key Pattern           │ TTL      │ Size Est  │
├─────────────────────────┼───────────────────────┼──────────┼───────────┤
│  Test Catalog           │ ref:tests:{code}      │ 24 hours │ ~10KB     │
│  Reference Ranges       │ ref:ranges:{test}     │ 24 hours │ ~5KB      │
│  Lab Locations          │ ref:labs:{id}         │ 24 hours │ ~2KB      │
│  User Profiles          │ ref:users:{id}        │ 1 hour   │ ~3KB      │
│  System Configuration   │ ref:config:{key}      │ 1 hour   │ ~1KB      │
│  ICD/CPT Codes          │ ref:codes:{type}:{id} │ 24 hours │ ~1KB      │
└─────────────────────────────────────────────────────────────────────────┘
```

### Patient Data Cache
```
Patient Data (Short TTL):

┌─────────────────────────────────────────────────────────────────────────┐
│  Data Type              │ Key Pattern           │ TTL      │ Size Est  │
├─────────────────────────┼───────────────────────┼──────────┼───────────┤
│  Patient Profile        │ patient:{id}          │ 15 min   │ ~5KB      │
│  Recent Orders          │ patient:{id}:orders   │ 5 min    │ ~20KB     │
│  Recent Results         │ patient:{id}:results  │ 5 min    │ ~50KB     │
│  Active Sessions        │ session:{token}       │ 30 min   │ ~2KB      │
└─────────────────────────────────────────────────────────────────────────┘
```

### Operational Cache
```
Operational Data (Very Short TTL):

┌─────────────────────────────────────────────────────────────────────────┐
│  Data Type              │ Key Pattern           │ TTL      │ Size Est  │
├─────────────────────────┼───────────────────────┼──────────┼───────────┤
│  Dashboard Stats        │ stats:dashboard:{lab} │ 1 min    │ ~10KB     │
│  Queue Counts           │ stats:queue:{lab}     │ 30 sec   │ ~1KB      │
│  Active Alerts          │ alerts:active:{lab}   │ 1 min    │ ~5KB      │
│  Rate Limits            │ ratelimit:{user}:{ep} │ 1 min    │ ~100B     │
└─────────────────────────────────────────────────────────────────────────┘
```

## Cache-Aside Pattern

### Implementation
```python
# Cache-aside pattern implementation

import redis
import json
from typing import Optional, Any

class CacheService:
    def __init__(self, redis_client: redis.Redis):
        self.redis = redis_client
    
    def get_or_set(
        self, 
        key: str, 
        fetch_func: callable, 
        ttl_seconds: int = 300
    ) -> Any:
        """
        Get from cache or fetch from source and cache.
        """
        # Try cache first
        cached = self.redis.get(key)
        if cached:
            return json.loads(cached)
        
        # Cache miss - fetch from source
        data = fetch_func()
        
        # Store in cache
        self.redis.setex(
            key, 
            ttl_seconds, 
            json.dumps(data)
        )
        
        return data
    
    def invalidate(self, key: str) -> None:
        """Invalidate a cache entry."""
        self.redis.delete(key)
    
    def invalidate_pattern(self, pattern: str) -> None:
        """Invalidate all keys matching pattern."""
        keys = self.redis.keys(pattern)
        if keys:
            self.redis.delete(*keys)

# Usage example
cache = CacheService(redis_client)

def get_patient(patient_id: int) -> dict:
    return cache.get_or_set(
        key=f"patient:{patient_id}",
        fetch_func=lambda: db.query(Patient).get(patient_id).to_dict(),
        ttl_seconds=900  # 15 minutes
    )
```

### Cache Flow
```
Cache-Aside Flow:

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Read Request                                                           │
│       │                                                                 │
│       ▼                                                                 │
│  ┌─────────────────────────┐                                            │
│  │  Check Redis Cache      │                                            │
│  └─────────────────────────┘                                            │
│       │                                                                 │
│   ┌───┴───────────────┐                                                 │
│   │                   │                                                 │
│ Cache Hit          Cache Miss                                           │
│   │                   │                                                 │
│   ▼                   ▼                                                 │
│ Return Data     ┌─────────────────────────┐                             │
│                 │  Query PostgreSQL       │                             │
│                 └─────────────────────────┘                             │
│                       │                                                 │
│                       ▼                                                 │
│                 ┌─────────────────────────┐                             │
│                 │  Store in Redis         │                             │
│                 │  (with TTL)             │                             │
│                 └─────────────────────────┘                             │
│                       │                                                 │
│                       ▼                                                 │
│                 Return Data                                             │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

## Cache Invalidation

### Invalidation Strategies
| Strategy | Use Case | Implementation |
|----------|----------|----------------|
| TTL-based | Reference data | Set appropriate TTL |
| Event-driven | Patient data | Publish invalidation events |
| Write-through | Critical data | Update cache on write |
| Manual | Admin changes | API endpoint for invalidation |

### Event-Driven Invalidation
```python
# Event-driven cache invalidation

class CacheInvalidator:
    def __init__(self, redis_client: redis.Redis):
        self.redis = redis_client
        self.pubsub = redis_client.pubsub()
    
    def publish_invalidation(self, entity_type: str, entity_id: int):
        """Publish cache invalidation event."""
        message = json.dumps({
            'entity_type': entity_type,
            'entity_id': entity_id,
            'timestamp': datetime.utcnow().isoformat()
        })
        self.redis.publish('cache:invalidate', message)
    
    def subscribe_invalidations(self):
        """Subscribe to invalidation events."""
        self.pubsub.subscribe('cache:invalidate')
        
        for message in self.pubsub.listen():
            if message['type'] == 'message':
                data = json.loads(message['data'])
                self._handle_invalidation(data)
    
    def _handle_invalidation(self, data: dict):
        """Handle invalidation event."""
        entity_type = data['entity_type']
        entity_id = data['entity_id']
        
        # Invalidate related cache keys
        patterns = {
            'patient': [
                f'patient:{entity_id}',
                f'patient:{entity_id}:*'
            ],
            'order': [
                f'order:{entity_id}',
                f'patient:*:orders'  # Invalidate patient order lists
            ],
            'result': [
                f'result:{entity_id}',
                f'patient:*:results'
            ]
        }
        
        for pattern in patterns.get(entity_type, []):
            self.invalidate_pattern(pattern)
```

## Redis Cluster Configuration

### Cluster Setup
```yaml
# Redis Cluster configuration

# redis-cluster.yaml (Kubernetes)
apiVersion: v1
kind: ConfigMap
metadata:
  name: redis-config
data:
  redis.conf: |
    cluster-enabled yes
    cluster-config-file nodes.conf
    cluster-node-timeout 5000
    appendonly yes
    maxmemory 2gb
    maxmemory-policy allkeys-lru
    
---
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: redis-cluster
spec:
  serviceName: redis-cluster
  replicas: 6  # 3 masters + 3 replicas
  selector:
    matchLabels:
      app: redis-cluster
  template:
    spec:
      containers:
      - name: redis
        image: redis:7-alpine
        ports:
        - containerPort: 6379
        - containerPort: 16379
        command: ["redis-server", "/conf/redis.conf"]
        volumeMounts:
        - name: conf
          mountPath: /conf
        - name: data
          mountPath: /data
```

### Memory Management
```
Memory Policy: allkeys-lru

┌─────────────────────────────────────────────────────────────────────────┐
│  When maxmemory is reached:                                             │
│  ├── Evict least recently used keys                                    │
│  ├── Applies to all keys (not just those with TTL)                     │
│  └── Ensures cache doesn't cause OOM                                   │
│                                                                         │
│  Memory Allocation:                                                     │
│  ├── Reference data: 20% (long-lived)                                  │
│  ├── Patient data: 50% (frequently accessed)                           │
│  ├── Operational data: 20% (short-lived)                               │
│  └── Buffer: 10% (headroom)                                            │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

## Cache Monitoring

### Key Metrics
| Metric | Target | Alert Threshold |
|--------|--------|-----------------|
| Hit rate | >80% | <70% |
| Memory usage | <80% | >90% |
| Evictions/sec | <100 | >500 |
| Connected clients | <1000 | >800 |
| Latency (P99) | <5ms | >20ms |

### Monitoring Commands
```bash
# Redis CLI monitoring

# Check memory usage
redis-cli INFO memory

# Check hit rate
redis-cli INFO stats | grep keyspace

# Check connected clients
redis-cli INFO clients

# Monitor commands in real-time
redis-cli MONITOR

# Check slow log
redis-cli SLOWLOG GET 10
```

### Prometheus Metrics
```yaml
# Redis exporter metrics

# Hit rate
redis_keyspace_hits_total / (redis_keyspace_hits_total + redis_keyspace_misses_total)

# Memory usage
redis_memory_used_bytes / redis_memory_max_bytes

# Evictions
rate(redis_evicted_keys_total[5m])

# Command latency
redis_commands_duration_seconds_total
```

## Cache Warming

### Startup Cache Warming
```python
# Cache warming on application startup

async def warm_cache():
    """Pre-populate cache with frequently accessed data."""
    
    # Warm reference data
    await warm_test_catalog()
    await warm_reference_ranges()
    await warm_lab_locations()
    
    # Warm recent patient data (top 1000 active)
    await warm_active_patients()
    
    logger.info("Cache warming completed")

async def warm_test_catalog():
    """Load all test definitions into cache."""
    tests = await db.query(TestDefinition).all()
    
    pipeline = redis.pipeline()
    for test in tests:
        key = f"ref:tests:{test.code}"
        pipeline.setex(key, 86400, json.dumps(test.to_dict()))
    
    await pipeline.execute()
    logger.info(f"Warmed {len(tests)} test definitions")

async def warm_active_patients():
    """Load recently active patients into cache."""
    patients = await db.query(Patient).filter(
        Patient.last_visit > datetime.utcnow() - timedelta(days=30)
    ).limit(1000).all()
    
    pipeline = redis.pipeline()
    for patient in patients:
        key = f"patient:{patient.id}"
        pipeline.setex(key, 900, json.dumps(patient.to_dict()))
    
    await pipeline.execute()
    logger.info(f"Warmed {len(patients)} patient profiles")
```

## Cache Hit Rate Optimization

### Improving Hit Rate
```
Hit Rate Optimization:

┌─────────────────────────────────────────────────────────────────────────┐
│  1. Analyze cache misses                                                │
│     ├── Log cache misses with key patterns                             │
│     ├── Identify frequently missed keys                                │
│     └── Adjust TTL or warming strategy                                 │
│                                                                         │
│  2. Optimize key design                                                 │
│     ├── Use consistent key patterns                                    │
│     ├── Include version in keys for schema changes                     │
│     └── Avoid overly specific keys                                     │
│                                                                         │
│  3. Tune TTL values                                                     │
│     ├── Longer TTL for stable data                                     │
│     ├── Shorter TTL for volatile data                                  │
│     └── Balance freshness vs hit rate                                  │
│                                                                         │
│  4. Implement read-through caching                                      │
│     ├── Automatic cache population on miss                             │
│     ├── Background refresh before expiry                               │
│     └── Stale-while-revalidate pattern                                 │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

## References

- Redis Cluster Documentation
- Cache-Aside Pattern
- Redis Best Practices for Caching
