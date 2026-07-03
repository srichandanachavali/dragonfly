# Technical Requirements Document (TRD)

## Architecture Overview
C++ 17 server using the Helio async I/O framework (io_uring on Linux). Thread-per-core shared-nothing design: each shard owns a subset of keyspace and processes requests without cross-thread locking. Redis-compatible protocol parsing + command dispatch layer sits on top.

## Tech Stack
| Layer | Technology |
|-------|-----------|
| Language | C++ 17 |
| Async I/O | Helio framework (io_uring) |
| Build system | CMake + Ninja |
| Data structures | DashTable (compressed hash map), HNSW index |
| Protocols | RESP (Redis), Memcached text |
| Testing | gtest |
| Container | Docker / Docker Compose |
| CI | GitHub Actions |

## Key Design Decisions
1. **Shared-nothing**: each thread owns its shard; no mutex contention across cores
2. **DashTable**: replaces Redis's ziplist+dict — more cache-friendly, lower memory overhead
3. **Fiber-based concurrency**: Helio uses fibers (green threads) per core — avoids OS thread context switch cost
4. **Optimistic locking** for multi-key transactions: MULTI/EXEC support without global lock
5. **Zero-copy GET**: response buffer managed to avoid copying key values

## Directory Structure (key paths)
```
src/
  server/         — core server: command dispatch, connection handling
  core/           — DashTable, data structures, string interning
  facade/         — Redis protocol facade, command implementations
  cluster/        — cluster mode implementation
  search/         — HNSW vector index
  tiered/         — async SSD tiering
docs/             — design docs (existing): transaction.md, dashtable.md, etc.
```

## Build Requirements
- Linux kernel ≥ 5.10 (for io_uring)
- GCC 11+ or Clang 14+
- CMake ≥ 3.20
- Dependencies: abseil, boost, glog, gflags (via CMake FetchContent)

## Configuration
Command-line flags, e.g.:
```bash
dragonfly --port 6379 --maxmemory 8gb --threads 0  # 0 = auto-detect cores
```

## Compatibility
- Redis: RESP2/RESP3 protocol; all core commands (strings, hashes, lists, sets, zsets, streams, pub/sub, scripting, transactions)
- Memcached: text protocol (get/set/delete/incr/decr)
