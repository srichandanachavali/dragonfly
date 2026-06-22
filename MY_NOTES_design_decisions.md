# Dragonfly Design Decisions

## 1. Shared-nothing sharding

The keyspace is split into N shards (N <= thread count); each shard is owned and
accessed by exactly **one thread**. Threads also handle client I/O via fibers, so a
thread splits time between serving connections and running its own shard's ops.

Cross-thread interaction happens only through **message passing**: a client
connection's fiber acts as a *coordinator* — it hashes the key (`HASH(key) % N`),
sends an async message to the owning shard's thread, and waits for the reply. No
thread ever touches another thread's data directly.

**Tradeoff:** because no data is shared, there's nothing to lock for single-key ops —
they're trivially serializable and contention-free, enabling near-linear multi-core
scaling. The cost is paid on multi-shard commands: each cross-shard access requires a
message round-trip ("hop") instead of a cheap mutex lock/unlock, so multi-key commands
(MSET, transactions, Lua) have higher fixed latency than single-key ones. See
`docs/df-share-nothing.md` and `docs/transaction.md`.

## 2. Forkless (point-in-time) snapshotting

Redis BGSAVE forks a child process; the parent's memory is shared via copy-on-write,
so as writes mutate pages during the snapshot, memory usage balloons — Dragonfly's own
benchmark showed Redis hitting ~3x peak memory during BGSAVE.

Dragonfly avoids forking entirely. Each shard:
1. Captures its current write **epoch** as a "cut" when snapshotting starts.
2. Runs a serialization fiber that scans its DashTable, emitting entries with
   `version <= cut.epoch` to a serialization sink (entries are tagged with a version
   to guarantee each is serialized at most once).
3. Installs a write hook: any mutation to an unserialized entry (`version <= cut`)
   pushes that entry's data into the sink *before* applying the new value, preserving
   point-in-time consistency without pausing writes.

Two variations:
- **Conservative** (used for file backups): pushes the *old* value before each
  concurrent overwrite — guarantees the snapshot reflects state exactly at cut time.
- **Relaxed** (used for replication): pushes the *new* value/diff instead, since
  replication snapshots can include writes up to when snapshotting finishes — this
  avoids buffering a changelog during what can be a long full-sync phase.

**Tradeoff:** no child process, no COW memory spike, no doubling of resident memory
during a save — at the cost of extra per-entry version bookkeeping and write-hook
overhead taken directly in the write path while a snapshot is active. This only works
because DashTable's compact metadata leaves room to embed version/epoch info cheaply
(see `docs/rdbsave.md`).

## 3. DashTable vs. Redis dict

Redis dict (`RD`) is a classic chained hash table: each entry is a 24-byte
`dictEntry` (3 pointers) plus an 8-byte bucket slot. Steady-state overhead is
**16–32 bytes/item** depending on load factor (e.g. `32N` bytes at 100% load,
`40N` at 50% load right after a resize).

Incremental resizing makes this worse: RD keeps **two full tables alive** during a
resize (`ht[0]` + a fresh `ht[1]` at `2N` buckets), spiking to **`48N` bytes/record**
at the worst point — directly contributing to Redis's BGSAVE memory spikes.

DashTable (DT) replaces the bucket-array-of-linked-lists with a small **directory**
of pointers to fixed-size **segments** (56 regular + 4 stash buckets, 14 slots/bucket,
840 records/segment), using open addressing instead of per-entry linked nodes:
- Directory overhead is `~N/840` entries (`8N/840` bytes) — ~9.6KB for 1M items,
  vs. RD's flat 8MB (`8N`) bucket array.
- No `dictEntry`-equivalent: DT's per-entry metadata "tax" is under 20 bits vs. RD's
  64-bit `next` pointer.
- Net: `≈19N` bytes at 100% utilization (close to the 16-byte theoretical minimum),
  smoothing to **22–32 bytes/item (6–16 bytes overhead)** in practice since segments
  grow independently.
- Resizing splits **one segment into two** (constant-size allocation), never
  duplicating a whole table — eliminating both the memory spike and the
  large-allocation latency spike RD suffers on resize.

**Tradeoff:** DT adds a layer of indirection (directory → segment → bucket) versus
RD's single bucket-array lookup, and segment-split logic is more complex than RD's
chaining. In exchange it gets roughly half RD's metadata overhead, smooth incremental
growth (no resize spikes), and — because its metadata is so compact — spare room to
embed Dragonfly-specific bookkeeping (e.g. per-entry version for forkless snapshotting,
above). See `docs/dashtable.md` for the full derivation and benchmark numbers.
