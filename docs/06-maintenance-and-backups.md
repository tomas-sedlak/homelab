# 6. Maintain and back up the server

## Update Debian

Apply package updates regularly and review the package list before confirming:

~~~sh
sudo apt update
sudo apt full-upgrade
~~~

Reboot when a kernel or core system update requires it. After reboot, check Docker and the Compose services:

~~~sh
sudo systemctl status docker
sudo docker compose ps
~~~

Automatic security updates are configured in [server security](02-secure-server.md). Review their logs and reboot status periodically.

## Update containers

Watchtower checks running containers every 24 hours. It can update an image when its configured tag points to a newer image. For version-pinned services, review upstream release notes, update the image tag in the relevant file under `apps/`, then pull and recreate that service:

~~~sh
sudo docker compose --profile PROFILE pull SERVICE_NAME
sudo docker compose --profile PROFILE up -d SERVICE_NAME
sudo docker compose --profile PROFILE logs --tail=100 SERVICE_NAME
~~~

Replace `PROFILE` and `SERVICE_NAME` with the service's Compose profile and name. For example, use `monitoring` and `grafana` to update Grafana.

## Check the server

~~~sh
sudo docker compose ps
sudo docker compose --profile PROFILE logs -f SERVICE_NAME
sudo systemctl status docker ssh tailscaled fail2ban unattended-upgrades
sudo ufw status verbose
df -h
free -h
~~~

Replace `PROFILE` and `SERVICE_NAME` with an active Compose profile and service. Check the service logs when a container is unhealthy or does not start.

## Back up configuration and service data

Include these items in the backup plan:

- The repository, including Compose files and monitoring configuration.
- The server's `.env`, which contains credentials.
- The full `appdata/` directory, which contains persistent service state.
- Logical PostgreSQL dumps and the credentials needed to restore project databases.
- Private notes for the hostname, reserved address, storage mounts, and firewall rules.

Keep backups outside the public Git repository and store at least one copy away from the server. Encrypt backups containing credentials or personal files, restrict access, and protect recovery keys separately.

Use application-aware procedures for Nextcloud and MariaDB so the files and database represent a consistent point in time. Back up Immich's library and database together. For project PostgreSQL databases, use `pg_dump`; the [project database guide](07-project-database.md) shows an example. A raw copy of a live database directory may not be usable. For ordinary file-level copies, stop the related service and preserve file ownership and permissions.

Periodically restore a backup to a separate test location. Keep the restore procedure with the backups so recovery steps are available if the server is unavailable.

## Restore on a replacement host

1. Install Debian, secure SSH and Tailscale, and install Docker by following guides 1–3.
2. Restore the repository and protected `.env` file. Set `.env` permissions back to `600`.
3. Restore `appdata/` using the backup procedure, preserving ownership and permissions.
4. Start the service profiles using the [deployment guide](04-deploy-homelab.md).
5. Check container health, logs, external hostnames, Nextcloud files, Immich media, and database-backed content.
