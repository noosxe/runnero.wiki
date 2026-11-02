# Install with Docker Compose

This page installs the supervisor as a single container from the published image `ghcr.io/noosxe/runnero-supervisor:v1.0.0-rc.1` (amd64 and arm64). The supervisor starts runners as sibling containers on the same Docker Engine.

## Prerequisites

- A Linux host with **Docker Engine** and the **Compose v2** plugin.
  **Check:** `docker compose version` prints `Docker Compose version v2.…`.
- Your **encryption key** from [Encryption key](Encryption-Key).
- You accept that the supervisor gets full access to the host's Docker Engine, which is equivalent to root on the host. See [Security](Security).

## Placeholders

| Placeholder | Value |
| --- | --- |
| `<ENCRYPTION_KEY>` | The key from [Encryption key](Encryption-Key) |
| `<HOST>` | The hostname or IP address of the Docker host |

## 1. Create the project directory

```bash
sudo mkdir -p /opt/runnero
cd /opt/runnero
```

**Check:** `pwd` prints `/opt/runnero`. Run every later command on this page from this directory.

## 2. Create the `.env` file

The `.env` file holds the supervisor's settings and secrets. Create it with the encryption key and restrictive permissions:

```bash
sudo install -m 600 /dev/null .env
sudo tee .env > /dev/null <<'EOF'
# Required: the encryption key. Never change it after the first start.
SUPERVISOR_DB_ENCRYPTION_KEY=<ENCRYPTION_KEY>

# Host port for the Web UI (the container port is always 8090).
SUPERVISOR_PORT=8090

# debug | info | warn | error
SUPERVISOR_LOG_LEVEL=info
EOF
```

Replace `<ENCRYPTION_KEY>` with your key, for example with `sudo nano .env`.

**Check:** `sudo grep -c '<ENCRYPTION_KEY>' .env` prints `0`, and `ls -l .env` shows `-rw-------`.

Do not commit `.env` to version control. Add other settings later from [Configuration](Configuration); every `SUPERVISOR_*` variable in `.env` reaches the supervisor.

## 3. Create `docker-compose.yml`

```bash
sudo tee docker-compose.yml > /dev/null <<'EOF'
services:
  supervisor:
    # Pin a release tag from https://github.com/noosxe/runnero/releases
    image: ghcr.io/noosxe/runnero-supervisor:v1.0.0-rc.1
    container_name: runnero-supervisor
    restart: unless-stopped
    ports:
      - "${SUPERVISOR_PORT:-8090}:8090"
    # Passes every setting in .env to the supervisor.
    env_file: .env
    environment:
      # Refuse to start the stack when the encryption key is missing.
      - SUPERVISOR_DB_ENCRYPTION_KEY=${SUPERVISOR_DB_ENCRYPTION_KEY:?set SUPERVISOR_DB_ENCRYPTION_KEY in .env}
      # The container port is fixed; SUPERVISOR_PORT in .env only sets the host port.
      - SUPERVISOR_PORT=8090
    volumes:
      # Database, backups, logs and Tailscale state.
      - supervisor-data:/data
      # Host Docker Engine, used to start runner containers. See the Security page.
      - /var/run/docker.sock:/var/run/docker.sock
    healthcheck:
      test: ["CMD-SHELL", "curl -fsS http://localhost:8090/readyz || exit 1"]
      interval: 10s
      timeout: 5s
      retries: 3
      start_period: 30s

volumes:
  supervisor-data:
    name: supervisor-data
EOF
```

**Check:** `sudo docker compose config --quiet` prints nothing and exits with status `0`. An error that mentions `SUPERVISOR_DB_ENCRYPTION_KEY` means step 2 is incomplete.

## 4. Start the supervisor

```bash
sudo docker compose up -d
```

This pulls the image from GHCR on the first run.

**Check:** after about 30 seconds, `sudo docker compose ps` shows the `supervisor` service with a status of `Up … (healthy)`.

## 5. Verify the supervisor is ready

```bash
curl -fsS http://localhost:8090/readyz
```

**Check:** the JSON output contains `"status":"ready"` and `"docker":"ok"`. If it contains `"docker":"degraded"`, the supervisor cannot reach the Docker Engine; check that `/var/run/docker.sock` exists on the host.

If you changed `SUPERVISOR_PORT`, use that port instead of `8090`.

## Next

Open `http://<HOST>:8090/` and create the administrator account: [First login](First-Login).

---

## Operations

Run these commands from `/opt/runnero`.

| Task | Command |
| --- | --- |
| Status | `sudo docker compose ps` |
| Follow logs | `sudo docker compose logs -f supervisor` |
| Apply a changed `.env` | `sudo docker compose up -d` |
| Restart | `sudo docker compose restart supervisor` |
| Stop | `sudo docker compose down` |
| On-demand database backup | `sudo docker compose exec -u supervisor supervisor runnero-supervisor backup` |
| Print the supervisor version | `sudo docker compose exec supervisor runnero-supervisor version` |

> [!NOTE]
> Restarting or recreating the container fails jobs that are running on this host at that moment.

### Upgrade to a new release

1. Pick a tag from the [releases page](https://github.com/noosxe/runnero/releases).
2. Replace `v1.0.0-rc.1` in the `image:` line of `docker-compose.yml` with that tag.
3. Pull and recreate:

   ```bash
   sudo docker compose pull
   sudo docker compose up -d
   ```

**Check:** `sudo docker compose exec supervisor runnero-supervisor version` prints the new tag.

### Backups

All persistent state lives in the `supervisor-data` volume: the database, automatic snapshots (every 6 hours, 7 kept by default, under `/data/backups/`), logs and Tailscale state. A complete backup is:

1. a copy of the `supervisor-data` volume, and
2. the encryption key, stored separately (see [Encryption key](Encryption-Key)).

The restore procedure is in [docs/backup-and-recovery.md](https://github.com/noosxe/runnero/blob/v1.0.0-rc.1/docs/backup-and-recovery.md).
