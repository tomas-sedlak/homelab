# 4. Configure and deploy the homelab

Complete the [Debian setup](01-install-debian.md), [server security](02-secure-server.md), and [Docker installation](03-install-docker.md) guides first. Run the commands below from the repository root; they use `sudo` because Docker daemon access grants root-level control of the host.

![Deployment flow from host setup through backups and restore](images/deployment-flow.svg)

## 4.1 Clone the repository

Use `/opt/homelab` for the checkout. Replace `ADMIN_USER` with the Linux account created during installation so that account can edit the files without running Git as root:

~~~sh
sudo install -d -o ADMIN_USER -g ADMIN_USER /opt/homelab
git clone https://github.com/tomas-sedlak/homelab.git /opt/homelab
cd /opt/homelab
~~~

The SFTP guide explains how to browse this directory from a desktop file-transfer app. Use Git to retrieve repository changes, and review them before applying them to running services.

## 4.2 Configure environment and storage

Create the private environment file and restrict its permissions:

~~~sh
cp .env.example .env
chmod 600 .env
~~~

Set `DOCKER_DIRECTORY` to `/opt/homelab`, `DOMAIN_NAME` to the domain for this server, and `TAILSCALE_IPV4` to the address from `sudo tailscale ip -4`. Set `PUBLIC_BIND_IPV4` to the server's LAN IPv4 address that receives router port forwards; reserve that address in the router's DHCP settings. Set `ACME_EMAIL` to an email address for Let's Encrypt certificate notices.

Set unique values for `CLOUDFLARE_TUNNEL_TOKEN`, `NEXTCLOUD_DB_PASSWORD`, `NEXTCLOUD_DB_ROOT_PASSWORD`, `IMMICH_DB_PASSWORD`, and `PROJECT_DB_ADMIN_PASSWORD`. Replace each `REPLACE_WITH_...` placeholder. Keep `.env` mode `600`; restrict access to the server and to backups containing it.

Create the persistent directories from the repository root. Prometheus runs as UID 65534 and Grafana as UID 472, so give those directories to their container users:

~~~sh
mkdir -p appdata/portainer appdata/prometheus appdata/grafana appdata/traefik \
  appdata/nextcloud/database appdata/nextcloud/html \
  appdata/immich/library appdata/immich/database appdata/immich/model-cache \
  appdata/postgresql
touch appdata/traefik/acme.json
chmod 600 appdata/traefik/acme.json
sudo chown 65534:65534 appdata/prometheus
sudo chown 472:472 appdata/grafana
~~~

## 4.3 Configure Cloudflare Tunnel

Create or select a Cloudflare Tunnel and put its token in `CLOUDFLARE_TUNNEL_TOKEN` in `.env`. In the tunnel's **Published application routes**, add one route for `*.YOUR_DOMAIN` to `http://traefik:80`, replacing `YOUR_DOMAIN` with the domain set in `.env`. Traefik uses each request's hostname to choose the app, so this covers `nextcloud.YOUR_DOMAIN`, `immich.YOUR_DOMAIN`, and other subdomains without adding another tunnel route. It does not cover the domain apex (`YOUR_DOMAIN`). Cloudflare documents [wildcard tunnel hostnames](https://developers.cloudflare.com/tunnel/features/locally-managed-tunnels/configuration-file/#wildcards).

A wildcard route may not create its DNS record automatically. If there is no wildcard record already, add a proxied CNAME in the domain's DNS settings with name `*` and target `<TUNNEL_ID>.cfargotunnel.com`, using the tunnel ID shown in Cloudflare. See [Cloudflare's wildcard DNS instructions](https://developers.cloudflare.com/dns/manage-dns-records/reference/wildcard-dns-records/).

For `immich.YOUR_DOMAIN` and `nextcloud.YOUR_DOMAIN`, add exact-name **DNS-only** A records pointing to your router's public IPv4 address. These records take precedence over the proxied wildcard and send uploads directly to your server, bypassing Cloudflare's upload limit. Traefik allows 10 minutes to receive an HTTPS request body for large uploads, matching Immich's current Traefik guidance. In your router, forward TCP port 443 to the server's LAN IPv4 address set as `PUBLIC_BIND_IPV4`. Traefik uses Let's Encrypt's TLS-ALPN challenge on that port, so no public port 80 forward is needed. These two services are public and do not receive Cloudflare Access protection. If your public IPv4 changes, update both records; if you use public IPv6, add matching AAAA records only when the server is reachable on IPv6 port 443.

In the Cloudflare zone, enable **Always Use HTTPS** and add a 301 redirect from `www.YOUR_DOMAIN` to `YOUR_DOMAIN`, preserving the path and query string. Cloudflare's [WWW-to-root redirect example](https://developers.cloudflare.com/rules/url-forwarding/examples/redirect-www-to-root/) shows the rule setup. Redirect rules require proxied DNS records; the wildcard record covers `www`, but the apex needs its own proxied record if Cloudflare should receive requests for it.

The wildcard sends matching subdomains to Traefik over the Cloudflare Tunnel. Keep the Immich and Nextcloud DNS-only records above, and add exact-name DNS-only A records for `grafana.YOUR_DOMAIN` and `portainer.YOUR_DOMAIN` pointing to `TAILSCALE_IPV4`; those admin routes remain reachable only over Tailscale.

## 4.4 Start the service profiles

Start the tunnel and reverse proxy first:

~~~sh
sudo docker compose --profile ingress up -d
~~~

Start monitoring, Nextcloud, and Immich:

~~~sh
sudo docker compose --profile monitoring up -d
sudo docker compose --profile nextcloud up -d
sudo docker compose --profile immich up -d
~~~

Start the optional shared project database after setting `TAILSCALE_IPV4` as described in section 4.5:

~~~sh
sudo docker compose --profile database up -d
~~~

Portainer is optional. Start it when needed, then start Watchtower if you want automatic image checks:

~~~sh
sudo docker compose --profile management up -d portainer
sudo docker compose --profile updates up -d
~~~

Check container status and logs:

~~~sh
sudo docker compose ps
sudo docker compose logs --tail=100
~~~

Open `https://nextcloud.YOUR_DOMAIN` and `https://immich.YOUR_DOMAIN`. On a fresh Nextcloud data directory, complete the setup wizard to create the admin account; the configured MariaDB connection is supplied automatically. Existing Nextcloud data keeps its current admin account. Immich's initial admin account is created in its web interface. On a fresh Grafana data directory, sign in with `admin` for both username and password, then set a unique password when prompted. If Grafana was already initialized, its saved password remains in effect; sign in with it and change it in Grafana. Grafana's Prometheus data source and dashboards are provisioned automatically.

## 4.5 Reach private admin routes over Tailscale

Traefik listens on `TAILSCALE_IPV4:80` for private admin routes and on `PUBLIC_BIND_IPV4:443` for Immich and Nextcloud. Set `TAILSCALE_IPV4` to the result of `sudo tailscale ip -4`. Add exact-name DNS A records for `grafana.YOUR_DOMAIN` and `portainer.YOUR_DOMAIN` pointing to that address. Keep these records DNS-only (unproxied) by Cloudflare so they take precedence over the wildcard tunnel DNS record; a client must be connected to the tailnet to reach them.

With ingress and monitoring running from section 4.4, open `http://grafana.YOUR_DOMAIN` from a Tailscale-connected device. Start Portainer with `sudo docker compose --profile management up -d portainer` when you need it, then open `http://portainer.YOUR_DOMAIN`. Portainer's internal HTTPS endpoint is proxied by Traefik, so the browser uses the HTTP URL. Restrict tailnet access to devices and accounts you trust.

If an app must be available to a device outside Tailscale, put a [Cloudflare Access policy](https://developers.cloudflare.com/cloudflare-one/access-controls/applications/http-apps/) limited to your identity in front of it before adding a tunnel route.

## 4.6 Storage and separate Portainer stacks

Built-in services keep persistent data in host bind mounts under `${DOCKER_DIRECTORY}/appdata/`. The service files under `apps/` define the paths. `docker compose down` stops containers but leaves bind-mounted files in place. Include the whole `appdata/` tree in the backup plan; see [maintenance and backups](06-maintenance-and-backups.md).

For a separate Portainer stack, use a distinct host directory for each app's persistent data, such as `${DOCKER_DIRECTORY}/appdata/myapp`. Join the shared Traefik network to route a web app:

~~~yaml
services:
  myapp:
    image: ghcr.io/owner/myapp:1.0.0
    restart: unless-stopped
    volumes:
      - ${DOCKER_DIRECTORY:?Set DOCKER_DIRECTORY in the stack environment}/appdata/myapp:/var/lib/myapp
    networks: [traefik]
    labels:
      traefik.enable: "true"
      traefik.docker.network: traefik
      traefik.http.routers.myapp.rule: 'Host("myapp.example.com")'
      traefik.http.routers.myapp.entrypoints: web
      traefik.http.services.myapp.loadbalancer.server.port: "8080"

networks:
  traefik:
    external: true
    name: traefik
~~~

Set `DOCKER_DIRECTORY` in the Portainer stack environment to the same absolute path as the server's `.env`. Replace the hostname, app port, and container data path with the values documented by the app. Remove the volume if the app does not need persistent data. Add a `database` network only when the app needs the shared PostgreSQL service; see the [project database guide](07-project-database.md).

The wildcard tunnel route already sends public app hostnames to `http://traefik:80`; no additional tunnel route is needed. A Traefik `Host(...)` rule for a new subdomain will make that app reachable through Cloudflare. Put a [Cloudflare Access policy](https://developers.cloudflare.com/cloudflare-one/access-controls/applications/http-apps/) in front of apps that should require sign-in. In Portainer, choose **Stacks → Add stack → Git Repository**, enter the repository and Compose path, and enable GitOps polling if you want changes to deploy automatically. Add private registry credentials in Portainer, not in Compose or Git. Portainer deploys the Compose file; build and publish the app image separately. Use a new image tag for each release.

See Portainer's [Git stack setup](https://docs.portainer.io/user/docker/stacks/add) for its current interface.
