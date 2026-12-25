# Configuration

This page lists the supervisor settings. Each setting has two names that mean the same thing:

- **Docker Compose:** the environment variable, set in `.env` ([Docker Compose, step 2](Installation-Docker-Compose#2-create-the-env-file)). Apply a change with `sudo docker compose up -d`.
- **NixOS:** the `services.runnero.settings` key ([NixOS, step 4](Installation-NixOS#4-configure-the-service)). Apply a change with `sudo nixos-rebuild switch`.

**Secrets** (marked 🔒) never go in `services.runnero.settings`. On NixOS they go in the secret environment file ([NixOS, step 3](Installation-NixOS#3-create-the-secret-environment-file)) under their environment-variable name. The module refuses to build a configuration that puts them in `settings`.

Precedence, highest first: command-line flags, then environment variables, then the config file (`settings` on NixOS), then built-in defaults.

## Core

| Environment variable | NixOS `settings` key | Default | Purpose |
| --- | --- | --- | --- |
| `SUPERVISOR_DB_ENCRYPTION_KEY` 🔒 | — | none (required) | The encryption key. See [Encryption key](Encryption-Key). |
| `SUPERVISOR_PORT` | `port` | `8090` | Web UI and API port. With Docker Compose this is the **host** port. |
| `SUPERVISOR_LOG_LEVEL` | `log-level` | `info` | `debug`, `info`, `warn` or `error`. |
| `SUPERVISOR_DOCKER_HOST` | `docker-host` | `unix:///var/run/docker.sock` (NixOS: `unix:///run/docker.sock`) | Docker Engine endpoint. A `tcp://` value points at a socket proxy or remote engine. |
| `SUPERVISOR_DATA_DIR` | `data-dir` (read-only) | `/data` (NixOS: `/var/lib/runnero`, fixed) | Database, backups, logs, Tailscale state. |

## Web UI access

| Environment variable | NixOS `settings` key | Default | Purpose |
| --- | --- | --- | --- |
| `SUPERVISOR_SECURE_COOKIES` | `secure-cookies` | `auto` | Session cookie `Secure` flag: `auto` (HTTPS requests only), `always` (behind a TLS-terminating reverse proxy), `never` (plain-HTTP LAN). |
| `SUPERVISOR_TRUSTED_PROXY` | `trusted-proxy` | `false` | Trust `X-Forwarded-For` / `X-Forwarded-Proto` from a reverse proxy. Set `true` only behind one. See [docs/10](https://github.com/noosxe/runnero/blob/v1.0.0-rc.2/docs/10-reverse-proxy-tls.md). |
| `SUPERVISOR_WEBAUTHN_RP_ID` | `webauthn-rp-id` | unset (passkeys off) | Enables passkey login. The hostname the Web UI is served under, e.g. the tailnet UI name. Never an IP address. |
| `SUPERVISOR_WEBAUTHN_ORIGINS` | `webauthn-origins` | `https://<rp-id>` | Comma-separated allowed origins. Set it when the Web UI uses a port other than 443, e.g. `https://runnero.<TAILNET_NAME>.ts.net:8443`. |
| `SUPERVISOR_SESSION_IDLE_TIMEOUT` | `session-idle-timeout` | `168h` | Sessions unused this long are signed out. |
| `SUPERVISOR_SESSION_ABSOLUTE_TIMEOUT` | `session-absolute-timeout` | `720h` | Maximum session lifetime. Must not be shorter than the idle timeout. |
| `SUPERVISOR_BCRYPT_COST` | `bcrypt-cost` | `12` | Password hashing cost, `4`–`31`. |

## GitHub webhooks

| Environment variable | NixOS `settings` key | Default | Purpose |
| --- | --- | --- | --- |
| `SUPERVISOR_WEBHOOK_GITHUB_SECRET` 🔒 | — | unset (endpoint off) | Webhook secret. Enables `POST /hooks/github`. See [GitHub App](GitHub-App). |
| `SUPERVISOR_ENRICH_JOB_CONCLUSIONS` | `enrich-job-conclusions` | `true` | Ask GitHub for each finished job's result, for job history on deployments without webhooks. |

## Tailscale

See [Tailscale](Tailscale) for setup.

| Environment variable | NixOS `settings` key | Default | Purpose |
| --- | --- | --- | --- |
| `SUPERVISOR_TAILSCALE_AUTHKEY` 🔒 | — | unset (Tailscale off) | Tailscale auth key. Turns the integration on. |
| `SUPERVISOR_TAILSCALE_HOSTNAME` | `tailscale-hostname` | `runnero` | Node name: `<hostname>.<TAILNET_NAME>.ts.net`. Change it when you run more than one supervisor. |
| `SUPERVISOR_TAILSCALE_UI` | `tailscale-ui` | `true` | Serve the tailnet UI. |
| `SUPERVISOR_TAILSCALE_UI_PORT` | `tailscale-ui-port` | `8443` | tailnet UI port. Must not be `443` while Funnel is on. |
| `SUPERVISOR_TAILSCALE_FUNNEL` | `tailscale-funnel` | `false` | Serve the public Funnel for webhooks. |
| `SUPERVISOR_TAILSCALE_STATE_DIR` | `tailscale-state-dir` | `<data dir>/tailscale` | Tailscale node state. |

## Backups, logs and retention

| Environment variable | NixOS `settings` key | Default | Purpose |
| --- | --- | --- | --- |
| `SUPERVISOR_BACKUP_INTERVAL_HOURS` | `backup-interval-hours` | `6` | Automatic database snapshot interval. |
| `SUPERVISOR_BACKUP_RETENTION_COUNT` | `backup-retention-count` | `7` | Snapshots kept. |
| `SUPERVISOR_AUDIT_RETENTION` | `audit-retention` | `2160h` | Audit log retention. |
| `SUPERVISOR_LOG_PERSISTENCE_ENABLED` | `log-persistence-enabled` | `true` | Keep supervisor and runner logs under `<data dir>/logs`. |
| `SUPERVISOR_LOG_SUPERVISOR_ROTATION_BYTES` | `log-supervisor-rotation-bytes` | `33554432` | Size of one supervisor log file. |
| `SUPERVISOR_LOG_SUPERVISOR_MAX_FILES` | `log-supervisor-max-files` | `10` | Supervisor log files kept. |
| `SUPERVISOR_LOG_RUNNER_CAPTURE_MAX_BYTES` | `log-runner-capture-max-bytes` | `16777216` | Log tail captured per runner. |
| `SUPERVISOR_LOG_RUNNER_CAPTURE_TIMEOUT_SECONDS` | `log-runner-capture-timeout-seconds` | `10` | Time limit for one runner log capture. |
| `SUPERVISOR_LOG_RUNNER_MAX_FILES` | `log-runner-max-files` | `200` | Runner log captures kept. |
| `SUPERVISOR_LOG_TOTAL_BUDGET_BYTES` | `log-total-budget-bytes` | `1073741824` | Total size cap for `<data dir>/logs`. |

## Advanced

| Environment variable | NixOS `settings` key | Default | Purpose |
| --- | --- | --- | --- |
| `SUPERVISOR_ENGINE_OWNERSHIP` | `engine-ownership` | `strict` | `strict` never touches runner containers this supervisor did not create. `adopt-all` takes over all Runnero containers on the engine once, e.g. after restoring a wiped data directory; start once with it, then remove it. |
| `SUPERVISOR_SHUTDOWN_MODE` | `shutdown-mode` | `detach` | What stopping the supervisor does to runners: `detach` leaves them running; `drain` removes idle runners and waits up to 300 seconds (by default) for busy ones before terminating them. With Docker Compose, `drain` also needs a longer `SUPERVISOR_STOP_GRACE_PERIOD`. |
| `SUPERVISOR_STOP_GRACE_PERIOD` | — | `30s` | Docker Compose only: read by `docker-compose.yml`, not by the supervisor. Time Docker gives the supervisor to stop before it kills it. See [Docker Compose](Installation-Docker-Compose#take-the-host-out-of-service). |
