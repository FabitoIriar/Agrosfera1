# Agrosfera

Multi-user farm management web application.

## Overview

Single Express server that:
- Exposes a REST API under `/api`
- Serves a vanilla HTML/CSS/JS frontend from `artifacts/api-server/public/`

Users register with their company name. If the company exists they join it; otherwise it is created and they become admin. All data (animals, crops, alerts) is scoped to the user's company via JWT-based middleware.

## Stack

- **Backend**: Node.js + Express 5 (TypeScript, ESM, bundled with esbuild)
- **Database**: PostgreSQL via Drizzle ORM
- **Auth**: JWT (`jsonwebtoken`) + `bcryptjs` for password hashing
- **Frontend**: Vanilla HTML, CSS, JavaScript (no framework)

## Folder Structure

```
artifacts/api-server/
  public/                # Static frontend (index.html, app.js, styles.css)
  src/
    app.ts               # Express app: middleware, /api routes, static + SPA fallback
    index.ts             # Server bootstrap (PORT)
    middlewares/auth.ts  # JWT signing + requireAuth middleware
    routes/
      auth.ts            # /api/auth/register, /api/auth/login
      animals.ts         # /api/animals  (GET, POST, PUT, DELETE; GET /:id detail, POST /:id/events, POST /:id/images)
      crops.ts           # /api/crops    (GET, POST, PUT, DELETE; GET /:id detail, POST /:id/events, POST /:id/images)
      storage.ts         # /api/storage/usage (per-company image storage used vs 500MB limit)
      alerts.ts          # /api/alerts   (GET, POST, DELETE)
      dashboard.ts       # /api/dashboard summary
      settings.ts        # /api/settings (GET, PUT /appearance, PUT /notifications)
      backup.ts          # /api/backup/export (admin-only company JSON)
      trash.ts           # /api/trash (GET, POST /:type/:id/restore, DELETE /:type/:id)
      health.ts          # /api/healthz
    lib/purge.ts         # purgeExpiredTrash() — purges soft-deleted rows past retention

lib/db/src/schema/index.ts  # Drizzle schema: companies, users, animals, crops, alerts
```

## DB Schema

- `companies(id, name unique)`
- `users(id, full_name, email unique, password, role, company_id)`
- `animals(id, name, age, breed, health_status, company_id)`
- `crops(id, name, crop_type, planting_date, status, estimated_yield, company_id)`
- `alerts(id, message, created_at, company_id)`
- `password_reset_tokens(id, user_id, token, expires_at, used, created_at)`
- `entity_events(id, company_id, entity_type 'animal'|'crop', entity_id, event_type, title, description, user_id nullable→set null, user_name, image_path, image_size, created_at)` — traceability timeline log
- `users` also store settings: `theme` ('system'|'light'|'dark', default 'system'), `notify_push` (bool, default false), `notify_intervals` (csv string, default '7,3,1,0')
- `animals`, `crops`, `tasks` each have a nullable `deleted_at` timestamp for soft-delete (Recycle Bin)

## Traceability (Trazabilidad Visual)

Per-entity detail/history views for animals and crops, reached via "Ver historial" on each card (frontend routes `animalDetalle`/`cultivoDetalle`, keyed by `state.activeAnimalId`/`activeCropId`). Each shows General Info + a vertical visual timeline (newest→oldest) — no tables, no separate gallery.

- **Events** are rows in `entity_events`, written by `lib/events.ts` `logEvent()`. Actor name comes from `getActor()` (superadmin → "Superadministrador", else `users.full_name`). `getEvents()` returns desc by `created_at`.
  - Animals: `created` ("Animal registrado"), `updated` ("Animal actualizado"), `status_changed` ("Estado modificado", on health change), `vaccination`, `observation`, `image`.
  - Crops: `created`, `status_changed` ("Estado actualizado"), `harvest_changed` ("Fecha de cosecha modificada"), `observation`, `image`. (Crops have NO generic "updated" event.)
- **API**: `GET /api/animals|crops/:id` → `{animal|crop, events[]}` (each image event carries a signed `imageUrl` for direct `<img>` loading). `POST /:id/events` (type + required description). `POST /:id/images` (multer `single("image")` + required `description`).
- **Images**: JPG/JPEG/PNG/WEBP, ≤5MB (larger rejected). Upload requires a non-empty description and auto-creates an "Imagen agregada" event with an inline thumbnail. Stored in object storage at `${PRIVATE_OBJECT_DIR}/company_<id>/animals|crops/<uuid>.<ext>` via `lib/objectStorage.ts` (sidecar signed-URL upload/download/delete — NO GCS SDK/Uppy; `@google-cloud/*` is externalized by esbuild). Consts: `MAX_IMAGE_BYTES` (5MB), `STORAGE_LIMIT_BYTES` (500MB), `ALLOWED_IMAGE_MIME`.
- **Storage quota**: per-company usage = `SUM(entity_events.image_size)` (`getStorageUsage()`). `GET /api/storage/usage` → `{used, limit}`. Uploads that would exceed `STORAGE_LIMIT_BYTES` are blocked server-side. Ajustes shows an "Almacenamiento" progress bar (green/warn≥70%/danger≥90%).
- **Quota reclamation**: `entity_events` has NO FK cascade to animals/crops, so `deleteEntityEvents()` (`lib/events.ts`) is invoked on permanent deletion to remove the rows and their object-storage images. Wired into both permanent-delete paths: `DELETE /api/trash/:type/:id` and the 30-day `purgeExpiredTrash()`. Soft-delete (Papelera) keeps images counted until permanent removal.

## Password Reset

- `POST /api/auth/forgot-password` — always returns a generic message (never reveals if an account exists); invalidates outstanding tokens, issues a crypto-secure 32-byte token valid 30 min, single-use, and emails a `/reset-password?token=...` link. Email failures are swallowed.
- `GET /api/auth/reset-token/:token` — validates a token exists, is unused, and not expired.
- `POST /api/auth/reset-password` — requires min 8 chars, bcrypt-hashes the new password, marks the token used.
- Frontend: "¿Olvidaste tu contraseña?" link on login → forgot view; `/reset-password?token=...` is reachable while unauthenticated.
- Email is delivered through the Gmail integration (`@replit/connectors-sdk`, `src/lib/mailer.ts`). Mail is sent from the connected Gmail account (`agrosfera.team@gmail.com`) via `POST /gmail/v1/users/me/messages/send` and can reach any recipient — no domain verification required. `MAIL_FROM` overrides only the sender display name (default "Agrosfera").
- `APP_URL` builds the reset link and is set per environment: development → the workspace dev domain, production → `https://agrosfera.replit.app`. Update production's value if the published domain changes.

## Feedback System

Integrated inside **Comunicados** — no new sidebar section. Three tabs:

- **📢 Comunicados** — existing messages from superadmin (unchanged).
- **💬 Enviar Feedback** — form with title, category (Error/Sugerencia/Consulta/Seguridad/Otro), and message. Blocked for superadmin (403 server-side, placeholder client-side).
- **📋 Mis Reportes** — lists the current user's own submissions; shows status badge, category badge, and admin response block (green card) when provided.

Superadmin sees a **Reportes de Feedback** section inside Moderación (below Comunicados enviados). Each report card shows user name, company, date, category/status badges, and a "Ver reporte" button that opens a modal to change the status and write a response.

Statuses: `pendiente`, `en_revision`, `resuelto`, `cerrado`. Frontend uses `feedbackStatusBadge` / `feedbackCategoryBadge` helpers for colour-coded badges.

**API routes** (all under `/api/feedback`, registered in `routes/feedback.ts`):
- `POST /feedback` — submit (blocked for superadmin). Accepts optional `diagnosticData` object; server sanitizes to allowed keys only.
- `GET /feedback/mine` — current user's own reports (includes `diagnosticData`).
- `GET /feedback` — all reports (superadmin only), JOINs users + companies (includes `diagnosticData`).
- `PUT /feedback/:id` — update status + adminResponse (superadmin only).

**DB**: `feedback(id, userId FK→users.id, companyId FK→companies.id, title, category, message, status default "pendiente", adminResponse nullable, diagnosticData text nullable, createdAt)`.

## Feedback Diagnostics

Optional per-report technical diagnostic data. Users opt in via a checkbox on the feedback form. Data collected (no PII):
- `version` — Agrosfera version string from `/platform-settings`
- `browser` — browser name + major version (parsed from User Agent)
- `os` — operating system detected from User Agent
- `device` — Desktop / Mobile / Tablet
- `resolution` — screen width × height
- `language` — `navigator.language`
- `timestamp` — ISO string of when the report was created

Server sanitizes via `sanitizeDiagnostics()` — only the 7 allowed keys accepted, each capped at 200 chars. Stored as JSON text in `feedback.diagnostic_data`.

Frontend helpers: `_collectDiagnostics(version)` builds the object; `_diagBlock(diagnosticData)` renders the 🔧 section in admin modal and "Mis Reportes" shows a `🔧 Diagnóstico adjunto` badge when present.

## Settings (Ajustes)

The Ajustes view has four sections, all reusing the existing design system:

- **Apariencia** — light/dark/system theme. Stored per user (`PUT /api/settings/appearance`) and in `localStorage` (`agrosfera_theme`); applied via a `data-theme="dark"` attribute on `<html>`. `system` follows `prefers-color-scheme` live.
- **Copias de seguridad** (admin only) — `GET /api/backup/export` returns a JSON dump of the company's users (no passwords), animals, crops, tasks, alerts, and activity logs; downloaded client-side as `backup-agrosfera-<date>.json`.
- **Papelera** (Recycle Bin) — deleting an animal/crop/task is a soft delete (`deleted_at` set). `GET /api/trash` lists deleted rows and triggers a purge of anything older than 30 days; `POST /api/trash/:type/:id/restore` clears `deleted_at`; `DELETE /api/trash/:type/:id` removes permanently. `lib/purge.ts` also runs on boot and every 24h (`TRASH_RETENTION_DAYS = 30`).
- **Notificaciones** — planner reminder prefs (`PUT /api/settings/notifications`): `notify_push` toggle + `notify_intervals` (days before due: 7/3/1/0). Reminders use the browser Notification API (no VAPID/service worker); `maybeNotifyReminders()` runs once per page load, fires for planner tasks matching an enabled interval, and dedupes per task+interval per day via `localStorage`.

## How to Run

The Replit workflow `artifacts/api-server: Agrosfera` runs the server.
Manually:
- `pnpm --filter @workspace/db run push` — create/update DB tables
- `pnpm --filter @workspace/api-server run dev` — build and start the server (uses `PORT`)

The app is then served at the workspace preview URL. Open it, register, and start adding animals and crops.

## Secrets

- `DATABASE_URL` — Postgres connection string (provisioned automatically)
- `SESSION_SECRET` — JWT signing secret
