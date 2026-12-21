# 2. Secure server access

Complete this guide before installing Docker. It configures key-based SSH, puts remote administration on a private Tailscale VPN, disables SSH password login, enables automatic security updates, and turns on the firewall.

## 2.1 Install the host packages

~~~
sudo apt update
sudo apt install sudo openssh-server ca-certificates curl gnupg git ufw fail2ban unattended-upgrades
~~~

These packages provide:

- SSH server and sudo access for remote administration.
- UFW, a simple host firewall manager.
- Fail2ban, which can temporarily block repeat failed SSH logins.
- unattended-upgrades, which can install Debian security updates automatically.
- CA certificates, curl, and GnuPG, which are also needed to configure Docker's signed package repository.
- Git, which is used to clone and update this public repository.

## 2.2 Add and test an SSH key

Create an SSH key on the computer you will use to administer the server. Name the private key `~/.ssh/homelab` and protect it with a passphrase. If that file already exists, do not overwrite it; reuse it or choose another filename. For initial setup, connect from the local network or console; do not forward SSH port 22 from the router to the internet.

On the admin computer:

~~~
ssh-keygen -t ed25519 -a 64 -f ~/.ssh/homelab
~~~

Add this entry to `~/.ssh/config` on the admin computer, replacing the two uppercase values. Keep any existing entries in that file:

~~~
Host homelab
    HostName SERVER_LAN_IP
    User ADMIN_USER
    IdentityFile ~/.ssh/homelab
    IdentitiesOnly yes
~~~

Install the public key on the server and connect using the short host name:

~~~
ssh-copy-id -i ~/.ssh/homelab.pub homelab
ssh homelab
~~~

Open a second terminal and verify that the key lets you sign in. Keep the first session open until the new SSH configuration is confirmed. Make sure you can reach the server's local console in case the network or SSH configuration needs recovery.

## 2.3 Disable SSH password and root login

Create a dedicated SSH configuration file on the server:

~~~
sudo tee /etc/ssh/sshd_config.d/00-homelab-hardening.conf >/dev/null <<'EOF'
PubkeyAuthentication yes
PasswordAuthentication no
KbdInteractiveAuthentication no
PermitRootLogin no
MaxAuthTries 3
LoginGraceTime 30
EOF
~~~

Check the configuration before reloading SSH:

~~~
sudo sshd -t
sudo sshd -T | grep -E '^(pubkeyauthentication|passwordauthentication|kbdinteractiveauthentication|permitrootlogin) '
sudo systemctl reload ssh
~~~

The reported settings should show public key authentication enabled, password and keyboard-interactive authentication disabled, and root login disabled. From the second terminal, start a new SSH session and verify it still works.

This disables password authentication over SSH. It does not remove the Linux account password, which may still be needed for sudo or local-console access.

## 2.4 Install Tailscale for remote SSH

Install Tailscale on the Debian server and on each device that needs remote access. The official installer supports Debian:

~~~
curl -fsSL https://tailscale.com/install.sh | sh
sudo tailscale up
~~~

Open the authentication link shown by `tailscale up` and add the server to your tailnet. Install and sign in to Tailscale on your admin computer as well. Check the server's Tailscale address:

~~~
sudo tailscale status
sudo tailscale ip -4
~~~

On the admin computer, change `HostName` in the `homelab` entry in `~/.ssh/config` to the server's Tailscale IP or MagicDNS name. Then connect with the same short host name:

~~~
ssh homelab
~~~

This uses the key-only OpenSSH setup from the previous section over the encrypted VPN. Restrict tailnet access to your own devices and account in the Tailscale admin console. Keep the original local session open until a new SSH session over Tailscale works.

## 2.5 Configure Fail2ban for SSH

Enable the SSH jail in a local configuration file:

~~~
sudo tee /etc/fail2ban/jail.d/sshd.local >/dev/null <<'EOF'
[sshd]
enabled = true
backend = systemd
EOF
sudo systemctl enable --now fail2ban
sudo fail2ban-client status sshd
~~~

The status command should list the sshd jail. Fail2ban complements key-only login; it does not replace updates, SSH key protection, or the firewall.

## 2.6 Enable automatic security updates

Run the Debian setup prompt and enable automatic updates:

~~~
sudo dpkg-reconfigure unattended-upgrades
~~~

Choose Yes when asked. Check the service timer and review update logs periodically:

~~~
systemctl list-timers apt-daily-upgrade.timer
sudo journalctl -u unattended-upgrades
~~~

Security updates do not remove the need for planned reboots. Reboot after kernel updates or when the system reports that a restart is required.

## 2.7 Enable UFW

Allow SSH only through the Tailscale interface before enabling the firewall. Do this after confirming a new SSH session over Tailscale works. The commands below assume SSH listens on the default port 22:

~~~
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow in on tailscale0 to any port 22 proto tcp comment 'SSH over Tailscale'
sudo ufw enable
sudo ufw status verbose
~~~

If SSH uses a different port, allow that port on `tailscale0` instead. Check `sudo ufw status verbose` and confirm SSH is allowed only on the Tailscale interface. Do not configure an internet-facing router port-forward for SSH.

### Docker and UFW

Docker manages packet-filter rules for bridge networks. Published container ports can bypass UFW's normal incoming rules. This project binds Traefik's HTTP port to the server's Tailscale IPv4 address for private admin routes and its HTTPS port to the configured LAN IPv4 address for Immich and Nextcloud. Forward only TCP 443 from the router to that LAN address; do not forward SSH, database, Docker, or admin UI ports. Keep other host port mappings bound to 127.0.0.1 unless you deliberately configure and review Docker firewall rules. Do not expose the Docker API on a network port.

See Docker's [packet filtering and firewall notes](https://docs.docker.com/engine/network/packet-filtering-firewalls/) before changing published ports or firewall behavior.

## References

- [OpenSSH server configuration](https://manpages.debian.org/trixie/openssh-server/sshd_config.5.en.html)
- [Install Tailscale on Linux](https://tailscale.com/docs/install/linux)
- [Use Tailscale with your firewall](https://tailscale.com/docs/integrations/firewalls)
- [Debian unattended upgrades](https://wiki.debian.org/PeriodicUpdates)
- [UFW manual](https://manpages.debian.org/trixie/ufw/ufw.8.en.html)
- [Fail2ban jail configuration](https://manpages.debian.org/trixie/fail2ban/jail.conf.5.en.html)
