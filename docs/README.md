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

| Group | Services | Access |
| --- | --- | --- |
| Ingress | Cloudflare Tunnel, Traefik, Docker socket proxy | Tunnel routes Nextcloud web traffic to Traefik; no host web port is published |
| Monitoring | Prometheus, Grafana, node-exporter | Grafana is bound to loopback and accessed through Tailscale SSH forwarding; Prometheus and node-exporter stay on internal networks |
| Nextcloud | Nextcloud, MariaDB, Redis, cron | Nextcloud is served through the tunnel |
| Management | Portainer | Optional; bound to 127.0.0.1:9443 and accessed through Tailscale SSH forwarding |
| Updates | Watchtower | Checks running containers every 24 hours |

Compose profiles are defined in the service files under apps/. The root Compose file includes the built-in service definitions and declares their shared networks, volumes, and secrets. Apps deployed as separate Portainer stacks have their own Compose project and declare their own volumes.

## Important data locations

Docker stores application state in named volumes. The built-in volume keys are declared in docker-compose.yml: portainer_data, prometheus_data, grafana_data, nextcloud_data, and nextcloud_db. Docker Compose adds the project name to the actual volume name (for this project, normally `homelab_`). A separate Portainer stack should declare its own named volumes in its Compose file; Compose scopes them to that stack's project name. Keep the stack name stable so the volume names remain predictable.

For user-created apps, use one named volume per independent data store, such as `app_data` and `db_data`. Mount each at the data path documented by that app. Reuse one volume across services only when they must read or write the same files, such as a web service and its cron worker. Prefer named volumes for app data; use a host bind mount only when you specifically need a fixed host path or direct host access. Record every added volume in the backup plan.

Keep the repository configuration, the server's .env file, and the real files in secrets/ in the backup plan. Secrets need encrypted, access-controlled storage. See [maintenance and backups](05-maintenance-and-backups.md).

## Search terms

Useful terms used consistently in these docs: Debian, Trixie, SSH, SSH key, Tailscale, MagicDNS, PasswordAuthentication, UFW, Docker Engine, Docker Compose, Cloudflare Tunnel, Traefik, Nextcloud, MariaDB, Prometheus, Grafana, Portainer, Watchtower, named volume, backup, restore.
