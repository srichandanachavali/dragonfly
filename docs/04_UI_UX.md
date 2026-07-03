# UI/UX Design Brief

## Application Type
Server daemon — no graphical user interface. "Users" are engineers and operators interacting via:
- `redis-cli` (Redis CLI tool)
- Application code using any Redis client library
- Monitoring dashboards (Prometheus metrics, Grafana)
- Admin HTTP endpoint (`--admin_port`)

## Operator Interface

### CLI (`redis-cli`)
```
$ redis-cli -h localhost -p 6379
127.0.0.1:6379> SET foo bar
OK
127.0.0.1:6379> GET foo
"bar"
127.0.0.1:6379> INFO server
# Server
dragonfly_version:1.x.x
...
```

### Admin HTTP Endpoint
When `--admin_port` is set, exposes:
- `/metrics` — Prometheus-format metrics
- `/usage` — memory and connection stats

### Startup Log (what operators see)
```
I Server main thread tid=... bound to cpu 0
I Listening on port 6379
I maxmemory: 8gb, num_threads: 16
```

## Monitoring / Observability
- Prometheus metrics via admin HTTP port
- Compatible with Redis Exporter dashboards
- `INFO` command returns server stats same as Redis

## Design Principles (operator UX)
- **Drop-in replacement**: zero learning curve for Redis operators
- **Single binary**: no external dependencies at runtime
- **Familiar flags**: `--port`, `--requirepass`, `--maxmemory` match Redis config names
- **Standard logging**: structured log lines for ops tooling

## Study Repo Notes
This repo contains `MY_NOTES_*.md` files added by the repo owner documenting:
- Architecture observations
- Design decisions studied
- Running instructions for local development
