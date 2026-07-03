# Implementation Plan

## Project Type
Open-source C++ in-memory database server (study/contribution fork of dragonflydb/dragonfly).

## Phase 1 — Core (Upstream / Complete)
- [x] Helio async I/O framework integration (io_uring)
- [x] Thread-per-core shard architecture
- [x] DashTable implementation (replaces Redis dict+ziplist)
- [x] Redis RESP2/RESP3 protocol parsing
- [x] All core Redis commands (strings, hashes, lists, sets, zsets, pub/sub, transactions)
- [x] Memcached text protocol support
- [x] RDB persistence (snapshots)
- [x] Replication (primary/replica)

## Phase 2 — Advanced Features (Upstream / Complete)
- [x] Cluster mode (multi-node)
- [x] Async SSD tiering (hot/cold data)
- [x] HNSW vector index for semantic search
- [x] Namespace support (multi-tenant isolation)
- [x] Zero-copy GET optimization
- [x] ACL user system (Redis 6 compatible)

## Phase 3 — Study Goals (This Fork)
- [ ] Read and annotate `docs/transaction.md` — understand optimistic locking
- [ ] Read `docs/dashtable.md` — understand DashTable vs Redis dict
- [ ] Build from source locally (see `docs/build-from-source.md`)
- [ ] Run `memtier_benchmark` and compare vs Redis
- [ ] Study `src/core/` — DashTable implementation
- [ ] Study `src/server/` — command dispatch and fiber scheduling
- [ ] Document personal observations in `MY_NOTES_*.md` files

## How to Build & Run
```bash
# Build from source (Linux)
git clone --recurse-submodules https://github.com/srichandanachavali/dragonfly
cd dragonfly
./helio/blaze.sh -release
cd build-opt && ninja dragonfly

# Run
./dragonfly --port 6379

# Docker (easier)
docker run --network=host --ulimit memlock=-1 \
  docker.dragonflydb.io/dragonflydb/dragonfly
```

## Key Docs to Read
| File | Topic |
|------|-------|
| `docs/transaction.md` | Multi-key transaction design |
| `docs/dashtable.md` | Hash table internals |
| `docs/df-share-nothing.md` | Thread-per-core architecture |
| `docs/zero_copy_get.md` | Memory optimization |
| `docs/async-tiering.md` | SSD tiering |
| `docs/cluster-mode.md` | Distributed mode |
