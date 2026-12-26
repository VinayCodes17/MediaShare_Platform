# MediaShare architecture plan

This file is the current architecture. `MediaShare_Complete_Project_Overview.md` is still the product spec (what we build, API shapes, security rules). Where that overview describes three backend microservices, this plan replaces that layout: one backend process, three modules.

## Decision

MediaShare is a monorepo with two apps:

- `apps/api` — one Node.js server. Identity, media, and the URL shortener are modules inside that process.
- `apps/web` — the React dashboard and share pages, added when the API flows exist.

Language is JavaScript with ESM (`"type": "module"`). The folder layout stays the same when files are renamed from `.js` to `.ts`. Turn TypeScript on later with `allowJs` and convert one module at a time: `shared`, then `identity`, then `media`, then `shortener`.

One server is the product shape. This API creates records, checks access, and returns links. File bytes go to object storage with a presigned URL, so Node does not hold the upload. That design serves a real product at millions of requests per day on one machine. Millions of requests per second needs more copies of this same server, plus a cache on the short-link redirect. The code stays stateless so a second copy can be added without splitting into microservices: sessions and rate-limit counters live in a database or Redis, never in a process-local `Map`.

`server.js` and `worker.js` are two processes of the same codebase. The HTTP process answers requests. The worker runs slow jobs (abandoned upload cleanup, click counts) so those jobs do not sit on the request path.

## Repository layout

```text
MediaShare_Platform/
├── apps/
│   ├── api/
│   │   ├── src/
│   │   │   ├── main/                 # server.js, worker.js, app.js
│   │   │   ├── config/               # env → one config object
│   │   │   ├── modules/
│   │   │   │   ├── identity/
│   │   │   │   ├── media/
│   │   │   │   └── shortener/
│   │   │   ├── infrastructure/       # db, storage, cache, queue
│   │   │   └── shared/               # errors, logger, http, middleware, observability
│   │   └── tests/
│   │       ├── unit/
│   │       └── integration/
│   └── web/
│       └── src/                      # app, pages, features, components, lib
├── packages/
│   └── contracts/                    # shared constants, only once both apps need them
├── infra/
│   ├── compose/                      # api, worker, postgres, minio, redis, nginx
│   └── nginx/
├── package.json                      # npm workspaces
└── ARCHITECTURE.md
```

Each feature module uses the same layers:

```text
modules/<name>/
├── index.js                 # the only file other modules may import
├── http/                    # routes and controllers
├── application/             # one user action per file
├── domain/                  # pure rules: no Express, no database
├── persistence/             # SQL or the current Mongoose model
└── *.validator.js           # Zod request schemas, added with each endpoint
```

`src/main/app.js` is the composition root. It mounts:

| Mount | Module |
|---|---|
| `/v1/auth` | identity (email/password later, Google, GitHub) |
| `/v1/api-keys` | identity, when API keys are built |
| `/v1/media` | media |
| `/v1/urls` | shortener management |
| `GET /:code` | shortener redirect, mounted last so it does not swallow `/v1` |

That table is the target. The moved `app.js` still mounts the original paths: `/auth/google` and `/auth/github`.

## Rules

- A module calls another module only through that module's `index.js`. Media may ask identity to validate an API key. It does not import `identity/persistence`.
- HTTP handlers read the request and call one use case. They do not contain business rules or queries.
- Domain functions take plain data and return plain data. Tests for access rules (unlisted vs private) do not need Express or a database.
- Persistence is the only place that talks to the database.
- Infrastructure adapters (object storage, cache, queue) are swapped from `app.js` / config. Use cases depend on a small storage interface, so MinIO can be replaced by S3 or R2 later.
- One PostgreSQL database is the target, with tables owned by a module: `users` and `api_keys` (identity), `media` (media), `short_urls` (shortener). Modules do not query each other's tables. Migrations live in `infrastructure/db/migrations`.

## What is already in the tree

The old `Auth_Service` npm project was removed. Its source now lives in the identity module:

The old `Auth_Service` source was moved as written. Import paths are the only edits, so the files resolve from their new folders. Routes are still `/auth/google` and `/auth/github`.

| Old file | New file |
|---|---|
| `server.js` | `apps/api/src/main/server.js` |
| `src/app.js` | `apps/api/src/main/app.js` |
| `src/database/Auth.databse.js` | `apps/api/src/infrastructure/db/Auth.databse.js` |
| `src/routes/googleAuth.route.js` | `apps/api/src/modules/identity/http/googleAuth.route.js` |
| `src/routes/gitAuth.route.js` | `apps/api/src/modules/identity/http/gitAuth.route.js` |
| `src/routes/Auth.route.js` | `apps/api/src/modules/identity/http/Auth.route.js` |
| `src/controllers/createuser.controler.js` | `apps/api/src/modules/identity/application/createuser.controler.js` |
| `src/model/users.schema.js` | `apps/api/src/modules/identity/persistence/users.schema.js` |

`apps/api/.env` is the same local secret file, gitignored. Callback URLs in it are unchanged: `/auth/google/callback` and `/auth/github/callback`.

Identity still uses MongoDB through Mongoose. Media and shortener folders are empty until those modules are written. PostgreSQL remains the target database for the product.

## Build order

1. Config, database connection, error shape, and the HTTP server.
2. Finish identity: create or find the user after Google and GitHub login, then add email/password register and login with a session or JWT stored outside process memory.
3. Media module and `infrastructure/storage`: presigned upload, pending → ready, share token, delete.
4. Shortener module: create a code, redirect on `GET /:code`.
5. API keys inside identity, then middleware that protects media and shortener routes.
6. Redis cache, rate limit, and the worker, after the three modules work.
7. Request logs, health checks, and integration tests before treating it as a product.

## Runtime, local

```text
Browser or developer app
        |
        v
   nginx (later, in infra/nginx)     one public entry
        |
        v
   apps/api  server.js               modules in one process
        |
        +---- PostgreSQL             target database for all modules
        +---- MongoDB                current identity database only
        +---- MinIO                  file bytes, private bucket
        +---- Redis                  cache and rate limits, when added

   apps/api  worker.js               same image, different command, added with the job work
```

Run the API from the repo root with `npm run dev` after `npm install`.

## Concepts and where they go

| Concept | Home |
|---|---|
| Routing and `/v1` versioning | `modules/*/http`, mounted in `main/app.js` |
| Input validation | `*.validator.js` next to the module |
| Use cases | `application/` |
| Password hashing, session or JWT | `identity` + `shared/middleware` |
| Unlisted vs private access | `media/domain` |
| API keys | `identity`, checked by middleware |
| Queries, transactions, migrations | `persistence/` and `infrastructure/db` |
| Presigned uploads | media use case + `infrastructure/storage` |
| Rate limit and idempotency | `shared/middleware` + `infrastructure/cache` |
| Hot short-link lookups | `infrastructure/cache`, used by shortener |
| Jobs off the request | `main/worker.js` + `infrastructure/queue` |
| Request id, logs, health | `shared/logger`, `shared/observability` |
| Tests against a real database | `tests/integration` |
