# Install on NixOS

This page installs the supervisor as a native systemd service with the `services.runnero` NixOS module from the Runnero flake. The flake builds the supervisor from source. Runners still run as Docker containers, and the supervisor pulls their **runner image** (`ghcr.io/noosxe/runnero`) from GHCR; nothing is built locally for runners.

## Prerequisites

- A NixOS host (`x86_64-linux` or `aarch64-linux`) configured with a **flake**. The module is tested against `nixpkgs-unstable`, which the Runnero flake pins.
- **Docker** on the host. The module requires `virtualisation.docker.enable = true` (step 2). Podman is not supported.
- Your **encryption key** from [Encryption key](Encryption-Key).
- A way to put a secret file on the host outside the Nix store. This page shows [sops-nix](https://github.com/Mic92/sops-nix) and a manual alternative.

## Placeholders

| Placeholder | Value |
| --- | --- |
| `<HOSTNAME>` | The name of your `nixosConfigurations` entry |
| `<ENCRYPTION_KEY>` | The key from [Encryption key](Encryption-Key) |
| `<HOST>` | The hostname or IP address of the NixOS host |

## 1. Add the Runnero flake input

In the `flake.nix` of your host configuration, add the `runnero` input and its module:

```nix
{
  inputs = {
    nixpkgs.url = "github:NixOS/nixpkgs/nixos-unstable";
    runnero.url = "github:noosxe/runnero";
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
> `github:noosxe/runnero` follows the `main` branch, because no release tag contains the NixOS module yet. Your `flake.lock` pins the exact revision. This page will switch to a release tag once one ships with the module.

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

1. Set up sops-nix with an age or GPG key, following the [sops-nix README](https://github.com/Mic92/sops-nix). Add its input and module to `flake.nix`:

   ```nix
   inputs.sops-nix.url = "github:Mic92/sops-nix";
   ```

   ```nix
   modules = [
     sops-nix.nixosModules.sops
     runnero.nixosModules.default
     ./configuration.nix
   ];
   ```

   Also add `sops-nix` to the `outputs = { nixpkgs, runnero, sops-nix, ... }:` arguments.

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
     sops.defaultSopsFile = ./secrets/runnero.yaml;

     sops.secrets.runnero-db-key.restartUnits = [ "runnero.service" ];

     sops.templates."runnero.env".content = ''
       SUPERVISOR_DB_ENCRYPTION_KEY=${config.sops.placeholder.runnero-db-key}
     '';

     services.runnero.environmentFile = config.sops.templates."runnero.env".path;
   }
   ```

   To add another secret later, add a `sops.secrets.<name>` entry and one more `SUPERVISOR_…=${config.sops.placeholder.<name>}` line to the template.

### Option B: a file you manage by hand

1. Create the file as root with mode `0600`:

   ```bash
   sudo install -d -m 700 /etc/runnero
   sudo install -m 600 /dev/null /etc/runnero/runnero.env
   echo 'SUPERVISOR_DB_ENCRYPTION_KEY=<ENCRYPTION_KEY>' | sudo tee /etc/runnero/runnero.env > /dev/null
   ```

   **Check:** `sudo ls -l /etc/runnero/runnero.env` shows `-rw------- 1 root root`.

2. Point the module at it in `configuration.nix`. Use a **string**, not a Nix path literal; a path literal would copy the secret into the store:

   ```nix
   {
     services.runnero.environmentFile = "/etc/runnero/runnero.env";
   }
   ```

## 4. Configure the service

Add to `configuration.nix`:

```nix
{
  services.runnero = {
    enable = true;
    openFirewall = true; # open the Web UI port to other hosts
    settings = {
      port = 8090;
      log-level = "info";
    };
  };
}
```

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
| `data-dir` | `"/var/lib/runnero"` | Read-only. The data directory is fixed. |

> [!WARNING]
> Never put secrets in `settings`: the rendered file is world-readable in the Nix store. The module refuses to build when `settings` contains `db-encryption-key`, `webhook-github-secret` or `tailscale-auth-key`. Put them in the secret environment file from step 3.

## 5. Build and switch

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

Open `http://<HOST>:8090/` and create the administrator account: [First login](First-Login).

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
> `nixos-rebuild switch` restarts the service whenever the package or `settings` change. A restart fails jobs that are running on this host at that moment. To restart at a time you choose, set `systemd.services.runnero.restartIfChanged = false;` and run `sudo systemctl restart runnero` yourself.

### Upgrade

```bash
nix flake update runnero
sudo nixos-rebuild switch --flake .#<HOSTNAME>
```

**Check:** `sudo runnero-admin version` prints the new version.

### Backups

State lives in `/var/lib/runnero`, owned by the `runnero` system user with mode `0750`: the database, automatic snapshots (every 6 hours, 7 kept by default, under `/var/lib/runnero/backups/`), logs and Tailscale state. A complete backup is:

1. a copy of `/var/lib/runnero`, and
2. the encryption key, stored separately (see [Encryption key](Encryption-Key)).

The restore procedure is in [docs/backup-and-recovery.md](https://github.com/noosxe/runnero/blob/main/docs/backup-and-recovery.md).
