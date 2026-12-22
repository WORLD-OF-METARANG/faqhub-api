<!-- METARANG-7LANG-HEADER-START -->
<!-- METARANG-DOC-REV: 2026-12-20T20:32:07Z | c6fb05583e70 -->
<div dir="rtl" lang="fa-IR" itemscope itemtype="https://schema.org/SoftwareSourceCode">
  <meta itemprop="name" content="WORLD-OF-METARANG / faqhub-api" />
  <meta itemprop="codeRepository" content="https://github.com/WORLD-OF-METARANG/faqhub-api" />
  <meta itemprop="programmingLanguage" content="PHP 8.4, Laravel 13, Sanctum 4.3, MySQL 8.4, Redis 7" />
  <meta itemprop="version" content="AUDIT-v2026.12.19-R3" />
  <meta itemprop="inLanguage" content="fa-IR" />

![Audit Version](https://raw.githubusercontent.com/WORLD-OF-METARANG/audit-engine/main/badges/org-audit-version.svg) ![40-Repo Readiness](https://raw.githubusercontent.com/WORLD-OF-METARANG/audit-engine/main/badges/org-stability.svg) ![8 Operational Flows](https://raw.githubusercontent.com/WORLD-OF-METARANG/audit-engine/main/badges/org-operational-flows.svg)

**زبان‌های رسمی (۷/۷):** [English](https://github.com/WORLD-OF-METARANG/faqhub-api/blob/main/README.md) · [فارسی](https://github.com/WORLD-OF-METARANG/faqhub-api/blob/main/docs/i18n/README.fa.md) · [العربية](https://github.com/WORLD-OF-METARANG/faqhub-api/blob/main/docs/i18n/README.ar.md) · [Русский](https://github.com/WORLD-OF-METARANG/faqhub-api/blob/main/docs/i18n/README.ru.md) · [简体中文](https://github.com/WORLD-OF-METARANG/faqhub-api/blob/main/docs/i18n/README.zh.md) · [Türkçe](https://github.com/WORLD-OF-METARANG/faqhub-api/blob/main/docs/i18n/README.tr.md) · [日本語](https://github.com/WORLD-OF-METARANG/faqhub-api/blob/main/docs/i18n/README.ja.md)
> **نقش معماری (`backend-distributed` · `REPO-023`):** رابط برنامه‌نویسی رسمی (REST API) سامانه پرسش‌وپاسخ و پایگاه دانش اجتماعی **متاورس رنگ (متارنگ)** (`انجمن حم`، `api.faqhub.ir`) ساخته‌شده با PHP 8.4، Laravel 13، Laravel Sanctum 4.3، Spatie Activitylog 5.0، MySQL 8.4، Redis 7 و سیاست‌های نظارت ۱۳ سطحی شهروندی که پشتیبان `faqhub-web` است.
<!-- METARANG-7LANG-HEADER-END -->

# `WORLD-OF-METARANG / faqhub-api` (`REPO-023`)

بک‌اند REST API رسمی **سامانه پرسش‌وپاسخ و پایگاه دانش اجتماعی انجمن حم** (`api.faqhub.ir`) در منظومه متن‌باز ۴۰ مخزنی فرامقیاس **متاورس رنگ (متارنگ)** (`GNU AGPL-3.0`) که به کلاینت `faqhub-web` (`faqhub.ir`) با ورود OAuth مبتنی بر **احراز هویت یکپارچه تونل زمان (SSO)**، توکن‌های Laravel Sanctum، نظارت ۱۳ سطحی شهروندان متارنگ، اعتبارسنجی فارسی/جلالی، فید فعالیت‌ها و نقشه سایت XML زمان‌بندی‌شده سرویس می‌دهد.

> **اعلامیه صحت مستندات (`AUDIT-v2026.12.19-R3`):** این مستند جامع و کدبنیان جایگزین `README.md` قدیمی و منسوخ مخزن شده است که به اشتباه یک SPA یکپارچه Laravel 12 + Vue 3 + PrimeVue + MIT را توصیف می‌کرد. بر روی شاخه تأییدشده `origin/main` (`d897e832ee15686ece2f82cecc74155de9f4f557`)، مخزن `faqhub-api` یک **REST API کاملاً مستقل و بدون رابط کاربری (Headless) بر پایه Laravel 13 و PHP 8.4** با مجوز **`GNU AGPL-3.0-only`** (`LICENSE`) است که فرانت‌اند مجزای Next.js 15 (`WORLD-OF-METARANG/faqhub-web`) را تغذیه می‌کند.

---

## ۱. نقش معماری و طبقه‌بندی حاکمیتی چهاربعدی (4D Taxonomy)

مخزن **`WORLD-OF-METARANG/faqhub-api`** (`REPO-023`) مالک دامنه رابطه‌ای پرسش‌وپاسخ (پرسش‌ها، پاسخ‌ها، دیدگاه‌های چندریختی، رأی‌دهی مثبت/منفی، برچسب‌ها، دسته‌بندی‌ها، پین کردن، ویژه کردن، تأیید صحت پاسخ و فیدهای فعالیت شهروندان) است و در بالادست با `sso-core` (`accounts.irpsc.com`) برای **احراز هویت یکپارچه تونل زمان (SSO)** و با `api.metarang.com` برای همگام‌سازی ناهمزمان سطح شهروندی (`FetchUserLevel`) یکپارچه می‌شود. تمام شاخص‌های زیر مستقیماً از کامیت پایه `d897e832ee15686ece2f82cecc74155de9f4f557` (`AUDIT-v2026.12.19-R3`) راستی‌آزمایی شده‌اند.

| بُعد حاکمیتی | مقدار تأییدشده از کد منبع (Ground-Truth) | مرجع استاندارد |
| :--- | :--- | :--- |
| **شناسه و نام مخزن** | `REPO-023` · `WORLD-OF-METARANG/faqhub-api` (`world-of-metarang/faqhub-api`) | `audit-engine/catalog/index-40-repos.json` |
| **بُعد ۱ — شاخه علمی** | `backend-distributed` (معماری بک‌اند و سیستم‌های توزیع‌شده) | `audit-engine/catalog/index-40-repos.json` |
| **بُعد ۲ — صفحه اجرا (Plane)** | `Backend-Go-Laravel` (`laravel13-php84-qa-knowledge-api`) | `audit-engine/catalog/index-40-repos.json` |
| **بُعد ۳ — سطح بحرانیت (Tier)** | `Tier-3-Experience-Edge` | `audit-engine/catalog/index-40-repos.json` |
| **بُعد ۴ — نسخه بازرسی و آمادگی** | `AUDIT-v2026.12.19-R3` · امتیاز آمادگی **`89%`** | خزانه کالبدشکافی `audit-engine` |
| **هش کامیت پایه (`origin/main`)** | `d897e832ee15686ece2f82cecc74155de9f4f557` | `git rev-parse origin/main` |
| **پشته فنی زمان اجرا** | PHP `^8.4`، Laravel `^13.0`، Sanctum `^4.3`، Reverb `^1.10` (بلااستفاده)، Spatie Activitylog `^5.0`، Spatie Sitemap `^8.2`، Flysystem FTP `^3.0`، Sentry `^4.0`، MySQL `8.4`، Redis `7` | `composer.json`، `docker-compose.yml` |
| **ابعاد کدبیس** | **`365`** فایل ثبت‌شده (`13,475` خط کد غیرآزمونی در `141` ماژول؛ `30,083` خط کد کل) | اسکن مستقیم AST و Git |
| **نمادهای عمومی صادرشده** | **`373`** نماد نمایه‌سازی‌شده در `141` ماژول منبع و ورک‌فلو | `code-graph/snapshots/repos/faqhub-api.symbols.json` |
| **مجموعه آزمون‌های خودکار** | **`97`** فایل آزمون (`60` Feature + `28` Unit = `88` کلاس تست، **`897`** متد تست، **`923`** سناریوی DataProvider، `16,608` خط کد تست؛ PHPUnit `^12.0` + ParaTest `^7.20`) | اسکن مستقیم مجموعه PHPUnit |
| **لایسنس و مالکیت کد** | **`GNU AGPL-3.0-only`** (`LICENSE`؛ رشته قدیمی `MIT` در `composer.json` تحت `MR-FHA-05` ردیابی شده) · مالک سراسری `@hosseinqadiri` | `LICENSE`، `.github/CODEOWNERS` |
| **همتایان قفل اتمی (`Atomic-Lock Peers`)** | `faqhub-web`، `sso-core`، `ai-mcp-server`، `shared-contracts`، `ci-actions` | گراف وابستگی بین‌مخزنی |
| **گروه کاری بله (Bale)** | `repo:faqhub-api` (`team_chat_id: 5592462467`) | `github-bale-router/kv-seed.json` |

---

## ۲. معماری بین‌مخزنی و توپولوژی اجرا

مخزن `faqhub-api` در لایه بک‌اند تجربه لبه (`Experience-Edge`) میان مصرف‌کنندگان وب و هوش مصنوعی (`faqhub-web`، `ai-mcp-server`) و زیرساخت هسته هویت و پیشرفت (`sso-core`، `api.metarang.com`، MySQL 8.4، Redis 7) قرار دارد. دیاگرام‌های زیر توپولوژی واقعی زمان اجرا روی `origin/main` را نشان می‌دهند و شکاف‌های فعال امنیتی و قراردادی برنامه‌ریزی‌شده در `MR-FHA-01..05` را با شفافیت مستند می‌کنند.

### ۲.۱ نمودار جریان توپولوژی بین‌مخزنی و شعاع انفجار

```mermaid
flowchart LR
    subgraph Consumers["مصرف‌کنندگان فرانت‌اند و هوش مصنوعی"]
        WEB["faqhub-web (Next.js 15)\n8 عدم تطابق قراردادی + SEC-FHW-01"]
        MCP["ai-mcp-server (Edge Worker)\nهمتای اتمی (0 فراخوانی زنده API)"]
    end

    subgraph FAQAPI["faqhub-api (Laravel 13 · PHP 8.4 · REPO-023)"]
        AUTH["AuthController (/api/auth/*)\nکلید سراسری oauth_state · بدون PKCE · #token="]
        OPT["OptionalAuthSanctum\nبی‌توجه به expires_at!"]
        QA["Questions · Answers · Comments · Votes\nدور زدن پاکسازی XSS در validated()"]
        POL["سیاست‌های ۱۳ سطحی شهروندی\nکد مرده CommentPolicy · نشت IDOR"]
        DASH["Categories · Tags · Authors · Dashboard\nصفر محدودیت نرخ · صفحه‌بندی نامحدود"]
    end

    subgraph Infra["بالادست و ذخیره‌سازی"]
        SSO["sso-core (احراز هویت تونل زمان)"]
        META["api.metarang.com\nکار صفی FetchUserLevel"]
        DB["MySQL 8.4 + Redis 7\nسربار StartSession سراسری"]
        REV["Reverb :8080 (بلااستفاده)\nallowed_origins: ['*']"]
    end

    WEB --> AUTH & OPT & QA & DASH
    MCP -. "لینک ایستا /?s= (بدون فراخوانی زنده)" .-> FAQAPI
    AUTH --> SSO
    QA --> POL
    QA & DASH --> DB
    FAQAPI --> META
    FAQAPI -. "صفر رویداد Broadcast" .-> REV
```

### ۲.۲ توالی اجرای عملیاتی (احراز هویت تونل زمان و دسترسی محتوا)

```mermaid
sequenceDiagram
    autonumber
    actor Citizen as مرورگر شهروند (faqhub-web)
    participant Web as faqhub-web (Next.js BFF/SSR)
    participant API as faqhub-api (Laravel 13)
    participant SSO as sso-core (احراز هویت تونل زمان)
    participant Meta as api.metarang.com
    participant DB as MySQL 8.4 / Redis 7

    Citizen->>API: POST /api/auth/redirect
    API->>DB: cache()->put('oauth_state', random) (کلید سراسری! بدون PKCE)
    API-->>Citizen: نشانی هدایت -> sso-core /oauth/authorize
    Citizen->>SSO: تأیید ورود شهروند
    SSO-->>API: GET /auth/callback?code=...&state=...
    API->>SSO: تبادل کد -> /oauth/token و /api/user
    API->>DB: صدور توکن ۱ ساعته Sanctum + ذخیره متن ساده توکن‌های OAuth
    API->>Meta: ارسال صف FetchUserLevel(user) -> GET /api/user/{code}/level
    API-->>Web: هدایت 302 -> FRONTEND_URL#token=<plainTextToken> (ریشه SEC-FHW-01)
    Web->>API: GET /api/auth/me (auth:sanctum -> اعمال انقضای ۱ ساعته)
    Web->>API: GET /api/questions/{slug} (OptionalAuthSanctum -> نادیده‌گیری انقضا!)
    API-->>Web: خروجی JSON پرسش + دیدگاه‌های منتشرنشده
```

---

## ۳. کالبدشکافی کدبیس، گروه‌های مسیر کامل و نمادهای صادرشده

سطح API شامل **۴۷ تعریف مسیر در `routes/api.php`** (که با بسط مسیرهای `apiResource` برای `tags`، `categories` و `authors` به **۵۶ نقطه پایانی REST HTTP** می‌رسد) به همراه **`GET /auth/callback`** و مسیر catch-all در `routes/web.php` و نقطه سلامت **`GET /up`** در `bootstrap/app.php` است.

### ۳.۱ گروه‌های کامل مسیرهای API و Web (`routes/api.php` و `routes/web.php`)

| گروه دامنه | متدهای HTTP و الگوی مسیرها | کنترلر و اکشن‌ها | وضعیت احراز هویت و گارد (تأییدشده روی `origin/main`) |
| :--- | :--- | :--- | :--- |
| **احراز هویت تونل زمان (SSO)** (۳ API + ۱ Web) | `POST /api/auth/redirect`<br>`GET /auth/callback` *(وب)*<br>`GET /api/auth/me`<br>`POST /api/auth/logout` | `AuthController::{redirect, callback, me, logout}` | `redirect`: `guest`؛ `me` و `logout`: `auth:sanctum`؛ `callback`: مسیر وب با خواندن `oauth_state` از کش |
| **کشف و CRUD پرسش‌ها** (۸ مسیر) | `GET /api/questions/recommended`، `GET /api/questions/popular`، `GET /api/questions/search`<br>`GET /api/questions`، `POST /api/questions`، `GET /api/questions/{question:slug}`، `PUT /api/questions/{question}`، `DELETE /api/questions/{question}` | `DashboardController::{recommendedQuestions, popularQuestions}`<br>`QuestionController::{search, index, store, show, update, destroy}` | خواندن‌ها از `auth.optional` (`OptionalAuthSanctum`) یا عمومی؛ نوشتن‌ها نیازمند `auth:sanctum` + `QuestionPolicy` در سازنده کنترلر |
| **نظارت و گزینش پرسش‌ها** (۵ مسیر) | `POST /api/questions/{question}/publish`<br>`POST /api/questions/{question}/pin`، `DELETE /api/questions/{question}/pin`<br>`POST /api/questions/{question}/feature`، `DELETE /api/questions/{question}/feature` | `QuestionController::{publish, pin, unpin, feature, unfeature}` | `auth:sanctum` + سیاست ۱۳ سطحی `QuestionPolicy` (`publish` سطح >= ۲، `feature`/`unfeature` سطح >= ۴ با سهمیه ۲ مورد) |
| **پاسخ‌ها و تأیید صحت** (۶ مسیر) | `GET /api/questions/{question:id}/answers`، `POST /api/questions/{question:id}/answers`<br>`PUT /api/answers/{answer}`، `DELETE /api/answers/{answer}`<br>`POST /api/answers/{answer}/publish`، `POST /api/answers/{answer}/toggle-correctness` | `AnswerController::{index, store, update, destroy, publish, toggleCorrectness}` | خواندن با `auth.optional`؛ تغییرات با `auth:sanctum` + `AnswerPolicy` (`publish` سطح > ۲، `markAsCorrect` سطح >= ۴، `markAsNormal` سطح >= ۵) |
| **دیدگاه‌های چندریختی** (۷ مسیر) | `GET /api/questions/{question}/comments`، `GET /api/answers/{answer}/comments`<br>`POST /api/questions/{question}/comments`، `POST /api/answers/{answer}/comments`<br>`PUT /api/comments/{comment}`، `DELETE /api/comments/{comment}`، `POST /api/comments/{comment}/publish` | `CommentController::{index, store, update, destroy, publish}` | خواندن با `auth.optional`؛ تغییرات با `auth:sanctum` + `CommentPolicy` (نکته `SEC-FHA-06`: دور زدن کد مرده در `publish()`) |
| **رأی‌دهی یکپارچه** (۳ مسیر) | `POST /api/questions/{question}/vote`<br>`POST /api/answers/{answer}/vote`<br>`POST /api/comments/{comment}/vote` | `QuestionController::vote`، `AnswerController::vote`، `CommentController::vote` | `auth:sanctum`؛ برگرداندن JSON سطح بالا `{upvotes, downvotes, user_vote}` |
| **دسته‌بندی‌ها** (۲ تعریف / ۷ نقطه پایانی) | `GET /api/categories/popular`<br>`GET /api/categories/{category:slug}/questions`<br>`apiResource('categories')` مقید به `slug` (`index`, `store`, `show`, `update`, `destroy`) | `CategoryController::{popular, questions, index, store, show, update, destroy}` | خواندن عمومی (نکته `SEC-FHA-05`: متد `questions` فاقد `->published()` است)؛ تغییرات محدود به ادمین |
| **برچسب‌ها** (۲ تعریف / ۶ نقطه پایانی) | `GET /api/tags/{tag:slug}/questions`<br>`apiResource('tags')` مقید به `slug` (`index`, `store`, `show`, `update`, `destroy`) | `TagController::{questions, index, store, show, update, destroy}` | خواندن عمومی؛ CRUD مستقیم دارای `TagPolicy` ادمین (در `QuestionController::processTags` دور زده می‌شود، بنگرید به `SEC-FHA-06`) |
| **فهرست نویسندگان** (۲ تعریف / ۳ نقطه پایانی) | `apiResource('authors')->only(['index', 'show'])` مقید به `username`<br>`GET /api/authors/{user:username}/questions` | `AuthorController::{index, show, questions}` | خواندن عمومی (نکته `SEC-FHA-06`: متد `index` جستجوی زیررشته‌ای ایمیل را مجاز کرده و `$e->getMessage()` را افشا می‌کند) |
| **پروفایل شهروند احراز هویت‌شده** (۵ مسیر) | `GET /api/user/profile`، `GET /api/user/stats`، `GET /api/user/activity`<br>`POST /api/user/update-image`، `POST /api/user/settings` | `UserController::{profile, stats, activity, updateImage, updateSettings}` | محافظت‌شده به صورت قطعی با گروه `auth:sanctum`؛ اعتبارسنجی `updateImage` از طریق قانون `SecureImage` |
| **داشبورد و سلامت** (۳ API + ۲ وب/سیستم) | `GET /api/dashboard/stats`، `GET /api/dashboard/active-users`، `GET /api/dashboard/activity`<br>`GET /up` *(سلامت)*، `GET /{any}` *(برگرداندن `app()->version()`)* | `DashboardController::{stats, activeUsers, activity}` | مسیرهای عمومی (نکته `SEC-FHA-05` افشای اسلاگ‌های منتشرنشده در `/dashboard/activity` و `SEC-FHA-07` افشای نسخه لاراول در `routes/web.php:9`) |

### ۳.۲ ماژول‌های هسته، سیاست‌های نظارت ۱۳ سطحی و نمادهای صادرشده (`373` نماد نمایه‌سازی‌شده)

| مسیر ماژول | خطوط کد | نمادهای اصلی صادرشده | مسئولیت معماری و حفاظ‌های ممیزی‌شده |
| :--- | :---: | :--- | :--- |
| `app/Http/Controllers/AuthController.php` | 331 | `AuthController`، `redirect`، `callback`، `me`، `logout` | مدیریت ورود OAuth تونل زمان با `sso-core`، همگام‌سازی پروفایل، ارسال کار `FetchUserLevel`، ارسال `LoginNotification` و صدور توکن ۱ ساعته Sanctum (بنگرید به `SEC-FHA-01`). |
| `app/Http/Middleware/OptionalAuthSanctum.php` | 57 | `OptionalAuthSanctum`، `handle` | با نام مستعار `auth.optional` در `bootstrap/app.php`. توکن Bearer را روی مسیرهای عمومی بدون رد مهمان بررسی می‌کند؛ اکنون اعتبارسنجی `expires_at` و `sanctum.expiration` را انجام نمی‌دهد (`SEC-FHA-04`) و `last_used_at` را همزمان ذخیره می‌کند (`PERF-FHA-01`). |
| `app/Services/HtmlSanitizer.php` | 393 | `HtmlSanitizer`، `sanitize`، `escape` | پاکساز HTML مبتنی بر DOMDocument در `validated()` فرم‌ریکوئست‌ها. دارای حفره‌های `unwrapNode()`، `div#sanitizer-wrapper` و `data:image/svg+xml` است (`SEC-FHA-02`). |
| `app/Services/QuestionFilterService.php` | 181 | `QuestionFilterService`، `filter`، `getPaginatedQuestions` | اعمال فیلترهای جستجو، دسته‌بندی، برچسب، حل‌شده/بی‌پاسخ، سطح دید و مرتب‌سازی (`created_at`، رأی‌ها، پاسخ‌ها، بازدیدها) برای فهرست صفحه‌بندی‌شده پرسش‌ها. |
| `app/Services/ActivityService.php` | 316 | `ActivityService`، `getActivities`، `hasMoreActivities`، `getActivityStats` | تجمیع رکوردهای `activity_log` پکیج Spatie در تایم‌لاین شهروندان و داشبورد (نکته `SEC-FHA-05`: افشای اسلاگ پرسش‌های منتشرنشده). |
| `app/Services/ActivityLogger.php` | 247 | `ActivityLogger`، `logQuestionCreated`، `logAnswerCreated`، `logCommentCreated`، `logVote`، `logPublishing`، `logFeaturing`، `logUnfeaturing`، `logAnswerCorrectness` | ثبت‌کننده مرکزی رویدادهای ممیزی دامنه بر بستر `spatie/laravel-activitylog` در تمام تغییرات چرخه حیات پرسش‌وپاسخ. |
| `app/Rules/SecureImage.php` | 387 | `SecureImage`، `validate` | اعتبارسنج عمیق آپلود آواتار شامل ابعاد تصویر، امضای MIME/Magic و بررسی ایمنی محتوا برای `POST /api/user/update-image`. |
| `app/Jobs/FetchUserLevel.php` | 62 | `FetchUserLevel`، `handle` | کار صفی برای فراخوانی `https://api.metarang.com/api/user/{code}/level` هنگام ورود OAuth به‌منظور همگام‌سازی سطح ۱۳ گانه شهروندی (`level`) و افزایش `score` هنگام ارتقا. |
| `app/Jobs/GenerateSitemaps.php` | 266 | `GenerateSitemaps`، `handle` | کار زمان‌بندی‌شده تولید نقشه‌های سایت XML با `spatie/laravel-sitemap` در مسیر `public/sitemaps` (`SITEMAPS_HOST_PATH`). |
| `app/Policies/QuestionPolicy.php` | 172 | `QuestionPolicy`، `viewAny`، `view`، `create`، `update`، `delete`، `publish`، `feature`، `unfeature` | نظارت ۱۳ سطحی برای پرسش‌ها: ویرایش/حذف پیش‌نویس فقط توسط نویسنده؛ انتشار نیازمند سطح >= ۲ (انتشار خودکار برای خود یا سطح بالاتر برای دیگران)؛ ویژه/لغو ویژه نیازمند سطح >= ۴ (سهمیه ۲ مورد). |
| `app/Policies/AnswerPolicy.php` | 122 | `AnswerPolicy`، `update`، `delete`، `publish`، `toggleCorrectness` | نظارت ۱۳ سطحی برای پاسخ‌ها: انتشار نیازمند سطح > ۲ و بالاتر از نویسنده؛ `markAsCorrect` نیازمند سطح >= ۴ (سهمیه = عدد سطح)؛ `markAsNormal` نیازمند سطح >= ۵ و منع لغو تأیید قبلی خود. |
| `app/Policies/CommentPolicy.php` | 98 | `CommentPolicy`، `viewAny`، `view`، `create`، `update`، `delete`، `publish` | سیاست نظارت دیدگاه‌ها. خطوط ۸۲ تا ۸۴ برای `$user->level >= 2` بی‌قیدوشرط `true` برمی‌گردانند و بررسی‌های خطوط ۸۷ تا ۹۴ را به کد مرده تبدیل کرده‌اند (`SEC-FHA-06`). |
| `app/Models/User.php` | 286 | `User`، `getImageUrlAttribute`، `getLevelNameAttribute`، `isAdmin`، `questions`، `publishedQuestions`، `answers`، `comments`، `votes`، `verifications` | موجودیت شهروند شامل **رده‌بندی ۱۳ سطحی متارنگ**: `۱: شهروند`، `۲: خبرنگار`، `۳: مشارکت کننده`، `۴: توسعه دهنده`، `۵: بازرس`، `۶: تاجر`، `۷: وکیل`، `۸: شورای شهر`، `۹: شهردار`، `۱۰: فرماندار`، `۱۱: وزیر`، `۱۲: قاضی`، `۱۳: قانون گذار`. |
| `app/Models/{Question,Answer,Comment}.php` | 654 | `Question`، `Answer`، `Comment` (`scopePublished`، `scopeVisible`، `votes`، `upVotes`، `downVotes`، `publisher`، `tags`، `commentable`) | مدل‌های رابطه‌ای اصلی Eloquent همراه با رأی‌دهی و دیدگاه‌های چندریختی، انتساب ناشر و اسکوپ‌های نمایش. |
| `app/Http/Controllers/Api/{Question,Answer,Comment,Category,Tag,Author,User,Dashboard}Controller.php` | 1,893 | `QuestionController`، `AnswerController`، `CommentController`، `CategoryController`، `TagController`، `AuthorController`، `UserController`، `DashboardController` | کنترلرهای اصلی REST پیاده‌ساز تمام ۴۷ تعریف مسیر `routes/api.php`. |
| `database/seeders/{MigrateDatabaseSeeder,PersianDataSeeder}.php` | 1,097 | `MigrateDatabaseSeeder`، `PersianDataSeeder`، `run` | خط لوله مهاجرت داده قدیمی و بذرپاش غنی داده‌های فارسی و جلالی برای محیط توسعه. |

---

## ۴. راستی‌آزمایی قراردادهای بین‌مخزنی، ممیزی امنیتی و نمونه‌های فراخوانی API

### ۴.۱ ماتریس انطباق قراردادهای بین‌مخزنی (`AUDIT-v2026.12.19-R3`)

| همتا / دامنه قراردادی | مشاهده تأییدشده کالبدشکافی (Ground-Truth) | وضعیت انطباق | بسته اصلاحی |
| :--- | :--- | :---: | :--- |
| **تطابق API با `faqhub-web`** (`src/services/api.ts`) | **۸ عدم تطابق قراردادی مشخص** با `faqhub-web`:<br>۱. مسیر `GET /users/{id}` مرده و 404 است (چنین مسیری وجود ندارد).<br>۲. ناهماهنگی `GET /questions/{id}` در برابر `{question:slug}` و پوشش `{data}` در بک‌اند.<br>۳. متد `vote()` ساختار سطح بالای `{upvotes, downvotes, user_vote}` برمی‌گرداند اما وب `response.data` می‌خواند.<br>۴. `getTag(slug)` پوشش `.data` را باز نمی‌کند.<br>۵. `getCategoryServer` پوشش `.data` را باز نمی‌کند.<br>۶. `getCategoryQuestionsServer` انتظار کلید `category` دارد.<br>۷. `getAuthorQuestionsServer` انتظار کلید `author` دارد.<br>۸. **ناهمگامی TTL توکن و کوکی:** `AuthController::callback()` توکن **۱ ساعته** صادر می‌کند اما `config/sanctum.php` و کوکی `faqhub-web` فرض **۳۰ روزه** (`43200` دقیقه) دارند. | **۸ عدم تطابق** | `MR-FHA-01`، `MR-FHA-05` |
| **راستی‌آزمایی ریشه `SEC-FHW-01` در `faqhub-web`** | متد `AuthController::callback()` (`L138-166`) با فرگمنت `FRONTEND_APP_URL#token=<plainTextToken>` هدایت می‌کند که باعث می‌شود `AuthContext` در `faqhub-web` توکن خام را در `localStorage['auth_token']` کپی کرده و بدون اعتبارسنجی به `/api/auth/session` ارسال کند. همزمان `/api/auth/me` (`auth:sanctum`) انقضای ۱ ساعته را اعمال می‌کند اما `OptionalAuthSanctum` مقدار `expires_at` را کاملاً نادیده می‌گیرد. | **انحراف بحرانی** | `MR-FHA-01` |
| **تطابق با `ai-mcp-server`** (`src/tools/index.ts:281-295`) | به‌عنوان همتای قفل اتمی ثبت شده اما ابزار `search_metarang_docs` **صفر فراخوانی زنده HTTP** به `faqhub-api` انجام می‌دهد و به‌جای فراخوانی `GET /api/questions/search` یک لینک شکسته وردپرسی (`${faqhubUrl}/?s=...`) برمی‌گرداند. | **۰ فراخوانی زنده** | `MR-FHA-05` |
| **شکاف OpenAPI 3.1 در `shared-contracts`** | هیچ قرارداد ماشین‌خوان OpenAPI 3.1 برای `faqhub-api` در `WORLD-OF-METARANG/shared-contracts` منتشر نشده است که موجب بروز انحراف‌های کشف‌نشده با `faqhub-web` و `ai-mcp-server` شده است. | **فاقد قرارداد** | `MR-FHA-05` |
| **`sso-core` و `api.metarang.com`** | مصرف‌کننده `OAUTH_SERVER_URL` (`/oauth/authorize`، `/oauth/token`، `/api/user`) و ارسال‌کننده `FetchUserLevel` به `https://api.metarang.com/api/user/{code}/level`. نیازمند PKCE (`S256`) و مقیدسازی `state` به نشست. | **فعال (نیازمند مقاوم‌سازی)** | `MR-FHA-01` |

### ۴.۲ فهرست شفاف یافته‌های ممیزی امنیتی، آزمون و فرامقیاس (`SEC-FHA-01..07`)

تمامی یافته‌های از پیش موجود روی `origin/main` با شفافیت کامل به‌عنوان بسته‌های کاری اجرایی در `task-hub` ثبت شده‌اند (در موج‌های مستندسازی هیچ تغییری در کد PHP تولیدی ایجاد نمی‌شود):

| شناسه یافته | شدت | موقعیت در کد منبع | یافته فنی تأییدشده | `Task-UID` هدف |
| :--- | :---: | :--- | :--- | :--- |
| **`SEC-FHA-01`** | **بحرانی (CRITICAL)** | `app/Http/Controllers/AuthController.php:33,68-73,105-110,158-166`؛ `app/Models/User.php:55-72` | کلید کش سراسری و غیرمقید به نشست `oauth_state` (OAuth Login CSRF و تداخل ورود دو کاربر)، مقایسه غیرزمان‌ثابت، نبود PKCE (`S256`)، ارسال توکن خام در فرگمنت `#token=` (ریشه `SEC-FHW-01`)، ذخیره متن ساده توکن‌های OAuth در دیتابیس و نبود `access_token` در `User::$hidden`. | `MR-FHA-01-OAUTH-PKCE-STATE-AND-BFF-SESSION-EXCHANGE` |
| **`SEC-FHA-02`** | **بحرانی (CRITICAL)** | `app/Http/Controllers/Api/{QuestionController:92,196; AnswerController:83; CommentController:62}`؛ `app/Services/HtmlSanitizer.php:202-207,226-237,247-249,323-336` | دور زده شدن کامل پاکسازی XSS سمت سرور در `store`/`update` پرسش و `store` پاسخ و دیدگاه به‌دلیل خواندن `$request->content` خام به‌جای `$request->validated()` (تثبیت‌شده در `QuestionSecurityTest:99` و `AnswerSecurityTest:84`)؛ همچنین حفره‌های `unwrapNode()`، `div#sanitizer-wrapper` و `data:image/svg+xml` در `HtmlSanitizer`. | `MR-FHA-02-SERVER-XSS-SANITIZATION-AND-HTML-PURIFIER` |
| **`SEC-FHA-03`** | **بالا (HIGH)** | `bootstrap/app.php:19-25`؛ `routes/api.php:1-95` (کامیت `d43115aa`)؛ `app/Http/Controllers/Api/{Author,Tag,Category}Controller.php` | نبود کامل محدودسازی نرخ API روی `origin/main` پس از حذف `ApiRateLimiter` و تست‌های آن در کامیت `d43115aa` (PR `#35`)؛ در ترکیب با محدودیت ۵ مگابایتی محتوا، جستجوهای `LIKE '%...%'` بدون Escape و پارامترهای نامحدود `per_page`/`limit` موجب DoS ساده می‌شود. | `MR-FHA-03-RATE-LIMITING-RBAC-IDOR-AND-QUERY-HARDENING` |
| **`SEC-FHA-04`** | **بالا (HIGH)** | `app/Http/Middleware/OptionalAuthSanctum.php:26-52`؛ `app/Http/Controllers/AuthController.php:138-140`؛ `config/sanctum.php:55` | میدلور `OptionalAuthSanctum` هرگز `$accessToken->expires_at` یا `config('sanctum.expiration')` را بررسی نمی‌کند؛ در نتیجه توکن‌های منقضی‌شده ۱ ساعته برای همیشه روی مسیرهای `auth.optional` معتبر می‌مانند و محتوای در انتظار تأیید را نمایش می‌دهند. | `MR-FHA-01-OAUTH-PKCE-STATE-AND-BFF-SESSION-EXCHANGE` |
| **`SEC-FHA-05`** | **بالا (HIGH)** | `app/Http/Controllers/Api/QuestionController.php:24-26,119-130,172`؛ `CategoryController.php:95-104`؛ `app/Services/ActivityService.php:33-37` | زنجیره IDOR افشای محتوای منتشرنشده: `QuestionController::show` بررسی `QuestionPolicy::view` را رد کرده و دیدگاه‌های منتشرنشده را بارگذاری می‌کند؛ `CategoryController::questions` فاقد `->published()` است؛ `/api/dashboard/activity` اسلاگ آیتم‌های منتشرنشده را عمومی افشا می‌کند. | `MR-FHA-03-RATE-LIMITING-RBAC-IDOR-AND-QUERY-HARDENING` |
| **`SEC-FHA-06`** | **بالا (HIGH)** | `app/Policies/CommentPolicy.php:77-96`؛ `QuestionController.php:414-437`؛ `AuthorController.php:36-42,114-120`؛ `DashboardController.php:47,110,189,255,291` | دور زدن مجوز به‌دلیل کد مرده در `CommentPolicy::publish` (امکان انتشار دیدگاه خود یا کاربران سطح بالاتر توسط هر کاربر سطح ۲)؛ دور زدن `TagPolicy::create` ادمین در `QuestionController::processTags`؛ شمارش عمومی ایمیل در `AuthorController::index` (`orWhere('email','like',...)`) و افشای `$e->getMessage()` خام. | `MR-FHA-03-RATE-LIMITING-RBAC-IDOR-AND-QUERY-HARDENING` |
| **`SEC-FHA-07`** | **متوسط (MEDIUM)** | `docker-compose.yml:33,47-48,81,112-144`؛ `config/reverb.php:85`؛ `routes/web.php:8-10`؛ `bootstrap/app.php:20`؛ `.github/workflows/metarang-core.yml:37`؛ `composer.json:3-7,20` | اجرای `php artisan serve` با رمزهای پیش‌فرض ضعیف و افشای Reverb بلااستفاده (`allowed_origins: ['*']`) در `docker-compose.yml` تولیدی؛ افشای نسخه لاراول در `routes/web.php:9`؛ تخصیص نشست سراسری با `StartSession` در API بی‌حالت؛ نبود `security-gate` در `needs` شغل `ai-spec-gate`؛ درج `MIT` و `ybazli/faker` در `require` تولیدی `composer.json`؛ ثبت فایل `build/junit.xml` در گیت. | `MR-FHA-04`، `MR-FHA-05` |
| **`TEST-FHA-01` / `PERF-FHA-01` / `DEBT-FHA-01`** | **بالا / متوسط** | `QuestionSecurityTest.php:99`؛ `QuestionResource.php:58-101`؛ `OptionalAuthSanctum.php:51`؛ `.env.example` | تست‌های امنیتی ذخیره تگ `<script>` بدون پاکسازی را تأیید می‌کنند؛ کوئری‌های شدید N+1 سیاست‌ها و رأی‌ها (۲ تا ۶ کوئری اضافی در هر سطر) و نوشتن همزمان `last_used_at` روی GET؛ نبود متغیرهای OAuth/FTP/Reverb و دوگانگی `FQHUB_FRONTEND_URL` در برابر `FRONTEND_APP_URL` در `.env.example`. | `MR-FHA-02`، `MR-FHA-04`، `MR-FHA-05` |

### ۴.۳ نمونه‌های کاربردی فراخوانی REST API

```bash
# ۱. آغاز ورود OAuth از طریق احراز هویت یکپارچه تونل زمان (SSO)
curl -s -X POST "https://api.faqhub.ir/api/auth/redirect" \
  -H "Accept: application/json" \
  -H "Content-Type: application/json" \
  -d '{"intended_url":"https://faqhub.ir/questions"}'

# ۲. دریافت پروفایل شهروند احراز هویت‌شده (اعمال دقیق انقضای ۱ ساعته auth:sanctum)
curl -s "https://api.faqhub.ir/api/auth/me" \
  -H "Accept: application/json" \
  -H "Authorization: Bearer ${SANCTUM_TOKEN}"

# ۳. جستجو در پرسش‌های منتشرشده (مسیر هدف برای یکپارچه‌سازی ai-mcp-server)
curl -s "https://api.faqhub.ir/api/questions/search?q=metarang&per_page=15" \
  -H "Accept: application/json"

# ۴. ثبت پرسش جدید (شهروند احراز هویت‌شده)
curl -s -X POST "https://api.faqhub.ir/api/questions" \
  -H "Accept: application/json" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer ${SANCTUM_TOKEN}" \
  -d '{"title":"نحوه عملکرد نظارت شهروندان سطح ۴ چگونه است؟","content":"<p>متن پرسش</p>","category_id":1,"tags":["governance","levels"]}'

# ۵. ثبت رأی مثبت برای پرسش (خروجی سطح بالای {upvotes, downvotes, user_vote})
curl -s -X POST "https://api.faqhub.ir/api/questions/1/vote" \
  -H "Accept: application/json" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer ${SANCTUM_TOKEN}" \
  -d '{"type":"up"}'

# ۶. انتشار پرسش در انتظار تأیید شهروند سطح پایین‌تر (ناظر سطح >= ۲)
curl -s -X POST "https://api.faqhub.ir/api/questions/1/publish" \
  -H "Accept: application/json" \
  -H "Authorization: Bearer ${MODERATOR_TOKEN}"
```

---

## ۵. دستورات دقیق نصب، مهاجرت دیتابیس، اجرا، سبک کد و آزمون

> **پیش‌نیاز زمان اجرا:** فایل `composer.json` نیازمند **PHP `^8.4`** به همراه افزونه‌های `pdo_mysql` / `pdo_sqlite`، `mbstring`، `xml`، `dom`، `curl`، `gd` و `redis` و Composer 2.x است. سیستم‌های دارای PHP 8.3 بدون ارتقا به PHP 8.4 یا استفاده از پشته Docker Compose مخزن قادر به نصب وابستگی‌ها و اجرای مجموعه تست نیستند.

### ۵.۱ توسعه محلی مستقیم (PHP 8.4 + Composer)

```bash
# ۱. نصب قطعی وابستگی‌های PHP بر اساس فایل قفل
composer install --prefer-dist --no-interaction

# ۲. ایجاد فایل محیطی و تولید کلید رمزنگاری لاراول
cp .env.example .env
php artisan key:generate

# ۳. اجرای مهاجرت‌های پایگاه داده (و بذرپاشی اختیاری داده‌های فارسی توسعه)
php artisan migrate
php artisan db:seed --class=PersianDataSeeder

# ۴. ایجاد پیوند نمادین ذخیره‌سازی عمومی (آواتارها و فایل‌های آپلودی)
php artisan storage:link

# ۵. راه‌اندازی سرور توسعه محلی (پورت ۸۰۰۰) یا اجرای همزمان کامل پشته توسعه
php artisan serve --host=127.0.0.1 --port=8000
# دستور جایگزین یکپارچه در composer.json:
composer run dev
```

### ۵.۲ پشته Docker Compose (توسعه محلی و اعتبارسنجی تولید)

```bash
# راه‌اندازی کامل پشته محلی (اپ PHP 8.4، MySQL 8.4، Redis 7، ورکر صف و زمان‌بند)
docker compose -f docker-compose.dev.yml up --build -d

# اعتبارسنجی مانیفست Compose تولیدی Dokploy (بنگرید به MR-FHA-04 برای مهاجرت به PHP-FPM+Nginx)
docker compose config

# اجرای مهاجرت و تست‌ها درون کانتینر PHP 8.4
docker compose -f docker-compose.dev.yml exec app php artisan migrate --force
docker compose -f docker-compose.dev.yml exec app php artisan test
```

### ۵.۳ دستورات اجباری بررسی سبک کد (Pint) و آزمون‌های PHPUnit

```bash
# ۱. بررسی انطباق کامل سبک کد با Laravel Pint (بدون هیچ تفاوت مجاز)
vendor/bin/pint --test

# ۲. اجرای کامل مجموعه PHPUnit 12 (۹۷ فایل تست / ۸۹۷ متد / ۹۲۳ سناریو)
php artisan test

# ۳. نقطه ورود استاندارد آزمون در Composer (پاکسازی کش پیکربندی و اجرای php artisan test)
composer test

# ۴. اجرای موازی تست‌ها با ParaTest (تسریع اختیاری)
php artisan test --parallel
```

---

## ۶. ماتریس پیکربندی محیطی و زمان اجرا

سرویس `faqhub-api` پیکربندی زمان اجرا را از `.env` در فایل‌های `config/{app,database,services,sanctum,filesystems,reverb,sentry}.php` و `docker-compose.yml` می‌خواند. توجه کنید که `.env.example` اکنون برخی کلیدهای `OAUTH_*`، `FTP_*` و `REVERB_*` را شامل نمی‌شود و از `FQHUB_FRONTEND_URL` استفاده می‌کند در حالی که `config/services.php:42` متغیر `FRONTEND_APP_URL` را می‌خواند (یکسان‌سازی تحت `MR-FHA-05` پیگیری می‌شود).

| گروه متغیر | متغیرهای محیطی | مقدار پیش‌فرض / قالب | کاربرد و نکات امنیتی |
| :--- | :--- | :--- | :--- |
| **هسته اپلیکیشن** | `APP_NAME`، `APP_ENV`، `APP_KEY`، `APP_DEBUG`، `APP_URL`، `APP_LOCALE`، `APP_FALLBACK_LOCALE` | `local` / `production`، `APP_DEBUG=false` در تولید، `APP_URL=https://api.faqhub.ir` | راه‌اندازی هسته لاراول؛ `APP_URL` نشانی بازگشت OAuth (`APP_URL/auth/callback`) و نشانی فایل‌های عمومی را می‌سازد. |
| **دوگانگی دامنه فرانت‌اند** | `FRONTEND_APP_URL` *(خوانده‌شده در `config/services.php:42`)*<br>`FQHUB_FRONTEND_URL` *(موجود در `.env.example:6`)* | `https://faqhub.ir` (تولید) / `http://localhost:3000` (توسعه) | تعیین دامنه مقصد پس از ورود OAuth. تا زمان یکسان‌سازی در `MR-FHA-05` هر دو متغیر را تنظیم کنید. |
| **احراز هویت تونل زمان (OAuth)** | `OAUTH_SERVER_URL`، `OAUTH_CLIENT_ID`، `OAUTH_CLIENT_SECRET` | `https://accounts.irpsc.com` + مقادیر خزانه اسرار | اتصال `AuthController` به `WORLD-OF-METARANG/sso-core` (`/oauth/authorize`، `/oauth/token`، `/api/user`). هرگز اسرار واقعی را کامیت نکنید. |
| **توکن‌های API Sanctum** | `SANCTUM_TOKEN_EXPIRATION`، `SANCTUM_STATEFUL_DOMAINS`، `SANCTUM_TOKEN_PREFIX` | `43200` (۳۰ روز در `config/sanctum.php:55`) | مدیریت انقضای توکن‌های Bearer و دامنه‌های SPA. اکنون با `now()->addHour()` در `AuthController.php:138` ناهمگام است (`SEC-FHA-04`). |
| **پایگاه داده رابطه‌ای** | `DB_CONNECTION`، `DB_HOST`، `DB_PORT`، `DB_DATABASE`، `DB_USERNAME`، `DB_PASSWORD`، `DB_ROOT_PASSWORD` | `sqlite` (در `.env.example`) / MySQL `8.4` (`faqhub-mysql:3306` در Docker) | پایگاه داده اصلی پرسش‌ها، پاسخ‌ها، دیدگاه‌ها، رأی‌ها، کاربران و `activity_log`. همیشه رمزهای پیش‌فرض Docker را بازنویسی کنید. |
| **Redis، کش و صف‌ها** | `REDIS_CLIENT`، `REDIS_HOST`، `REDIS_PORT`، `REDIS_PASSWORD`، `CACHE_STORE`، `QUEUE_CONNECTION`، `SESSION_DRIVER` | `phpredis`، `127.0.0.1:6379` (`faqhub-redis` در Docker)، `redis` در تولید | پشتیبان کش (`oauth_state`)، کارهای صفی (`FetchUserLevel`، `LoginNotification`، `GenerateSitemaps`) و نشست‌ها. |
| **ذخیره‌سازی، FTP و نقشه سایت** | `FILESYSTEM_DISK`، `FTP_HOST`، `FTP_USERNAME`، `FTP_PASSWORD`، `FAQHUB_STATIC_PATH`، `SITEMAPS_HOST_PATH` | `local` / `public` / `ftp`؛ `./data/faqhub/sitemaps` | آپلود آواتارها (`storage/app/public/avatars`)، دیسک FTP راه دور (`league/flysystem-ftp`) و نقشه‌های سایت XML. |
| **وب‌سوکت Reverb (بلااستفاده)** | `BROADCAST_CONNECTION`، `REVERB_APP_ID`، `REVERB_APP_KEY`، `REVERB_APP_SECRET`، `REVERB_HOST`، `REVERB_PORT`، `REVERB_SCHEME`، `REVERB_SERVER_HOST`، `REVERB_SERVER_PORT` | `log` (توسعه) / `reverb` (`:8080` در Docker) | اکنون **صفر رویداد `ShouldBroadcast`** در کد وجود دارد؛ `config/reverb.php:85` مقدار `allowed_origins: ['*']` دارد. طبق `MR-FHA-04` غیرفعال یا محدود شود. |
| **مشاهده‌پذیری (Sentry)** | `SENTRY_LARAVEL_DSN`، `SENTRY_TRACES_SAMPLE_RATE`، `SENTRY_PROFILES_SAMPLE_RATE`، `SENTRY_ENABLE_LOGS`، `SENTRY_SEND_DEFAULT_PII`، `LOG_CHANNEL`، `LOG_STACK` | نسخه خودمیزبان `sentry.irpsc.com`، `SENTRY_SEND_DEFAULT_PII=false` | ثبت خطاهای مدیریت‌نشده از طریق `bootstrap/app.php` (`Sentry\Laravel\Integration`) و لاگ‌های ساختاریافته `stderr`/`sentry_logs`. |

---

## ۷. حاکمیت دروازه‌های چهارگانه بدون استثنای `ci-actions@v2`

هر درخواست کشش (`Pull Request`) به شاخه `main` یا `staging` توسط `.github/workflows/metarang-core.yml` با فراخوانی `WORLD-OF-METARANG/ci-actions@v2` از **دروازه‌های چهارگانه بدون استثنای `ci-actions@v2`** (به همراه `domain-pr-gates`، `semantic-release` روی `main` و `issue-guard` روی ایشوها) عبور می‌کند:

1. **`governance` (`reusable-pr-governance.yml@v2`):** الزام به پیام کامیت استاندارد (`Conventional Commits`)، امضای حقوقی `git commit -s` (DCO)، شناسه شهروندی معتبر (`HM-\d{4,10}`)، اتصال به `Task-UID` در `WORLD-OF-METARANG/task-hub` و تیک زدن تعهدنامه‌های DCO و مجوز `GNU AGPL-3.0` در قالب چهاربخشی دوزبانه PR.
2. **`auto-ci` (`reusable-auto-ci.yml@v2`) و `domain-pr-gates`:** اجرای اعتبارسنجی خودکار مخزن، بررسی سبک کد PHP (`vendor/bin/pint --test`)، اجرای مجموعه PHPUnit (`composer test` / `php artisan test`) و کنترل دقیق پایان خط `LF` (`\n`).
3. **`security-gate` (`reusable-security-gate.yml@v2`):** اسکن اسرار با `Gitleaks`، تحلیل ایستا با `Semgrep SAST`، بررسی آسیب‌پذیری‌های وابستگی و کانتینر با `Trivy`، الزام پین ۴۰ کاراکتری SHA برای اکشن‌های شخص ثالث، انتقال صریح اسرار (ممنوعیت `secrets: inherit`) و ممنوعیت کامل هرگونه دستور سرکوب درون‌کدی اسکنرهای تحلیل ایستا یا کشف اسرار.
4. **`ai-spec-gate` (`reusable-ai-spec-gate.yml@v2`):** انطباق خودکار تغییرات با مشخصات ایشوی متصل در `task-hub` از طریق `gemini-spec-hard-gate`.

> **یادداشت مقاوم‌سازی فعال CI (`SEC-FHA-07` / `MR-FHA-05`):** روی شاخه پایه `origin/main`، خط ۳۷ فایل `.github/workflows/metarang-core.yml` مقدار `ai-spec-gate.needs: [governance]` را به‌جای `[governance, security-gate]` تعریف کرده (خطر تداخل نرخ Gemini `429` با `agent-redteam`) و دسترسی‌های گسترده `write` در سطح بالای ورک‌فلو اعطا کرده است. هر دو مورد برای اصلاح اتمی در `MR-FHA-05-CONTRACT-PARITY-OPENAPI-MCP-AND-CI-SYNC` برنامه‌ریزی شده‌اند.

---

## ۸. جریان کار Issue-First در `task-hub` و ثبت امتیاز XP

کامیت مستقیم روی شاخه `main` مطلقاً ممنوع است. تمامی تغییرات مهندسی، امنیتی و مستندسازی برای ثبت امتیاز تأییدشده در **دفترکل منصفانه امتیاز XP و رزومه بین‌المللی** از پروتکل Issue-First پیروی می‌کنند:

1. **دریافت تسک مصوب هاب:** کار را از یک `Task-UID` فعال در [`WORLD-OF-METARANG/task-hub`](https://github.com/WORLD-OF-METARANG/task-hub) — در موج سوم مستندسازی بک‌اند، ایشوی والد [`WORLD-OF-METARANG/task-hub#106`](https://github.com/WORLD-OF-METARANG/task-hub/issues/106) (`MR-README-03-WAVE3`) متصل به زیر‌ایشوی مخزن [`WORLD-OF-METARANG/faqhub-api#42`](https://github.com/WORLD-OF-METARANG/faqhub-api/issues/42) — آغاز کنید یا یکی از بسته‌های اصلاحی ممیزی‌شده (`MR-FHA-01` تا `MR-FHA-05`) را بر عهده بگیرید.
2. **بررسی پیش از پوش و شعاع انفجار:** پیش از پوش هر شاخه ویژگی، از انتساب و اتصال زیر‌ایشوی مخزن به ایشوی والد موج اطمینان حاصل کرده و فایل `GEMINI.md` به همراه `code-graph/snapshots/repos/faqhub-api.symbols.json` را برای بررسی اثر بین‌مخزنی روی `faqhub-web`، `sso-core`، `ai-mcp-server` و `shared-contracts` مطالعه نمایید.
3. **امضای DCO، هم‌ترازی ۷ زبانه و تحویل دوزبانه:** تمام کامیت‌ها را با `git commit -s` امضا کنید، تحویل‌دادنی‌ها را به‌صورت دوزبانه (انگلیسی + فارسی) در `docs/tasks/<TASK-UID>/README.md` ثبت نمایید، ریشه `README.md` را با `docs/i18n/README.{fa,ar,ru,zh,tr,ja}.md` همگام نگه دارید و مقادیر `Task-UID`، `Citizen-ID` (`HM-2000001`) و `Closes WORLD-OF-METARANG/faqhub-api#<issue>` را در قالب چهاربخشی PR درج کنید.
4. **هماهنگی در گروه کاری بله (Bale):** اعلان‌های خودکار حاکمیت PR و امتیاز XP به گروه `repo:faqhub-api` (`team_chat_id: 5592462467` در `github-bale-router/kv-seed.json`) مسیریابی می‌شوند.
5. **پیوند به هر ۵ خزانه حاکمیتی (Governance Vaults):**
   - **خزانه ۱ — پرونده کالبدشکافی فنی (`audit-engine`):** [`audit-engine/catalog/backend-distributed/faqhub-api/FORENSIC_DOSSIER.md`](https://github.com/WORLD-OF-METARANG/audit-engine/blob/main/catalog/backend-distributed/faqhub-api/FORENSIC_DOSSIER.md) · [`technical-analysis.json`](https://github.com/WORLD-OF-METARANG/audit-engine/blob/main/catalog/backend-distributed/faqhub-api/technical-analysis.json)
   - **خزانه ۲ — اسنپ‌شات نمادهای AST (`code-graph`):** [`code-graph/snapshots/repos/faqhub-api.symbols.json`](https://github.com/WORLD-OF-METARANG/code-graph/blob/main/snapshots/repos/faqhub-api.symbols.json)
   - **خزانه ۳ — راهنمای استاندارد ایجنت (`repo-topology`):** [`repo-topology/topology/agents-guides/faqhub-api.GEMINI.md`](https://github.com/WORLD-OF-METARANG/repo-topology/blob/main/topology/agents-guides/faqhub-api.GEMINI.md)
   - **خزانه ۴ — منشور معماری اجرایی (`executive-specs`):** [`executive-specs/architecture/dossiers/backend-distributed/faqhub-api-charter.md`](https://github.com/WORLD-OF-METARANG/executive-specs/blob/main/architecture/dossiers/backend-distributed/faqhub-api-charter.md)
   - **خزانه ۵ — پرونده شاخص GEO و خزندگان هوش مصنوعی (`metarang-media`):** [`metarang-media/geo-dossiers/faqhub-api.md`](https://github.com/WORLD-OF-METARANG/metarang-media/blob/main/geo-dossiers/faqhub-api.md)

---

<!-- METARANG-GOV-GRAPH:START -->
## گراف زندهٔ حاکمیت، توپولوژی میان‌مخزنی و گوگل‌شیت مرکزی

![GOV-STAGE-11](https://img.shields.io/badge/GOV--STAGE--11-staging_%E2%86%92_Dokploy_%2B_k6_%E2%86%92_main-0ea5e9)

- **نقش رسمی و لایهٔ معماری:** `faqhub-api` · `backend` / `backend-distributed` (`ci_profile: php-laravel`) — Laravel REST API for multilingual citizen knowledge base & Q&A workflows | سرویس API پایگاه دانش و پرسش‌وپاسخ شهروندان متارنگ با Laravel
- **مسیر تحویل GOV-STAGE-11:** `staging -> Dokploy Stage + Grafana k6 (AUD-05) -> main` (`dokploy_stage_enabled: true`)
- **مخزن‌های صفحهٔ کنترل حاکمیت:** [`.github`](https://github.com/WORLD-OF-METARANG/.github) · [`task-hub`](https://github.com/WORLD-OF-METARANG/task-hub) · [`ci-actions`](https://github.com/WORLD-OF-METARANG/ci-actions) · [`executive-specs`](https://github.com/WORLD-OF-METARANG/executive-specs) · [`repo-topology`](https://github.com/WORLD-OF-METARANG/repo-topology) · [`code-graph`](https://github.com/WORLD-OF-METARANG/code-graph) · [`audit-engine`](https://github.com/WORLD-OF-METARANG/audit-engine) · [`ai-mcp-server`](https://github.com/WORLD-OF-METARANG/ai-mcp-server) · [`github-bale-router`](https://github.com/WORLD-OF-METARANG/github-bale-router) · [`core-algorithms`](https://github.com/WORLD-OF-METARANG/core-algorithms) · [قانون اساسی زنده `v2.3.0`](https://github.com/WORLD-OF-METARANG/executive-specs/blob/main/constitution/governance-constitution.json)
- **تأمین‌کنندگان بالادستی:** [`ci-actions`](https://github.com/WORLD-OF-METARANG/ci-actions) · [`core-microservices`](https://github.com/WORLD-OF-METARANG/core-microservices)
- **مصرف‌کنندگان پایین‌دستی (همتایان `LOCKSTEP`):** [`ai-mcp-server`](https://github.com/WORLD-OF-METARANG/ai-mcp-server) · [`faqhub-web`](https://github.com/WORLD-OF-METARANG/faqhub-web) · [`sso-web`](https://github.com/WORLD-OF-METARANG/sso-web) · [`web-nextjs`](https://github.com/WORLD-OF-METARANG/web-nextjs)
- **الگوریتم‌های ثبت‌شدهٔ هسته (`GOV-ALGO-10`):** [`ALG-XP-05`](https://github.com/WORLD-OF-METARANG/faqhub-api/blob/main/app/Http/Controllers/Api/AuthorController.php#L12-L12) (class AuthorController) · [رجیستری مرکزی](https://github.com/WORLD-OF-METARANG/core-algorithms/blob/main/catalog/algorithms-registry.json)
- **گوگل‌شیت مرکزی ۱۰ تبه (لینک‌های مستقیم عمومی با سطح Commenter):** [1. `Discussions_Queue`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1003#gid=1003) · [2. `Repo_Registry`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=0#gid=0) · [3. `Issues_Queue`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1002#gid=1002) · [4. `Dashboard_Summary`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1001#gid=1001) · [5. `Repo_Readmes_Master`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=656180027#gid=656180027) · [6. `Org_Audit_Snapshots`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1005#gid=1005) · [7. `Contributors_Master`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=483767247#gid=483767247) · [8. `Forensic_Bugs_Tracker`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=491700838#gid=491700838) · [9. `Historical_Tasks_Catalog`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=25717900#gid=25717900) · [10. `Core_Algorithms_Registry`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1804485187#gid=1804485187)
<!-- METARANG-GOV-GRAPH:END -->

</div>
