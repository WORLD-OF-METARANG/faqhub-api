<!-- METARANG-7LANG-HEADER-START -->
<!-- METARANG-DOC-REV: 2026-12-20T20:32:07Z | c6fb05583e70 -->
<div itemscope itemtype="https://schema.org/SoftwareSourceCode">
  <meta itemprop="name" content="WORLD-OF-METARANG / faqhub-api" />
  <meta itemprop="codeRepository" content="https://github.com/WORLD-OF-METARANG/faqhub-api" />
  <meta itemprop="programmingLanguage" content="PHP 8.4, Laravel 13, Sanctum 4.3, MySQL 8.4, Redis 7" />
  <meta itemprop="version" content="AUDIT-v2026.12.19-R3" />
  <meta itemprop="inLanguage" content="en-US" />
</div>

![Audit Version](https://raw.githubusercontent.com/WORLD-OF-METARANG/audit-engine/main/badges/org-audit-version.svg) ![40-Repo Readiness](https://raw.githubusercontent.com/WORLD-OF-METARANG/audit-engine/main/badges/org-stability.svg) ![8 Operational Flows](https://raw.githubusercontent.com/WORLD-OF-METARANG/audit-engine/main/badges/org-operational-flows.svg)

**Official Languages (7/7):** [English](https://github.com/WORLD-OF-METARANG/faqhub-api/blob/main/README.md) · [فارسی](https://github.com/WORLD-OF-METARANG/faqhub-api/blob/main/docs/i18n/README.fa.md) · [العربية](https://github.com/WORLD-OF-METARANG/faqhub-api/blob/main/docs/i18n/README.ar.md) · [Русский](https://github.com/WORLD-OF-METARANG/faqhub-api/blob/main/docs/i18n/README.ru.md) · [简体中文](https://github.com/WORLD-OF-METARANG/faqhub-api/blob/main/docs/i18n/README.zh.md) · [Türkçe](https://github.com/WORLD-OF-METARANG/faqhub-api/blob/main/docs/i18n/README.tr.md) · [日本語](https://github.com/WORLD-OF-METARANG/faqhub-api/blob/main/docs/i18n/README.ja.md)

> **Architectural Role (`backend-distributed` · `REPO-023`):** Official **WORLD-OF-METARANG** Community Q&A and Knowledge Base REST API (`Anjoman-Ham / انجمن حم`, `api.faqhub.ir`) built on PHP 8.4, Laravel 13, Laravel Sanctum 4.3, Spatie Activitylog 5.0, MySQL 8.4, Redis 7, and 13-tier citizen moderation policies powering `faqhub-web`.
<!-- METARANG-7LANG-HEADER-END -->

# WORLD-OF-METARANG / `faqhub-api` (`REPO-023`)

Official backend REST API for the **Anjoman-Ham (`انجمن حم`) Community Q&A & Knowledge Base** (`api.faqhub.ir`) within the 40-repository **WORLD-OF-METARANG** hyperscale open-source metaverse ecosystem (`GNU AGPL-3.0`), serving `faqhub-web` (`faqhub.ir`) with Time-Tunnel SSO OAuth login, Laravel Sanctum API tokens, 13-level MetaRang citizen moderation, Jalali/Persian validation, activity feeds, and scheduled XML sitemaps.

> **Documentation Accuracy Notice (`AUDIT-v2026.12.19-R3`):** This full-depth, code-grounded README supersedes the legacy repository README that inaccurately described a Laravel 12 + Vue 3 + PrimeVue + MIT monolithic SPA. On verified `origin/main` (`d897e832ee15686ece2f82cecc74155de9f4f557`), `faqhub-api` is a **pure headless Laravel 13 / PHP 8.4 REST API** licensed under **`GNU AGPL-3.0-only`** (`LICENSE`), serving the decoupled Next.js 15 frontend (`WORLD-OF-METARANG/faqhub-web`).

---

## 1. Architectural Role & 4D Governance Taxonomy

`WORLD-OF-METARANG/faqhub-api` (`REPO-023`) owns the relational Q&A domain (questions, answers, polymorphic comments, up/down voting, tags, categories, pins, featuring, answer correctness verification, and citizen activity feeds) and integrates upstream with `sso-core` (`accounts.irpsc.com`) for Time-Tunnel SSO authentication and `api.metarang.com` for asynchronous citizen level synchronization (`FetchUserLevel`). Every metric below is verified directly against baseline commit `d897e832ee15686ece2f82cecc74155de9f4f557` (`AUDIT-v2026.12.19-R3`).

| Governance Dimension | Verified Ground-Truth Value | Canonical Reference |
| :--- | :--- | :--- |
| **Repository ID & Slug** | `REPO-023` · `WORLD-OF-METARANG/faqhub-api` (`world-of-metarang/faqhub-api`) | `audit-engine/catalog/index-40-repos.json` |
| **Dimension 1 — Science Branch** | `backend-distributed` | `audit-engine/catalog/index-40-repos.json` |
| **Dimension 2 — Execution Plane** | `Backend-Go-Laravel` (`laravel13-php84-qa-knowledge-api`) | `audit-engine/catalog/index-40-repos.json` |
| **Dimension 3 — Criticality Tier** | `Tier-3-Experience-Edge` | `audit-engine/catalog/index-40-repos.json` |
| **Dimension 4 — Audit Version & Readiness** | `AUDIT-v2026.12.19-R3` · **`89%`** Audit Readiness Score | `audit-engine` Forensic Vault |
| **Baseline Commit SHA (`origin/main`)** | `d897e832ee15686ece2f82cecc74155de9f4f557` | `git rev-parse origin/main` |
| **Primary Runtime Stack** | PHP `^8.4`, Laravel `^13.0`, Sanctum `^4.3`, Reverb `^1.10` (unused), Spatie Activitylog `^5.0`, Spatie Sitemap `^8.2`, Flysystem FTP `^3.0`, Sentry `^4.0`, MySQL `8.4`, Redis `7` | `composer.json`, `docker-compose.yml` |
| **Codebase Footprint** | **`365`** tracked files (`13,475` non-test code LOC across `141` modules; `30,083` total code LOC) | Direct AST & git scan |
| **Exported Public Symbols** | **`373`** indexed symbols across `141` non-test source and workflow modules | `code-graph/snapshots/repos/faqhub-api.symbols.json` |
| **Automated Test Suite** | **`97`** test files (`60` Feature + `28` Unit = `88` test classes, **`897`** test methods, **`923`** DataProvider cases, `16,608` test LOC; PHPUnit `^12.0` + ParaTest `^7.20`) | Direct PHPUnit suite scan |
| **License & Code Ownership** | **`GNU AGPL-3.0-only`** (`LICENSE`; note stale `MIT` string in `composer.json` tracked under `MR-FHA-05`) · Global CODEOWNER `@hosseinqadiri` | `LICENSE`, `.github/CODEOWNERS` |
| **Atomic-Lock Peers** | `faqhub-web`, `sso-core`, `ai-mcp-server`, `shared-contracts`, `ci-actions` | Cross-repo topology mesh |
| **Mapped Bale Working Group** | `repo:faqhub-api` (`team_chat_id: 5592462467`) | `github-bale-router/kv-seed.json` |

---

## 2. Cross-Repository Architecture & Execution Topology

`faqhub-api` sits at the Experience-Edge backend plane between citizen web/AI consumers (`faqhub-web`, `ai-mcp-server`) and core identity/progression infrastructure (`sso-core`, `api.metarang.com`, MySQL 8.4, Redis 7). The diagrams below reflect the verified runtime topology on `origin/main`, transparently highlighting active cross-repo security and contract gaps scheduled for remediation under `MR-FHA-01..05`.

### 2.1 Cross-Repository Topology & Blast-Radius Flowchart

```mermaid
flowchart LR
    subgraph Consumers["Frontend & AI Consumers"]
        WEB["faqhub-web (Next.js 15)\n8 Contract Mismatches + SEC-FHW-01"]
        MCP["ai-mcp-server (Edge Worker)\nAtomic Peer (0 Live API Calls)"]
    end

    subgraph FAQAPI["faqhub-api (Laravel 13 · PHP 8.4 · REPO-023)"]
        AUTH["AuthController (/api/auth/*)\nGlobal oauth_state · No PKCE · #token="]
        OPT["OptionalAuthSanctum\nIgnores expires_at!"]
        QA["Questions · Answers · Comments · Votes\nBypasses validated() XSS Sanitization"]
        POL["13-Level Citizen Policies\nCommentPolicy Dead Code · IDOR Leaks"]
        DASH["Categories · Tags · Authors · Dashboard\n0 Rate Limiting · Unbounded Pagination"]
    end

    subgraph Infra["Upstream & Storage"]
        SSO["sso-core (Time-Tunnel OAuth)"]
        META["api.metarang.com\nFetchUserLevel Job"]
        DB["MySQL 8.4 + Redis 7\nGlobal StartSession Overhead"]
        REV["Reverb :8080 (Unused)\nallowed_origins: ['*']"]
    end

    WEB --> AUTH & OPT & QA & DASH
    MCP -. "Static /?s= Link (No Live Call)" .-> FAQAPI
    AUTH --> SSO
    QA --> POL
    QA & DASH --> DB
    FAQAPI --> META
    FAQAPI -. "0 Broadcast Events" .-> REV
```

### 2.2 Operational Execution Sequence (Time-Tunnel OAuth & Content Access)

```mermaid
sequenceDiagram
    autonumber
    actor Citizen as Citizen Browser (faqhub-web)
    participant Web as faqhub-web (Next.js BFF/SSR)
    participant API as faqhub-api (Laravel 13)
    participant SSO as sso-core (Time-Tunnel OAuth)
    participant Meta as api.metarang.com
    participant DB as MySQL 8.4 / Redis 7

    Citizen->>API: POST /api/auth/redirect
    API->>DB: cache()->put('oauth_state', random) (Global Key! No PKCE)
    API-->>Citizen: Redirect URL -> sso-core /oauth/authorize
    Citizen->>SSO: Approve Login
    SSO-->>API: GET /auth/callback?code=...&state=...
    API->>SSO: Exchange code -> /oauth/token & /api/user
    API->>DB: Create 1h Sanctum Token + Store Plaintext OAuth Tokens
    API->>Meta: Dispatch FetchUserLevel(user) -> GET /api/user/{code}/level
    API-->>Web: 302 Redirect -> FRONTEND_URL#token=<plainTextToken> (Drives SEC-FHW-01)
    Web->>API: GET /api/auth/me (auth:sanctum -> Enforces 1h Expiry)
    Web->>API: GET /api/questions/{slug} (OptionalAuthSanctum -> Ignores Expiry!)
    API-->>Web: Question + Unpublished Comments JSON
```

---

## 3. Codebase Anatomy, Complete Route Groups & Exported Symbols

The API surface consists of **47 route declarations in `routes/api.php`** (expanding to **56 HTTP REST endpoints** via `apiResource` bindings for `tags`, `categories`, and `authors`), plus **`GET /auth/callback`** and the catch-all route in `routes/web.php`, and Laravel's **`GET /up`** health endpoint configured in `bootstrap/app.php`.

### 3.1 Complete API & Web Route Groups (`routes/api.php` & `routes/web.php`)

| Domain Group | HTTP Method(s) & Endpoint Pattern(s) | Controller & Action(s) | Auth / Guard Posture (Verified `origin/main`) |
| :--- | :--- | :--- | :--- |
| **Time-Tunnel SSO & Auth** (3 API + 1 Web) | `POST /api/auth/redirect`<br>`GET /auth/callback` *(web)*<br>`GET /api/auth/me`<br>`POST /api/auth/logout` | `AuthController::{redirect, callback, me, logout}` | `redirect`: `guest`; `me`, `logout`: `auth:sanctum`; `callback`: web route (`oauth_state` cache pull) |
| **Questions Discovery & CRUD** (8 routes) | `GET /api/questions/recommended`, `GET /api/questions/popular`, `GET /api/questions/search`<br>`GET /api/questions`, `POST /api/questions`, `GET /api/questions/{question:slug}`, `PUT /api/questions/{question}`, `DELETE /api/questions/{question}` | `DashboardController::{recommendedQuestions, popularQuestions}`<br>`QuestionController::{search, index, store, show, update, destroy}` | Reads use `auth.optional` (`OptionalAuthSanctum`) or public; mutations require `auth:sanctum` + `QuestionPolicy` in controller constructor |
| **Question Moderation & Curation** (5 routes) | `POST /api/questions/{question}/publish`<br>`POST /api/questions/{question}/pin`, `DELETE /api/questions/{question}/pin`<br>`POST /api/questions/{question}/feature`, `DELETE /api/questions/{question}/feature` | `QuestionController::{publish, pin, unpin, feature, unfeature}` | `auth:sanctum` + 13-level `QuestionPolicy` (`publish` >= L2, `feature`/`unfeature` >= L4 with 2-item quota) |
| **Answers & Correctness** (6 routes) | `GET /api/questions/{question:id}/answers`, `POST /api/questions/{question:id}/answers`<br>`PUT /api/answers/{answer}`, `DELETE /api/answers/{answer}`<br>`POST /api/answers/{answer}/publish`, `POST /api/answers/{answer}/toggle-correctness` | `AnswerController::{index, store, update, destroy, publish, toggleCorrectness}` | `auth.optional` on reads; `auth:sanctum` + `AnswerPolicy` (`publish` > L2, `markAsCorrect` >= L4, `markAsNormal` >= L5) |
| **Polymorphic Comments** (7 routes) | `GET /api/questions/{question}/comments`, `GET /api/answers/{answer}/comments`<br>`POST /api/questions/{question}/comments`, `POST /api/answers/{answer}/comments`<br>`PUT /api/comments/{comment}`, `DELETE /api/comments/{comment}`, `POST /api/comments/{comment}/publish` | `CommentController::{index, store, update, destroy, publish}` | `auth.optional` on reads; `auth:sanctum` + `CommentPolicy` (note `SEC-FHA-06` dead-code bypass in `publish()`) |
| **Unified Voting** (3 routes) | `POST /api/questions/{question}/vote`<br>`POST /api/answers/{answer}/vote`<br>`POST /api/comments/{comment}/vote` | `QuestionController::vote`, `AnswerController::vote`, `CommentController::vote` | `auth:sanctum`; returns top-level `{upvotes, downvotes, user_vote}` JSON |
| **Categories** (2 declarations / 7 endpoints) | `GET /api/categories/popular`<br>`GET /api/categories/{category:slug}/questions`<br>`apiResource('categories')` scoped by `slug` (`index`, `store`, `show`, `update`, `destroy`) | `CategoryController::{popular, questions, index, store, show, update, destroy}` | Public reads (note `SEC-FHA-05`: `questions` omits `->published()`); admin-guarded writes |
| **Tags** (2 declarations / 6 endpoints) | `GET /api/tags/{tag:slug}/questions`<br>`apiResource('tags')` scoped by `slug` (`index`, `store`, `show`, `update`, `destroy`) | `TagController::{questions, index, store, show, update, destroy}` | Public reads; admin `TagPolicy` on direct CRUD (bypassed in `QuestionController::processTags`, see `SEC-FHA-06`) |
| **Authors Directory** (2 declarations / 3 endpoints) | `apiResource('authors')->only(['index', 'show'])` scoped by `username`<br>`GET /api/authors/{user:username}/questions` | `AuthorController::{index, show, questions}` | Public reads (note `SEC-FHA-06`: `index` allows email substring search and leaks `$e->getMessage()`) |
| **Authenticated User Profile** (5 routes) | `GET /api/user/profile`, `GET /api/user/stats`, `GET /api/user/activity`<br>`POST /api/user/update-image`, `POST /api/user/settings` | `UserController::{profile, stats, activity, updateImage, updateSettings}` | Strictly guarded by `auth:sanctum` group; `updateImage` validated by `SecureImage` rule |
| **Dashboard & Health** (3 API + 2 Web/System) | `GET /api/dashboard/stats`, `GET /api/dashboard/active-users`, `GET /api/dashboard/activity`<br>`GET /up` *(health)*, `GET /{any}` *(returns `app()->version()`)* | `DashboardController::{stats, activeUsers, activity}` | Public endpoints (note `SEC-FHA-05` unpublished slugs in `/dashboard/activity` & `SEC-FHA-07` version leak in `routes/web.php:9`) |

### 3.2 Core Modules, 13-Tier Moderation Policies & Exported Symbols (`373` Indexed Symbols)

| Module Path | LOC | Primary Exported Symbols | Architectural Responsibility & Audited Guardrails |
| :--- | :---: | :--- | :--- |
| `app/Http/Controllers/AuthController.php` | 331 | `AuthController`, `redirect`, `callback`, `me`, `logout` | Orchestrates Time-Tunnel OAuth login against `sso-core`, syncs user profile, dispatches `FetchUserLevel`, sends `LoginNotification`, and issues 1-hour Sanctum bearer tokens (see `SEC-FHA-01`). |
| `app/Http/Middleware/OptionalAuthSanctum.php` | 57 | `OptionalAuthSanctum`, `handle` | Aliased as `auth.optional` in `bootstrap/app.php`. Resolves Sanctum bearer token on public endpoints without rejecting guests; currently omits `expires_at` and `sanctum.expiration` validation (`SEC-FHA-04`) and writes `last_used_at` synchronously (`PERF-FHA-01`). |
| `app/Services/HtmlSanitizer.php` | 393 | `HtmlSanitizer`, `sanitize`, `escape` | DOMDocument-based HTML sanitizer invoked inside FormRequest `validated()`. Contains `unwrapNode()` child-skip, `div#sanitizer-wrapper`, and `data:image/svg+xml` bypasses (`SEC-FHA-02`). |
| `app/Services/QuestionFilterService.php` | 181 | `QuestionFilterService`, `filter`, `getPaginatedQuestions` | Applies search, category, tag, solved/unanswered, visibility, and sort filters (`created_at`, votes, answers, views) for paginated question listings. |
| `app/Services/ActivityService.php` | 316 | `ActivityService`, `getActivities`, `hasMoreActivities`, `getActivityStats` | Aggregates Spatie `activity_log` records into citizen and dashboard activity timelines (note `SEC-FHA-05` exposure of unpublished question slugs). |
| `app/Services/ActivityLogger.php` | 247 | `ActivityLogger`, `logQuestionCreated`, `logAnswerCreated`, `logCommentCreated`, `logVote`, `logPublishing`, `logFeaturing`, `logUnfeaturing`, `logAnswerCorrectness` | Centralized domain audit logger wrapping `spatie/laravel-activitylog` across all Q&A lifecycle mutations. |
| `app/Rules/SecureImage.php` | 387 | `SecureImage`, `validate` | Deep avatar upload validator verifying image dimensions, MIME/magic signatures, and safe payload checks for `POST /api/user/update-image`. |
| `app/Jobs/FetchUserLevel.php` | 62 | `FetchUserLevel`, `handle` | Queued job calling `https://api.metarang.com/api/user/{code}/level` upon OAuth login to synchronize the citizen's 13-tier rank (`level`) and increment `score` on promotion. |
| `app/Jobs/GenerateSitemaps.php` | 266 | `GenerateSitemaps`, `handle` | Scheduled job generating XML sitemaps via `spatie/laravel-sitemap` into `public/sitemaps` (`SITEMAPS_HOST_PATH`). |
| `app/Policies/QuestionPolicy.php` | 172 | `QuestionPolicy`, `viewAny`, `view`, `create`, `update`, `delete`, `publish`, `feature`, `unfeature` | 13-tier citizen moderation for questions: unpublished edits/deletes restricted to author; `publish` requires Level >= 2 (auto-publish own or strictly higher level for peers); `feature`/`unfeature` requires Level >= 4 (lifetime quota of 2). |
| `app/Policies/AnswerPolicy.php` | 122 | `AnswerPolicy`, `update`, `delete`, `publish`, `toggleCorrectness` | 13-tier moderation for answers: `publish` requires Level > 2 and strictly higher level than author; `markAsCorrect` requires Level >= 4 (quota = user level); `markAsNormal` requires Level >= 5 and forbids unmarking own prior verification. |
| `app/Policies/CommentPolicy.php` | 98 | `CommentPolicy`, `viewAny`, `view`, `create`, `update`, `delete`, `publish` | Comment moderation policy. Lines 82–84 unconditionally return `true` when `$user->level >= 2`, making own-comment and higher-level checks on lines 87–94 unreachable (`SEC-FHA-06`). |
| `app/Models/User.php` | 286 | `User`, `getImageUrlAttribute`, `getLevelNameAttribute`, `isAdmin`, `questions`, `publishedQuestions`, `answers`, `comments`, `votes`, `verifications` | Citizen entity implementing MetaRang's **13-tier Persian level taxonomy**: `1: شهروند`, `2: خبرنگار`, `3: مشارکت کننده`, `4: توسعه دهنده`, `5: بازرس`, `6: تاجر`, `7: وکیل`, `8: شورای شهر`, `9: شهردار`, `10: فرماندار`, `11: وزیر`, `12: قاضی`, `13: قانون گذار`. |
| `app/Models/{Question,Answer,Comment}.php` | 654 | `Question`, `Answer`, `Comment` (`scopePublished`, `scopeVisible`, `votes`, `upVotes`, `downVotes`, `publisher`, `tags`, `commentable`) | Core relational Eloquent models with polymorphic voting/comments, publisher attribution, and visibility scopes. |
| `app/Http/Controllers/Api/{Question,Answer,Comment,Category,Tag,Author,User,Dashboard}Controller.php` | 1,893 | `QuestionController`, `AnswerController`, `CommentController`, `CategoryController`, `TagController`, `AuthorController`, `UserController`, `DashboardController` | Primary REST resource controllers implementing all 47 `routes/api.php` declarations. |
| `database/seeders/{MigrateDatabaseSeeder,PersianDataSeeder}.php` | 1,097 | `MigrateDatabaseSeeder`, `PersianDataSeeder`, `run` | Legacy data migration pipeline and rich Persian/Jalali development dataset seeder. |

---

## 4. Cross-Repo Contracts Verification, Security Audit & API Usage Snippets

### 4.1 Cross-Repository Contract Parity Matrix (`AUDIT-v2026.12.19-R3`)

| Peer / Contract Domain | Forensic Ground-Truth Observation | Parity Status | Remediation Package |
| :--- | :--- | :---: | :--- |
| **`faqhub-web` API Parity** (`src/services/api.ts`) | **8 concrete contract mismatches** verified directly against `faqhub-web`:<br>1. `GET /users/{id}` — dead 404 route (no `/users/{id}` route exists).<br>2. `GET /questions/{id}` vs backend `{question:slug}` + `{data}` resource wrapper mismatch.<br>3. `vote()` returns top-level `{upvotes, downvotes, user_vote}`, while `faqhub-web` reads `response.data`.<br>4. `getTag(slug)` misses `.data` envelope unwrap.<br>5. `getCategoryServer` misses `.data` envelope unwrap.<br>6. `getCategoryQuestionsServer` expects a top-level `category` key.<br>7. `getAuthorQuestionsServer` expects a top-level `author` key.<br>8. **Token/Cookie TTL Desync:** `AuthController::callback()` mints a **1-hour** Sanctum token while `config/sanctum.php` & `faqhub-web` cookies assume **30 days** (`43200` min). | **8 Mismatches** | `MR-FHA-01`, `MR-FHA-05` |
| **`faqhub-web` `SEC-FHW-01` Root-Cause Cross-Check** | `AuthController::callback()` (`L138-166`) redirects to `FRONTEND_APP_URL#token=<plainTextToken>`, forcing `faqhub-web` `AuthContext` to copy the raw bearer token into `localStorage['auth_token']` and POST it unvalidated to `/api/auth/session`. Meanwhile `/api/auth/me` (`auth:sanctum`) enforces 1h expiry, whereas `OptionalAuthSanctum` ignores `expires_at` indefinitely. | **Critical Drift** | `MR-FHA-01` |
| **`ai-mcp-server` Parity** (`src/tools/index.ts:281-295`) | Listed as an atomic-lock peer, yet `search_metarang_docs` executes **0 live HTTP calls** to `faqhub-api` and returns a broken static WordPress-style link (`${faqhubUrl}/?s=...`) instead of calling `GET /api/questions/search`. | **0 Live Calls** | `MR-FHA-05` |
| **`shared-contracts` OpenAPI 3.1** | Zero machine-readable OpenAPI 3.1 schema for `faqhub-api` is published in `WORLD-OF-METARANG/shared-contracts`, enabling undetected contract drift with `faqhub-web` and `ai-mcp-server`. | **Missing Spec** | `MR-FHA-05` |
| **`sso-core` & `api.metarang.com`** | Consumes `OAUTH_SERVER_URL` (`/oauth/authorize`, `/oauth/token`, `/api/user`) and dispatches `FetchUserLevel` against `https://api.metarang.com/api/user/{code}/level`. Lacks PKCE (`S256`) and session-bound state. | **Active (Needs Hardening)** | `MR-FHA-01` |

### 4.2 Transparent Security, Testing & Hyperscale Audit Registry (`SEC-FHA-01..07`)

All pre-existing `origin/main` findings are tracked openly as actionable `task-hub` engineering work packages (no production PHP code is mutated during documentation waves):

| Finding ID | Severity | Source Location(s) | Verified Technical Finding | Target `Task-UID` |
| :--- | :---: | :--- | :--- | :--- |
| **`SEC-FHA-01`** | **CRITICAL** | `app/Http/Controllers/AuthController.php:33,68-73,105-110,158-166`; `app/Models/User.php:55-72` | Global non-session-bound `oauth_state` cache key (OAuth Login CSRF + 2-user race), non-constant-time comparison, missing PKCE (`S256`), raw token in `#token=` fragment (`SEC-FHW-01` root cause), plaintext OAuth tokens in DB, and `access_token` omitted from `User::$hidden`. | `MR-FHA-01-OAUTH-PKCE-STATE-AND-BFF-SESSION-EXCHANGE` |
| **`SEC-FHA-02`** | **CRITICAL** | `app/Http/Controllers/Api/{QuestionController:92,196; AnswerController:83; CommentController:62}`; `app/Services/HtmlSanitizer.php:202-207,226-237,247-249,323-336` | Server-side XSS sanitization completely bypassed on Question `store`/`update` and Answer/Comment `store` because controllers read raw `$request->content` instead of `$request->validated()` (codified in `QuestionSecurityTest:99` & `AnswerSecurityTest:84`); `HtmlSanitizer` also has `unwrapNode()` child-skip, `div#sanitizer-wrapper`, and `data:image/svg+xml` bypasses. | `MR-FHA-02-SERVER-XSS-SANITIZATION-AND-HTML-PURIFIER` |
| **`SEC-FHA-03`** | **HIGH** | `bootstrap/app.php:19-25`; `routes/api.php:1-95` (commit `d43115aa`); `app/Http/Controllers/Api/{Author,Tag,Category}Controller.php` | Zero API rate limiting on `origin/main` after `ApiRateLimiter` and its tests were deleted in commit `d43115aa` (PR `#35`); combined with 5 MB content limits, unescaped `LIKE '%...%'` full-table scans, and unbounded `per_page`/`limit`, enables trivial DoS. | `MR-FHA-03-RATE-LIMITING-RBAC-IDOR-AND-QUERY-HARDENING` |
| **`SEC-FHA-04`** | **HIGH** | `app/Http/Middleware/OptionalAuthSanctum.php:26-52`; `app/Http/Controllers/AuthController.php:138-140`; `config/sanctum.php:55` | `OptionalAuthSanctum` never checks `$accessToken->expires_at` or `config('sanctum.expiration')`, letting expired 1-hour tokens authenticate indefinitely on all `auth.optional` routes and view moderation-pending items. | `MR-FHA-01-OAUTH-PKCE-STATE-AND-BFF-SESSION-EXCHANGE` |
| **`SEC-FHA-05`** | **HIGH** | `app/Http/Controllers/Api/QuestionController.php:24-26,119-130,172`; `CategoryController.php:95-104`; `app/Services/ActivityService.php:33-37` | Unpublished content IDOR disclosure chain: `QuestionController::show` skips `QuestionPolicy::view` and eager-loads unpublished comments; `CategoryController::questions` omits `->published()`; `/api/dashboard/activity` exposes slugs of unpublished items. | `MR-FHA-03-RATE-LIMITING-RBAC-IDOR-AND-QUERY-HARDENING` |
| **`SEC-FHA-06`** | **HIGH** | `app/Policies/CommentPolicy.php:77-96`; `QuestionController.php:414-437`; `AuthorController.php:36-42,114-120`; `DashboardController.php:47,110,189,255,291` | Dead-code bypass in `CommentPolicy::publish` lets any Level-2 user publish own/higher-level comments; `QuestionController::processTags` bypasses admin-only `TagPolicy::create`; `AuthorController::index` allows public email enumeration via `orWhere('email','like',...)` and leaks raw `$e->getMessage()`. | `MR-FHA-03-RATE-LIMITING-RBAC-IDOR-AND-QUERY-HARDENING` |
| **`SEC-FHA-07`** | **MEDIUM** | `docker-compose.yml:33,47-48,81,112-144`; `config/reverb.php:85`; `routes/web.php:8-10`; `bootstrap/app.php:20`; `.github/workflows/metarang-core.yml:37`; `composer.json:3-7,20` | Production `docker-compose.yml` runs `php artisan serve` with weak fallback secrets and exposes unused Reverb (`allowed_origins: ['*']`); `routes/web.php:9` leaks Laravel version; global `StartSession` allocates sessions on stateless API traffic; `ai-spec-gate` misses `security-gate` in `needs`; `composer.json` claims `MIT` & places `ybazli/faker` in prod `require`; tracked `build/junit.xml`. | `MR-FHA-04`, `MR-FHA-05` |
| **`TEST-FHA-01` / `PERF-FHA-01` / `DEBT-FHA-01`** | **HIGH / MED** | `QuestionSecurityTest.php:99`; `QuestionResource.php:58-101`; `OptionalAuthSanctum.php:51`; `.env.example` | Security tests assert unstripped `<script>` storage; severe N+1 policy/vote queries (2–6 extra SQL queries per row) + synchronous `last_used_at` write on GET; missing OAuth/FTP/Reverb vars and `FQHUB_FRONTEND_URL` vs `FRONTEND_APP_URL` split in `.env.example`. | `MR-FHA-02`, `MR-FHA-04`, `MR-FHA-05` |

### 4.3 REST API Usage Snippets

```bash
# 1. Initiate Time-Tunnel SSO OAuth login (returns sso-core authorize URL)
curl -s -X POST "https://api.faqhub.ir/api/auth/redirect" \
  -H "Accept: application/json" \
  -H "Content-Type: application/json" \
  -d '{"intended_url":"https://faqhub.ir/questions"}'

# 2. Fetch authenticated citizen profile (strictly enforces auth:sanctum 1h expiry)
curl -s "https://api.faqhub.ir/api/auth/me" \
  -H "Accept: application/json" \
  -H "Authorization: Bearer ${SANCTUM_TOKEN}"

# 3. Search published questions (target endpoint for ai-mcp-server integration)
curl -s "https://api.faqhub.ir/api/questions/search?q=metarang&per_page=15" \
  -H "Accept: application/json"

# 4. Create a new question (authenticated citizen)
curl -s -X POST "https://api.faqhub.ir/api/questions" \
  -H "Accept: application/json" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer ${SANCTUM_TOKEN}" \
  -d '{"title":"How does Citizen Level 4 moderation work?","content":"<p>Question body</p>","category_id":1,"tags":["governance","levels"]}'

# 5. Upvote a question (returns top-level {upvotes, downvotes, user_vote})
curl -s -X POST "https://api.faqhub.ir/api/questions/1/vote" \
  -H "Accept: application/json" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer ${SANCTUM_TOKEN}" \
  -d '{"type":"up"}'

# 6. Publish a lower-level citizen's pending question (Level >= 2 moderator)
curl -s -X POST "https://api.faqhub.ir/api/questions/1/publish" \
  -H "Accept: application/json" \
  -H "Authorization: Bearer ${MODERATOR_TOKEN}"
```

---

## 5. Exact Install, Migrate, Serve, Lint & Test Commands

> **Runtime Prerequisite:** `composer.json` requires **PHP `^8.4`** with `pdo_mysql` / `pdo_sqlite`, `mbstring`, `xml`, `dom`, `curl`, `gd`, and `redis` extensions, plus Composer 2.x. Hosts running PHP 8.3 cannot install or execute the test suite directly without PHP 8.4 or the repository's Docker Compose stack.

### 5.1 Local Bare-Metal Development (PHP 8.4 + Composer)

```bash
# 1. Install PHP dependencies (deterministic lockfile install)
composer install --prefer-dist --no-interaction

# 2. Create environment file and generate Laravel application key
cp .env.example .env
php artisan key:generate

# 3. Run database migrations (and optional Persian development seed data)
php artisan migrate
php artisan db:seed --class=PersianDataSeeder

# 4. Create public storage symlink (avatars & uploaded assets)
php artisan storage:link

# 5. Start local development server (port 8000) or full concurrent dev stack
php artisan serve --host=127.0.0.1 --port=8000
# Alternative all-in-one dev runner from composer.json:
composer run dev
```

### 5.2 Docker Compose Stack (Local Dev & Production Validation)

```bash
# Start full local stack (PHP 8.4 app, MySQL 8.4, Redis 7, queue worker, scheduler)
docker compose -f docker-compose.dev.yml up --build -d

# Validate production Dokploy Compose manifest (see MR-FHA-04 for PHP-FPM+Nginx migration)
docker compose config

# Execute migrations and tests inside the containerized PHP 8.4 runtime
docker compose -f docker-compose.dev.yml exec app php artisan migrate --force
docker compose -f docker-compose.dev.yml exec app php artisan test
```

### 5.3 Mandatory Code Style (Pint) & PHPUnit Verification Commands

```bash
# 1. Verify Laravel Pint PSR-12 / Laravel style compliance (zero diffs allowed)
vendor/bin/pint --test

# 2. Run the full PHPUnit 12 suite (97 test files / 897 methods / 923 cases)
php artisan test

# 3. Canonical Composer test entrypoint (clears config cache then runs php artisan test)
composer test

# 4. Run parallel test execution with ParaTest (optional acceleration)
php artisan test --parallel
```

---

## 6. Environment & Runtime Configuration Matrix

`faqhub-api` reads runtime configuration from `.env` across `config/{app,database,services,sanctum,filesystems,reverb,sentry}.php` and `docker-compose.yml`. Note that `.env.example` currently omits several `OAUTH_*`, `FTP_*`, and `REVERB_*` keys and uses `FQHUB_FRONTEND_URL` whereas `config/services.php:42` reads `FRONTEND_APP_URL` (tracked for unification under `MR-FHA-05`).

| Variable Group | Environment Variable(s) | Default / Format | Purpose & Security Notes |
| :--- | :--- | :--- | :--- |
| **Core Application** | `APP_NAME`, `APP_ENV`, `APP_KEY`, `APP_DEBUG`, `APP_URL`, `APP_LOCALE`, `APP_FALLBACK_LOCALE` | `local` / `production`, `APP_DEBUG=false` in prod, `APP_URL=https://api.faqhub.ir` | Core Laravel bootstrap; `APP_URL` builds the OAuth redirect URI (`APP_URL/auth/callback`) and public storage URLs. |
| **Frontend Origin Split** | `FRONTEND_APP_URL` *(read by `config/services.php:42`)*<br>`FQHUB_FRONTEND_URL` *(present in `.env.example:6`)* | `https://faqhub.ir` (prod) / `http://localhost:3000` (dev) | Controls post-OAuth redirect base URL. Set **both** variables until `MR-FHA-05` reconciles the split. |
| **Time-Tunnel SSO OAuth** | `OAUTH_SERVER_URL`, `OAUTH_CLIENT_ID`, `OAUTH_CLIENT_SECRET` | `https://accounts.irpsc.com` + secret vault values | Connects `AuthController` to `WORLD-OF-METARANG/sso-core` (`/oauth/authorize`, `/oauth/token`, `/api/user`). Never commit real secrets. |
| **Sanctum API Tokens** | `SANCTUM_TOKEN_EXPIRATION`, `SANCTUM_STATEFUL_DOMAINS`, `SANCTUM_TOKEN_PREFIX` | `43200` (30 days in `config/sanctum.php:55`) | Governs bearer token expiration and SPA domains. Currently desynced from hardcoded `now()->addHour()` in `AuthController.php:138` (`SEC-FHA-04`). |
| **Relational Database** | `DB_CONNECTION`, `DB_HOST`, `DB_PORT`, `DB_DATABASE`, `DB_USERNAME`, `DB_PASSWORD`, `DB_ROOT_PASSWORD` | `sqlite` (`.env.example`) / MySQL `8.4` (`faqhub-mysql:3306` in Docker) | Primary persistence store for questions, answers, comments, votes, users, and `activity_log`. Always override Docker fallback passwords. |
| **Redis, Cache & Queues** | `REDIS_CLIENT`, `REDIS_HOST`, `REDIS_PORT`, `REDIS_PASSWORD`, `CACHE_STORE`, `QUEUE_CONNECTION`, `SESSION_DRIVER` | `phpredis`, `127.0.0.1:6379` (`faqhub-redis` in Docker), `redis` in prod | Powers cache (`oauth_state`), queued jobs (`FetchUserLevel`, `LoginNotification`, `GenerateSitemaps`), and sessions. |
| **Storage, FTP & Sitemaps** | `FILESYSTEM_DISK`, `FTP_HOST`, `FTP_USERNAME`, `FTP_PASSWORD`, `FAQHUB_STATIC_PATH`, `SITEMAPS_HOST_PATH` | `local` / `public` / `ftp`; `./data/faqhub/sitemaps` | Avatar uploads (`storage/app/public/avatars`), remote FTP disk (`league/flysystem-ftp`), and generated XML sitemaps. |
| **Reverb WebSockets (Unused)** | `BROADCAST_CONNECTION`, `REVERB_APP_ID`, `REVERB_APP_KEY`, `REVERB_APP_SECRET`, `REVERB_HOST`, `REVERB_PORT`, `REVERB_SCHEME`, `REVERB_SERVER_HOST`, `REVERB_SERVER_PORT` | `log` (dev) / `reverb` (`:8080` in Docker) | Currently **0 `ShouldBroadcast` events** exist; `config/reverb.php:85` sets `allowed_origins: ['*']`. Disable or restrict per `MR-FHA-04`. |
| **Observability (Sentry)** | `SENTRY_LARAVEL_DSN`, `SENTRY_TRACES_SAMPLE_RATE`, `SENTRY_PROFILES_SAMPLE_RATE`, `SENTRY_ENABLE_LOGS`, `SENTRY_SEND_DEFAULT_PII`, `LOG_CHANNEL`, `LOG_STACK` | Self-hosted `sentry.irpsc.com`, `SENTRY_SEND_DEFAULT_PII=false` | Captures unhandled exceptions via `bootstrap/app.php` (`Sentry\Laravel\Integration`) and structured `stderr`/`sentry_logs` output. |

---

## 7. Zero-Override 4-Gate `ci-actions@v2` Governance

Every Pull Request targeting `main` or `staging` is enforced by `.github/workflows/metarang-core.yml` invoking `WORLD-OF-METARANG/ci-actions@v2` across **4 mandatory Zero-Override CI Gates** (plus `domain-pr-gates`, `semantic-release` on `main`, and `issue-guard` on issue events):

1. **`governance` (`reusable-pr-governance.yml@v2`):** Enforces Conventional Commits, `git commit -s` DCO Sign-Off, valid `Citizen-ID` (`HM-\d{4,10}`), linked `WORLD-OF-METARANG/task-hub` `Task-UID`, and checked DCO / `GNU AGPL-3.0` legal boxes in the 4-section bilingual PR template.
2. **`auto-ci` (`reusable-auto-ci.yml@v2`) & `domain-pr-gates`:** Executes automated repository validation, PHP syntax/style checks (`vendor/bin/pint --test`), PHPUnit execution (`composer test` / `php artisan test`), and strict `LF` (`\n`) line-ending verification.
3. **`security-gate` (`reusable-security-gate.yml@v2`):** Runs Gitleaks secret scanning, Semgrep SAST, Trivy dependency/container CVE scanning, 40-character commit SHA pinning for third-party GitHub Actions, explicit secret passing (no `secrets: inherit`), and strictly prohibits inline static-analysis or secret-scanner suppression directives.
4. **`ai-spec-gate` (`reusable-ai-spec-gate.yml@v2`):** Validates specification conformance against the linked `task-hub` issue (`gemini-spec-hard-gate`).

> **Active CI Hardening Note (`SEC-FHA-07` / `MR-FHA-05`):** On baseline `origin/main`, `.github/workflows/metarang-core.yml:37` sets `ai-spec-gate.needs: [governance]` instead of `[governance, security-gate]` (risking concurrent Gemini `429` rate-limit collisions with `agent-redteam`) and grants broad top-level `write` permissions. Both items are scheduled for atomic remediation under `MR-FHA-05-CONTRACT-PARITY-OPENAPI-MCP-AND-CI-SYNC`.

---

## 8. `task-hub` Issue-First Workflow & XP Attribution

Direct commits to `main` are strictly prohibited. All engineering, security, and documentation changes follow the **WORLD-OF-METARANG** Issue-First protocol to earn verified credit in the **XP Equity Ledger**:

1. **Resolve the Approved Hub Task:** Begin from an active `Task-UID` in [`WORLD-OF-METARANG/task-hub`](https://github.com/WORLD-OF-METARANG/task-hub) — for Wave 3 Backend Documentation, Parent Hub Issue [`WORLD-OF-METARANG/task-hub#106`](https://github.com/WORLD-OF-METARANG/task-hub/issues/106) (`MR-README-03-WAVE3`) linked to repository sub-issue [`WORLD-OF-METARANG/faqhub-api#42`](https://github.com/WORLD-OF-METARANG/faqhub-api/issues/42) — or claim one of the audited remediation packages (`MR-FHA-01` through `MR-FHA-05`).
2. **Pre-Push Sub-Issue & Blast-Radius Check:** Before pushing any feature branch, verify the repository sub-issue is assigned and attached to its Wave Hub issue, and inspect `GEMINI.md` plus `code-graph/snapshots/repos/faqhub-api.symbols.json` for cross-repo impact on `faqhub-web`, `sso-core`, `ai-mcp-server`, and `shared-contracts`.
3. **DCO Sign-Off, 7-Language Parity & Bilingual Handoff:** Sign every commit (`git commit -s`), record deliverables bilingually (English + Persian) in `docs/tasks/<TASK-UID>/README.md`, keep root `README.md` synchronized with `docs/i18n/README.{fa,ar,ru,zh,tr,ja}.md`, and populate `Task-UID`, `Citizen-ID` (`HM-2000001`), and `Closes WORLD-OF-METARANG/faqhub-api#<issue>` in the 4-section PR body.
4. **Coordinate via Mapped Bale Working Group:** Automated PR governance and XP notifications route to `repo:faqhub-api` (`team_chat_id: 5592462467` in `github-bale-router/kv-seed.json`).
5. **Five Governance Vault Cross-References:**
   - **Vault 1 — Forensic Dossier (`audit-engine`):** [`audit-engine/catalog/backend-distributed/faqhub-api/FORENSIC_DOSSIER.md`](https://github.com/WORLD-OF-METARANG/audit-engine/blob/main/catalog/backend-distributed/faqhub-api/FORENSIC_DOSSIER.md) · [`technical-analysis.json`](https://github.com/WORLD-OF-METARANG/audit-engine/blob/main/catalog/backend-distributed/faqhub-api/technical-analysis.json)
   - **Vault 2 — AST Symbol Snapshot (`code-graph`):** [`code-graph/snapshots/repos/faqhub-api.symbols.json`](https://github.com/WORLD-OF-METARANG/code-graph/blob/main/snapshots/repos/faqhub-api.symbols.json)
   - **Vault 3 — Canonical Agent Guide (`repo-topology`):** [`repo-topology/topology/agents-guides/faqhub-api.GEMINI.md`](https://github.com/WORLD-OF-METARANG/repo-topology/blob/main/topology/agents-guides/faqhub-api.GEMINI.md)
   - **Vault 4 — Executive Architecture Charter (`executive-specs`):** [`executive-specs/architecture/dossiers/backend-distributed/faqhub-api-charter.md`](https://github.com/WORLD-OF-METARANG/executive-specs/blob/main/architecture/dossiers/backend-distributed/faqhub-api-charter.md)
   - **Vault 5 — GEO & AI-Crawler Dossier (`metarang-media`):** [`metarang-media/geo-dossiers/faqhub-api.md`](https://github.com/WORLD-OF-METARANG/metarang-media/blob/main/geo-dossiers/faqhub-api.md)

---

<!-- METARANG-GOV-GRAPH:START -->
## Live Governance, Cross-Repo Topology & Master Sheet Graph

![GOV-STAGE-11](https://img.shields.io/badge/GOV--STAGE--11-staging_%E2%86%92_Dokploy_%2B_k6_%E2%86%92_main-0ea5e9)

- **Canonical Role & Layer:** `faqhub-api` · `backend` / `backend-distributed` (`ci_profile: php-laravel`) — Laravel REST API for multilingual citizen knowledge base & Q&A workflows | سرویس API پایگاه دانش و پرسش‌وپاسخ شهروندان متارنگ با Laravel
- **GOV-STAGE-11 Delivery Route:** `staging -> Dokploy Stage + Grafana k6 (AUD-05) -> main` (`dokploy_stage_enabled: true`)
- **Governance Control Plane:** [`.github`](https://github.com/WORLD-OF-METARANG/.github) · [`task-hub`](https://github.com/WORLD-OF-METARANG/task-hub) · [`ci-actions`](https://github.com/WORLD-OF-METARANG/ci-actions) · [`executive-specs`](https://github.com/WORLD-OF-METARANG/executive-specs) · [`repo-topology`](https://github.com/WORLD-OF-METARANG/repo-topology) · [`code-graph`](https://github.com/WORLD-OF-METARANG/code-graph) · [`audit-engine`](https://github.com/WORLD-OF-METARANG/audit-engine) · [`ai-mcp-server`](https://github.com/WORLD-OF-METARANG/ai-mcp-server) · [`github-bale-router`](https://github.com/WORLD-OF-METARANG/github-bale-router) · [`core-algorithms`](https://github.com/WORLD-OF-METARANG/core-algorithms) · [Living Constitution `v2.3.0`](https://github.com/WORLD-OF-METARANG/executive-specs/blob/main/constitution/governance-constitution.json)
- **Upstream Providers:** [`ci-actions`](https://github.com/WORLD-OF-METARANG/ci-actions) · [`core-microservices`](https://github.com/WORLD-OF-METARANG/core-microservices)
- **Downstream Consumers (`LOCKSTEP` Peers):** [`ai-mcp-server`](https://github.com/WORLD-OF-METARANG/ai-mcp-server) · [`faqhub-web`](https://github.com/WORLD-OF-METARANG/faqhub-web) · [`sso-web`](https://github.com/WORLD-OF-METARANG/sso-web) · [`web-nextjs`](https://github.com/WORLD-OF-METARANG/web-nextjs)
- **Cataloged Core Algorithms (`GOV-ALGO-10`):** [`ALG-XP-05`](https://github.com/WORLD-OF-METARANG/faqhub-api/blob/main/app/Http/Controllers/Api/AuthorController.php#L12-L12) (class AuthorController) · [Central Registry](https://github.com/WORLD-OF-METARANG/core-algorithms/blob/main/catalog/algorithms-registry.json)
- **Live 10-Tab Master Google Sheet (Public Commenter Deep-Links):** [1. `Discussions_Queue`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1003#gid=1003) · [2. `Repo_Registry`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=0#gid=0) · [3. `Issues_Queue`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1002#gid=1002) · [4. `Dashboard_Summary`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1001#gid=1001) · [5. `Repo_Readmes_Master`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=656180027#gid=656180027) · [6. `Org_Audit_Snapshots`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1005#gid=1005) · [7. `Contributors_Master`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=483767247#gid=483767247) · [8. `Forensic_Bugs_Tracker`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=491700838#gid=491700838) · [9. `Historical_Tasks_Catalog`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=25717900#gid=25717900) · [10. `Core_Algorithms_Registry`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1804485187#gid=1804485187)
<!-- METARANG-GOV-GRAPH:END -->
