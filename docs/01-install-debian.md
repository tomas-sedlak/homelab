# 1. Install Debian on the server

This guide assumes Debian stable on a 64-bit PC or supported ARM64 host. It was written for Debian 13 (Trixie); when installing later, choose the current stable release and use Docker's matching installation instructions.

## 1.1 Choose names and network settings

Write these values down before starting the installer. Use the same names in the router, SSH commands, and private server notes.

| Item | Convention | Example |
| --- | --- | --- |
| Hostname | Lowercase letters and numbers separated by hyphens; name the machine's role. Do not use spaces, underscores, or `localhost`. | `homelab-server-01` |
| Linux username | One personal account per administrator. Use lowercase letters, start with a letter, and avoid spaces, punctuation, and accents. Do not use `root`, `admin`, or a shared account as the daily login. | `sam` or `sam-admin` |
| Full name | Human-readable display label shown in account information; spaces are fine. | `Sam Example` |
| Router label | Match the hostname so the DHCP reservation is easy to identify. | `homelab-server-01` |

Keep the hostname stable. If you later add servers, append a two-digit number, such as `homelab-server-02`. Do not put passwords, tokens, addresses, or other private details in a hostname or username. The Linux username is separate from the full-name display field.

Decide the server's network details:

- Use a wired Ethernet connection where possible.
- Use DHCP during installation unless your network administrator has given you static network settings.
- After installation, reserve the server's current address for its network adapter in the router's DHCP settings. This keeps the address stable without hard-coding it in Debian.
- Leave the installer domain-name field blank unless you already manage a local DNS domain. Do not enter the public website domain just because this Compose stack uses it.
- Select the actual location and time zone for the server. Accurate time is important for logs and certificates.

## 1.2 Prepare installation media

1. Download the Debian stable network installer from the [official Debian installation media page](https://www.debian.org/CD/netinst/).
2. Write the image to a USB drive using a trusted imaging tool. This erases the selected USB drive, so check the target before writing.
3. If practical, verify the downloaded image using Debian's published checksum or signature instructions.
4. Connect the server to Ethernet, insert the USB drive, and boot from it. Use the machine's boot menu if it starts from the existing disk instead.

Follow Debian's [installation guide](https://www.debian.org/releases/stable/amd64/) for screen-specific details. The wording can vary slightly between installer versions.

## 1.3 Installer choices

Proceed through the installer in this order:

1. Choose the graphical or text installer, then select language, country, keyboard, and time zone.
2. Configure networking. Use DHCP if offered. Set the hostname chosen above, such as `homelab-server-01`. Leave the domain name blank unless you have a managed local domain.
3. At the root password screen, leave both root password fields empty for a single-admin homelab host. Debian disables direct root login and gives the first regular user sudo access. Use `sudo` for administration. If your environment requires a separate root password or multiple administrators, set a unique, strong root password and still use individual non-root accounts for routine work.
4. Enter the full-name display label, then the Linux username. For example, the full name could be `Sam Example` and the login name `sam`. Use the same Linux username consistently in SSH instructions and private notes. Set a unique password; it will be used for local login and sudo even after SSH password login is disabled later.
5. Choose guided partitioning for a new, dedicated server disk unless you have an existing storage plan. Double-check the selected disk: guided partitioning can erase its contents. Accept the installer's default layout for a simple single-disk setup. Use manual partitioning only if you already know the intended mount points and disk layout.
6. Full-disk encryption is optional. Consider it if someone could remove the disk or access the machine physically. A remotely managed server with encrypted root storage may stop at a passphrase prompt after power loss or reboot, so arrange local console access or another reliable unlock method first.
7. Select a nearby Debian mirror when asked and allow the installer to configure the package manager.
8. At software selection, leave a desktop environment unchecked. Select **SSH server** and **standard system utilities**. The SSH server lets the next guide configure remote administration.
9. Install the boot loader to the server's boot disk when prompted, remove the USB drive when installation completes, and reboot.

## 1.4 First login and account checks

Log in at the console as the regular Linux username you created. Confirm the hostname, account, network, and sudo access:

~~~sh
whoami
id
hostnamectl
ip -br address
sudo -v
~~~

The output of `whoami` should be your regular account, not `root`. The `id` output should include the `sudo` group when the installer was told to leave the root password blank. If `sudo -v` succeeds, the account can run administrative commands.

If you set a root password during installation and the regular user is not in the sudo group, switch to root once and add the user. Replace `sam` with the actual Linux username:

~~~sh
su -
apt update
apt install sudo
usermod -aG sudo sam
exit
~~~

Sign out and back in so the new group membership applies, then confirm `sudo -v` succeeds.

## 1.5 Update Debian and reserve the server address

Install the available OS updates, review the package changes, and reboot if a kernel or core system package was updated:

~~~sh
sudo apt update
sudo apt full-upgrade
sudo reboot
~~~

After reboot, sign in again and run `hostnamectl` and `ip -br address`. In the router, create a DHCP reservation for the server's network adapter using the hostname label and the address shown by Debian. Record the hostname, reserved IP address, Linux username, and whether disk encryption is enabled in private notes. Do not commit these host-specific details to this public repository.

Continue with [server security and SSH setup](02-secure-server.md).
