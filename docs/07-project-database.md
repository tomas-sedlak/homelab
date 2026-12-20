# 7. Shared project database

The `database` Compose profile runs a dedicated PostgreSQL instance for projects you create. Existing Nextcloud and Immich databases stay separate. Database files persist under `appdata/postgresql`.

## Start PostgreSQL

Set a unique `PROJECT_DB_ADMIN_PASSWORD` in the server's `.env`, and set `TAILSCALE_IPV4` to the server's address from `sudo tailscale ip -4`. Start the service from the repository root:

~~~
sudo docker compose --profile database up -d
sudo docker compose --profile database ps
~~~

PostgreSQL listens on port 5432 on the Tailscale address only. Keep the server connected to Tailscale and restrict tailnet access to your own devices. Do not add a router port-forward or public tunnel route for this port.

## Create an isolated project database and user

Create a separate database and login for each project. Connect to the admin database from the server:

~~~
sudo docker exec -it postgresql psql -U project_admin -d postgres
~~~

Replace `project_admin` if you changed `PROJECT_DB_ADMIN_USER`. At the `postgres=#` prompt, create a database and role (choose a unique password):

~~~sql
CREATE ROLE myapp LOGIN PASSWORD 'replace-with-a-long-unique-password';
CREATE DATABASE myapp OWNER myapp;
\q
~~~

Use the project role in your app, not the admin account. A project container attached to the Compose `database` network connects to host `postgresql`, port `5432`. In a separate Portainer stack, declare:

~~~yaml
networks:
  database:
    external: true
    name: homelab_database
~~~

Then attach the application service to `database` and set its PostgreSQL host, database, username, and password to `postgresql`, `myapp`, `myapp`, and the password you chose. The key `database` is the network name used inside this stack; `homelab_database` is the actual Docker network created by the root Compose project named `homelab`.

## Deploying app stacks from Git in Portainer

Keep the app's Compose file in its Git repository and add it in Portainer using **Stacks → Add stack → Git Repository**. Set its repository URL, branch, Compose path, and GitOps polling options as described in the [deployment guide](04-deploy-homelab.md#46-storage-and-separate-portainer-stacks). Include the external network declaration above in that Compose file and attach the app service to `database`. Put that project's database password in the Portainer stack environment variables. For app environment variables, use `DB_HOST=postgresql`, `DB_PORT=5432`, `DB_NAME=myapp`, `DB_USER=myapp`, and `DB_PASSWORD` set to the project role password (variable names may differ by app).

## Connect with DBeaver

Install and open DBeaver on your computer, connected to the same Tailscale network as the server. Select **New Database Connection**, choose **PostgreSQL**, and enter:

| Field | Value |
| --- | --- |
| Host | Server's Tailscale IPv4 address (`TAILSCALE_IPV4`) |
| Port | `5432` |
| Database | `myapp` |
| Username | `myapp` |
| Password | The project role password |

Select **Test Connection**, download the PostgreSQL driver if DBeaver asks, then finish and save the connection. Create one DBeaver connection per project database, using that project's role. Do not save the admin password in project connection profiles.

## Backups and recovery

Add `appdata/postgresql` to the server's protected backup plan. For consistent logical backups, use `pg_dump` for each database while the service is running, and keep the output encrypted and off the server. Example for one project:

~~~
sudo docker exec postgresql pg_dump -U myapp -d myapp -Fc > myapp.dump
~~~

Restore into an existing empty database with `pg_restore`; test restores periodically. Keep the role passwords in the protected `.env` or password manager, never in Git.

