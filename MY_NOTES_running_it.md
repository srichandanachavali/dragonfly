# Running Dragonfly on Windows 11 (WSL2 + Docker)

There are two viable setups. Either works; pick one.

## Option A — Docker Desktop with the WSL2 backend (simplest)

1. Install WSL2 (PowerShell, as Administrator):
   ```powershell
   wsl --install
   ```
   Reboot if prompted.

2. Install [Docker Desktop for Windows](https://docs.docker.com/desktop/install/windows-install/)
   and enable the WSL2 backend: Settings → General → "Use the WSL 2 based engine".
   Under Settings → Resources → WSL Integration, enable integration with your default
   WSL distro (e.g. Ubuntu).

3. Open a WSL2 terminal (or PowerShell — Docker Desktop exposes the daemon to both) and
   pull/run Dragonfly. `--network=host` is **not** reliable on Docker Desktop for
   Windows (same limitation as macOS), so map the port explicitly:
   ```bash
   docker run -p 6379:6379 --ulimit memlock=-1 docker.dragonflydb.io/dragonflydb/dragonfly
   ```

4. From another WSL2 or Windows terminal, connect with `redis-cli` (install via
   `sudo apt install redis-tools` inside WSL2, or use any Redis client on Windows):
   ```bash
   redis-cli -h localhost -p 6379
   127.0.0.1:6379> set hello world
   OK
   127.0.0.1:6379> get hello
   "world"
   ```

## Option B — Docker Engine running natively inside WSL2 (no Docker Desktop)

1. Inside your WSL2 distro (e.g. Ubuntu), install Docker Engine directly:
   ```bash
   curl -fsSL https://get.docker.com | sudo sh
   sudo service docker start
   ```

2. Now `--network=host` works normally, since this is a real Linux environment:
   ```bash
   docker run --network=host --ulimit memlock=-1 docker.dragonflydb.io/dragonflydb/dragonfly
   ```

3. Connect from inside the same WSL2 instance:
   ```bash
   redis-cli
   127.0.0.1:6379> set hello world
   OK
   ```

## Docker Compose (persistent data volume)

Using the compose file at `contrib/docker/docker-compose.yml`:
```bash
cd contrib/docker
docker compose up -d
```
This maps port 6379 and persists data in a named volume (`dragonflydata`), instead of
using `network_mode: host` (commented out in the file — host mode isn't supported in
Swarm mode and is unreliable on Docker Desktop for Windows anyway).

## Notes / gotchas

- If you hit container init errors, retry with `docker run --privileged ...`.
- `--ulimit memlock=-1` is required — Dragonfly uses locked memory.
- Building Dragonfly from source directly on Windows is **not supported**; always run
  it inside a Linux environment (WSL2 or a container), per `docs/build-from-source.md`.
