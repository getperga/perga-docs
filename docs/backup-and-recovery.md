---
sidebar_position: 2.1
title: Backup and recovery
description: Back up and restore a self-hosted Perga installation.
---

# Backup and recovery

For [self-hosted installations](./installation.md), keep PostgreSQL, attachments,
Redis, and configuration in the same backup.


Run these commands from the installation directory. They stop writes and back
up PostgreSQL, attachments, Redis, and configuration together. Stop if any
command fails; restart services only after resolving the failure.

```bash
umask 077
perga_checkpoint="backups/checkpoint-$(date +%F-%H%M%S)"
mkdir -p "$perga_checkpoint"
docker compose stop api worker beat web nginx
docker compose exec -T redis redis-cli SAVE
docker compose stop redis

docker compose exec -T db sh -c \
  'pg_dump --format=custom --no-owner --username="$POSTGRES_USER" "$POSTGRES_DB"' \
  > "$perga_checkpoint/postgres.dump"
docker compose exec -T db pg_restore --list < "$perga_checkpoint/postgres.dump" > /dev/null
docker compose run --rm --no-deps -T --entrypoint tar api \
  -C /app/data/attachments -czf - . > "$perga_checkpoint/attachments.tar.gz"
docker compose run --rm --no-deps -T --entrypoint tar redis \
  -C /data -czf - . > "$perga_checkpoint/redis.tar.gz"
tar -czf "$perga_checkpoint/config.tar.gz" \
  .env docker-compose.yml nginx postgres redis

tar -tzf "$perga_checkpoint/attachments.tar.gz" > /dev/null
tar -tzf "$perga_checkpoint/redis.tar.gz" > /dev/null
tar -tzf "$perga_checkpoint/config.tar.gz" > /dev/null
docker compose up -d
```

Include local Compose overrides and HTTPS proxy configuration. Encrypt the whole
checkpoint before copying it off-host: it contains user data and secrets.

For recovery, restore `config.tar.gz` into a separate installation directory
with empty data volumes. Avoid container-name and port conflicts on the same
host. Set the checkpoint path, then run:

```bash
# Set this to the checkpoint you copied to the recovery host.
perga_checkpoint="/path/to/checkpoint"
docker compose build --pull db redis nginx
docker compose up -d --wait db

docker compose exec -T db sh -c \
  'dropdb --if-exists --username="$POSTGRES_USER" "$POSTGRES_DB" && \
   createdb --username="$POSTGRES_USER" "$POSTGRES_DB"'
docker compose exec -T db sh -c \
  'pg_restore --exit-on-error --no-owner --username="$POSTGRES_USER" --dbname="$POSTGRES_DB"' \
  < "$perga_checkpoint/postgres.dump"
docker compose run --rm --no-deps -T --entrypoint tar api \
  -C /app/data/attachments -xzf - < "$perga_checkpoint/attachments.tar.gz"
docker compose run --rm --no-deps -T --entrypoint tar redis \
  -C /data -xzf - < "$perga_checkpoint/redis.tar.gz"
docker compose up -d
docker compose ps
```

Use matching images for recovery. For rollback, load saved images instead of
rebuilding. Restore attachments and Redis into empty volumes to avoid stale
files. Check sign-in, planner, notes, attachments, and background jobs afterward.

