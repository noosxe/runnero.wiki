Welcome to the Runnero wiki.

Runnero is a self-hosted supervisor for ephemeral GitHub Actions runners. Start with [Installation](Installation).

## Pages

- [Installation](Installation): the installation path, method choice, and glossary.
  - [Docker Compose](Installation-Docker-Compose): install the supervisor as a container.
  - [NixOS](Installation-NixOS): install the supervisor as a NixOS systemd service.
- Setup steps shared by both methods:
  - [Encryption key](Encryption-Key): create and keep the mandatory encryption key.
  - [First login](First-Login): create the administrator account.
  - [Tailscale](Tailscale): tailnet UI and public Funnel for webhooks.
  - [GitHub App](GitHub-App): register the App, create the auth profile, enable webhooks.
- [Configuration](Configuration): every supervisor setting, as a `.env` variable and as a NixOS `settings` key.
- [Security](Security): Docker socket access and hardening.
