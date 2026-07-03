# Product Requirements Document (PRD)

## Product Name
Dragonfly

## One-Line Summary
An in-memory data store fully compatible with Redis and Memcached APIs that delivers 25× more throughput by exploiting modern multi-core hardware through a shared-nothing thread-per-core architecture.

## Problem Statement
Redis is single-threaded and cannot efficiently utilize modern servers with 16–128 CPU cores. Organizations must either over-provision hardware or run many Redis instances with complex sharding. Dragonfly solves this by being a drop-in replacement that scales vertically, using all cores with no code changes required from the application.

## Target Users
- Engineering teams running Redis/Memcached workloads who need higher throughput or lower memory usage
- Cloud-native applications that need a single in-memory store instead of a Redis cluster
- Developers studying high-performance in-memory database design (the codebase serves as an educational reference)

## Core Features
1. **Redis compatibility** — full Redis API compatibility; no application code changes
2. **Memcached compatibility** — supports Memcached text protocol
3. **Multi-core vertical scaling** — thread-per-core, shared-nothing architecture via Helio framework
4. **25× throughput** — vs single-threaded Redis on same hardware
5. **80% memory savings** — compressed data structures (DashTable replacing Redis's dict/ziplist)
6. **Cluster mode** — distributed multi-node support
7. **Replication** — primary/replica with HNSW index replication support
8. **Async tiering** — hot/cold data tiering to SSD

## Out of Scope (for this study repo)
- This is a study/contribution fork — production deployment decisions are upstream at dragonflydb/dragonfly
- Dragonfly Cloud (managed service) is a separate product

## Success Metrics
- API-level compatibility with Redis benchmark suite
- Throughput benchmarks: ≥25× Redis on m5.xlarge (multi-core)
- Memory usage: ≤ 20% of Redis for same dataset size
