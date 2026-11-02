# Installation

This page is the entry point for installing Runnero. Follow the path below in order.

Runnero supports **GitHub** as its Git provider.

## What you need

- A Linux host running **Docker Engine**. The supervisor starts runners as containers on that engine.
- An **encryption key** you generate once and keep safe. Create it in [Encryption key](Encryption-Key).
- A GitHub account or organization where you can register a GitHub App.

## Choose an installation method

| Method | Use it when | Page |
| --- | --- | --- |
| Docker Compose | Any Linux host with Docker | [Docker Compose](Installation-Docker-Compose) |
| NixOS module | The host runs NixOS and you manage it with a flake | [NixOS](Installation-NixOS) |

Both methods run the same supervisor and pull the same runner image (`ghcr.io/noosxe/runnero`) from GHCR.

## Installation path

1. Create the encryption key: [Encryption key](Encryption-Key).
2. Install the supervisor with **one** method: [Docker Compose](Installation-Docker-Compose) or [NixOS](Installation-NixOS).
3. Create the administrator account: [First login](First-Login).
4. *Optional, needed for webhooks:* connect the supervisor to your tailnet and enable Funnel: [Tailscale](Tailscale).
5. Register and install a GitHub App: [GitHub App](GitHub-App).
6. Create a runner pool: open the Web UI, go to **Runner Pools**, and click **+ Add Runner Pool**.

All settings are listed in [Configuration](Configuration). Read [Security](Security) before you expose the supervisor to anyone else.

## Glossary

Every page in this wiki uses these terms with these meanings.

| Term | Meaning |
| --- | --- |
| supervisor | The Runnero daemon. It runs as a container (Docker Compose) or as a systemd service (NixOS). |
| runner | An ephemeral container that the supervisor starts for one job and then removes. |
| runner pool | A set of runners with shared labels, limits and GitHub targets, configured in the Web UI. |
| runner image | The container image runners start from. It is set per runner pool; the default is `ghcr.io/noosxe/runnero:latest`. |
| encryption key | The value of `SUPERVISOR_DB_ENCRYPTION_KEY`. It encrypts stored credentials. |
| Web UI | The supervisor's browser interface, served on the supervisor port (default `8090`). |
| auth profile | A credential stored in the supervisor (**Auth Profiles** in the Web UI), e.g. a GitHub App ID and private key. |
| webhook secret | The shared secret GitHub uses to sign webhook deliveries (`SUPERVISOR_WEBHOOK_GITHUB_SECRET`). |
| tailnet UI | The Web UI served over HTTPS to devices in your tailnet only (port `8443`). |
| Funnel | The public HTTPS listener (port `443`) that accepts only GitHub webhook deliveries. |

## Placeholder convention

Values you must replace look like `<UPPER_SNAKE_CASE>`, for example `<GITHUB_APP_ID>`. Each page lists its placeholders and where their values come from. A placeholder name means the same value on every page.

## Moved sections

This page used to contain the full guide. The sections now live here:

- Docker Compose setup, `.env`, starting the stack, day-2 operations: [Docker Compose](Installation-Docker-Compose)
- Mandatory configuration (encryption key): [Encryption key](Encryption-Key)
- First login: [First login](First-Login)
- Tailscale: [Tailscale](Tailscale)
- GitHub App: [GitHub App](GitHub-App)
- Security: [Security](Security)
