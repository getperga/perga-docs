---
sidebar_position: 3
sidebar_label: Perga Web
title: Browser Client for the Perga Planner and Notes App
description: Set up Perga Web and connect it to your own Perga API server. Configure the browser client for daily planning, organized notes, and access on desktop or mobile.
---

# Perga Web

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://github.com/getperga/perga-web/blob/main/LICENSE)
![Node.js](https://img.shields.io/badge/Node.js-24-green.svg)
[![CI](https://github.com/getperga/perga-web/actions/workflows/ci.yml/badge.svg)](https://github.com/getperga/perga-web/actions/workflows/ci.yml)

The browser client for Perga. Plan your days and manage notes with your own [Perga API](./perga-api) server.

## Overview

Perga Web uses React and Vite. Set `API_BASE_URL` to connect it to your API server.

## Screenshots

<p>
  <img src="/img/planner_screenshot.png" alt="Planner" width="300" />
  <span>&nbsp;&nbsp;&nbsp;</span>
  <img src="/img/planner_weekly_screenshot.png" alt="Planner Weekly" width="300" />
  <span>&nbsp;&nbsp;&nbsp;</span>
  <img src="/img/notes_screenshot.png" alt="Notes" width="300" />
</p>

## Demo

Try Perga without installing it at [demo.getperga.me](https://demo.getperga.me/).

## Features

- Daily planning
- Monthly and custom agendas
- Notes with folders, pinned notes, import, export, and full-text search
- User authentication, including Google sign-in
- Responsive design with mobile support
- PWA support
- Dark theme

## Capture from Chrome

Use [Perga Capture](./perga-capture.md) to save selected web text, images, and files
into new or existing notes.

## Tech Stack

- React 19.0
- TypeScript (~5.7.2)
- Vite 6.3
- Tailwind CSS 4.1
- Tiptap 3.20
- React Router 7.4
- Axios 1.8
- Prettier 3.3
- ESLint 9.21

## Requirements

- Node.js 24.22.3 (see `.nvmrc`)
- npm 8+

## Environment variables

Create a `.env` file from the example and adjust values as needed:
```bash
cp .env.example .env
```
Available variables:
- `API_BASE_URL` — Base URL of Perga API (example: `http://127.0.0.1:8000/api/v1`)
- `IS_SIGNUP_DISABLED` — Set to `true` to hide Signup
- `GOOGLE_CLIENT_ID` — Enables Google sign-in; must match the API's `GOOGLE_CLIENT_ID`
- `CSP_MODE` — Docker runtime only: `report-only` (default), `enforce`, or `off`.
- `CSP_POLICY` — Custom CSP for Docker; leave empty for the default policy.

### Content Security Policy

The Docker runtime defaults to `report-only`: violations appear in the browser
console without blocking resources. Check sign-in, editing, attachments and
PWA updates, then set `CSP_MODE=enforce` and recreate Web. Use `CSP_MODE=off`
if your proxy manages CSP.

`CSP_POLICY` replaces the generated policy, including its API and Google
sign-in sources. Keep the sources your installation needs. Use a single line
without double quotes, backslashes, dollar signs or control characters;
invalid settings prevent startup. These options do not configure Vite dev.

## Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/getperga/perga-web.git
   cd perga-web
   ```
2. Install dependencies:
   ```bash
   npm install
   ```
3. Configure environment:
   ```bash
   cp .env.example .env
   # then edit .env
   ```

## Development

Start the Vite development server (defaults to http://localhost:5173):
```bash
npm run dev
```

Code quality and formatting (ESLint & Prettier):
```bash
npm run lint         # check linting
npm run format       # write formatting
npm run format:check # check formatting only
```

## Build & Preview

Build production assets (TypeScript build + Vite build):
```bash
npm run build
```

Preview the production build locally:
```bash
npm run preview
```

The build output is written to the `dist/` directory.

## Docker

The app can be built and served by nginx using Docker Compose.
The runtime uses the pinned nginx 1.31.9 Alpine slim image.

```bash
# Build and start
docker compose up -d

# Stop
docker compose down
```

Defaults:
- Container serves on port 80 via nginx
- Host is mapped to http://localhost:3000 (compose maps `3000:80`)
- `API_BASE_URL` is passed as a build ARG and from `.env` (compose uses `env_file: .env`)

Health endpoint (inside container): `GET /health/` → `200 ok`

## Project Structure

```
perga-web/
├── src/                  # Source code
│   ├── api/              # API clients & types
│   ├── assets/           # Static assets
│   ├── common/           # Shared UI/components/utils
│   ├── contexts/         # React contexts
│   ├── sections/         # Main application sections
│   │   ├── auth/         # Authentication components
│   │   ├── planner/      # Planning functionality
│   │   ├── notes/        # Notes functionality
│   │   └── settings/     # User settings
│   ├── App.tsx           # Main application component
│   └── main.tsx          # Application entry point
├── public/               # Public assets
├── .env.example          # Example environment variables
├── docker-compose.yml    # Docker Compose configuration
├── Dockerfile            # Multi-stage build (Node 24) + nginx runner
├── nginx/nginx.conf      # nginx config for SPA
├── index.html            # HTML entry point
├── package.json          # Scripts and dependencies
├── tsconfig.json         # TypeScript project references
└── vite.config.ts        # Vite configuration and path aliases
```

## Testing

The project uses [Vitest](https://vitest.dev/) for unit and component testing.

Image builds check Nginx and block publication on fixable High or Critical
vulnerabilities. Security reports and SBOMs are kept for 14 days.

Run all tests:
```bash
npm run test
```

Run tests in watch mode:
```bash
npm run test:watch
```

Run tests with coverage:
```bash
npm run test:coverage
```

## Link a note from the planner

Type `@` at the start of a task or after a space to see recent notes. Type part
of a title to narrow the list. Click a note or use **↑** and **↓** followed by
**Enter**. Press **Esc** to keep the text as typed.

You can add several links to a day, monthly, or custom list item. Press **Enter**
again to save. Click a linked title to open the note, or click the surrounding
text to edit the task. Links follow notes when you rename or move them.

## On mobile

Swipe in from the left edge to open the main menu. In Notes, swipe in from
the right edge to see pinned notes. Swipe back toward the same edge to close
either panel.

When editing a note, scroll the toolbar sideways to see more formatting tools.

## Notes Section

Use Notes to organize and search your writing:

- **Folders**: Group notes in folders and subfolders.
- **Pinned notes**: Use the note menu or editor toolbar to pin a note. Find
  pinned notes in the right panel on desktop, or tap the pin button on mobile.
- **[Import and export](#import-and-export-notes)**: Move notes between Perga and other apps.
- **Search**: Search across note titles and contents.

For a project example, see [Perga Notes](https://getperga.me/notes/).
Search does not read text inside images or attached files.

Pinned notes show the most recently updated first, with their folder paths.
Notes in Trash are hidden from the list and cannot be pinned or unpinned.
Use **Restore** to return a note to the root Notes folder; pinned notes reappear in the list.

### Import and export notes

- **Root folder** — Go to **Settings → Notes → Import Notes → Select Files**.
- **Specific folder** — Open the folder menu and choose **Import**.

Select one or more Markdown (`.md`, `.markdown`), HTML (`.html`, `.htm`),
plain text (`.txt`), or ZIP files. Try a few notes first.

#### Prepare your files

- Use UTF-8 when possible. Perga also reads UTF-16 and UTF-32 with a byte
  order mark and tries to detect Windows-1251 and Windows-1252.
- Start a Markdown note with a heading such as
  `# Project notes` to set the title. Otherwise, Perga uses the filename.
- Zip related notes and attachments together. Keep their relative paths.
  Folders become subfolders in Perga. Use `assets` only for attachments.
- For a multi-part export, put all ZIP parts in one ZIP with nothing else.
  Each file needs a unique path across all parts.

Perga preserves relative links and wiki links between notes. Wiki links with
no match or multiple matches stay as text.

#### Check the results

In **Settings → Notes**, look below **Select Files**. Each import shows how
many notes Perga saved and how many errors it found. Select the error count
to see up to 100 errors. Choose **Show older imports** for earlier results.

Perga keeps valid notes even when others fail. One note can have several errors.

- **Duplicate note** — Perga skips notes with the same title, formatted
  content, links, and attachments. It checks all folders except Trash,
  including notes saved during this import.
- **Cannot read this file** — Open the file in a text editor. Choose the
  encoding that displays the text correctly. Save a copy as UTF-8 and import it.
- **Attachment is missing** — Perga saved the note. Attach the missing file
  directly to it. Importing a corrected ZIP can create a second copy.

Perga cancels the entire import if a ZIP contains unsafe or duplicate paths
or the upload exceeds the [import limits](./note-attachments.md#export-and-import).

#### Export notes

Choose **Export** from a note or folder menu. To keep subfolders, export
the folder. To export all notes in one ZIP, go to **Settings → Notes → Export Notes**.

Choose Markdown or HTML to keep attachments. Keep the `assets` folder with
the notes. PDFs include images but omit downloadable files. You can import
a PDF as an attachment only.

### Opening a note from a link

Link to a note with `<webBaseUrl>/notes/<id>/`, for example
`https://app.getperga.me/notes/38479/`. After sign-in, Web opens the note and
changes the URL to `/notes/`. Back returns to the previous page.
Invalid or unavailable notes show an error without changing the selection.
For self-hosted installations, replace the base URL with your own.

### Moving and duplicating content in the editor

Use **Shift+Option+↑/↓** on macOS or **Shift+Alt+↑/↓** on Windows and Linux
to move the current block or selected blocks. In a list, this moves list items.
Paragraphs move as a whole, including wrapped lines and soft line breaks.

Use **Cmd+D** on macOS to duplicate the current block, list item, or selection
below the original. The cursor or selection moves to the copy.

## Preferences

Check **Settings → General → Timezone**. Perga uses your browser's timezone
by default.

To receive your daily plan by email, turn on **Planner Digest** in
**Settings → Planner → Preferences**. Choose the hour, then the minute in
your local time. You need a saved timezone and
[email configured in the API](./perga-api.md#email).

### Task reminders

Select the bell on a saved to-do or **… → Remind me** on a phone or in week view.
Choose a time for that day and select **Set reminder**. Select the time beside
the task to change or remove the reminder.

Email reminders work even with Planner Digest off. You need a saved timezone and
[email delivery set up on the server](./perga-api.md#notifications).

When you move or snooze a task, the reminder keeps its local time. If that
time has passed or doesn't exist on the new day, Perga cancels the reminder.
Copies have no reminders. Completing, dropping or deleting a task cancels its reminder.

## Path Aliases

- `@` → `src`
- `@api` → `src/api`
- `@assets` → `src/assets`
- `@common` → `src/common`
- `@contexts` → `src/contexts`
- `@sections` → `src/sections`
- `@auth` → `src/sections/auth`
- `@planner` → `src/sections/planner`
- `@notes` → `src/sections/notes`
- `@settings` → `src/sections/settings`

## CI

GitHub Actions workflow: `.github/workflows/ci.yml`

Badge: ![Build](https://github.com/getperga/perga-web/actions/workflows/ci.yml/badge.svg)

## Troubleshooting

- CORS errors: check `API_BASE_URL` and add the Web origin to the API's `CORS_ORIGINS`.
- Signup hidden: set `IS_SIGNUP_DISABLED=false` (or omit) to show the Signup link.
- Blank page: check that nginx serves `index.html` for app routes (`try_files` in `nginx.conf`).

## License

Released under the [MIT License](https://github.com/getperga/perga-web/blob/main/LICENSE).
