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
| `SUPERVISOR_TAILSCALE_AUTHKEY` | Embedded Tailscale (Funnel webhooks + tailnet-only HTTPS UI) — see the Tailscale section below | unset (off) |
| `SUPERVISOR_WEBHOOK_GITHUB_SECRET` / `..._GITEA_` / `..._FORGEJO_` | Per-provider HMAC secrets enabling the webhook receiver for real-time autoscaling — see the GitHub App section below | unset (endpoint disabled) |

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

## Optional: Tailscale — tailnet management & public webhook ingress

The supervisor embeds a Tailscale node directly in the binary
([tsnet](https://pkg.go.dev/tailscale.com/tsnet)) — no sidecar container, no
extra daemon, no published ports ([docs/26](https://github.com/noosxe/runnero/blob/main/docs/26-tailscale-funnel.md)).
With an auth key configured you get two extra listeners:

| Listener | Reachable by | Serves |
| --- | --- | --- |
| Tailnet-only HTTPS UI (`:8443`) | devices in your tailnet | full Web UI + ConnectRPC API — the supervisor login still applies |
| Public Funnel (`:443`, opt-in) | the public internet | only the HMAC-verified `POST /hooks/{provider}` webhook routes |

Without an auth key the integration is completely off — no listeners, no
network activity.

### Getting an auth key

1. Open the [Tailscale admin console](https://login.tailscale.com/admin/settings/keys)
   and generate an auth key (**Settings → Keys → Generate auth key**).
2. Make it **reusable** and **non-ephemeral**, and set an expiry you are
   comfortable with. The key is consumed once at enrollment, but reuses keep
   re-enrollment working (wiped state, rebuilt host) without a new key.
3. **Tag the key** (e.g. `tag:runnero`) so the node acts as the tag instead of
   your user account. The tag must be listed under `tagOwners` in your tailnet
   policy. Ephemeral keys are wrong for this: the node identity persists in the
   supervisor's data directory on purpose, so the webhook URL survives restarts.

Details in Tailscale's docs: [About auth keys](https://tailscale.com/kb/1085/auth-keys).

### One-time tailnet prerequisites

In the admin console, enable **MagicDNS** and **HTTPS Certificates** for your
tailnet (both listeners use auto-issued ts.net certificates). To use Funnel,
grant the `funnel` node attribute in your tailnet policy file:

```json
"nodeAttrs": [
  {
    "target": ["tag:runnero"],
    "funnel": true
  }
]
```

See [Tailscale Funnel](https://tailscale.com/kb/1223/funnel). Connectivity
requirement is **outbound only** (UDP for WireGuard, TCP 443 for the control
plane and DERP relays) — nothing new is published on the host.

### Configure and boot

```bash
SUPERVISOR_TAILSCALE_AUTHKEY=tskey-auth-...   # enables the integration
#SUPERVISOR_TAILSCALE_HOSTNAME=runnero        # final DNS: <hostname>.<tailnet>.ts.net — set when running >1 supervisor
#SUPERVISOR_TAILSCALE_FUNNEL=false            # public webhook listener — see below
#SUPERVISOR_TAILSCALE_UI=true                 # tailnet-only HTTPS UI
#SUPERVISOR_TAILSCALE_UI_PORT=8443            # must differ from 443 while the funnel is on
```

Then `docker compose up -d` (or `make restart`). Boot is **fail-fast** while
an auth key is set: if enrollment fails (dead key, blocked egress) the
supervisor refuses to start instead of silently dropping the feature. On
success the resulting URLs are logged at boot, e.g.:

```
tailscale UI:     https://runnero.<tailnet>.ts.net:8443/
tailscale funnel: https://runnero.<tailnet>.ts.net/hooks/{github,gitea,forgejo}
```

### Funnel — when, why, and how

The Funnel listener is **off by default** and is only needed on the deployment
that receives provider **webhooks** — GitHub/Gitea/Forgejo deliver
`workflow_job` events so pools scale in real time. Enable it with:

```bash
SUPERVISOR_TAILSCALE_FUNNEL=true
```

Why it is opt-in: it publishes a **public** endpoint. The surface is minimal
by construction — the listener serves exactly one route group, the
HMAC-signature-verified webhook receiver; every other path and method answers
`404`, and there are no cookies, sessions, or UI code on it. TLS certificates
are issued and renewed automatically. Without Funnel (or any other public
ingress, see [docs/10](https://github.com/noosxe/runnero/blob/main/docs/10-reverse-proxy-tls.md))
Runnero keeps working via the provider polling fallback — job pickup is simply
not instantaneous.

> [!NOTE]
> With the funnel enabled but no webhook secret configured, the listener only
> ever answers `405`/`404` and boot logs a warning. Set the matching
> `SUPERVISOR_WEBHOOK_GITHUB_SECRET` / `..._GITEA_` / `..._FORGEJO_`.

Other things worth knowing:

- The tailnet UI requires tailnet membership **and** the supervisor login —
  network reachability is not an authorization bypass.
- tsnet uploads node diagnostics to `log.tailscale.com` by default; set
  `TS_NO_LOGS_NO_SUPPORT=true` to disable. Webhook payloads never reach
  Tailscale's logs.
- Node identity (keys, certs) lives in `<data dir>/tailscale/` inside the
  `supervisor-data` volume — treat it as secret and include it in backups. To
  rotate the auth key: delete the node in the admin console, clear that
  directory, set the new key, restart.

## Optional: GitHub App — provider auth & webhooks

GitHub deployments authenticate through a **GitHub App** you register and own
(a PAT auth profile also works for a quick start, but the App gives
fine-grained repository grants and is not tied to a personal account). Four
parts, in order:

1. the App registration on GitHub (identity, permissions, webhook),
2. the **auth profile** in Runnero (App ID + private key),
3. the App **installation** on your account/organization with repository
   grants,
4. the **webhook secret** in `.env` so the supervisor accepts deliveries
   ([docs/15](https://github.com/noosxe/runnero/blob/main/docs/15-github-app-installation-flow.md)).

### 1. Register the App

GitHub → **Settings → Developer settings → GitHub Apps → New GitHub App**
(or an organization's equivalent). Suggested configuration:

| Setting | Value |
| --- | --- |
| GitHub App name | anything, e.g. `runnero` |
| Homepage URL | any URL identifying your deployment (e.g. the tailnet UI URL) |
| Webhook → Active | checked |
| Webhook URL | the **funnel URL**: `https://<hostname>.<tailnet>.ts.net/hooks/github` (from the Tailscale section above; any public HTTPS ingress works, and it can be edited later) |
| Webhook secret | a strong random value (`openssl rand -hex 32`) — you will reuse it in `.env` |
| Content type | `application/json` |
| Repository permission: **Administration** | **Read and write** — runner registration and removal |
| Repository permission: **Actions** | **Read-only** — job/run metadata (conclusion enrichment) |
| Subscribe to events | **Workflow job** |

Create the app, then note the **App ID** (General page), generate and download
the **private key** (`.pem`), and keep the webhook secret.

### 2. Create the auth profile in Runnero

Web UI → **Auth Profiles → New** (or the onboarding wizard's provider step) →
auth method **GitHub App** → enter the **App ID** and the **private key**
contents. The key is encrypted at rest with `SUPERVISOR_DB_ENCRYPTION_KEY` and
never leaves the server; the profile card shows the App's installation status.

### 3. Install the App on your account or organization

A GitHub App has zero access until it is installed. Runnero deep-links the
right page: use **Install App / Manage Access ↗** on the profile card or in the
pool wizard's target step — or open
`https://github.com/apps/<slug>/installations/new` directly. Pick the account,
grant **all** or **selected** repositories. When you switch back to Runnero,
target discovery refreshes automatically; the same deep link ("Manage Access in
GitHub") reopens the grant page whenever you need to add or remove
repositories.

### 4. Enable webhook delivery

```bash
SUPERVISOR_WEBHOOK_GITHUB_SECRET=<the webhook secret from step 1>
```

Restart the stack (`make restart`) — the `/hooks/github` route only mounts
while a secret is configured. Verify under GitHub → your App → **Advanced**
(recent deliveries; the `ping` delivery is acknowledged with `200`) and in the
supervisor logs (`accepted webhook workflow_job event`). A queued job now
spawns a runner immediately.

Webhook-less operation is supported: without a secret the endpoint stays
disabled and pools follow the demand-polling fallback instead
([docs/24](https://github.com/noosxe/runnero/blob/main/docs/24-demand-polling-fallback.md)).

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
