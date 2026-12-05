# Homelab server documentation

Use these guides in order when building a new server. For routine work, use the maintenance guide or search by the headings below.

This is a public repository. Only commit configuration that is safe to share openly. Never commit the server's .env, real files in secrets/, SSH private keys, backups, logs, or private host notes.

## Guides

| Order | Guide | Covers |
| --- | --- | --- |
| 1 | [Install Debian](01-install-debian.md) | OS installation, hostname and username conventions, admin account, network, and first updates |
| 2 | [Secure server access](02-secure-server.md) | SSH keys, Tailscale VPN, password login, automatic updates, and UFW |
| 3 | [Install Docker Engine](03-install-docker.md) | Docker's signed APT repository, Engine, Buildx, and Compose |
| 4 | [Configure and deploy the homelab](04-deploy-homelab.md) | Secrets, Cloudflare Tunnel, service profiles, Tailscale access, and Portainer |
| 5 | [Maintain and back up the server](05-maintenance-and-backups.md) | Updates, logs, storage, backups, and recovery |

## Service overview

![Homelab service layout showing public ingress, private admin access, monitoring, and appdata host directories](images/architecture.svg)

| Group | Services | Access |
| --- | --- | --- |
| Ingress | Cloudflare Tunnel, Traefik, Docker socket proxy | Tunnel routes Nextcloud web traffic to Traefik; no host web port is published |
| Monitoring | Prometheus, Grafana, node-exporter | Grafana is bound to loopback and accessed through Tailscale SSH forwarding; Prometheus and node-exporter stay on internal networks |
| Nextcloud | Nextcloud, MariaDB, Redis, cron | Nextcloud is served through the tunnel |
| Management | Portainer | Optional; bound to 127.0.0.1:9443 and accessed through Tailscale SSH forwarding |
| Updates | Watchtower | Checks running containers every 24 hours |

Compose profiles are defined in the service files under apps/. The root Compose file includes the built-in service definitions and declares their shared networks and secrets. Apps deployed as separate Portainer stacks use host bind mounts under `appdata/` for persistent state.

## Important data locations

![Deployment flow from host setup through backups and restore](images/deployment-flow.svg)

Application state uses host bind mounts under `appdata/`, rooted at the absolute `DOCKER_DIRECTORY` path in `.env`. Built-in data paths are `portainer`, `prometheus`, `grafana`, `nextcloud/html`, and `nextcloud/database`. This makes each service's files visible in one predictable host directory, as in the reference repository. The `appdata/` directory is ignored by Git and belongs in the backup plan.

For user-created apps, use one host directory per independent data store, such as `appdata/myapp` and `appdata/myapp/database`. Mount each at the path documented by that app. Reuse one directory across services only when they must share the same files, such as Nextcloud's web and cron containers. Record every added directory in the backup plan.

Keep the repository configuration, the server's .env file, and the real files in secrets/ in the backup plan. Secrets need encrypted, access-controlled storage. See [maintenance and backups](05-maintenance-and-backups.md).

## Search terms

Useful terms used consistently in these docs: Debian, Trixie, SSH, SSH key, Tailscale, MagicDNS, PasswordAuthentication, UFW, Docker Engine, Docker Compose, Cloudflare Tunnel, Traefik, Nextcloud, MariaDB, Prometheus, Grafana, Portainer, Watchtower, appdata, bind mount, backup, restore.
