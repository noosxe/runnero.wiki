# First login

This page creates the administrator account in the Web UI. It is the same for both installation methods.

## Prerequisites

- The supervisor is running and ready: [Docker Compose, step 5](Installation-Docker-Compose#5-verify-the-supervisor-is-ready) or [NixOS, step 6](Installation-NixOS#6-verify-the-supervisor-is-ready).

## Placeholders

| Placeholder | Value |
| --- | --- |
| `<HOST>` | Docker Compose only: the hostname or IP address of the supervisor host |
| `<TAILNET_NAME>` | NixOS with [Tailscale](Tailscale): your tailnet's DNS name |
| `<ADMIN_USERNAME>` | The administrator username you choose |
| `<HOSTNAME>` | NixOS only: the name of your `nixosConfigurations` entry |
| `<WEBAUTHN_RP_ID>` | Optional: the hostname you serve the Web UI under for passkey login |

## Steps

1. Open the Web UI in a browser:
   - Docker Compose: `http://<HOST>:8090/`
   - NixOS: `https://runnero.<TAILNET_NAME>.ts.net:8443/`, or `http://localhost:8090/` through the [SSH tunnel](Installation-NixOS#next)

   **Check:** the page shows **System Onboarding** with the steps **Admin**, **Git Auth**, **Safeguards**, **Initial Pool** and **Review**.

2. In the **Admin** step, enter `<ADMIN_USERNAME>` and a password of at least 12 characters, enter it again in **Confirm Password**, and click **Next: Git Provider**.

   **Check:** the wizard moves on to the **Git Auth** step, and a **Skip to Dashboard** link appears at the top.

3. Click **Skip to Dashboard**. You create the GitHub credential later, in [GitHub App](GitHub-App).

   **Check:** the dashboard opens. The onboarding wizard does not appear again.

## Optional: passkey login

1. Set `SUPERVISOR_WEBAUTHN_RP_ID` (NixOS: `settings.webauthn-rp-id`) to `<WEBAUTHN_RP_ID>`, the hostname you open the Web UI under, e.g. the tailnet UI name from [Tailscale](Tailscale). Do not use an IP address. If you open the Web UI on a port other than 443, also set `SUPERVISOR_WEBAUTHN_ORIGINS` (NixOS: `settings.webauthn-origins`) to the full origin, e.g. `https://<WEBAUTHN_RP_ID>:8443`. See [Configuration](Configuration#web-ui-access).
2. Apply the change (Docker Compose: `sudo docker compose up -d`; NixOS: `sudo nixos-rebuild switch --flake .#<HOSTNAME>`).
3. Sign in and open the account security page, `/account/security` (for example `https://<WEBAUTHN_RP_ID>:8443/account/security` on the tailnet UI). Add a passkey there.

**Check:** the login page shows **Sign in with passkey** next to the password form.

## Next

- To receive GitHub webhooks, set up [Tailscale](Tailscale) first.
- Otherwise continue with [GitHub App](GitHub-App).
