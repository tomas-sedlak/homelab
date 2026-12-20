# Documentation

## Guides

| Guide | Use it to |
| --- | --- |
| [01 · Install Debian](01-install-debian.md) | Set up the operating system and admin account |
| [02 · Secure server access](02-secure-server.md) | Configure SSH keys, Tailscale, automatic security updates, and UFW |
| [03 · Install Docker](03-install-docker.md) | Install Docker Engine and Compose |
| [04 · Deploy services](04-deploy-homelab.md) | Configure environment values, routing, and Compose profiles |
| [05 · SFTP file access](05-sftp-file-access.md) | Browse and transfer server files from a desktop app |
| [06 · Maintenance and backups](06-maintenance-and-backups.md) | Update services, check health, and plan recovery |
| [07 · Project database](07-project-database.md) | Create project databases and connect with DBeaver |

## Service map

![Homelab service layout showing public ingress, private admin access, monitoring, and appdata host directories](images/architecture.svg)

| Group | Services | Access |
| --- | --- | --- |
| Ingress | Cloudflare Tunnel, Traefik, Docker socket proxy | One wildcard tunnel route sends subdomains to Traefik. Admin routes use the server's Tailscale address. |
| Files and photos | Nextcloud, MariaDB, Redis, cron; Immich, PostgreSQL, Valkey, machine learning | Nextcloud and Immich web apps use Cloudflare Tunnel. |
| Monitoring | Prometheus, Grafana, node-exporter | Grafana is available through a private Traefik route on Tailscale; metrics services stay on internal networks. |
| Management | Portainer | Optional private Traefik route on Tailscale. |
| Updates | Watchtower | Checks running containers every 24 hours. |
| Project database | PostgreSQL | Optional; port 5432 is bound to the server's Tailscale address. |

Service definitions and Compose profiles are in `apps/`. Persistent service state is stored on the server under the path set by `DOCKER_DIRECTORY` in `.env`.
