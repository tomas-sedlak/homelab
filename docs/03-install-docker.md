# 3. Install Docker Engine

Install Docker from Docker's official Debian APT repository. This installs the Docker Engine, CLI, Buildx plugin, and Compose plugin required by this repository.

The commands below follow Docker's current [Debian installation guide](https://docs.docker.com/engine/install/debian/). Use that guide if the Debian release or package instructions have changed.

## 3.1 Add Docker's signing key and APT repository

~~~
sudo apt update
sudo apt install ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/debian/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc
~~~

Add the stable repository for the Debian release running on the server:

~~~
sudo tee /etc/apt/sources.list.d/docker.sources >/dev/null <<EOF
Types: deb
URIs: https://download.docker.com/linux/debian
Suites: $(. /etc/os-release && echo "$VERSION_CODENAME")
Components: stable
Architectures: $(dpkg --print-architecture)
Signed-By: /etc/apt/keyrings/docker.asc
EOF
~~~

## 3.2 Install and start Docker

~~~
sudo apt update
sudo apt install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
sudo systemctl enable --now docker
~~~

Verify that Docker works and that Compose is available:

~~~
sudo docker run --rm hello-world
docker compose version
~~~

The root Compose file uses the Compose include feature and requires Docker Compose 2.20.3 or newer.

## 3.3 Keep Docker access limited

Use sudo for Docker commands, as shown throughout these guides. Do not add an account to the docker group unless you accept that membership grants root-level control of the host. Docker's [post-installation guide](https://docs.docker.com/engine/install/linux-postinstall/) explains the security impact.

Do not enable remote access to the Docker daemon over TCP. Administer Docker through SSH. The project's Traefik HTTP port is bound only to the server's Tailscale IPv4 address; Grafana and Portainer use private Traefik routes through that address.
