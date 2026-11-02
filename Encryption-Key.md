# Encryption key

The supervisor needs one mandatory secret: the **encryption key** (`SUPERVISOR_DB_ENCRYPTION_KEY`). It encrypts stored credentials, such as GitHub App private keys and tokens, in the supervisor database. The supervisor refuses to start without it.

## Prerequisites

- `openssl` on the machine where you generate the key (any tool that prints 32 random bytes as base64 works).
- A place to keep a copy of the key **outside** the supervisor's data directory, for example a password manager or your secret manager.

## Steps

1. Generate the key:

   ```bash
   openssl rand -base64 32
   ```

   **Check:** the output is one line of 44 characters ending in `=`. The supervisor accepts any value of at least 32 bytes.

2. Save a copy of the key in your password manager or secret manager.

   **Check:** you can retrieve the key from there without access to the supervisor host.

3. Give the key to the supervisor. How depends on the installation method:
   - Docker Compose: [Docker Compose, step 2](Installation-Docker-Compose#2-create-the-env-file)
   - NixOS: [NixOS, step 3](Installation-NixOS#3-create-the-secret-environment-file)

> [!WARNING]
> Set the key **before the first start** and never change it afterwards. If the key is changed or lost:
> - every stored credential becomes undecryptable, and runner pools show the diagnostic `AUTH_DECRYPTION_FAILED`;
> - database backups cannot be restored.
>
> Never store the key next to the database or inside its backups. Anyone holding both can decrypt the credentials.

## Next

Install the supervisor: [Docker Compose](Installation-Docker-Compose) or [NixOS](Installation-NixOS).
