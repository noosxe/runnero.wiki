# Install on NixOS

This page installs the supervisor as a native systemd service with the `services.runnero` NixOS module from the Runnero flake. The flake builds the supervisor from source. Runners still run as Docker containers, and the supervisor pulls their **runner image** (`ghcr.io/noosxe/runnero`) from GHCR; nothing is built locally for runners. A runner pool's image that is missing from the host is pulled when its first runner starts, so no manual `docker pull` is needed.

## Prerequisites

- A NixOS host (`x86_64-linux` or `aarch64-linux`) configured with a **flake**. The module is tested against `nixpkgs-unstable`. The supervisor is built from your `nixpkgs` (step 1), which must provide Go 1.27.4 or newer: an up-to-date `nixos-26.05` or `nixos-unstable` does, `nixos-25.11` does not. If your `flake.lock` has an older revision of `nixpkgs`, run `nix flake update nixpkgs`.
- **Docker** on the host. The module requires `virtualisation.docker.enable = true` (step 2). Podman is not supported.
- Your **encryption key** from [Encryption key](Encryption-Key).
- A way to put a secret file on the host outside the Nix store. This page shows [sops-nix](https://github.com/Mic92/sops-nix) and a manual alternative.

## Placeholders

| Placeholder | Value |
| --- | --- |
| `<HOSTNAME>` | The name of your `nixosConfigurations` entry |
| `<ENCRYPTION_KEY>` | The key from [Encryption key](Encryption-Key) |
| `<HOST>` | The hostname or IP address of the NixOS host |
| `<USER>` | Your SSH user on the NixOS host |
| `<TAILNET_NAME>` | Your tailnet's DNS name, see [Tailscale](Tailscale) |

## 1. Add the Runnero flake input

In the `flake.nix` of your host configuration, add the `runnero` input and its module:

```nix
{
  inputs = {
    nixpkgs.url = "github:NixOS/nixpkgs/nixos-unstable";
    runnero.url = "github:noosxe/runnero/v1.0.0-rc.2";
    runnero.inputs.nixpkgs.follows = "nixpkgs";
  };

  outputs = { nixpkgs, runnero, ... }: {
    nixosConfigurations.<HOSTNAME> = nixpkgs.lib.nixosSystem {
      system = "x86_64-linux";
      modules = [
        runnero.nixosModules.default
        ./configuration.nix
      ];
    };
  };
}
```

> [!NOTE]
> The URL pins a release tag, and your `flake.lock` records the exact revision. To move to a newer release, see [Upgrade](#upgrade).

**Check:** `nix flake lock` succeeds and `flake.lock` contains a `runnero` node.

## 2. Enable Docker

In `configuration.nix`:

```nix
{
  virtualisation.docker.enable = true;
}
```

> [!NOTE]
> The module refuses to build if Docker is off while `services.runnero.settings.docker-host` is a local `unix://` socket (the default). To use a socket proxy or remote engine instead, set `docker-host` to its `tcp://` address.

## 3. Create the secret environment file

The supervisor reads its secrets from a dotenv file that systemd loads at service start. The file must live **outside** the Nix store: anything in the store is world-readable. The module rejects store paths.

The file contains one `SUPERVISOR_*` variable per line:

```
SUPERVISOR_DB_ENCRYPTION_KEY=<ENCRYPTION_KEY>
```

Later you add the other secrets here too: `SUPERVISOR_WEBHOOK_GITHUB_SECRET` from [GitHub App](GitHub-App) and `SUPERVISOR_TAILSCALE_AUTHKEY` from [Tailscale](Tailscale).

Choose **one** of the two options below.

### Option A: sops-nix (recommended)

1. Set up sops-nix following the [sops-nix README](https://github.com/Mic92/sops-nix). Add its input and module to `flake.nix`:

   ```nix
   inputs.sops-nix.url = "github:Mic92/sops-nix";
   inputs.sops-nix.inputs.nixpkgs.follows = "nixpkgs";
   ```

   ```nix
   modules = [
     sops-nix.nixosModules.sops
     runnero.nixosModules.default
     ./configuration.nix
   ];
   ```

   Also add `sops-nix` to the `outputs = { nixpkgs, runnero, sops-nix, ... }:` arguments.

   The host needs a private key to decrypt the secrets file, and the file must be encrypted to it. Choose one:

   - **SSH host key (default):** with `services.openssh.enable = true`, sops-nix uses the host's Ed25519 SSH key.
   - **age key file:** set `sops.age.keyFile = "/var/lib/sops-nix/key.txt";` and put the key there.

   > [!IMPORTANT]
   > The key must survive reboots. On a host with a tmpfs or otherwise wiped root, `/etc/ssh` and `/var/lib/sops-nix` are often not persisted, and then the secrets cannot be decrypted. Persist the key and make it available early in boot: see the impermanence note in the [sops-nix README](https://github.com/Mic92/sops-nix#setting-a-users-password).

2. Create the encrypted secrets file and add the key:

   ```bash
   nix-shell -p sops --run "sops secrets/runnero.yaml"
   ```

   Contents:

   ```yaml
   runnero-db-key: <ENCRYPTION_KEY>
   ```

   **Check:** `cat secrets/runnero.yaml` shows `runnero-db-key: ENC[…]`, not the plain key.

3. Render the environment file from the secret in `configuration.nix`:

   ```nix
   { config, ... }:
   {
     sops.secrets.runnero-db-key.sopsFile = ./secrets/runnero.yaml;

     sops.templates."runnero.env" = {
       content = ''
         SUPERVISOR_DB_ENCRYPTION_KEY=${config.sops.placeholder.runnero-db-key}
       '';
       restartUnits = [ "runnero.service" ];
     };

     services.runnero.environmentFile = config.sops.templates."runnero.env".path;
   }
   ```

   To add another secret later, add a `sops.secrets.<name>.sopsFile` entry and one more `SUPERVISOR_…=${config.sops.placeholder.<name>}` line to the template. `restartUnits` on the template restarts the service when any of its secrets changes.

### Option B: a file you manage by hand

1. Create the file as root with mode `0600`, then open it in an editor:

   ```bash
   sudo install -d -m 700 /etc/runnero
   sudo install -m 600 /dev/null /etc/runnero/runnero.env
   sudoedit /etc/runnero/runnero.env
   ```

   Add this line and save. Typing the key in the editor keeps it out of your shell history:

   ```
   SUPERVISOR_DB_ENCRYPTION_KEY=<ENCRYPTION_KEY>
   ```

   **Check:** `sudo ls -l /etc/runnero/runnero.env` shows `-rw------- 1 root root`.

2. Point the module at it in `configuration.nix`. Use a **string**, not a Nix path literal; a path literal would copy the secret into the store:

   ```nix
   {
     services.runnero.environmentFile = "/etc/runnero/runnero.env";
   }
   ```

`nixos-rebuild switch` doesn't see changes to the file's contents. Once the service is installed, run `sudo systemctl restart runnero` after changing the file by hand.

## 4. Configure the service

Add to `configuration.nix`:

```nix
{
  services.runnero = {
    enable = true;
    settings = {
      port = 8090;
      log-level = "info";
    };
  };
}
```

The Web UI port stays closed to other hosts: `openFirewall` is off by default. Reach the UI over your tailnet with [Tailscale](Tailscale), or over an SSH tunnel (see [Next](#next)).

`services.runnero` options:

| Option | Type | Default | Purpose |
| --- | --- | --- | --- |
| `enable` | bool | `false` | Run the supervisor. |
| `package` | package | the Runnero flake's `packages.<system>.default` | The supervisor build to run. |
| `environmentFile` | absolute path outside the Nix store | `null` (**required**) | The secret environment file from step 3. |
| `openFirewall` | bool | `false` | Open `settings.port` on TCP in the NixOS firewall. |
| `settings` | attribute set | the typed keys in the next table | Supervisor settings, rendered to a YAML config file in the Nix store. |

Typed `settings` keys (any other key from [Configuration](Configuration) is accepted too):

| Key | Default | Purpose |
| --- | --- | --- |
| `port` | `8090` | Web UI and API port. A port below 1024 grants the service `CAP_NET_BIND_SERVICE`. |
| `log-level` | `"info"` | `debug`, `info`, `warn` or `error`. |
| `docker-host` | `"unix:///run/docker.sock"` | Docker Engine endpoint. |
| `shutdown-mode` | `"detach"` | What stopping the service does to runners: `detach` leaves them running, `drain` removes them. |
| `data-dir` | `"/var/lib/runnero"` | Read-only. The data directory is fixed. |

> [!WARNING]
> Never put secrets in `settings`: the rendered file is world-readable in the Nix store. The module refuses to build when `settings` contains `db-encryption-key`, `webhook-github-secret`, `webhook-gitea-secret`, `webhook-forgejo-secret` or `tailscale-auth-key`. Put them in the secret environment file from step 3.

### Impermanence

On a host with a wiped root, `/var/lib/runnero` (database, backups, logs and Tailscale identity) must persist. With [impermanence](https://github.com/nix-community/impermanence), replace `/persist` with your persistent storage path:

```nix
{
  environment.persistence."/persist".directories = [
    {
      directory = "/var/lib/runnero";
      user = "runnero";
      group = "runnero";
      mode = "0750";
    }
  ];
}
```

## 5. Build and switch

Moving from Docker Compose? [Copy your data](#moving-from-docker-compose) before this step.

```bash
sudo nixos-rebuild switch --flake .#<HOSTNAME>
```

**Check:** the command finishes without an `assertion` error. An assertion error names the option to fix (missing `environmentFile`, a secret in `settings`, or Docker not enabled).

## 6. Verify the supervisor is ready

```bash
systemctl status runnero
curl -fsS http://localhost:8090/readyz
```

**Check:** `systemctl status runnero` shows `active (running)`, and the JSON output contains `"status":"ready"` and `"docker":"ok"`. If the service is not running, read `journalctl -u runnero -e`. A missing or too-short encryption key is reported there.

## Next

Create the administrator account ([First login](First-Login)) through one of these, not over plain HTTP across the network:

- **Tailnet:** set up [Tailscale](Tailscale), then open `https://runnero.<TAILNET_NAME>.ts.net:8443/`.
- **SSH tunnel:** run this on your own computer, then open `http://localhost:8090/`:

  ```bash
  ssh -L 8090:localhost:8090 <USER>@<HOST>
  ```

---

## Operations

| Task | Command |
| --- | --- |
| Status | `systemctl status runnero` |
| Follow logs | `journalctl -u runnero -f` |
| Restart | `sudo systemctl restart runnero` |
| On-demand database backup | `sudo runnero-admin backup` |
| Print the supervisor version | `sudo runnero-admin version` |

`runnero-admin` runs a `runnero-supervisor` subcommand as the `runnero` user with the service's config and secret environment file. It must be run as root.

> [!NOTE]
> `nixos-rebuild switch` restarts the service whenever the package or `settings` change. With the default `shutdown-mode` (`detach`), runners and their jobs keep running, and the supervisor picks them up when it starts again. This covers restarts of the supervisor only: a reboot stops the runners, and so does a switch that restarts Docker (for example after a `nixpkgs` update), unless Docker's `live-restore` is on. To take the host out of service, set `services.runnero.settings.shutdown-mode = "drain";`, switch, and wait until `curl -fsS http://localhost:8090/readyz` answers (use your `port`); a supervisor that is stopped while it is still starting removes no runners. Then run `sudo systemctl stop runnero`: idle runners are removed, and busy ones get up to 300 seconds (by default) to finish before they are terminated. `sudo docker ps -a --filter label=com.runnero.managed=true` then lists no containers.

### Upgrade

1. Pick a tag from the [releases page](https://github.com/noosxe/runnero/releases).
2. Change the tag in `runnero.url` in `flake.nix` to that tag. If the URL has no tag, add it.
3. Update the lock, pull the runner image and switch. The second command pulls the default runner image; if your runner pools use another tag that moves, such as their own `latest`, pull that too.

   ```bash
   nix flake update runnero
   sudo docker pull ghcr.io/noosxe/runnero:latest
   sudo nixos-rebuild switch --flake .#<HOSTNAME>
   ```

**Check:** `sudo runnero-admin version` prints the new tag, and `systemctl status runnero` shows `active (running)`.

Upgrading the supervisor does not update a runner image that is already on the host, not even with the `latest` tag; step 3 pulls it.

- Idle runners that were already running keep the old image until they have run a job. To replace them now, open the pool's page and choose **Terminate** in the menu of each idle runner.
- A pool whose **Runner Image** names a version tag stays on that version, and **Check for Updates** reports it as up to date. Click **Edit Configuration**, change **Runner Image** to the new tag and save; its idle runners are then replaced.

### Backups

State lives in `/var/lib/runnero`, owned by the `runnero` system user with mode `0750`: the database, automatic snapshots (every 6 hours, 7 kept by default, under `/var/lib/runnero/backups/`), logs and Tailscale state. A complete backup is:

1. a copy of `/var/lib/runnero`, and
2. the encryption key, stored separately (see [Encryption key](Encryption-Key)).

The restore procedure is in [docs/backup-and-recovery.md](https://github.com/noosxe/runnero/blob/v1.0.0-rc.2/docs/backup-and-recovery.md).

## Moving from Docker Compose

Copy the contents of the `supervisor-data` volume into the data directory **before the service first starts**. Without the Tailscale state, the host joins your tailnet as a new machine, `runnero-1`, and the webhook URL changes. The steps assume the Compose stack runs on the same host.

Do steps 1 to 4 first, using the **same encryption key** as in your Docker Compose `.env` and carrying over its other secrets and settings.

The destination must be empty. If the service has already started once, stop it and move the directory's contents aside, so that its database journal is not mixed with the copied database.

1. Stop the Compose stack. The volume is kept:

   ```bash
   cd /opt/runnero && sudo docker compose down
   ```

2. Copy the volume's contents. Keep the `/.` at the end of the source path: it also gives the data directory the container user as its owner. With impermanence, use `/persist/var/lib/runnero` as the destination in both commands:

   ```bash
   sudo mkdir -p /var/lib/runnero
   ```

   ```bash
   vol=$(sudo docker volume inspect -f '{{.Mountpoint}}' supervisor-data) && [ -n "$vol" ] && sudo cp -a "$vol/." /var/lib/runnero/
   ```

   If this prints an error, stop and fix it before you continue.

3. Continue with step 5. At service start, systemd sees that the data directory is not owned by `runnero` and changes the ownership of everything in it.

**Check** (after step 5): `sudo ls -ln /var/lib/runnero` shows the files with the user ID that `id -u runnero` prints. If they still have another owner (for example, you copied them another way), run `sudo chown -R runnero:runnero /var/lib/runnero` and `sudo systemctl restart runnero`.
