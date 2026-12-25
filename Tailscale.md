# Tailscale

This page connects the supervisor to your tailnet. The supervisor runs its own Tailscale node inside the process, so nothing is installed on the host and no inbound ports are opened. It provides two listeners:

| Listener | Port | Reachable by | Serves |
| --- | --- | --- | --- |
| tailnet UI | `8443` | devices in your tailnet | the full Web UI; the supervisor login still applies |
| Funnel (optional) | `443` | the public internet | only `POST /hooks/github`, verified with the webhook secret |

You need **Funnel** only to receive GitHub webhooks, which start runners as soon as a job is queued. Without webhooks, a runner pool can still poll GitHub for queued jobs: see [GitHub App, without webhooks](GitHub-App#without-webhooks).

## Prerequisites

- The supervisor is installed: [Docker Compose](Installation-Docker-Compose) or [NixOS](Installation-NixOS).
- Admin access to your tailnet's [Tailscale admin console](https://login.tailscale.com/admin).
- The host allows **outbound** UDP and TCP port 443.

## Placeholders

| Placeholder | Value |
| --- | --- |
| `<TAILSCALE_AUTH_KEY>` | The auth key from step 3 (starts with `tskey-auth-`) |
| `<TAILNET_NAME>` | Your tailnet's DNS name, shown on the **DNS** page of the admin console (the part before `.ts.net`) |
| `<HOSTNAME>` | NixOS only: the name of your `nixosConfigurations` entry |

## 1. Edit the tailnet policy

In the admin console, open **Access controls** and add the `tag:runnero` tag owner. If you want Funnel, also add the `funnel` node attribute:

```json
"tagOwners": {
  "tag:runnero": ["autogroup:admin"]
},
"nodeAttrs": [
  {
    "target": ["tag:runnero"],
    "attr": ["funnel"]
  }
]
```

Merge these keys into your existing policy instead of replacing it.

**Check:** the policy saves without errors.

## 2. Enable MagicDNS and HTTPS certificates

In the admin console, open **DNS**. Turn on **MagicDNS**, then turn on **HTTPS Certificates**.

**Check:** both show as enabled on the **DNS** page.

## 3. Generate an auth key

In the admin console, open **Settings → Keys** and click **Generate auth key**. Choose:

| Setting | Value |
| --- | --- |
| Reusable | on, or off for a single-use key (see below) |
| Ephemeral | **off** |
| Tags | `tag:runnero` |
| Expiration | your choice |

Copy the key (`<TAILSCALE_AUTH_KEY>`).

> [!NOTE]
> The node identity is stored in the supervisor's data directory, so the tailnet name and webhook URL stay the same across restarts. An ephemeral node would lose that identity. A reusable key lets the node enroll again after the data directory is wiped.

**Single-use key (safer).** Turn **Reusable** off and set a short **Expiration**. A leaked copy of the key is then useless once the node has used it. This depends on:

- The data directory persisting: the `supervisor-data` volume, or `/var/lib/runnero` ([persist it](Installation-NixOS#impermanence) on a wiped root). The key only enrolls the node; while the node state exists, the supervisor ignores it. If the state is lost, generate a new key.
- `SUPERVISOR_TAILSCALE_AUTHKEY` staying set after the key is used up or expired, because removing it turns Tailscale off.
- The node's own key not expiring. Tailscale disables key expiry for tagged devices by default; check the machine on the **Machines** page after it joins.

## 4. Configure the supervisor

Set `SUPERVISOR_TAILSCALE_FUNNEL` to `true` only if you want webhooks.

**Docker Compose:** append to `/opt/runnero/.env`:

```bash
SUPERVISOR_TAILSCALE_AUTHKEY=<TAILSCALE_AUTH_KEY>
SUPERVISOR_TAILSCALE_FUNNEL=true
```

**NixOS:** add the auth key to the secret environment file ([NixOS, step 3](Installation-NixOS#3-create-the-secret-environment-file)):

```
SUPERVISOR_TAILSCALE_AUTHKEY=<TAILSCALE_AUTH_KEY>
```

and the non-secret setting to `configuration.nix`:

```nix
services.runnero.settings.tailscale-funnel = true;
```

Other Tailscale settings (node name, tailnet UI port) are listed in [Configuration](Configuration#tailscale).

## 5. Apply and verify

Apply the change:

- Docker Compose: `sudo docker compose up -d`
- NixOS: `sudo nixos-rebuild switch --flake .#<HOSTNAME>`

If you manage the secret file by hand on NixOS, also run `sudo systemctl restart runnero`: the switch doesn't see changes to the file's contents.

**Check:** the supervisor log contains `tailscale management listener serving` with the URL `https://runnero.<TAILNET_NAME>.ts.net:8443`. With Funnel on, it also contains `tailscale funnel listener serving`.

- Docker Compose: `sudo docker compose logs supervisor | grep 'tailscale'`
- NixOS: `journalctl -u runnero | grep 'tailscale'`

Then open `https://runnero.<TAILNET_NAME>.ts.net:8443/` from a device in your tailnet.

**Check:** the Runnero login page loads over HTTPS.

Your webhook URL is `https://runnero.<TAILNET_NAME>.ts.net/hooks/github`. You use it in [GitHub App, step 1](GitHub-App#1-register-the-github-app).

## Troubleshooting

- **The supervisor does not start after step 5.** While an auth key is set, the supervisor stops with an error if it cannot join the tailnet (expired or revoked key, blocked outbound traffic). Read the log, fix the key or the network, and apply again.
- **The log warns `tailscale funnel enabled but no webhook secrets configured`.** Funnel is on but `SUPERVISOR_WEBHOOK_GITHUB_SECRET` is not set yet. That is expected until you finish [GitHub App, step 5](GitHub-App#5-enable-webhook-delivery).

## Notes

- **Diagnostics upload.** The embedded node sends Tailscale diagnostics logs to `log.tailscale.com` by default. To turn this off, set `TS_NO_LOGS_NO_SUPPORT=true` in the same file as the auth key. Webhook payloads are never included.
- **Node state is secret.** It lives in `<data dir>/tailscale/`: `/data/tailscale/` in the `supervisor-data` volume (Docker Compose) or `/var/lib/runnero/tailscale/` (NixOS). Include it in backups.

### Replace the auth key

1. In the admin console, open **Machines** and remove the `runnero` machine.
2. Stop the supervisor (Docker Compose: `sudo docker compose stop supervisor`; NixOS: `sudo systemctl stop runnero`).
3. Delete the node state:
   - Docker Compose: `sudo docker run --rm -v supervisor-data:/data alpine rm -rf /data/tailscale`
   - NixOS: `sudo rm -rf /var/lib/runnero/tailscale`
4. Put the new key in place of the old one (step 4) and apply (step 5).

## Next

Continue with [GitHub App](GitHub-App).
