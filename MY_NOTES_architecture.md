# Dragonfly Architecture Notes

## Main components

- **`helio/`** — submodule providing fiber-based cooperative threading (`util::fb2`) and
  async I/O (io_uring/epoll). Foundation for the shared-nothing design.
- **`src/facade/`** — protocol/networking layer: accepts connections, parses
  RESP/Memcached wire format.
- **`src/server/`** — command implementations, dispatch, transactions, and per-shard
  storage (DashTable-based).

Dragonfly is single-process, multi-threaded. The keyspace is split into N shards
(N <= thread count), each owned exclusively by one thread. Threads also handle client
I/O via fibers, splitting time between serving connections and running their own shard.

## SET command flow

1. `src/facade/dragonfly_connection.cc` — accepts the TCP connection, reads bytes off
   the socket into a fiber-local connection loop.
2. `src/facade/redis_parser.cc` — parses the RESP bytes into a `CmdArgList`
   (e.g. `["SET", "k", "v"]`).
3. `src/server/main_service.cc:1435` — `Service::DispatchCommand` looks up the command
   in the registry, resolves args via `ParsedArgs`, hashes the key to pick the owning
   shard, and starts a transaction.
4. `src/server/string_family.cc:95` (`SetCmd` class, registered at line 1832) — executes
   the actual SET logic: validates params, builds the value.
5. `src/server/db_slice.cc` — per-thread shard storage; `SetCmd` writes into the shard's
   DashTable, handling expiry/journal as needed.
6. Reply is serialized back through facade and written to the socket, completing the
   round trip.

Because the key's shard is owned by a single thread, there is no shared mutable state
across threads to lock — the only single-key SET, the operation runs entirely on its
shard's thread without contention.

## Transaction model (multi-key commands)

Based on VLL (Very Lightweight Locking), adapted to Dragonfly's fiber/shared-nothing
design. The client connection fiber is the **coordinator** — it never touches shard
data directly, only sends async messages ("hops") to shards and waits.

**Single-shard, uncontended (common case):** executes inline during scheduling — no
`TxId`, no tx-queue entry. Fastest path, used by the vast majority of commands.

**Multi-shard commands** (e.g. `MSET`, `MGET`, `RENAME`):
1. Coordinator allocates a global `TxId` from an atomic counter (gives total order).
2. Sends a scheduling message to every involved shard. Each shard's `ScheduleInShard()`
   acquires intent locks (SHARED for reads, EXCLUSIVE for writes) on a per-shard
   `LockTable`, and inserts the transaction into that shard's `TxQueue`.
3. Execution proceeds in one or more **hops** — each hop runs in parallel across all
   shards; the coordinator blocks on a barrier until every shard acks.
   - `MSET`/`MGET`: each key's access is independent of the others, so the whole
     command fits in **one hop**.
   - `RENAME`: needs **two hops**, since writing `dst` depends on the value read from
     `src` in hop 1.
4. On the final hop, each shard releases its locks and removes the transaction from
   its queue.

**Optimizations:**
- **Out-of-order execution** — a transaction can jump ahead in the queue if its keys
  are uncontended.
- **Command squashing** — in MULTI/EXEC or Lua, consecutive single-shard commands are
  grouped by shard and run in one parallel hop instead of one hop per command.
- **Global transactions** (FLUSHALL, MOVE) lock every shard at the shard level,
  serializing all activity — used sparingly.

Full detail (including BLPOP's suspend/wake mechanism) is in `docs/transaction.md`.
