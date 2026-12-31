---
sidebar_position: 2
sidebar_label: Perga API
title: REST API for the Perga Planner and Notes App
description: Set up the FastAPI backend for Perga. Explore its REST API for daily planning, notes, and authentication, and configure PostgreSQL and attachment storage.
---

# Perga API

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://github.com/getperga/perga-api/blob/main/LICENSE)
![Python](https://img.shields.io/badge/python-3.11-blue.svg)
[![CI](https://github.com/getperga/perga-api/actions/workflows/ci.yml/badge.svg)](https://github.com/getperga/perga-api/actions/workflows/ci.yml)

The backend for Perga, a personal workspace for notes, plans, and ideas.

## Overview

Perga API uses FastAPI to serve requests from [Perga Web](./perga-web) and other API clients.

## Features

- Daily planning
- Monthly and custom agendas
- Notes management with folders, export and import
- Notes Attachments with local or S3-compatible storage
- Full-text note search
- User authentication with JWT tokens, including Google sign-in

## Demo and Documentation

- Demo: https://demo.getperga.me/
- Repo: https://github.com/getperga/perga-api

## Tech Stack

- **Framework:** [FastAPI](https://fastapi.tiangolo.com/) 0.135
- **Database:** [PostgreSQL](https://www.postgresql.org/) 16 with [SQLAlchemy](https://www.sqlalchemy.org/) 2.0
- **Migrations:** [Alembic](https://alembic.sqlalchemy.org/) 1.18
- **Validation:** [Pydantic](https://docs.pydantic.dev/) 2.12
- **Authentication:** JWT (JSON Web Tokens)
- **Containerization:** [Docker](https://www.docker.com/) & [Docker Compose](https://docs.docker.com/compose/)

## Requirements

- Python 3.11
- PostgreSQL
- Docker (optional)

## Installation (local)

1) Clone and enter the repo
```bash
git clone https://github.com/getperga/perga-api.git
cd perga-api
```

2) Create and activate a virtual environment
```bash
python3 -m venv venv
source venv/bin/activate   # Windows: venv\Scripts\activate
```

3) Install dependencies
```bash
pip install -r docs/requirements.txt -r docs/requirements-dev.txt
```

4) Configure environment
```bash
cp .env.example .env
# then edit .env
```
Important variables (from `.env.example`):
- `SECRET_KEY` — any secure random string
- `WEB_BASE_URL` — public Web origin, e.g. `https://planner.example.com`, without a path or query
- `POSTGRES_HOST`, `POSTGRES_USER`, `POSTGRES_PASSWORD`, `POSTGRES_DB`
- `SQLALCHEMY_POOL_SIZE`, `SQLALCHEMY_MAX_OVERFLOW` — database connection pool capacity
- `SQLALCHEMY_POOL_TIMEOUT`, `SQLALCHEMY_POOL_RECYCLE` — connection wait and recycle times in seconds
- `CORS_ORIGINS` — JSON array of allowed origins (e.g. ["http://localhost:5173"])
- `IS_SIGNUP_DISABLED` — when `True`, disables the signup endpoint
- `GOOGLE_CLIENT_ID` — Google OAuth 2.0 Client ID (for "Sign in with Google")
- `GOOGLE_CLIENT_SECRET` — Google OAuth 2.0 Client Secret
- `ROOT_URL_REDIRECT` — optional URL to redirect `/` to (used by nginx demo)
- Email settings are described under [Email](#email).

5) Run migrations
```bash
alembic upgrade head
```

6) Start the app
```bash
uvicorn app.main:app --reload
```
- Base URL: http://localhost:8000
- Swagger UI: http://localhost:8000/docs

## Docker

The Docker image includes PDF and image libraries, without build tools or
package installers. To add a dependency, update `docs/requirements.txt` and
`docs/constraints.txt`, then rebuild. The constraints keep dependency versions fixed.

A Docker Compose setup is included. It runs:
- `db`: PostgreSQL 16
- `app`: the FastAPI app (exposed on host port 8000)
- `redis`, `worker`, `beat`: background jobs
- `nginx`: reverse proxy that serves the app on host port 8080

Start/stop:
```bash
docker compose up -d
# ...
docker compose down
```

Default ports and health:
- App direct: http://localhost:8000 (health: `GET /health/`)
- Via nginx: http://localhost:8080 (health inside nginx: `GET /health/`)

Keep port 8000 on loopback and route public traffic through nginx. Default
per-IP limits are 10 requests/minute for password login and Google code
exchange, and 5/minute for signup. Excess attempts return `429` with
`Retry-After: 60`. Configure limits and trusted proxies in `nginx/nginx.conf`.

## Background tasks

Compose starts Redis, a Celery worker, and one Beat scheduler automatically.
For a local Python setup, start Redis, set `CELERY_BROKER_URL` (default
`redis://localhost:6379/1`), and run each command in a separate terminal:

```bash
celery -A app.tasks.celery_app:celery_app worker --loglevel=INFO --queues=perga_api.default --concurrency=2
celery -A app.tasks.celery_app:celery_app beat --loglevel=INFO --schedule=/tmp/perga-api-celerybeat
```

Apply migrations before starting jobs. Use the same API image for all processes
and run exactly one Beat. Keep Redis private and monitor queue backlog and memory.
The development Compose uses `redis://redis:6379/1`; override it with
`COMPOSE_CELERY_BROKER_URL` in the shell if needed.

## Notifications

**Planner Digest** emails you today's to-do list, yesterday's tasks with their
statuses, and a link to the planner. It shows up to 20 tasks per day and
includes the titles of linked notes. It arrives at your chosen local time,
even on days with no tasks.

**Task reminders** email you the latest task text and linked note titles.
After each email, you can set another reminder for the same task.

For self-hosting, apply the API migrations, configure [email](#email) and
`WEB_BASE_URL`, and run Redis, a Celery worker and one Beat instance.
Upgrade the API, worker and Beat together before updating Web.

Beat checks every minute. Perga tries up to three times within 15 minutes
of the scheduled time. Delivery can take longer. If a worker stops after
SMTP accepts the message but before the database records it, you may get
a duplicate.

## Email

Email is disabled by default. Set these values in the API's `.env`:

```dotenv
IS_EMAIL_ENABLED=True
EMAIL_FROM=notifications@example.com
EMAIL_FROM_NAME=Perga
EMAIL_REPLY_TO=support@example.com
SMTP_HOST=smtp.example.com
SMTP_PORT=587
SMTP_USERNAME=your-smtp-username
SMTP_PASSWORD=your-smtp-password
SMTP_TIMEOUT_SECONDS=10
```

Set `EMAIL_FROM` to a single email address. `EMAIL_FROM_NAME` sets the sender
name and defaults to `Perga`. Set `EMAIL_FROM_NAME=` to show only the address.
Set `EMAIL_REPLY_TO` to a single address for replies to planner emails. Leave it empty to receive replies at `EMAIL_FROM`.

The SMTP server must support STARTTLS
with a valid certificate. Leave both credentials empty if authentication is unused.
Set `WEB_BASE_URL` for links and run the worker and Beat for scheduled delivery.
Failed sends allow up to three attempts within 15 minutes of the scheduled time.
Recreate API, worker, and Beat containers after changing `.env`.

## API Documentation

- Swagger UI: http://localhost:8080/docs (via nginx) or http://localhost:8000/docs (direct)

Application logs go to stdout. For Compose deployments, use
`docker compose logs api` from the combined installation directory.

## API Endpoints (v1)

### Authentication
- `POST /api/v1/auth/signup/` — Register a new user
- `POST /api/v1/auth/access_token/` — Get access token (form data)
- `POST /api/v1/auth/access_token_json/` — Get access token (JSON)
- `POST /api/v1/auth/refresh_token/` — Refresh access token within the current session
- `POST /api/v1/auth/logout/` — Revoke the current session using its refresh credential
- `GET /api/v1/auth/user/` — Get current user
- `PUT /api/v1/auth/user/` — Update username and email
- `PUT /api/v1/auth/user/password/` — Change password
- `GET /api/v1/preferences/` — Get timezone, planner, and digest preferences
- `PUT /api/v1/preferences/` — Update `timezone`, `week_start_day`, `merge_weekends`,
  `is_planner_digest_enabled`, or `planner_digest_time`

Send only the preferences you want to change. `timezone` accepts an IANA name
or `null`; `week_start_day` accepts `monday` or `sunday`.
`planner_digest_time` uses local time with minute precision, such as `08:00`.
Enabling the digest requires a timezone; disable it and remove pending reminders before clearing the zone.
Read-only `is_email_available` indicates whether email is configured.

Send the access token as `Authorization: Bearer …`. Send the refresh token in
the JSON body when refreshing or signing out. Refresh tokens have a fixed
30-day lifetime. Signing out ends the current session; password changes and
account deactivation end all sessions. Google sign-in requires a verified
email and identifies linked accounts by Google ID.

Perga Web sends `X-Perga-Session: browser`. Keep Web and API on the same site
and list each exact Web origin in `CORS_ORIGINS`. Each origin has its own
HttpOnly refresh cookie with the Secure flag on HTTPS. Signing in or out
affects only that origin. After upgrading from a version that used one
shared cookie, sign in again on each origin.

### Note links in planner items

Day and agenda items accept an optional `note_links` array. Each link points
to an `@` in `text`. For example, send `"text": "Read @"` with
`"note_links": [{"offset": 5, "note_id": 42}]` to link your note 42.
Offsets start at zero and count Unicode code points. List them in increasing
order. Other `@` characters stay plain text.

Send `text` and `note_links` together when editing a linked task. Sending only
`text` removes its links. Updating only the state or date keeps them.

### Planner Days
- `GET /api/v1/planner/days/items/?days=YYYY-MM-DD&days=YYYY-MM-DD` — Get items for multiple days; returns a dictionary keyed by date string
- `POST /api/v1/planner/days/items/` — Create a new day item
- `PUT /api/v1/planner/days/items/{item_id}/` — Update a day item
- `DELETE /api/v1/planner/days/items/{item_id}/` — Delete a day item
- `POST /api/v1/planner/days/items/reorder/` — Reorder items for a day
- `POST /api/v1/planner/days/items/{item_id}/copy/` — Copy a day item to another day
- `POST /api/v1/planner/days/items/{item_id}/snooze/` — Snooze a day item to another day

#### Task reminders

Send `{"reminder_time":"18:15"}` in the day item PUT request. Use a future
minute on the task's day in the owner's saved timezone. Send `null` to
remove the reminder. Omit the field to keep it when editing text.
Perga rejects skipped minutes and uses the first occurrence of repeated minutes.

Day items return `reminder_time` as `HH:MM` in the owner’s timezone or `null`
if no reminder is set or delivery failed. The read-only field `is_reminder_sent` is `true` only
after Perga sends the current reminder. Setting a new reminder resets it to `false`.

### Agendas (monthly, custom, archived)
- `GET /api/v1/planner/agendas/?agenda_types=monthly&selected_day=YYYY-MM-DD&with_counts=false` — List agendas (filters optional)
- `POST /api/v1/planner/agendas/` — Create an agenda
- `PUT /api/v1/planner/agendas/{agenda_id}/` — Update an agenda (including archive/unarchive)
- `DELETE /api/v1/planner/agendas/{agenda_id}/` — Delete an agenda
- `POST /api/v1/planner/agendas/reorder/` — Reorder agendas
- `POST /api/v1/planner/agendas/{agenda_id}/action/` — Perform an action on agenda (e.g., resolve monthly)

Agenda items:
- `GET /api/v1/planner/agendas/items/?agenda_ids=1&agenda_ids=2` — Get items for multiple agendas; returns a dictionary keyed by agenda id
- `POST /api/v1/planner/agendas/items/` — Create an agenda item
- `PUT /api/v1/planner/agendas/items/{item_id}/` — Update an agenda item
- `DELETE /api/v1/planner/agendas/items/{item_id}/` — Delete an agenda item
- `POST /api/v1/planner/agendas/items/reorder/` — Reorder items within an agenda
- `POST /api/v1/planner/agendas/items/{item_id}/copy/` — Copy an item (optionally to another agenda)
- `POST /api/v1/planner/agendas/items/{item_id}/move/` — Move an item to another agenda

### Notes
- `POST /api/v1/notes/` — Create a new note
- `GET /api/v1/notes/search/?query=...` — Search note titles and contents
- `GET /api/v1/notes/{note_id}/` — Get a note by ID
- `PATCH /api/v1/notes/{note_id}/` — Update a note (partial), including its
  `is_pinned` state
- `POST /api/v1/notes/{note_id}/append/` — Append an HTML fragment to an existing note
  using `{"body": "<p>More text</p>"}`. Returns the updated note; empty fragments return
  `422`, unavailable notes `404`, and notes in Trash `409`. Check the note before
  retrying after a network error or `5xx` to avoid duplicates.

#### Notes Folders
- `GET /api/v1/notes/folders/` — Get all folders for the current user
- `POST /api/v1/notes/folders/` — Create a new folder
- `PATCH /api/v1/notes/folders/{folder_id}/` — Update a folder
- `POST /api/v1/notes/folders/empty-trash/` — Permanently delete all notes and folders in the trash

#### Notes Import & Export
- `GET /api/v1/notes/export/` — Export notes (HTML, Markdown, or PDF)
- `POST /api/v1/notes/import/` — Use `multipart/form-data` with one `files` field per [supported file](./perga-web.md#import-and-export-notes). Omit the `folder_id` query parameter to import into the root folder.
- `GET /api/v1/notes/import/` — List imports, newest first. Set `limit` to 1–50 (default 10). For the next page, pass the last `id` as `before_id`.

| POST status | Result |
| --- | --- |
| `200` | Saved at least one note. Returns `imported_count` and `error_count`. |
| `400` | No notes saved. Check the import history for errors. |
| `413` | Exceeded a [request limit](./note-attachments.md#export-and-import). No notes saved. |
| `422` | Unsafe or duplicate ZIP path. No notes saved. |

Each request that reaches the importer creates one history entry with
`id`, `created_dt`, `filename` (first file), `file_count`, `imported_count`,
`error_count`, and `errors` (first 100 errors, each with `path` and `message`).
Each duplicate counts as one error. A saved note can have several attachment errors.

#### Notes Attachments

See [Notes Attachments](./note-attachments.md) for endpoints, storage, limits, and cleanup.

## Development

### Project Structure
- `app/`
  - `commands/` — standalone maintenance commands, run with `python -m app.commands.<command>`
  - `api/` — API endpoints and routers
  - `core/` — config, DB
  - `models/` — SQLAlchemy models
  - `schemas/` — Pydantic models
  - `services/` — business logic
  - `tests/` — test suite

### Testing
```bash
python -m pytest
# or
python -m pytest app/tests/test_services/test_user_service.py
```

Image builds check PDF rendering and Nginx and block publication on fixable
High or Critical vulnerabilities. Security reports and SBOMs are kept for 14 days.

### Database Migrations
```bash
./scripts/create_migration.sh <migration_name>
# then
alembic upgrade head
```

## License

Released under the [MIT License](https://github.com/getperga/perga-api/blob/main/LICENSE).
