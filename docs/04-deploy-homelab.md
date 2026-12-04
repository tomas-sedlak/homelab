# 4. Configure and deploy the homelab

This guide configures the repository and starts its services. Complete [server setup](01-install-debian.md), [server hardening](02-secure-server.md), and [Docker installation](03-install-docker.md) first.

Run the Compose commands from the root of this repository. They use sudo because membership in Docker's group grants root-level access.

## 4.1 Copy the repository to the server

Clone the public repository to a persistent directory on the server, then enter it:

~~~
git clone https://github.com/tomas-sedlak/homelab.git
cd homelab
~~~

Git is installed in the host security setup. Edit the Compose files and non-secret configuration in this checkout as needed. To retrieve later changes from GitHub, run git pull from this directory and review the changes before applying them. Keep real passwords and tokens only in the server's .env and secrets files; never commit them.

## 4.2 Configure the domain and secrets

Create the environment file:

~~~
cp .env.example .env
chmod 600 .env
~~~

Set DOMAIN_NAME to the domain used for this server and set NEXTCLOUD_ADMIN_USER to the initial Nextcloud admin name.

Create the secret files from the templates:

~~~
install -d -m 700 secrets
for template in secrets/*.example; do cp "$template" "${template%.example}"; done
chmod 644 secrets/*
~~~

Edit these files and replace each example value:

- secrets/cloudflare_tunnel_token
- secrets/grafana_admin_password
- secrets/nextcloud_admin_password
- secrets/nextcloud_db_password
- secrets/nextcloud_db_root_password

The templates are safe to store in Git; the real files without the .example suffix are ignored. Compose mounts the real files as container secrets, but the source files remain on the server. Keep the secrets directory restricted and include it in encrypted backups.

For an existing deployment, copy the exact current token and passwords into their matching secret files. Keep both Nextcloud database passwords unchanged so they continue to match the existing database volume. Remove old secret values from .env after they have been moved.

## 4.3 Configure Cloudflare Tunnel

Create or select a Cloudflare Tunnel and put its token in secrets/cloudflare_tunnel_token.

In the tunnel's Public Hostnames settings, route this name to http://traefik:8080:

- nextcloud.YOUR_DOMAIN

Replace YOUR_DOMAIN with the domain set in .env. Grafana and Portainer are private admin tools; access them through Tailscale and SSH port forwarding as described in section 4.5. Remove any older Grafana or Portainer hostnames from the tunnel. The tunnel provides the Nextcloud route; the Compose stack does not publish a public web port on the host.

## 4.4 Start the service groups

The service profiles are ingress, monitoring, nextcloud, updates, and management. Start each main group separately:

Start the tunnel and reverse proxy:

~~~
sudo docker compose --profile ingress up -d
~~~

Start monitoring:

~~~
sudo docker compose --profile monitoring up -d
~~~

Start Nextcloud, its database and cache, and scheduled jobs:

~~~
sudo docker compose --profile nextcloud up -d
~~~

Start automatic image updates after the other groups:

~~~
sudo docker compose --profile updates up -d
~~~

Check that containers are running:

~~~
sudo docker compose ps
sudo docker compose logs -f
~~~

Open https://nextcloud.YOUR_DOMAIN. Grafana's Prometheus datasource and dashboards are provisioned automatically. The first Nextcloud admin account uses NEXTCLOUD_ADMIN_USER from .env and the password in secrets/nextcloud_admin_password.

## 4.5 Access Grafana and Portainer over Tailscale

Grafana and Portainer listen on the server's loopback interface only. From a computer connected to the same Tailscale network, open an SSH tunnel to the server. Keep this command running while using either UI:

~~~
ssh -N -L 3000:127.0.0.1:3000 -L 9443:127.0.0.1:9443 ADMIN_USER@TAILSCALE_IP
~~~

Open Grafana at http://localhost:3000. Portainer is optional; start it with `sudo docker compose --profile management up -d portainer`, then open https://localhost:9443. Portainer uses its own HTTPS endpoint. The Tailscale address is shown by `sudo tailscale ip -4` on the server; the SSH key and firewall setup are covered in [server security](02-secure-server.md).

If you need to open a UI from a device that cannot join Tailscale, put a [Cloudflare Access policy](https://developers.cloudflare.com/cloudflare-one/access-controls/applications/http-apps/) in front of that specific app before adding a tunnel route. Do not add a public tunnel hostname without an Access allow policy limited to your identity.

## 4.6 Data and Compose profiles

Application data is stored in named Docker volumes. Running docker compose down stops the containers but keeps their volumes. Do not add -v unless you intend to delete all volumes declared by this project.

The built-in services' shared networks, volumes, and secrets live in docker-compose.yml. Their service definitions are under apps/. A user-created Portainer stack is a separate Compose project, so declare that app's named volumes in its own Compose file. The Docker socket proxy is part of ingress and filters Docker API access for Traefik. Watchtower needs direct Docker socket access to update containers.

If the old local Registry was already deployed, removing its Compose definition does not remove its existing container or `homelab_registry_data` volume. Find the old container with `sudo docker ps -a --filter label=com.docker.compose.service=registry`, then remove the identified container with `sudo docker rm --force CONTAINER_NAME`. Keep or remove its volume only after deciding whether any stored images are still needed.

## 4.7 Deploy an app from GitHub with Portainer

An app Compose file should use an image hosted by a container registry such as GitHub Container Registry or Docker Hub, join the shared Traefik network, and label the service for routing. For example:

~~~yaml
services:
  myapp:
    image: ghcr.io/owner/myapp:1.0.0
    restart: unless-stopped
    volumes:
      - myapp_data:/var/lib/myapp
    networks: [edge]
    labels:
      traefik.enable: "true"
      traefik.docker.network: homelab_edge
      traefik.http.routers.myapp.rule: 'Host("myapp.example.com")'
      traefik.http.routers.myapp.entrypoints: web
      traefik.http.services.myapp.loadbalancer.server.port: "8080"

networks:
  edge:
    external: true
    name: homelab_edge

volumes:
  myapp_data:
~~~

Change the hostname, application port, and `/var/lib/myapp` to the app's documented data directory. Remove the volume mount if the app does not need persistent data. For an app with a database, use a separate named volume such as `db_data` for the database's data directory. Keep the Portainer stack name stable: Compose scopes these volumes to the stack's project name, so changing that name can make the app start with a new, empty volume. Reuse a volume across services only when those services must share the same files.

In Cloudflare Tunnel, route that hostname to http://traefik:8080.

In Portainer:

1. If the image is private, add its registry and read-only credentials in Portainer. Do not put registry tokens in Compose files or Git.
2. Choose Stacks, then Add stack, then Git Repository.
3. Enter the GitHub repository and Compose file path. Add GitHub credentials if the repository is private.
4. Enable GitOps updates with polling.
5. When releasing, publish a new image tag to the registry, update the tag in the GitHub Compose file, and commit. Portainer detects the commit and redeploys the stack.

Portainer GitOps deploys the Compose file; it does not build and publish the app image. Build and push the image separately. Prefer a new image tag per release. If you reuse a tag, enable Re-pull image.

See Portainer's [Git stack setup](https://docs.portainer.io/user/docker/stacks/add).
