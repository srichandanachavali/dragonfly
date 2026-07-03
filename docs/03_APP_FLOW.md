# App Flow — Navigation & User Journey Map

## Application Type
Server daemon (no UI). Clients connect via Redis or Memcached protocol using any compatible client library or CLI tool (`redis-cli`, `memtier_benchmark`, etc.).

## Entry Point
```bash
dragonfly --port 6379
# or via Docker:
docker run --network=host --ulimit memlock=-1 docker.dragonflydb.io/dragonflydb/dragonfly
```

## Connection Flow
1. Client connects to Dragonfly on port 6379 (default) via TCP
2. Client sends RESP-encoded commands (same as Redis)
3. Dragonfly dispatches command to owning shard thread based on key hash
4. Response returned over same connection
5. Connection persists (multiplexed) until client closes

## Core User Journeys

### Journey 1 — Drop-In Redis Replacement
1. Stop Redis server
2. Start Dragonfly on same port (6379)
3. Existing application connects — no code changes
4. Application observes higher throughput, same API behavior

### Journey 2 — Benchmark / Load Test
```bash
memtier_benchmark -s localhost -p 6379 -c 20 --test-time 100 -t 4 -d 256
```
Compare QPS and latency percentiles vs Redis.

### Journey 3 — Study / Contribution (this repo use case)
1. Build from source (see `docs/build-from-source.md`)
2. Run tests: `ctest --test-dir build`
3. Read design docs in `docs/` (transaction.md, dashtable.md, etc.)
4. Read personal study notes in `MY_NOTES_*.md`
5. Make changes, submit PR upstream

## Auth Flow
Optional:
- `--requirepass <password>` flag enables AUTH command
- ACL support for user-level permissions (Redis 6 ACL compatible)

## Error States
- Connection refused: server not running or port mismatch
- OOM: `maxmemory` reached — eviction policy applied (same as Redis `maxmemory-policy`)
- Cluster node failure: automatic failover if configured
