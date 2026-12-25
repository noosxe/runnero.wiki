# Security

This page explains the access the supervisor needs and how to limit it. It applies to both installation methods.

## Docker Engine access is root access

The supervisor starts and removes runner containers through the host's Docker Engine socket. Access to that socket is equivalent to root on the host.

- **Docker Compose:** the container mounts `/var/run/docker.sock` read-write ([Docker Compose, step 3](Installation-Docker-Compose#3-create-docker-composeyml)).
- **NixOS:** the service joins the `docker` group through systemd `SupplementaryGroups`. The `runnero` user itself is not in the `docker` group, so `runnero-admin` and other processes running as `runnero` get no Docker access. The unit's systemd hardening (`ProtectSystem=strict`, system-call and address-family filters, `NoNewPrivileges`) limits what the supervisor can do to the host directly. It cannot limit what the supervisor can do through the Docker socket.

## Recommendations

1. Run the supervisor on a dedicated host or VM. That is the simplest boundary.
2. Check **Enable Docker-in-Docker socket access** on a runner pool only when its workflows need Docker, for example to build images. It gives those workflows the same root-equivalent access.
3. To narrow the supervisor's own Docker access, put a socket proxy in front of the engine. Set `SUPERVISOR_DOCKER_HOST` (NixOS: `settings.docker-host`) to the proxy's `tcp://` address. See [Configuration](Configuration#core).
4. Keep the encryption key out of the data directory and its backups: [Encryption key](Encryption-Key).
5. Do not publish the Web UI port to the internet. Use the tailnet UI from [Tailscale](Tailscale) or a TLS reverse proxy ([docs/10](https://github.com/noosxe/runnero/blob/v1.0.0-rc.2/docs/10-reverse-proxy-tls.md)).

## Further reading

- [README security notes](https://github.com/noosxe/runnero#-security-notes)
- [docs/05 §4: Docker socket isolation](https://github.com/noosxe/runnero/blob/v1.0.0-rc.2/docs/05-security-and-isolation.md#4-docker-socket-isolation-dood-safety)
