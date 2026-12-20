# 5. Browse server files with SFTP

Use SFTP in a desktop file-transfer app to browse the server over SSH. It uses the same SSH account and key as server administration, so no separate FTP service or port is needed.

## Connect with FileZilla

Install [FileZilla Client](https://filezilla-project.org/download.php) and connect the computer to the server's Tailscale network first. Find the server address with `sudo tailscale ip -4` on the server, or use its MagicDNS name.

In FileZilla, open **File → Site Manager → New Site** and enter:

| Field | Value |
| --- | --- |
| Protocol | `SFTP - SSH File Transfer Protocol` |
| Host | Server's Tailscale IPv4 address or MagicDNS name |
| Port | `22` |
| Logon Type | `Key file` |
| User | The Linux admin username created during Debian installation |
| Key file | The private key used in the SSH guide, such as `~/.ssh/homelab` |

Select **Connect** and enter the key's passphrase when prompted. FileZilla can convert an OpenSSH key to its required format if needed. On the first connection, verify the server's SSH host-key fingerprint before accepting it. On the server, display the Ed25519 fingerprint with:

~~~sh
sudo ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub
~~~

Save the site if you want to reuse it. After connecting, browse to `/opt/homelab`, the repository location used by the deployment guide. If `DOCKER_DIRECTORY` is different on your server, browse to that path instead.

See FileZilla's [SFTP private key guide](https://filezillapro.com/docs/v3/basic-usage-instructions/connect-to-sftp-with-a-private-key-in-filezilla/) for current Site Manager details.

## Work with files safely

Use SFTP for Compose files, documentation, and monitoring configuration in the repository. You can also edit `.env` on the server, but keep it private and do not copy it into a public GitHub repository.

Do not upload, rename, or edit files inside `appdata/` through SFTP. That directory contains live application and database state. Manage Nextcloud and Immich files through their apps, and use the backup procedures for service data. SFTP cannot run `sudo` or deploy changed Compose files; use SSH or Portainer for those tasks as described in the deployment guide.

If the connection fails, confirm that Tailscale is connected, the server address is correct, and SSH works from a terminal with `ssh homelab`. If a transfer is denied, the Linux account may not own that path; SFTP cannot bypass Unix file permissions.
