# Installation

Runnero is installed with **Docker Compose** — the only supported
installation method. The stack is a single `supervisor` service that
builds from the repository's `Dockerfile.supervisor` (multi-arch, native
ARM64 and AMD64), persists state in the `supervisor-data` named volume,
and spawns ephemeral runner containers through the host Docker daemon.

## Prerequisites

- **Docker Engine** with the **Compose v2** plugin (`docker compose`)
- A host you are willing to grant the supervisor access to the Docker
  daemon of (see [Security](#security) — this is root-equivalent access)
- `git`, to clone this repository
- `openssl`, to generate the encryption key (any equivalent works)

## 1. Clone the repository

```bash
git clone https://github.com/noosxe/runnero.git
cd runnero
```

## 2. Create the `.env` file

Configuration is read by Compose from a `.env` file next to
`docker-compose.yml`. The repository ships a fully commented template:

```bash
cp .env.example .env
```

`.env` is gitignored — never commit it.

### Mandatory configuration

Exactly **one** setting is mandatory for a real deployment:

```bash
SUPERVISOR_DB_ENCRYPTION_KEY=<256-bit key>
```

Generate one with:

```bash
openssl rand -base64 32
```

This single master key expands (HKDF-SHA256) into the AES-256 key that
encrypts credentials at rest (Git provider tokens, PATs, App private
keys) in the SQLite database.

> [!WARNING]
> - The compose file carries a **dev fallback key** so the stack boots
>   without a `.env` for local testing. Never rely on it: the key is
>   public and shipped in the repository.
> - Set the key **before first boot** and never change it afterwards.
>   Changing or losing it makes all stored credentials undecryptable
>   (pools surface `AUTH_DECRYPTION_FAILED`) and renders backup
>   snapshots unrecoverable. Back the key up wherever you keep your
>   backups of the `supervisor-data` volume.

Everything else in `.env.example` has safe defaults and can stay
untouched at install time.

### Common post-install settings

| Variable | Purpose | Default |
| --- | --- | --- |
| `SUPERVISOR_PORT` | Host port for the Web UI and ConnectRPC API (container port is fixed at 8090) | `8090` |
| `SUPERVISOR_LOG_LEVEL` | `debug` \| `info` \| `warn` \| `error` | `info` |
| `SUPERVISOR_SECURE_COOKIES` | Session cookie Secure mode: `auto` \| `always` \| `never` — set `always` behind a TLS-terminating reverse proxy ([docs/10](https://github.com/noosxe/runnero/blob/main/docs/10-reverse-proxy-tls.md)) | `auto` |
| `SUPERVISOR_TRUSTED_PROXY` | Trust `X-Forwarded-For`/`X-Forwarded-Proto` from your reverse proxy | `false` |
| `SUPERVISOR_WEBAUTHN_RP_ID` | Enables passkey login; the domain the UI is served under (hostname, never an IP). `SUPERVISOR_WEBAUTHN_ORIGINS` for non-443 ports | unset (passkeys off) |
| `SUPERVISOR_TAILSCALE_AUTHKEY` | Embedded Tailscale (Funnel webhooks + tailnet-only HTTPS UI) | unset (off) |
| `SUPERVISOR_WEBHOOK_GITHUB_SECRET` / `..._GITEA_` / `..._FORGEJO_` | Per-provider HMAC secrets enabling the webhook receiver for real-time autoscaling | unset (endpoint disabled) |

The template documents every knob, including log persistence and
session lifetime settings.

## 3. Start the stack

```bash
docker compose up -d        # builds the image on first run
```

or equivalently `make launch`. The first boot builds the supervisor
image locally (tagged `ghcr.io/noosxe/runnero-supervisor:local`).

Check health:

```bash
docker compose ps                        # or: make status
curl -fsS http://localhost:8090/readyz   # readiness (db + control loop)
```

`/healthz` is the liveness probe; `/readyz` reports `degraded` (but
keeps answering) while the Docker daemon is unreachable.

## 4. First login

Open `http://localhost:<SUPERVISOR_PORT>/` and follow the onboarding
wizard: it creates the administrator account (12-character password
floor), optionally configures a Git provider and a first runner pool,
and offers *Skip to Dashboard*. After the bootstrap, the wizard never
appears again.

If you set `SUPERVISOR_WEBAUTHN_RP_ID`, the login screen offers
**Sign in with passkey** alongside the password form; enrollment lives
in **Account → Security**.

## Day-2 operations

| Task | Command |
| --- | --- |
| Start / stop / restart | `make launch` / `make stop` / `make restart` |
| Follow logs | `make logs` |
| Container status | `make status` |
| Rebuild image and redeploy | `make rebuild` |

All persistent state (SQLite database, rolling snapshot backups — every
6 h, 7 retained by default — and durable runner/supervisor logs) lives
in the `supervisor-data` named volume. Backing up that volume plus the
encryption key is a complete backup.

## Optional: standalone runner (legacy)

The compose file also defines a legacy single-repository static runner
under the `runner-standalone` profile, which runs *without* the
supervisor. It requires `GITHUB_REPOSITORY_URL` and `RUNNER_TOKEN` in
`.env` and is started with `docker compose --profile runner-standalone
up runner`. The supervisor stack is the supported deployment; prefer it.

## Security

The supervisor mounts the **host Docker daemon socket read-write** —
architecturally required (Docker-outside-of-Docker), and equivalent to
root on the host. Only run it on a Docker engine you trust it with; a
dedicated host or VM is the simplest boundary. Hardening options
(socket proxy, host isolation) and the threat model are covered in the
repository [README Security Notes](https://github.com/noosxe/runnero#-security-notes)
and [docs/05 §4](https://github.com/noosxe/runnero/blob/main/docs/05-security-and-isolation.md).
