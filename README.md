# Homelab server

This repository contains the Docker Compose configuration for the homelab server. The docs cover the host from a fresh operating system install through deployment and ongoing maintenance.

## Public repository

This repository is public. Treat every committed file and its Git history as visible to anyone. Keep passwords, API tokens, private keys, backups, personal information, and private host notes out of commits. The example files must contain placeholders only. See the [public repository and secrets guidance](docs/04-deploy-homelab.md#public-repository-and-secrets).

## Start here

Follow the guides in order:

1. [Install Debian](docs/01-install-debian.md)
2. [Secure server access](docs/02-secure-server.md)
3. [Install Docker Engine](docs/03-install-docker.md)
4. [Configure and deploy the services](docs/04-deploy-homelab.md)
5. [Maintain and back up the server](docs/05-maintenance-and-backups.md)

The [documentation index](docs/README.md) includes a service overview and links to each guide.

![Homelab service layout showing public ingress, private admin access, monitoring, and appdata host directories](docs/images/architecture.svg)

## Repository layout

- docker-compose.yml: built-in service includes, shared networks, and secrets. Persistent application files live under `appdata/` on the server.
- apps/: Compose definitions for ingress, monitoring, Nextcloud, Portainer, and updates.
- .env.example: non-secret settings template.
- appdata/: per-service bind-mounted state on the server; ignored by Git.
- secrets/*.example: templates for credentials. Copy these to files without the .example suffix on the server; keep the real files out of Git.

The guides assume Debian stable, Docker Engine from Docker's official APT repository, and the Compose plugin. Review the [host setup guide](docs/01-install-debian.md) before deployment.
