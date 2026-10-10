# Jobful — Technical Deep Dive

> Software Engineering project documentation: architecture, workflows, frameworks, data model, security, and design decisions. Written for presentation and viva preparation.

---

## 1. Problem Statement

Job seekers repeat the same work across every application: reading listings that don't fit, re-typing their profile, and hand-tailoring a CV and cover letter for each role. Job boards return results by keyword, not by *fit*.

**Jobful** is an end-to-end job application assistant that:

1. Builds a structured, normalized profile from the user's CV (LLM-assisted parsing, human-confirmed).
2. Searches live job listings from multiple providers and **filters them by fit** using a two-tier pipeline (cheap algorithm first, LLM only when needed).
3. Tracks applications through a status pipeline with full audit history.
4. Generates a **tailored CV and cover letter per job** and compiles them to PDF.

---

## 2. High-Level Architecture

```mermaid
flowchart LR
    U[User / Browser] -->|HTTPS, JSON| FE[Next.js 15 Frontend<br/>React 19 + Tailwind]
    FE -->|REST /api/* + Bearer JWT| BE[FastAPI Backend<br/>Python 3.12]
    BE -->|psycopg2, raw SQL| DB[(PostgreSQL<br/>local / Supabase)]
    BE -->|LLM calls| GROQ[Groq API<br/>llama-3.3-70b-versatile]
    BE -.fallback.-> HF[HuggingFace Inference]
    BE -->|live search| JS[JSearch via RapidAPI]
    BE -->|live search| AZ[Adzuna API]
    BE -->|SMTP/STARTTLS| MAIL[Gmail SMTP]
    BE -->|HTML to PDF| PW[Playwright Chromium]
    BE -->|PDF upload| ST[Supabase Storage]
```

**Style:** a classic three-tier client–server architecture (presentation → application → data), with the backend acting as the single gateway to every external service. The browser never talks to the database, the LLM, or the job APIs directly, so **all secrets stay server-side**.

### Backend layering (separation of concerns)

```
routes/        → HTTP surface: path, method, rate limit, auth dependency
controllers/   → thin adapters: request schema → service call → response schema
services/      → business logic (auth, CV parsing, search, filtering, documents)
db/            → connection, executor helpers, SQL file loader
db/queries/    → one .sql file per query (69 files)
core/          → config (pydantic-settings), JWT security, rate limiter
api/schemas/   → Pydantic request/response models (validation + OpenAPI docs)
```

This is a **layered architecture**. Each layer depends only on the one below it, which keeps the HTTP code, the business rules and the persistence code independently testable and replaceable.

---

## 3. Technology Stack and Why Each Was Chosen

| Layer | Technology | Why |
|---|---|---|
| Frontend framework | **Next.js 15 (App Router)** | File-based routing, React Server/Client components, dev rewrites to proxy `/api`, static export for single-image deploy |
| UI library | **React 19** | Component model, hooks (`useState`, `useEffect`, context) |
| Styling | **Tailwind CSS 3** | Utility-first, consistent design tokens, no CSS file sprawl |
| Language (FE) | **TypeScript 5** | Typed API contracts (`EducationPreview`, `Tag`, …) catch mismatches at compile time |
| Backend framework | **FastAPI** | Async ASGI, automatic validation via Pydantic, auto-generated OpenAPI docs at `/docs`, dependency injection |
| Server | **Uvicorn** (ASGI) | High-performance async server with hot reload |
| Validation | **Pydantic v2 + pydantic-settings** | Request/response schemas, typed `.env` config |
| Database | **PostgreSQL** (17 locally / Supabase in prod) | Relational integrity, `CHECK` constraints, triggers, views, `citext`, `pgcrypto` |
| DB driver | **psycopg2** | Mature, parameterized queries; **no ORM by design** |
| Auth | **PyJWT + bcrypt** | Stateless access tokens, hashed passwords, rotating refresh tokens |
| Rate limiting | **slowapi** | Per-IP limits on expensive endpoints (CV upload: 5/min) |
| LLM orchestration | **LangChain (`langchain-groq`)** | Structured JSON-mode calls to Groq for CV parsing |
| LLM provider | **Groq — `llama-3.3-70b-versatile`** | Very low latency inference, JSON mode, generous free tier |
| PDF text extraction | **PyMuPDF (fitz)** | Fast, reliable text extraction from uploaded CVs |
| Templating | **Jinja2** | HTML templates for the generated CV / cover letter |
| PDF rendering | **Playwright (Chromium)** | Pixel-accurate HTML→PDF with real CSS support |
| Package mgmt | **uv** (Python), **npm** (Node) | uv: fast, lockfile-based (`uv.lock`) reproducible installs |
| Deployment | **Docker** (multi-stage) → Railway; DB + Storage → Supabase | One image serves both the static frontend and the API |

### Why no ORM? (common viva question)

- **Transparency:** every query lives in its own `.sql` file and can be read, reviewed and run directly in `psql`.
- **Performance control:** joins, `distinct`, `union` and `for update` locking are written explicitly.
- **Database-first design:** constraints, triggers and views live in the database, not in application code.
- **Safety is kept:** every query is **parameterized** (`%s` placeholders), so SQL injection is prevented by the driver, not by string building.

All 69 query files are validated against the live schema with `PREPARE` statements.

---

## 4. Database Design

### 4.1 Entity overview

```mermaid
erDiagram
    users ||--o{ refresh_sessions : has
    users ||--o{ user_education : has
    users ||--o{ user_experiences : has
    users ||--o{ user_projects : has
    users ||--o{ user_assigned_tags : has
    users ||--o{ user_selected_tags : chooses
    users ||--o{ applications : tracks
    canonical_tags ||--o{ user_education : classifies
    canonical_tags ||--o{ user_experiences : classifies
    canonical_tags ||--o{ user_projects : classifies
    canonical_tags ||--o{ user_selected_tags : ""
    canonical_tags ||--o{ job_tags : ""
    user_experiences ||--o{ experience_keywords : ""
    user_projects ||--o{ project_keywords : ""
    keywords ||--o{ experience_keywords : ""
    keywords ||--o{ project_keywords : ""
    job_sources ||--o{ jobs : provides
    jobs ||--o{ job_tags : ""
    jobs ||--o{ applications : ""
    applications ||--o{ application_status_history : audits
    applications ||--o{ generated_documents : owns
    generated_documents ||--o{ document_versions : versions
```

**20 tables + 1 view** (`application_summary`), created by one rerunnable script, `database/schema/setup.sql`.

### 4.2 Key tables

| Table | Purpose | Notable design |
|---|---|---|
| `users` | Account and profile | `email citext unique` (case-insensitive), bcrypt `password_hash`, `experience_years` |
| `refresh_sessions` | One row per login session | `current_jti` (unique), `revoked_at`, `revoke_reason`: enables rotation and reuse detection |
| `canonical_tags` | Controlled vocabulary of 41 skill tags | Single source of truth; LLM output is restricted to this list |
| `user_education` / `user_experiences` / `user_projects` | Parsed CV data | Each row links to one `canonical_tag`; `CHECK` constraints on `degree_level`, `experience_type` |
| `keywords` + `experience_keywords` + `project_keywords` | Shared skill vocabulary | Many-to-many junction tables; one `keyword` row reused across all users |
| `user_selected_tags` | Tags used for job search | Composite PK (user_id, tag_id) |
| `jobs` / `job_sources` | Tracked job listings | `is_active`, `stale_reason`, `last_checked_at` for freshness detection |
| `applications` | Tracked roles | `status CHECK in ('interested','applying','applied','response','placed')` |
| `application_status_history` | **Audit log** of every status change | previous → new status, who changed it, when |
| `generated_documents` / `document_versions` / `document_generation_runs` | Tailored CV / cover letter | Versioned content, storage path, generation status lifecycle |

### 4.3 Normalization

- **1NF:** atomic columns; keywords are rows in `keywords`, never comma-separated strings.
- **2NF / 3NF:** junction tables have composite keys with no partial dependencies, and tag names live only in `canonical_tags`, so there are no transitive dependencies.
- **Toward 4NF/5NF:** independent multi-valued facts (a user's experiences, the experience's keywords, the project's keywords) are split into separate junction tables, so no table mixes two independent many-to-many relationships.

### 4.4 Integrity mechanisms used

- `PRIMARY KEY` defaults with `gen_random_uuid()` (pgcrypto): non-guessable IDs.
- `FOREIGN KEY ... ON DELETE CASCADE / SET NULL / RESTRICT`, chosen per relationship (deleting a user removes their data; deleting a tag in use by education is *restricted*).
- `CHECK` constraints for enums (status, degree level, document type).
- `set_updated_at()` **trigger** keeps `updated_at` correct automatically.
- **Row Level Security** is enabled on every table (bootstrap permissive policies, ready for per-user policies).

---

## 5. Core Workflows

### 5.1 Registration with email verification (stateless challenge)

```mermaid
sequenceDiagram
    participant B as Browser
    participant API as FastAPI
    participant M as SMTP
    participant DB as PostgreSQL
    B->>API: POST /auth/register {name, email, password}
    API->>DB: email already exists?
    API->>API: 6-digit code (secrets.randbelow)<br/>hash = SHA-256(secret + salt + code)
    API->>API: verification_token = signed JWT {email, hash, salt, exp}
    API->>M: send code
    API-->>B: {verification_token}  (no DB row yet)
    B->>API: POST /auth/verify-email {code, verification_token, details}
    API->>API: verify JWT signature + expiry, re-hash code, constant-time compare
    API->>DB: INSERT user (bcrypt password, email_verified_at = now)
    API-->>B: access token + refresh token
```

**Design point:** the account is created **only after** verification. The pending state lives in a signed, expiring token instead of the database, so unverified sign-ups never pollute the `users` table. The code itself is never stored or sent in plain text; only its salted, peppered hash goes into the token.

### 5.2 Authentication: access and refresh token rotation

- **Access token:** a JWT, 15 minutes, with claims `sub, type=access, sid, iss, aud, iat, exp` and a `kid` header for **key rotation** (`JWT_KEYS_JSON` supports several signing keys).
- **Refresh token:** a JWT, 7 days, carrying `sid` (session) and `jti` (token id). The DB stores only the session's **current** `jti`.
- **On `/auth/refresh`:**
  1. Decode and validate the token (type, issuer, audience, expiry).
  2. Lock the session row (`SELECT ... FOR UPDATE`) to prevent race conditions.
  3. If `jti != current_jti`, **reuse detected**: revoke the whole session (a stolen token is useless).
  4. Otherwise issue a new refresh token and rotate `current_jti` in the same transaction.
- **Middleware:** `AuthContextMiddleware` decodes the bearer token once per request; the `get_current_user` dependency then loads the user and enforces `email_verified_at`.
- The frontend's `fetchWithRefresh` retries a request once after silently refreshing on a 401.

### 5.3 CV ingestion (human-in-the-loop AI)

```mermaid
flowchart TD
    A[Upload PDF] --> B{Validate<br/>type, size ≤ 5MB, %PDF magic bytes}
    B -->|bad| X[415 / 413 / 400]
    B --> C[PyMuPDF text extraction]
    C --> D{≥ 200 chars?}
    D -->|no| Y[400: scanned/image CV]
    D --> E[Regex contact extraction<br/>email, phone, GitHub, LinkedIn]
    E --> F[Groq LLM, JSON mode<br/>prompt includes the 41 allowed tags]
    F --> G[Server-side validation<br/>tags not in vocabulary are corrected/nulled]
    G --> H[Preview returned to UI<br/>NOTHING written to DB]
    H --> I[User reviews / edits]
    I --> J[POST /confirm-cv<br/>single transaction: education, experiences,<br/>projects, keywords, tags]
```

**Why preview-then-confirm?** LLMs can hallucinate. The user is the final authority, and the database only ever stores **confirmed** data. The LLM is constrained to the canonical tag list, and the server re-validates every tag anyway (defence in depth).

### 5.4 Tag generation

`GET /onboarding/generate-tags` is **pure SQL, no AI**: a `UNION` of the tag IDs attached to the user's education, experiences and projects. On the onboarding page, tags are derived from the current (unsaved) draft first, then from saved data.

### 5.5 Live job search and the two-tier fit filter

```mermaid
flowchart TD
    S[User picks one tag + filters<br/>country, type, work model, min salary] --> Q[Query JSearch + Adzuna<br/>N pages, polite delay]
    Q --> D[Normalize + de-duplicate across sources]
    D --> SAL[Salary floor filter]
    SAL --> ST[Build SESSION_TRUTH from DB<br/>skills, tags, experiences, projects, constraints]
    ST --> T0{Tier 0 — algorithmic<br/>zero API cost}
    T0 -->|posted > 7 days| R[Reject]
    T0 -->|region-restricted| R
    T0 -->|seniority gap > 4 yrs| R
    T0 -->|skill overlap ≥ 20%| A[Accept + reason]
    T0 -->|otherwise| INC[Inconclusive]
    INC --> T1{Tier 1 — Groq AI gate<br/>max 8 calls per search}
    T1 -->|passes| A2[Accept + why_fit,<br/>tech stack, matching projects]
    T1 -->|fails| R
    T1 -.Groq down.-> HF[HuggingFace fallback] -.down.-> ALG[algorithmic pass-through]
    A --> OUT[Sorted newest first → UI cards]
    A2 --> OUT
```

**Engineering trade-offs:**

- **Cost and latency control:** the cheap deterministic filter handles most jobs; the LLM runs only on ambiguous ones, with a hard **budget of 8 calls**.
- **Graceful degradation:** Groq → HuggingFace → algorithmic fallback, so search never fails just because an AI provider is down.
- **Explainability:** every card shows *why* it matched (e.g. "35% skill overlap", or the LLM's `why_fit`).
- Skill overlap uses **light stemming + tokenization**; seniority uses regex patterns like `3-5 years`, `5+ yrs`, `minimum 2 years`.
- Search is **read-only**: nothing is written until the user *tracks* a job.

### 5.6 Application tracking and stale-job detection

- `POST /applications/track` upserts the job and creates an application with status `interested`.
- Status pipeline: **interested → applying → applied → response → placed**. Every transition writes a row to `application_status_history` (audit trail).
- **Freshness checks:** on dashboard load, tracked job URLs are checked **in parallel** (max 6 concurrent, 8 s timeout). Results are **cached for 1 hour** (`last_checked_at`). Pages matching closed-listing patterns ("no longer accepting applications", HTTP 404/410) are flagged stale and appear in the header **Alerts** dropdown.

### 5.7 Tailored document generation

1. Load the application bundle: job + user profile + education + experiences + projects + keywords.
2. Extract job keywords (LLM, falling back to token frequency).
3. **Rank** the user's experiences and projects by tag + keyword match against the job and select the top N.
4. Groq **rewrites bullet points** to emphasise relevant skills (without inventing facts), and writes the cover letter body.
5. Render with **Jinja2 HTML templates**, show in a side-by-side **editable HTML editor**.
6. Compile: **Playwright Chromium → PDF**, upload to **Supabase Storage**, record a `document_versions` row.
7. Regenerate: the old PDF is deleted from storage first (no orphaned files).

---

## 6. API Surface (33 endpoints, all under `/api`)

| Area | Endpoints |
|---|---|
| Health | `GET /health` |
| Auth | `POST /auth/register`, `/auth/verify-email`, `/auth/resend-verification`, `/auth/login`, `/auth/refresh`, `/auth/logout`, `/auth/session`; `GET /auth/me`; Google SSO `GET /auth/google/start`, `/auth/google/callback` (feature-flagged) |
| Onboarding | `GET /onboarding/state`, `PUT /onboarding/profile`, `PUT /onboarding/selected-tags`, `GET /onboarding/generate-tags`, `GET /onboarding/eligible-jobs`, `POST /onboarding/upload-cv`, `POST /onboarding/confirm-cv` |
| Profile | `PUT /profile/account`, `GET /profile/cv-data`, `GET /profile/stats` |
| Jobs / Search | `GET /jobs/search` (live search + fit filter), `GET /jobs/eligible` |
| Applications | `GET /applications`, `GET /applications/overview`, `GET /applications/{id}`, `POST /applications/track`, `PUT /applications/{id}/status`, `POST /applications/{id}/prepare-apply`, `GET /applications/{id}/documents`, `POST /applications/{id}/documents/generate`, `POST /applications/{id}/documents/compile`, `DELETE /applications/{id}` |

Interactive OpenAPI (Swagger) docs are generated automatically at **`/docs`**.

---

## 7. Frontend Architecture

| Route | Purpose |
|---|---|
| `/` | Landing page |
| `/register`, `/login` | Auth (register → verify code → tokens) |
| `/onboarding` | Profile editor, CV upload + review, tag selection |
| `/jobs` | Live search, filters, fit cards, track button |
| `/dashboard` | Profile snapshot, tracked roles, status updates, per-tag stats, stale alerts |
| `/applications/[applicationId]` | Document workspace: generate, edit HTML, compile to PDF, download |

- **State:** React Context (`auth-context` for session and tokens, `job-tracker-context` for tracked jobs, giving instant in-place updates).
- **Route protection:** the `<ProtectedRoute>` component redirects unauthenticated users and enforces onboarding completion.
- **API client:** `services/auth.ts` wraps `fetch` with typed functions and automatic token refresh.
- **Config:** `NEXT_PUBLIC_API_BASE_URL` via `.env.local`; in Docker the frontend is statically exported and served by FastAPI on the same origin (`/api`).

---

## 8. Security Measures (checklist)

| Threat | Mitigation |
|---|---|
| Password theft from DB | **bcrypt** with per-password salt |
| SQL injection | 100% parameterized queries via psycopg2 |
| Token theft / replay | Short-lived access tokens; **refresh rotation with reuse detection**; session revocation |
| Key compromise | `kid`-based **JWT key rotation** (`JWT_KEYS_JSON`) |
| Token misuse across systems | `iss` and `aud` claims validated |
| Forging/guessing verification codes | Code hashed with salt + server secret inside a signed JWT; 10-min expiry; `hmac.compare_digest` constant-time check; client-side resend cooldown (server-side attempt limit is future work) |
| Abuse of expensive endpoints | **slowapi rate limits** (CV upload 5/min, confirm 10/min) |
| Malicious uploads | MIME check, 5 MB cap, `%PDF` magic-byte check |
| Cross-origin attacks | Strict **CORS allow-list** from env; CORS applied outermost so error responses carry headers too |
| Secret leakage | All keys in git-ignored `.env`; the browser never sees third-party keys |
| LLM hallucination | Human confirmation before DB writes; server-side vocabulary validation |
| Data isolation | Every query filters on `user_id` from the verified token; RLS enabled on all tables |

---

## 9. Software Engineering Practices

- **SDLC model:** iterative / incremental. Each feature (auth → CV → tags → search → tracker → documents) was built, integrated and tested before the next one.
- **Modularity:** layered backend (routes / controllers / services / db), one SQL file per query, reusable React components.
- **Configuration management:** 12-factor style. All environment-specific values come from `.env` (`pydantic-settings`), with committed `.env.example` templates.
- **Reproducible builds:** `uv.lock` and `package-lock.json` pin exact dependency versions.
- **Version control:** Git + GitHub.
- **Containerization:** a multi-stage `Dockerfile` (Node build stage → slim runtime with Python, Chromium deps and the static frontend).
- **API documentation:** auto-generated OpenAPI/Swagger at `/docs`.
- **Fault tolerance:** LLM fallback chain, partial job-source failure tolerated, freshness cache.
- **Testing done:**
  - Schema validation: all 69 SQL files `PREPARE`d against the live schema (0 failures).
  - End-to-end API smoke tests: register → verify → login → `/me` → onboarding.
  - CV pipeline test: PDF → PyMuPDF → Groq → confirm → DB rows → generate-tags.
  - Playwright PDF rendering check.
  - Manual UI testing of every page.

---

## 10. How to Run (local)

```powershell
# 1. Database (PostgreSQL 17)
psql -h 127.0.0.1 -U postgres -c "create database jobfinder"
psql -h 127.0.0.1 -U postgres -d jobfinder -f database/schema/setup.sql

# 2. Backend
cd backend
uv sync
uv run uvicorn main:app --reload --host 127.0.0.1 --port 8001

# 3. Frontend
cd frontend
npm install
npm run dev
```

Required `backend/.env` keys: `APP_DATABASE_URL`, `JWT_SECRET_KEY`, `GROQ_API_KEY`, `SMTP_*`, and at least one of `RAPIDAPI_KEY` or `ADZUNA_APP_ID` + `ADZUNA_APP_KEY`.

---

## 11. Limitations and Future Work

| Limitation | Planned improvement |
|---|---|
| Depends on third-party job APIs (quotas, coverage) | Add direct ATS scanners (Greenhouse / Lever / Ashby; `ats_scanner.py` prototype already exists) |
| Scanned/image CVs can't be parsed | OCR fallback (Tesseract) |
| No server-side limit on verification-code attempts | Track attempts per challenge (e.g. a short-lived table or Redis counter) |
| RLS policies are permissive (backend-only access) | Per-user RLS policies tied to `auth.uid()` |
| No automated test suite in CI | pytest + Playwright E2E in GitHub Actions |
| Single LLM prompt per job in the gate | Batch evaluation, embedding-based similarity for Tier 0 |
| Manual apply step | Assisted form-filling for common ATS portals |

---

## 12. Viva Quick-Answer Sheet

**Q: Why FastAPI over Flask/Django?**
Async support, automatic request validation and OpenAPI docs via Pydantic, dependency injection, and high performance. Django's ORM and admin weren't needed because we deliberately use raw SQL.

**Q: Why PostgreSQL over MongoDB?**
The data is highly relational (users ↔ experiences ↔ keywords ↔ tags ↔ jobs ↔ applications). We need foreign keys, constraints, transactions and joins. PostgreSQL also gives `citext`, triggers, views and RLS.

**Q: How do you prevent SQL injection without an ORM?**
Every query uses driver-level parameter binding (`%s`). User input is never concatenated into SQL.

**Q: What is refresh token rotation and why do it?**
Each refresh issues a new refresh token and invalidates the old one (tracked by `jti`). If an old token is ever presented again, it must have been stolen, so the entire session is revoked.

**Q: Why are access tokens short-lived?**
JWTs can't be revoked individually. A 15-minute lifetime limits the damage window, and the refresh flow keeps the user logged in.

**Q: How do you stop the LLM from producing garbage?**
JSON mode, a strict schema in the prompt, a restricted tag vocabulary, server-side validation of every field, and the user confirming the data before anything is saved.

**Q: Why two tiers in the filter?**
Cost, latency and determinism. Most jobs can be accepted or rejected by cheap rules; the LLM is reserved for ambiguous cases, with a capped budget.

**Q: What happens if Groq is down?**
The gate falls back to HuggingFace, then to an algorithmic pass-through. Search still returns results.

**Q: What normal form is the database in?**
At least 3NF throughout; the keyword/tag design separates independent multi-valued facts into their own junction tables (4NF/5NF-style decomposition).

**Q: How is the email verification code stored?**
It isn't stored. A salted, server-secret-peppered SHA-256 hash travels inside a signed, expiring JWT. The user row is created only after the code is verified.

**Q: How does stale-job detection work?**
Parallel HTTP checks of tracked job URLs (6 concurrent, 8 s timeout), matched against "position closed" patterns and 404/410 responses, cached for 1 hour per job.

**Q: How is the system deployed?**
A multi-stage Docker image: Next.js is built and statically exported, then served by FastAPI alongside the API on one origin. Railway hosts the container; Supabase hosts PostgreSQL and file storage.

**Q: What design patterns are used?**
Layered architecture, Dependency Injection (FastAPI `Depends`), Repository-style query loader, Strategy/Chain of Responsibility (LLM fallback chain), Middleware (auth context, CORS), and Template (Jinja2 documents).
