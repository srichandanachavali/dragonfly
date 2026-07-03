# Backend Schema — Data Model & Auth Architecture

## Database Tables
None — Dragonfly IS the database. Data lives entirely in-memory (with optional SSD tiering).

## Data Model (in-memory)

### Keyspace
Each key maps to a typed value. All Redis data types supported:

| Type | Description |
|------|-------------|
| String | Byte string (also used for integers, floats) |
| List | Ordered linked list of strings |
| Hash | Field-value map |
| Set | Unordered set of unique strings |
| Sorted Set (ZSet) | Set with float score, ordered by score |
| Stream | Append-only log of entries (Redis Streams) |
| HyperLogLog | Probabilistic cardinality estimator |
| Bitmap | Bit array operations on string values |
| Geospatial | Sorted set encoding of lat/lon pairs |

### DashTable
Internal replacement for Redis's dict+ziplist. A chained hash table with:
- Bucket-level segments for better cache locality
- Flat layout reducing pointer chasing
- Lower memory overhead than Redis's jemalloc+dict combination

### Sharding
- Keyspace divided into N shards (N = number of CPU cores by default)
- Shard assignment: `shard_id = crc32(key) % N`
- Each shard is a fiber running on a dedicated CPU core

## Auth
- Optional password via `--requirepass` flag (same as Redis AUTH command)
- ACL user system (compatible with Redis 6 ACL): `ACL SETUSER`, `ACL LIST`, `ACL WHOAMI`
- Default: no auth required (development/trusted network mode)

## Row Level Security
N/A — key-level access controlled via ACL rules (user → allowed commands + key patterns).

## User Roles
ACL-based:
- `default` user — created automatically, no password by default
- Custom users with `ACL SETUSER` — can restrict to specific commands and key patterns

## Sensitive Fields
- Passwords stored hashed in ACL table (SHA-256)
- `requirepass` value in config / startup flags

## File Storage
- **RDB snapshots**: `--dbfilename dump.rdb` — periodic point-in-time snapshots
- **AOF**: not natively supported (RDB is primary persistence mechanism)
- **Tiered storage**: hot keys in memory, cold keys on SSD via async tiering module

## Replication
- `REPLICAOF` command (same as Redis SLAVEOF)
- Primary streams RDB snapshot + command stream to replicas
- HNSW vector index replication documented in `docs/hnsw-index-replication.md`
