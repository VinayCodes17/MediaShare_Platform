# MediaShare — Complete Project Overview

> **Tagline:** Upload. Store. Share. Integrate.
>
> MediaShare is a developer-friendly media upload and sharing platform with an independent URL shortener. Users can upload images, videos and documents, get shareable links, and optionally shorten those links. External developers can use the same capabilities through a public API authenticated with API keys.

---

# 1. The project in one minute

MediaShare has two main products under one platform:

1. **Media platform:** Upload a file once, store it in object storage, and share it through a web link. Recipients can view or download it based on the link's access rules.
2. **URL shortener:** Submit any valid HTTP/HTTPS URL and receive a short link. It works independently of the media platform.

A third layer makes both products useful to other developers:

3. **Developer platform:** Users create API keys and call MediaShare's public REST APIs from their own backend applications.

The backend is divided into a small number of microservices so that identity/API-key management, media management and URL shortening have clear responsibilities.

## Core product flow

```text
                    MEDIA SHARING

 User / Developer
       |
       | Upload a file
       v
  Media API
       |
       +-------> Object Storage (actual file bytes)
       |
       +-------> PostgreSQL (file metadata)
       |
       v
  Share Page URL
       |
       v
  URL Shortener (optional)
       |
       v
  Short Share URL
       |
       v
  Recipient opens link
       |
       v
  View / Download
```

## The main promise

A developer should not need to build an upload system, object-storage integration, share-link handling and URL-shortening functionality from scratch. They should be able to integrate these capabilities through a documented API.

This is not intended to be a complete Google Drive or Dropbox replacement. The focus is **upload + store + share + developer integration**.

---

# 2. What problem are we solving?

## Problem A: Sharing media is repetitive

A user has a large video or a set of images and wants to share them with other people. Sending the full file repeatedly is inconvenient. MediaShare lets the user upload it once and share a link.

## Problem B: Developers repeatedly implement the same upload infrastructure

Imagine a developer building:

- A college event management website where students upload photos.
- A feedback application where users attach screenshots.
- A job portal where applicants upload documents.
- A small content platform where creators upload images and videos.

Each application may need upload validation, storage, file metadata, access links and download handling. Instead of rebuilding all of that, the developer can call MediaShare's API.

## Problem C: Long URLs are inconvenient to share

A separate URL-shortening tool converts long HTTP/HTTPS URLs into short links. It should not depend on the Media Service. It can shorten a MediaShare share-page URL or an unrelated external URL.

## Who will use it?

| User | What they need |
|---|---|
| Individual user | Upload a file and share a link |
| Student/team | Share event photos, project demos or documents |
| Developer | Integrate upload and short-link features into their application |
| Small product/team | Outsource basic media storage and link generation instead of implementing it |

## What makes this project useful as a portfolio project?

The product gives us practical opportunities to implement authentication, API keys, API design, object storage, service boundaries, rate limiting, database design, large-file handling, Docker, observability and security. The project is valuable because of the quality of its implementation, not because the basic idea is unprecedented.

---

# 3. Product boundaries: what are we building and what are we not building?

## We are building

- User registration and login.
- Image, video and document uploads.
- File metadata management.
- Object storage integration.
- Shareable media pages and download access.
- Independent URL shortening and redirection.
- API-key generation, listing and revocation.
- Public REST APIs for developers.
- Basic usage limits and API documentation.

## We are not building in Version 1

- A full cloud-drive replacement with folders, collaboration and document editing.
- Video streaming infrastructure comparable to YouTube.
- Video transcoding and adaptive bitrate streaming.
- Global CDN infrastructure.
- Kubernetes or a large event-driven system from day one.
- A billing/subscription platform.
- Complex organization/team permissions.

These can be considered only after the core product works reliably.

---

# 4. Important concepts: understand these before coding

## 4.1 Actual file vs file metadata

A video may be 150 MB. We should not store those 150 MB as a binary value inside PostgreSQL.

Instead:

- **Object storage** stores the actual file bytes.
- **PostgreSQL** stores information about the file: who uploaded it, its name, type, size, storage key, status and timestamps.

Example metadata:

```json
{
  "media_id": "med_8f72a1d9",
  "owner_id": "usr_123",
  "file_name": "college-event.mp4",
  "mime_type": "video/mp4",
  "size_bytes": 157286400,
  "storage_key": "users/usr_123/med_8f72a1d9",
  "status": "ready"
}
```

The `storage_key` is an internal object-storage identifier. It is not the public URL. The share token should be a separate, high-entropy random value; do not expose a predictable database ID as the only protection for an unlisted link.

## 4.2 Object storage

Object storage is designed to store large files as objects. We will use **MinIO locally** because it exposes an S3-compatible API. In a production deployment, we can evaluate an S3-compatible managed provider such as Amazon S3 or Cloudflare R2.

MinIO is not our application database. It stores the file bytes. PostgreSQL stores the metadata.

## 4.3 Media ID, share URL and short URL are different

These three things must not be confused:

```text
Internal media ID: med_8f72a1d9
Share token:      random, high-entropy token (separate from the media ID)
Share page URL:   https://app.mediashare.dev/s/<share-token>
Short URL:        https://ms.to/a7Kx2
```

- **Media ID** identifies a media record internally.
- **Share page URL** is the user-facing page on MediaShare. It can display a preview and offer a download.
- **Short URL** is a compact redirect link pointing to the share page.

The object-storage URL is a separate technical URL. It may be temporary/signed and should not be treated as the permanent public share link.

## 4.4 Public, unlisted and private access

For Version 1, keep the access model simple:

- **Unlisted link:** Anyone who has the hard-to-guess share link can access it. It is not searchable or listed publicly, but anyone can forward the link.
- **Private:** Only the owner or an authenticated, authorized user can access it.

Do not describe an unlisted link as fully private. Possession of the link grants access. Password-protected links and expiry can be future features.

## 4.5 API key vs user login token

They serve different purposes:

- A **login session/JWT** represents a user who is interacting with the MediaShare website.
- An **API key** identifies a developer application or integration calling the public API.

API keys are intended for server-to-server use. Never put a secret API key in frontend JavaScript, a public mobile app bundle or a Git repository. A browser-based app should call its own backend, and that backend should call MediaShare.

---

# 5. Proposed architecture

Keep four logical components. Only three of them need to be application microservices at first; the gateway is the entry point/reverse proxy.

```text
                         USERS / DEVELOPER APPS
                                  |
                                  v
                         NGINX API GATEWAY
                          /       |       \
                         /        |        \
                        v         v         v
                   Identity     Media      URL Shortener
                    Service    Service       Service
                       |          |             |
                       v          +-------> PostgreSQL
                  PostgreSQL      |
                                  +-------> MinIO
                                  |
                                  v
                             Share Page API
```

A more complete request view:

```text
Browser / External Backend
          |
          v
     Nginx Gateway
          |
          +---- /auth/*, /api-keys/* ----> Identity Service
          |
          +---- /media/* ---------------> Media Service
          |
          +---- /urls/* and /{code} ----> URL Shortener Service
```

## Service 1: Identity & Developer Service

**Purpose:** Know who the user is and which developer application is making an API request.

Responsibilities:

- User registration and login.
- Password hashing and login-token issuing.
- API-key generation.
- API-key validation.
- API-key revocation and listing.
- Associating API keys with an owner.
- Optional API-key scopes and quotas later.

Keep API-key management inside this service initially. A separate API-Key microservice would add network calls and deployment complexity without providing much value at this stage.

## Service 2: Media Service

**Purpose:** Manage media records and coordinate file uploads/downloads.

Responsibilities:

- Create an upload request.
- Validate filename, content type and maximum file size.
- Generate a unique media ID and storage key.
- Create a pre-signed upload URL for object storage.
- Confirm that upload completed.
- Save and retrieve metadata.
- Generate/return a share-page URL.
- Enforce owner and access permissions.
- Delete the object and corresponding metadata when requested.

The Media Service should not become a video-processing service in Version 1. It should reliably upload, store, identify, share and retrieve files. For API-key protected endpoints, it can call a private Identity Service validation endpoint to resolve the key owner and status. Keep that internal endpoint reachable only on the private service network.

## Service 3: URL Shortener Service

**Purpose:** Convert a destination URL into a short code and resolve that code later.

Responsibilities:

- Accept a destination HTTP/HTTPS URL.
- Generate a unique short code.
- Store the short-code-to-destination mapping.
- Resolve a short code when someone opens it.
- Return an HTTP redirect.
- Support expiry and custom aliases later.
- Record basic click analytics later.

It must work with arbitrary supported URLs, not only MediaShare media links. It should not call the Media Service to do its basic job.

## Component 4: API Gateway / Reverse Proxy

**Purpose:** Provide one public entry point to the backend services.

Responsibilities:

- Route requests to the correct service.
- Keep internal service addresses hidden from clients.
- Apply basic request-size and connection limits.
- Add request IDs and access logs.
- Optionally apply simple edge rate limits.

Use **Nginx** initially. It is a reverse proxy and gateway for our small deployment. Do not add Kong on day one. Kong can be evaluated later if we need API-consumer management, plugins or more advanced gateway policies.

---

# 6. Technology stack and why we use each part

| Technology | Where it is used | Purpose / why |
|---|---|---|
| Python + FastAPI | Each backend service | Build typed, documented REST APIs quickly |
| Pydantic | Request/response schemas and settings | Validate incoming data and configuration |
| SQLAlchemy | Database access | Map Python models to PostgreSQL records |
| Alembic | Database migrations | Change schema safely as the project evolves |
| PostgreSQL | Service-owned metadata | Store users, API-key hashes, media metadata and URL mappings |
| MinIO | Local object storage | Store actual image/video/document bytes using an S3-compatible API |
| Nginx | Public gateway | Route incoming traffic to internal services |
| Docker | Package each service | Ensure consistent development/runtime environments |
| Docker Compose | Local orchestration | Run gateway, services, PostgreSQL and MinIO together |
| React (optional frontend) | Web dashboard and share pages | Give users a visual interface to upload/manage/share files |
| Redis (later) | Cache and rate-limit counters | Reduce repeated lookups and support fast counters when needed |
| RabbitMQ (later) | Background jobs | Process work asynchronously when tasks become slow/heavy |
| Prometheus + Grafana (later) | Monitoring | Measure service health, latency, throughput and errors |
| OpenTelemetry (later) | Tracing | Follow a request across multiple services |

## Why FastAPI?

FastAPI is a good fit for this project because it supports request validation, typed schemas, async endpoints and automatic OpenAPI documentation. Each service can expose its own API contract.

## Why PostgreSQL?

We need reliable structured data and relationships: user ownership, API-key metadata, media records and short-code mappings. PostgreSQL is a solid relational database for these records.

## Why MinIO?

It lets us practise the same general S3-style object-storage workflow locally. We can develop without putting large binary files into PostgreSQL. The storage adapter should be written so a managed S3-compatible service can replace MinIO later.

## Why Docker Compose?

Even with multiple services, we can start the whole local system with one Compose project. That makes development and demos manageable without introducing Kubernetes.

## Why REST first?

REST is sufficient for our initial service-to-service communication. gRPC is a learning/optimization option later, not a requirement. We should introduce it only when there is a clear need or a specific learning objective.

---

# 7. Detailed end-to-end flows

## Flow A: A normal user uploads and shares a file

1. User logs into the MediaShare website.
2. User selects an image, video or document.
3. Frontend sends an authenticated request to create an upload.
4. Nginx routes the request to the Media Service.
5. Media Service validates file metadata such as expected type and size.
6. Media Service creates a `pending` media record in PostgreSQL.
7. Media Service asks MinIO for a pre-signed upload URL and returns it to the frontend.
8. Frontend uploads file bytes directly to MinIO using that temporary URL. The large file does not need to pass through the Media Service process.
9. Frontend tells Media Service that upload is complete.
10. Media Service verifies the object exists and checks relevant metadata, then marks the media record `ready`.
11. Media Service returns a share-page URL.
12. Optionally, the frontend calls the URL Shortener Service and receives a short URL.
13. User shares that short URL with the recipient.

Example response:

```json
{
  "media_id": "med_8f72a1d9",
  "status": "ready",
  "share_url": "https://app.mediashare.dev/m/med_8f72a1d9",
  "short_url": "https://ms.to/a7Kx2"
}
```

The short URL can be returned in the same overall user experience, but keep the services independent: the Media Service creates the share URL; the URL Shortener creates a short link when requested. The frontend or API orchestration layer can call both.

## Flow B: Recipient opens a short media link

1. Recipient opens `https://ms.to/a7Kx2`.
2. Nginx routes the short-code request to the URL Shortener Service.
3. URL Shortener looks up `a7Kx2` in its database.
4. It checks whether the link exists and has not expired.
5. It responds with a temporary redirect (normally HTTP 302) to the stored share-page URL.
6. Browser loads the MediaShare share page.
7. Share page requests media details from the Media Service.
8. Media Service checks the share access rules and returns permitted metadata plus a temporary signed download/view URL, or another safe delivery method.
9. Browser displays the image/video or lets the recipient download the file.

For a large file, the browser should fetch the bytes from object storage or a CDN using a suitable signed URL. Do not make the application server stream every large file unless there is a specific reason.

## Flow C: Developer uses the public API

1. Developer creates a MediaShare account.
2. Developer generates an API key from the dashboard.
3. The secret key is shown once. Developer copies it to their backend's secret manager/environment variables.
4. Their backend calls MediaShare through the public API and sends the key in the Authorization header.
5. Gateway routes the request to the relevant service.
6. The Media Service validates the API key through a private Identity Service validation endpoint (or receives a trusted identity assertion from a properly configured gateway). For the first implementation, calling the private validation endpoint is easiest to reason about. Do not trust user-supplied identity headers.
7. The Media Service performs the requested action for that owner.
8. Developer receives a normal JSON response containing the media ID and share URL.

Example:

```bash
curl -X POST https://api.mediashare.dev/v1/media/uploads \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"filename":"poster.png","content_type":"image/png","size_bytes":240000}'
```

The response contains the temporary upload URL. The developer's backend or client then uploads the bytes to that URL and calls the upload-completion endpoint.

**Important:** The API key should stay on the developer's server. Do not expose it in public frontend code.

## Flow D: URL Shortener works independently

1. User or developer submits any supported destination URL.
2. Gateway routes the request to URL Shortener Service.
3. URL Shortener validates the scheme and applies abuse-prevention checks.
4. It generates a unique short code.
5. It saves the mapping in its own data store.
6. It returns the short URL.
7. When anyone opens the short URL, the service resolves the code and redirects to the original destination.

Example request:

```json
{
  "url": "https://example.com/a/very/long/path?campaign=summer"
}
```

Example response:

```json
{
  "short_code": "K8xP2",
  "short_url": "https://ms.to/K8xP2"
}
```

---

# 8. API surface: what endpoints do we need?

Exact paths can change during implementation. This is a practical starting contract.

## Identity and API keys

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/v1/auth/register` | Create an account |
| POST | `/v1/auth/login` | Log in and receive a session token |
| POST | `/v1/api-keys` | Generate an API key |
| GET | `/v1/api-keys` | List key metadata (never return full secrets) |
| DELETE | `/v1/api-keys/{key_id}` | Revoke an API key |

Do not implement a regenerate endpoint that reveals an old key. Generate a new key and revoke the old one. The secret should only be shown when first created.

## Media

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/v1/media/uploads` | Create a media record and get a pre-signed upload URL |
| POST | `/v1/media/{media_id}/complete` | Confirm the upload completed |
| GET | `/v1/media/{media_id}` | Get metadata/access details |
| GET | `/v1/media` | List the caller's media |
| DELETE | `/v1/media/{media_id}` | Delete media and its object |

## URL shortener

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/v1/urls` | Create a short link |
| GET | `/{short_code}` | Resolve and redirect |
| GET | `/v1/urls/{short_code}/stats` | Optional click statistics |
| DELETE | `/v1/urls/{short_code}` | Optional owner deletion |

Keep the public redirect route short and easy to share. Keep management routes under `/v1/urls`.

---

# 9. Database design and data ownership

A microservice should own the data it writes. Other services should use its API instead of querying its tables directly.

For a student project, we can run one PostgreSQL container initially, while keeping separate databases or schemas and separate credentials for each service. That gives us simpler local operations without pretending all services share one application database.

## Identity database

### `users`

- `id`
- `email`
- `password_hash`
- `created_at`
- `status`

### `api_keys`

- `id`
- `user_id`
- `name`
- `key_prefix`
- `key_hash`
- `created_at`
- `last_used_at`
- `revoked_at`

Never store the raw API key. Generate a high-entropy random secret, show it once, and store a secure hash. Keep a non-secret prefix to help a user identify which key they are revoking.

## Media database

### `media`

- `id`
- `owner_id`
- `original_filename`
- `mime_type`
- `size_bytes`
- `storage_key`
- `status` (`pending`, `ready`, `failed`, `deleted`)
- `visibility` (`unlisted`, `private`)
- `share_token_hash` (for unlisted sharing; nullable for private-only media)
- `created_at`
- `deleted_at`

The Media Service owns this table. `owner_id` refers to the identity of the user, but the Media Service does not directly edit the Identity Service's user table. Add a separate random `share_token_hash` (or equivalent token record) for unlisted access; store a hash rather than exposing the internal media ID as the share secret.

## URL database

### `short_urls`

- `id`
- `owner_id` (nullable for anonymous links only if we explicitly support them)
- `short_code`
- `destination_url`
- `created_at`
- `expires_at`
- `disabled_at`

### `url_clicks` (later)

- `id`
- `short_url_id`
- `clicked_at`
- `referrer` (optional)
- `country/region` (only if collected responsibly and accurately)

The URL Shortener owns these tables. A shortener mapping should not depend on the Media database.

---

# 10. Security and reliability requirements

File upload and URL redirection are both abuse-prone features. Security is part of the core product, not just an advanced add-on.

## API key safety

- Generate keys using a cryptographically secure random generator.
- Store only a hash, never the raw secret.
- Show the secret only once at creation.
- Allow revocation.
- Record last-used time and key owner.
- Add per-key limits and scopes when needed.
- Keep keys in backend environment variables/secret management, not in frontend bundles or source control.

## Upload safety

- Enforce maximum file size.
- Validate actual content type where possible; do not trust filename extension alone.
- Use random storage keys rather than user-provided paths.
- Keep the object bucket private by default.
- Use short-lived pre-signed URLs.
- Verify upload completion before marking a media record `ready`.
- Restrict allowed file types in the first release.
- Set safe download headers, including `Content-Disposition` where appropriate and `X-Content-Type-Options: nosniff` for relevant responses.
- Add malware scanning before broad public use if arbitrary file types are supported.

## Share-link safety

- Use high-entropy, unguessable IDs/tokens for unlisted sharing.
- Make expiry/revocation possible in a later iteration.
- Do not expose storage credentials or permanent internal storage paths.
- Be clear that unlisted links can be forwarded.

## Short-link safety

- Accept only `http` and `https` destinations.
- Prevent custom-code collisions.
- Add creation rate limits and abuse reporting.
- Consider blocking known malicious destinations or using a reputation provider if this becomes a public service.
- Avoid building automatic URL previews in Version 1. Fetching arbitrary URLs to generate previews introduces SSRF and other security risks.

## Reliability

- A failed upload should not leave an object and database record permanently inconsistent.
- Use `pending`/`ready`/`failed` states and a cleanup job for stale pending uploads.
- Make delete operations idempotent where possible.
- Set database constraints and indexes for frequently used lookup fields.
- Log errors with a request ID so a request can be traced across services.

---

# 11. Feasibility: how realistic is this?

## Overall assessment

| Scope | Feasibility | Why |
|---|---|---|
| Basic working MVP | High | Upload, metadata, storage, links and redirects are standard backend workflows |
| Small microservice deployment | High | Three services plus Nginx can run with Docker Compose |
| Developer API and API keys | High | Clear authentication and REST API requirements |
| Production-grade public file service | Medium | Requires strong abuse controls, storage cost management, scanning, monitoring and operational work |
| Large-scale video platform | Low for an initial solo project | Video delivery, transcoding, bandwidth, CDN and storage costs grow significantly |

The right target is a reliable MVP that can handle a controlled number of users and files. Do not promise unlimited storage or production-scale video delivery.

## Main difficult areas

1. **Large-file uploads:** Uploads can fail midway. Use pre-signed multipart uploads later for very large files.
2. **Access control:** A share URL must not accidentally expose private media.
3. **Storage lifecycle:** Deleting metadata and deleting the actual object must stay consistent.
4. **API-key security:** Keys need secure generation, hashing, revocation and rate limits.
5. **Public URL shortener abuse:** Short links can be used for spam or phishing, so rate limits and abuse controls matter.
6. **Operational complexity:** Multiple services mean multiple logs, configs, health checks and deployments.

## Cost reality

Local development with Docker Compose, PostgreSQL and MinIO can be done without paying for a cloud storage service. A public deployment may incur storage, bandwidth/egress, compute and domain costs. Video is particularly expensive to serve at scale because repeated viewing consumes bandwidth. Start with file-size limits and a small test audience.

---

# 12. How to make the project challenging without overengineering it

Choose challenges that deepen the current product instead of adding unrelated technologies.

## Level 1 — Strong MVP (must complete)

- User login.
- API-key generation and revocation.
- Upload images/documents and a small video.
- MinIO object storage.
- PostgreSQL metadata.
- Public/unlisted share page.
- Independent URL shortening.
- Redirect handling.
- Docker Compose and Nginx.
- OpenAPI/Swagger documentation.

## Level 2 — Strong backend engineering

- Per-user storage quota.
- Per-API-key rate limits.
- File size/type policies.
- Short-link expiry and disable functionality.
- Basic analytics: upload count, storage used, short-link clicks.
- Pagination and filtering for media listing.
- Idempotency for upload-completion requests.
- Retry-safe cleanup for incomplete uploads.
- Request IDs and structured logs.

## Level 3 — Advanced distributed-systems features

Add these only after the core product is stable:

- **Redis:** Cache frequently resolved short codes and maintain fast rate-limit counters.
- **RabbitMQ:** Queue background tasks such as image thumbnail generation, metadata extraction or malware scanning.
- **Worker service:** Consume jobs and update media-processing status.
- **gRPC:** Try it for a specific internal service-to-service interaction if you want to learn typed RPC; do not replace every REST endpoint just to use it.
- **Prometheus + Grafana:** Track request rate, errors, latency, storage usage and worker queue depth.
- **OpenTelemetry:** Trace one request across Gateway → Identity → Media → Storage.
- **CDN:** Improve delivery performance for frequently accessed media once deployment and cost justify it.

## Level 4 — Product maturity

- Password-protected share links.
- Expiring links.
- Custom short aliases.
- Bulk upload.
- Multipart/resumable uploads.
- Media thumbnails and previews.
- Video metadata extraction.
- Malware scanning.
- Webhook notifications.
- Developer usage dashboard.
- API-key scopes, quotas and usage analytics.

Do not add every item. Pick two or three advanced features that you can finish and explain deeply.

---

# 13. Recommended development roadmap

## Phase 0 — Design the contracts

- Finalize the user-facing flows.
- Decide what is public vs private/unlisted.
- Define the request/response schemas.
- Draw the service boundaries.
- Decide the maximum file size and supported types for the MVP.

**Deliverable:** Architecture diagram, API endpoint list and database model.

## Phase 1 — Build the simplest media workflow

- Create Media Service.
- Connect PostgreSQL.
- Connect MinIO.
- Implement upload creation, upload completion and metadata retrieval.
- Build a simple share page and download flow.

**Deliverable:** A user can upload a file and another person can open its share page.

## Phase 2 — Build the independent URL shortener

- Create URL Shortener Service.
- Generate unique short codes.
- Save URL mappings.
- Resolve a code and redirect.
- Verify it works for both MediaShare links and unrelated external links.

**Deliverable:** A long URL becomes a short URL and redirects correctly.

## Phase 3 — Add identity and developer access

- Add registration and login.
- Add API-key generation, one-time display, hashing and revocation.
- Protect API endpoints.
- Implement per-key request limits.

**Deliverable:** An external backend can upload through the public API using an API key.

## Phase 4 — Gateway and local orchestration

- Put Nginx in front of services.
- Add health endpoints.
- Add Dockerfiles and Docker Compose.
- Keep environment variables and secrets outside source control.

**Deliverable:** Start the whole system with Docker Compose and use it through one public local entry point.

## Phase 5 — Hardening and presentation

- Add file validation and limits.
- Add expiry/deletion behavior.
- Add structured logs and request IDs.
- Add tests for unauthorized access, expired links and duplicate short codes.
- Write API documentation and an integration example.

**Deliverable:** A demo-ready platform with documented APIs and tested failure cases.

---

# 14. What should we deliberately postpone?

| Technology/feature | Why postpone it? | When to add it |
|---|---|---|
| Kafka | More operational complexity than the initial workflows need | If we later need durable event streams or multiple consumers |
| Kubernetes | Not required to run a few services locally | After containerized deployment and scaling needs are understood |
| gRPC | REST is easier to debug and sufficient initially | For a measured internal RPC use case or learning milestone |
| Redis | PostgreSQL is enough for initial traffic and simple limits | When caching/rate-limit throughput becomes a bottleneck |
| Separate API-Key Service | Identity Service can own keys initially | Only if key management becomes a genuinely independent domain |
| Video transcoding | Adds CPU/GPU workers, queues and storage variants | After basic upload and playback are reliable |
| Billing | Adds payment, plans and entitlement complexity | Only after real usage and quota requirements exist |

A good microservice project is not the one with the highest number of technologies. It is the one where every service has a clear reason to exist and the system behaves reliably.

---

# 15. How we will test whether the platform actually works

## Functional tests

- Upload an allowed image and retrieve it.
- Upload a supported video and open its share page.
- Upload an invalid or oversized file and confirm rejection.
- Create a short link for a MediaShare page.
- Create a short link for an unrelated external URL.
- Open a short URL and confirm the redirect destination.
- Revoke an API key and confirm it can no longer make requests.
- Try to access another user's private media and confirm denial.
- Expire or disable a link and confirm it no longer works.

## Reliability tests

- Retry an upload-completion request and ensure it does not create duplicate records.
- Stop MinIO during an upload and confirm the media record does not become `ready` incorrectly.
- Restart a service and confirm persisted metadata remains available.
- Try two requests that generate short codes concurrently and confirm there is no collision.

## Basic performance tests

Measure separately:

- API response latency.
- Upload completion time.
- Redirect latency.
- Media download throughput.
- Database query time.

Do not confuse API latency with file-transfer time. For direct-to-object-storage uploads, the application API creates the upload session, while the file bytes travel directly between client and storage.

---

# 16. Suggested repository structure

A monorepo is easiest for the first version. It keeps shared docs and Compose configuration together while preserving separate service folders.

```text
mediashare/
|
|-- services/
|   |-- identity-service/
|   |   |-- app/
|   |   |-- tests/
|   |   |-- Dockerfile
|   |   `-- pyproject.toml
|   |
|   |-- media-service/
|   |   |-- app/
|   |   |-- tests/
|   |   |-- Dockerfile
|   |   `-- pyproject.toml
|   |
|   `-- url-shortener-service/
|       |-- app/
|       |-- tests/
|       |-- Dockerfile
|       `-- pyproject.toml
|
|-- gateway/
|   `-- nginx.conf
|
|-- frontend/                 # optional React application
|-- infra/
|   `-- docker-compose.yml
|-- docs/
|   |-- architecture.md
|   `-- api-examples.md
|-- .env.example
|-- .gitignore
`-- README.md
```

Avoid sharing database models between services. If common utilities are needed, share only small, stable contracts/helpers; do not create a giant shared package that couples every service.

---

# 17. Final architecture decisions

These are the recommended decisions for Version 1:

| Decision | Choice |
|---|---|
| Architecture | Small microservice-based system |
| Services | Identity/Developer, Media, URL Shortener |
| Entry point | Nginx reverse proxy/API gateway |
| Backend framework | FastAPI |
| API style | REST/JSON |
| Primary database | PostgreSQL, logically owned by each service |
| File storage | MinIO locally; S3-compatible provider in production if needed |
| Upload approach | Pre-signed direct-to-object-storage upload |
| Auth for website | Session/JWT-based user authentication |
| Auth for developers | Hashed API keys, stored and managed by Identity Service |
| Media sharing | Unlisted share page initially, private access supported by owner checks |
| URL shortening | Independent service that accepts supported HTTP/HTTPS URLs |
| Redirect response | HTTP 302 for flexible short-link destinations |
| Local deployment | Docker Compose |
| Internal communication | REST initially |
| Redis/queue/Kubernetes | Later, only when justified |

---

# 18. One final mental model

When you are confused about what belongs where, remember these questions:

- **Who is making the request?** Identity Service answers this.
- **What file is this and who owns it?** Media Service answers this.
- **Where are the actual file bytes?** Object Storage answers this.
- **What should this short code redirect to?** URL Shortener answers this.
- **Where should the incoming request go?** Nginx Gateway answers this.
- **How can another application use our platform?** Public APIs and API keys answer this.

The core system is:

```text
AUTHENTICATE
     |
     v
UPLOAD --> STORE --> CREATE SHARE PAGE --> SHORTEN (OPTIONAL)
                                          |
                                          v
                                      REDIRECT
                                          |
                                          v
                                     VIEW / DOWNLOAD
```

**Build the complete end-to-end flow first.** Once a user can upload a file, share it, open it from another device, shorten the link, and use the same workflow through an API key, the core project is real. Add queues, caching, analytics and observability only after that flow is reliable.
