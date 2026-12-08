# MiCurso

An e-learning platform built as two independent applications: a **NestJS API** that owns
all state and business rules, and a **Next.js web client** that renders the marketplace,
the classroom, a creator studio and an admin back office.

This repository is the **index** for the project. It contains no application code: each
half lives in its own repository, is installed, tested and deployed on its own, and is
pinned here so the system can be understood and started from one place.

| Repository | Role | Stack | URL |
| --- | --- | --- | --- |
| **mi-curso-backend** | HTTP API + transcode worker. Owns identity, authorization, courses, curriculum, commerce, wallets, media and the audit trail. | Node.js 24 · TypeScript (ESM) · NestJS 12 · PostgreSQL 18 + TypeORM · Redis 8 · RabbitMQ · SeaweedFS · ffmpeg · Vitest · oxlint | https://github.com/saikoostark/mi-curso-backend |
| **mi-curso-frontend** | Browser-only web client. Every screen the learner, creator and administrator use. | Node.js ≥ 20.9 · Next.js 16 (App Router) · React 19 · TypeScript · Tailwind v4 · zod + react-hook-form · hls.js · Vitest | https://github.com/saikoostark/mi-curso-frontend |

---

## The problem it solves

Selling and delivering online courses usually means gluing together a storefront, a video
host, an access-control layer and a payment ledger — each with its own notion of who owns
what. MiCurso puts those concerns behind one API so that a single purchase decision drives
everything downstream:

- **One source of truth for entitlement.** Whether a course was bought with wallet credits
  or claimed for free, exactly one code path (`CommerceService`) writes the enrollment.
  Refunds revoke it and return the money in the same transaction.
- **Money that cannot drift.** Balances are projections of an append-only double-entry
  ledger; the database itself rejects updates or deletes on transactions and postings and
  enforces net-zero at commit. Amounts travel as decimal strings and are computed with
  `BigInt` cents.
- **Video access that matches entitlement.** Uploads go straight to object storage, are
  transcoded to HLS, and the API only hands out a playable URL when the viewer is entitled
  to that lesson.
- **Administration you can audit.** Concrete `module:action` attributes (granted directly
  or through groups) gate every admin route, and every mutating request is recorded —
  route, actor, target, IP, outcome — never bodies, query strings or cookies.

## How it is built

```
                    ┌──────────────────────────────┐
   browser  ──────► │  mi-curso-frontend (Next.js) │
                    │  :3001 — client components,  │
                    │  access token in memory,     │
                    │  refresh cookie (httpOnly)   │
                    └──────────────┬───────────────┘
                                   │  HTTPS + CORS (credentials: include)
                    ┌──────────────▼───────────────┐
                    │  mi-curso-backend (NestJS)   │        ┌────────────┐
                    │  :3000 — envelope, guards,   │───────►│ PostgreSQL │
                    │  capabilities, rate limits   │        └────────────┘
                    └───┬───────────┬──────────┬───┘        ┌────────────┐
                        │           │          │───────────►│   Redis 8  │
              ┌─────────▼──┐  ┌─────▼─────┐  ┌─▼─────────┐  └────────────┘
              │ SeaweedFS  │  │ RabbitMQ  │  │  worker   │
              │ raw/ + hls │  │  durable  │  │ (ffmpeg)  │
              └────────────┘  │   queue   │  └───────────┘
```

- **Two processes, one domain.** `main.ts` serves HTTP; `worker.ts` consumes the
  `media.transcode` queue and runs ffmpeg. Both boot from the compiled build, because Nest
  dependency injection needs the decorator metadata that `tsx`/esbuild drops.
- **The API is the only backend.** The frontend has no database, no server actions and no
  route handlers. Server components render static shells; anything session-aware is a
  client component, because the access token never leaves JavaScript memory.
- **Sessions rotate.** A 15-minute JWT for requests, plus an opaque
  `httpOnly`/`SameSite=Strict` refresh cookie scoped to `/auth` that rotates on every use.
  Presenting an already-rotated token is treated as theft and revokes every session of the
  account.
- **Errors are a contract.** Successes come back as `{ success: true, data }`; failures as
  `{ success: false, error: { code, message, details?, meta? } }`, with typed error-code
  maps owned by the module that raises them. The client branches on `code`
  (`insufficient_funds`, `already_enrolled`, …) instead of parsing prose.
- **Uploads never pass through the API.** The client asks for a presigned PUT, uploads
  bytes directly to SeaweedFS, reports completion, and polls the asset while the worker
  produces a 144p–4K adaptive HLS ladder (master playlist plus one rendition per rung, capped at the source height).

## What it covers

**Backend**

| Area | Highlights |
| --- | --- |
| Identity | Registration with email verification, login by email or username, rotating refresh sessions, refresh-reuse detection, session listing/revocation, profile editing, password change, two-sided email change, self-deletion and recovery. |
| Authorization | 24 concrete `module:action` attributes granted directly or via groups, enforced by per-route capability guards; superusers hold the full catalog. |
| Courses & curriculum | Draft → published → archived lifecycle, unique active slugs, nested catalogs with a cached public tree, ordered sections and lessons, reorder-by-full-replacement, preview flags and per-viewer video state. |
| Commerce | Paid and free acquisition with wallet debit, purchase history, admin refunds — all idempotent (`Idempotency-Key`). |
| Wallets | Append-only double-entry ledger with database-enforced invariants and admin credits. |
| Media | Presigned uploads with per-kind size/MIME caps, transcode job publishing, progress polling, HLS playback URLs. |
| Operations | Liveness/readiness/metrics, structured logging with redaction, audit trail, rate limiting, graceful shutdown, Swagger UI at `/docs`. |

**Frontend**

| Area | Routes |
| --- | --- |
| Landing | `/` — themed marketing page fed by live course and catalog data. |
| Auth | `/login`, `/register`, `/auth/verify-email`, `/auth/forgot-password`, `/auth/reset-password`, `/auth/recover-account`, `/auth/email/approve`. |
| Browse | `/courses`, `/catalogs`, `/courses/[id]` — search, catalog filters, and a CTA that reflects ownership, entitlement or price. |
| Learning | `/learning`, `/learning/[courseId]` — enrolled courses, lesson list, HLS player. |
| Studio | `/studio/courses`, `/studio/courses/new`, `/studio/courses/[id]/curriculum` — create courses, manage sections, lessons and ordering. |
| Media | `/media`, `/media/[id]` — upload with progress, watch transcode status, stream. |
| Account | `/account` (+ `password`, `email`, `sessions`, `wallet`, `purchases`). |
| Admin | `/admin/users`, `/admin/groups`, `/admin/courses`, `/admin/catalogs`, `/admin/audit`, `/admin/wallets`, `/admin/purchases`. |

Seven CSS-variable themes are switchable from the header (`vibrant` by default), and every
component styles itself through those tokens, so no page carries a hardcoded colour.

## Running it locally

Clone both repositories side by side (or use this folder as the parent):

```bash
git clone https://github.com/saikoostark/mi-curso-backend.git
git clone https://github.com/saikoostark/mi-curso-frontend.git
```

**Requirements:** Node.js 24, PostgreSQL 18 and Redis 8 for the API; for media features
also SeaweedFS, RabbitMQ 4.x and `ffmpeg`/`ffprobe` on `PATH`.

1. **Backend** — install, create `micurso_dev` / `micurso_test`, copy `.env.example` to
   `.env`, run migrations, bootstrap a superuser:

   ```bash
   cd mi-curso-backend
   npm install
   cp .env.example .env        # set DATABASE_URL, DATABASE_URL_TEST, REDIS_URL,
                               # REDIS_URL_TEST, JWT_SECRET, APP_URL, CORS_ORIGINS
   npm run db:migration:run
   npm run build && npm run create-superuser
   npm run start:dev           # http://localhost:3000/docs
   ```

2. **Frontend** — point it at the API and start it on 3001 (the API owns 3000):

   ```bash
   cd mi-curso-frontend
   npm install
   cp .env.example .env.local  # NEXT_PUBLIC_API_URL=http://localhost:3000
   npm run dev                 # http://localhost:3001
   ```

   The API must allow that origin: `CORS_ORIGINS=http://localhost:3001`. Cookies are sent
   with `credentials: 'include'`, so a wildcard origin is rejected at boot.

Emails (verification, reset, email-change approval) are written to a local outbox under
`mi-curso-backend/var/email-outbox/` during development; open the links from there.

## Testing

Both repositories test without external services by default.

```bash
cd mi-curso-backend  && npm test        # unit (Vitest, mocked dependencies)
cd mi-curso-backend  && npm run test:e2e   # real app + test Postgres/Redis
cd mi-curso-frontend && npm test        # jsdom: helpers, components, page flows
```

The backend e2e suite refuses to run unless `DATABASE_URL_TEST` / `REDIS_URL_TEST` differ
from the development targets, since it truncates data and clears keys. `npm run build` and
type-aware lint (`npm run lint`) are the type checks on the API; the frontend's
`npm run build` typechecks too.

## More detail

Each repository's README is the authoritative reference — API route tables, environment
variables, security notes and conventions:

- API and worker: https://github.com/saikoostark/mi-curso-backend
- Web client: https://github.com/saikoostark/mi-curso-frontend
- Interactive API docs, once running: http://localhost:3000/docs (OpenAPI at
  `/docs-json`)

## License

Private and unlicensed (`UNLICENSED`). All rights reserved.
