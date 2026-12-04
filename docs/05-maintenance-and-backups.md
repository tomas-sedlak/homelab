# 5. Maintain and back up the server

Use this guide for routine host updates, Docker service checks, backups, and recovery planning.

## 5.1 Update Debian

Apply package updates regularly:

~~~
sudo apt update
sudo apt full-upgrade
~~~

Read the package list before confirming upgrades. Reboot when the kernel or another core component requires it, then check that Docker and the Compose services returned:

~~~
sudo systemctl status docker
sudo docker compose ps
~~~

The unattended-upgrades service handles configured Debian security updates. Review its logs and the system's reboot status. Do not assume that an automatic package update also restarts every service or applies a new kernel.

## 5.2 Update containers

Watchtower checks running containers every 24 hours. It can update an image only when the configured tag points to a newer image. Version-pinned tags in the Compose files do not automatically move to a newer version number.

To upgrade a pinned service, update its image tag in the appropriate file under apps/, then pull and recreate that service from the repository root. Replace PROFILE with the service's Compose profile and SERVICE_NAME with its Compose service name; for example, use monitoring and grafana for Grafana:

~~~
sudo docker compose --profile PROFILE pull SERVICE_NAME
sudo docker compose --profile PROFILE up -d SERVICE_NAME
sudo docker compose --profile PROFILE ps
~~~

Review the upstream release notes before changing a major version. Check service logs after an update:

~~~
sudo docker compose --profile PROFILE logs --tail=100 SERVICE_NAME
~~~

For example, set PROFILE to nextcloud and SERVICE_NAME to nextcloud to inspect the Nextcloud web service logs.

## 5.3 Check services and the host firewall

Useful status commands:

~~~
sudo docker compose ps
sudo docker compose --profile PROFILE logs -f SERVICE_NAME
sudo systemctl status docker ssh tailscaled fail2ban unattended-upgrades
sudo ufw status verbose
df -h
free -h
~~~

Replace PROFILE with the active service profile and SERVICE_NAME with a Compose service name. Container logs are size-limited by the Compose service definitions. Use the Docker status and logs commands to diagnose startup or connection issues.

## 5.4 Back up configuration, secrets, and application data

A usable backup needs both configuration and persistent data:

- This repository, including Compose files and monitoring configuration.
- The server's .env file and real files in secrets/. Treat these as credentials.
- Every built-in Docker named volume listed in docker-compose.yml: portainer_data, prometheus_data, grafana_data, nextcloud_data, and nextcloud_db. Compose includes the project name in each actual Docker volume name.
- Every named volume declared by a user-created Portainer stack, including app files and databases. Use `sudo docker volume ls` to review the host's volume names and include newly added stack volumes in the backup plan.
- Any bind-mounted app data added later, plus notes about hostname, reserved IP, storage mounts, and firewall rules.

Keep the private backups and host notes outside the public Git repository. Do not commit backup archives, logs, exported databases, or credential files.

Store at least one backup outside the server. Encrypt backups that contain secrets or personal files, restrict access, and protect any recovery keys separately.

Use application-aware backups for Nextcloud and MariaDB so files and database contents represent a consistent point in time. A raw copy of a live database volume may not be a usable backup. Document how the backup was made and periodically restore it to a test location.

Running docker compose down keeps volumes. Running docker compose down -v removes the project's named volumes and their contents; do not use it as a normal update command.

## 5.5 Recovery outline

For a replacement host:

1. Install Debian, establish key-based SSH access, enable the firewall, and install Docker by following guides 1–3.
2. Restore the repository, .env, secrets, and any host-specific notes. Reapply restrictive file permissions.
3. Restore named-volume data using the backup tool and application procedure used to create the backup.
4. Start the service groups using [the deployment guide](04-deploy-homelab.md).
5. Check container health, logs, external hostnames, Nextcloud files, and database-backed content.

Keep the restore procedure alongside the backups. A backup that has never been restored is not yet a verified recovery plan.
