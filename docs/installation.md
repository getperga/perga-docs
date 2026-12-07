---
sidebar_position: 2
title: Installation and Self-Hosting Guide
description: Self-host Perga with Docker Compose. Set up the web client, API, and PostgreSQL, configure HTTPS for public access, and learn to back up, restore, and update.
---

# Installation and self-hosting

Use Docker Compose to run Perga locally or on your own server.

By default, Perga is available only on your machine. For public access, use an HTTPS reverse proxy and follow the [production checklist](#production-deployment).

## Requirements

- Docker Engine with the Compose plugin
- Access to GitHub Container Registry and Docker Hub
- For public access: a domain, HTTPS, a firewall, monitoring, and backups on another machine

## Services and data

The installer starts:

| Service | Purpose | Default local access |
| --- | --- | --- |
| `db` | PostgreSQL 16 database | Internal Docker network only |
| `api` | Perga API | `http://localhost:8000` |
| `redis` | Background job broker | Internal Docker network only |
| `worker` | Runs background jobs | No public port |
| `beat` | Schedules background jobs | No public port |
| `web` | Perga browser client | `http://localhost:3000` |
| `nginx` | Combined reverse proxy | `http://localhost` |

Data persists in Docker volumes: `postgres_data` for PostgreSQL,
`attachments_data` for attachments, and `redis_data` for queued jobs. Keep separate backups.
Run exactly one Beat scheduler.

## Quick local installation

### 1. Download the installer

```bash
mkdir -p perga-install
cd perga-install
curl -fsSL -o install.sh https://docs.getperga.me/installation/install.sh
chmod +x install.sh
```

Review scripts downloaded from the internet before running them.

### 2. Run the installer

```bash
./install.sh
```

On the first run, the script downloads the setup files and uses OpenSSL to
create `.env` with a random signing key and database password. It then
downloads the application images, builds nginx, and starts Perga.

Existing files are kept. Running the installer again starts your current
setup without downloading new images. To upgrade, follow [Update Perga](#update-perga).

### 3. Verify the installation

```bash
docker compose ps
docker compose logs --tail=100 api web nginx db
```

Open:

- Perga through nginx: http://localhost
- Web client directly: http://localhost:3000
- API documentation directly: http://localhost:8000/docs

## Manual local installation

### 1. Download the installation files

```bash
mkdir -p perga-install/nginx
cd perga-install
curl -fsSL \
  -o docker-compose.yml https://docs.getperga.me/installation/docker-compose.yml \
  -o .env.example https://docs.getperga.me/installation/.env.example \
  -o nginx/nginx.conf https://docs.getperga.me/installation/nginx/nginx.conf \
  -o nginx/Dockerfile https://docs.getperga.me/installation/nginx/Dockerfile
```

### 2. Create the environment file

```bash
cp .env.example .env
chmod 600 .env
```

Edit `.env` before starting the services.

Important variables:

- `POSTGRES_HOST`, `POSTGRES_PORT`, `POSTGRES_USER`, `POSTGRES_PASSWORD`, `POSTGRES_DB`: database settings. Keep `POSTGRES_HOST=db` with the supplied Compose file.
- `SECRET_KEY`: API signing secret. Replace the example value with a long random value.
- `WEB_BASE_URL`: public Web origin, e.g. `https://perga.example.com`, without a path or query.
- `CORS_ORIGINS`: JSON array of browser origins allowed to call the API.
- `API_BASE_URL`: API URL used by the browser client.
- `IS_SIGNUP_DISABLED`: set to `true` to disable public signup.
- `SQLALCHEMY_POOL_SIZE`, `SQLALCHEMY_MAX_OVERFLOW`, `SQLALCHEMY_POOL_TIMEOUT`, `SQLALCHEMY_POOL_RECYCLE`: API database pool settings.
- `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`: Google sign-in credentials. Leave both empty if unused.
- `IS_EMAIL_ENABLED`, `EMAIL_FROM`, `SMTP_*`: optional [email setup](./perga-api.md#email). Email is disabled by default.

You can generate a random secret with:

```bash
openssl rand -hex 32
```

### 3. Start and verify the services

```bash
docker compose pull
docker compose build --pull nginx
docker compose up -d
docker compose ps
docker compose logs --tail=100 api web nginx db
```

The API container runs pending Alembic database migrations when it starts.

## Production deployment

For public access, add HTTPS, a firewall, backups, and monitoring to the default setup.

Before exposing Perga to the internet:

1. Point your domain to the server with a DNS record.
2. Set up an HTTPS reverse proxy, such as Caddy, Traefik, or nginx.
3. Forward traffic to Perga nginx. Keep PostgreSQL private.
4. Keep the direct API and Web ports on localhost, or remove their port mappings.
5. Set `API_BASE_URL`, for example `https://perga.example.com/api/v1`. Keep Web and API on the same site so session cookies work.
6. Set `WEB_BASE_URL` to the Web origin and `CORS_ORIGINS` to its JSON array, e.g. `["https://perga.example.com"]`.
7. Replace example passwords and generate `SECRET_KEY` with `openssl rand -hex 32`. Restrict access to `.env` to the server operator.
8. Set `IS_SIGNUP_DISABLED=true` if public signup should be disabled.
9. Schedule backups to another machine and test restoring them.
10. Monitor service health, disk space, certificates, and backups.

Keep the API port local and use nginx to limit login and signup attempts.
Update API before nginx, and roll them back together.
See [API ingress protection](./perga-api#docker).

Web reports CSP issues without blocking resources. Check the browser console,
then set `CSP_MODE=enforce` and recreate Web.
See [Web CSP configuration](./perga-web#content-security-policy).

A common layout is:

```text
Internet -> HTTPS reverse proxy -> 127.0.0.1:8080 -> Perga nginx -> web/API
                                                   -> PostgreSQL on Docker network
```

Bind Perga's ports to localhost as shown below. Configure the HTTPS proxy to
forward the original host and client IP; trust only that proxy in Perga nginx.

```yaml
services:
  api:
    ports:
      - "127.0.0.1:8000:8000"
  web:
    ports:
      - "127.0.0.1:3000:80"
  nginx:
    ports:
      - "127.0.0.1:8080:80"
```

Update the existing `services` entries or use a Compose override. Do not add a second `services` block.

For local use, open Web at `http://localhost:3000` and use
`http://localhost:8000/api/v1`. Use the same hostname in both URLs.
When upgrading an older installation, give API user `10001:10001` write access
to the attachments volume. Sign in again after upgrading to server-side sessions.

## Back up PostgreSQL

Back up PostgreSQL regularly and before each update. Keep copies on another machine.

From the installation directory:

```bash
mkdir -p backups
perga_backup_file="backups/perga-$(date +%F-%H%M%S).dump"
docker compose exec -T db sh -c \
  'pg_dump --format=custom --no-owner --username="$POSTGRES_USER" "$POSTGRES_DB"' \
  > "$perga_backup_file"
test -s "$perga_backup_file"
docker compose exec -T db pg_restore --list < "$perga_backup_file" > /dev/null
echo "$perga_backup_file"
```

The checks confirm that the backup is nonempty and readable. Also test restoring it.

Also back up `.env`, `docker-compose.yml`, and the nginx configuration. Encrypt
backups of `.env` and keep them private: it contains passwords and signing keys.

## Restore PostgreSQL

Restoring replaces the current database. Check the backup filename and save a copy of the current database first.

Stop services that connect to the database:

```bash
docker compose stop api worker beat web nginx
```

Recreate the application database:

```bash
docker compose exec -T db sh -c \
  'dropdb --if-exists --username="$POSTGRES_USER" "$POSTGRES_DB" && \
   createdb --username="$POSTGRES_USER" "$POSTGRES_DB"'
```

Restore a selected archive and start the services:

```bash
perga_restore_file="backups/perga-2026-09-21-120000.dump"
test -s "$perga_restore_file"
docker compose exec -T db sh -c \
  'pg_restore --no-owner --username="$POSTGRES_USER" --dbname="$POSTGRES_DB"' \
  < "$perga_restore_file"
docker compose up -d
docker compose ps
docker compose logs --tail=100 api web nginx db
```

Replace the example filename with your backup. After restoring, sign in and
check your planner, notes, search, import, and export.

## Update Perga

The Compose file uses the `latest` application images. Updates may change the database, so create and check a backup first.

Update API and Web together. The API applies migrations on startup; worker
and Beat wait for it to become healthy.

Merge changes from the latest [Compose template](/installation/docker-compose.yml),
[nginx configuration](pathname:///installation/nginx/nginx.conf), and
[nginx Dockerfile](pathname:///installation/nginx/Dockerfile), keeping your local settings.

```bash
mkdir -p backups
perga_backup_file="backups/perga-before-update-$(date +%F-%H%M%S).dump"
docker compose exec -T db sh -c \
  'pg_dump --format=custom --no-owner --username="$POSTGRES_USER" "$POSTGRES_DB"' \
  > "$perga_backup_file"
test -s "$perga_backup_file"
docker compose exec -T db pg_restore --list < "$perga_backup_file" > /dev/null

docker compose pull
docker compose build --pull --no-cache nginx
docker compose stop worker beat
docker compose up -d
docker compose ps
docker compose logs --tail=100 api web nginx db
```

After updating, check sign-in, daily and weekly plans, agendas, notes, search, import, and export.

For rollback, save the previous Compose file and pin image tags or digests.
`PERGA_API_IMAGE` in `.env` sets the image for API, worker, and Beat.
Older versions may require restoring the matching database backup.

## Stop or remove the installation

Remove the containers but keep PostgreSQL data:

```bash
docker compose down
```

To also delete the PostgreSQL volume and its data:

```bash
docker compose down --volumes
```

Use `--volumes` only if you want to delete the data and have checked your backup.
