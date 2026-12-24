# GitHub App

This page connects the supervisor to GitHub with a GitHub App you own. The supervisor uses the App to register and remove runners, and receives job events through the App's webhook.

## Prerequisites

- The administrator account exists: [First login](First-Login).
- For webhooks: a public HTTPS URL that reaches the supervisor. The simplest is Funnel from [Tailscale](Tailscale); a reverse proxy also works ([docs/10](https://github.com/noosxe/runnero/blob/v1.0.0-rc.1/docs/10-reverse-proxy-tls.md)). Without webhooks, see [Without webhooks](#without-webhooks).
- Owner or admin rights on the GitHub account or organization whose repositories the runners will serve.
- `openssl`, to generate the webhook secret.

## Placeholders

| Placeholder | Value |
| --- | --- |
| `<WEBHOOK_URL>` | `https://runnero.<TAILNET_NAME>.ts.net/hooks/github` from [Tailscale, step 5](Tailscale#5-apply-and-verify), or `https://<YOUR_DOMAIN>/hooks/github` behind a reverse proxy |
| `<WEBHOOK_SECRET>` | The secret you generate in step 1 |
| `<GITHUB_APP_ID>` | The App ID GitHub shows in step 2 |
| `<GITHUB_APP_SLUG>` | The App's URL name, from its public page `https://github.com/apps/<GITHUB_APP_SLUG>` |
| `<ORG_NAME>` | The GitHub account or organization name |
| `<YOUR_DOMAIN>` | Only behind a reverse proxy: the public domain of the supervisor |
| `<HOSTNAME>` | NixOS only: the name of your `nixosConfigurations` entry |

## 1. Register the GitHub App

1. Generate the webhook secret and keep it for step 5:

   ```bash
   openssl rand -hex 32
   ```

2. Open the App registration page:
   - personal account: [github.com/settings/apps/new](https://github.com/settings/apps/new)
   - organization: `https://github.com/organizations/<ORG_NAME>/settings/apps/new`

3. Fill in the form:

   | Field | Value |
   | --- | --- |
   | GitHub App name | any unique name, e.g. `runnero-<ORG_NAME>` |
   | Homepage URL | any URL that identifies your deployment |
   | Webhook → Active | checked (uncheck it if you will not use webhooks) |
   | Webhook URL | `<WEBHOOK_URL>` |
   | Webhook secret | `<WEBHOOK_SECRET>` |
   | Repository permissions → **Administration** | **Read and write** (register and remove runners) |
   | Repository permissions → **Actions** | **Read-only** (job status and polling) |
   | Organization permissions → **Self-hosted runners** | **Read and write**, only if you will create runner pools for whole organizations |
   | Subscribe to events | **Workflow job** |

4. Click **Create GitHub App**.

**Check:** GitHub opens the App's settings page.

## 2. Note the App ID and create a private key

1. On the App's **General** page, copy the **App ID** (`<GITHUB_APP_ID>`).
2. Under **Private keys**, click **Generate a private key**. GitHub downloads a `.pem` file.

**Check:** you have the App ID and the `.pem` file. Keep the file private; you paste it into the supervisor in step 3.

## 3. Create the auth profile

1. In the Web UI, open **Auth Profiles** and click **Add Auth Profile**.
2. Choose the method **GitHub App**.
3. Fill in **Profile Name** (any name), **GitHub App ID** (`<GITHUB_APP_ID>`), and **Private Key (.pem)** (the full contents of the `.pem` file).
4. Save the profile.

**Check:** the profile appears in **Auth Profiles** with the status **Not Installed** and an **Install App** link.

The private key is encrypted with the encryption key and is never shown again.

## 4. Install the App

1. On the profile, click **Install App**. This opens `https://github.com/apps/<GITHUB_APP_SLUG>/installations/new`.
2. Choose the account or organization.
3. Choose **All repositories** or **Only select repositories**, and click **Install**.
4. Return to the Web UI.

**Check:** the profile shows **Installed on 1 account** (reload the page if it still shows **Not Installed**), and its link now reads **Configure Access**. Use that link whenever you want to add or remove repositories.

## 5. Enable webhook delivery

Skip this step if you do not use webhooks.

1. Add the webhook secret from step 1:
   - Docker Compose: append to `/opt/runnero/.env`:

     ```bash
     SUPERVISOR_WEBHOOK_GITHUB_SECRET=<WEBHOOK_SECRET>
     ```

   - NixOS: add the same line to the secret environment file ([NixOS, step 3](Installation-NixOS#3-create-the-secret-environment-file)).

2. Apply the change:
   - Docker Compose: `sudo docker compose up -d`
   - NixOS: `sudo nixos-rebuild switch --flake .#<HOSTNAME>`

   If you manage the secret file by hand on NixOS, also run `sudo systemctl restart runnero`: the switch doesn't see changes to the file's contents.

3. On GitHub, open the App's settings, then **Advanced → Recent Deliveries**. Open the `ping` delivery and click **Redeliver**.

**Check:** the redelivered `ping` shows response code `200`. A `405` means the secret is not set yet; a `401` means the secret on GitHub and in the supervisor differ.

After you create a runner pool, a queued job starts a runner right away, and the supervisor log contains `accepted webhook workflow_job event`.

## Without webhooks

Without webhooks, a runner pool can poll GitHub for queued jobs instead. When you create the pool, check **Scale without webhooks (poll for queued jobs)**.

- Polling works only for runner pools that target **repositories**. Pools that target whole organizations need webhooks.
- Runners start after the next poll (about every 30 seconds) instead of immediately.

## Next

Create a runner pool: in the Web UI, open **Runner Pools** and click **+ Add Runner Pool**. Choose the auth profile from step 3.
