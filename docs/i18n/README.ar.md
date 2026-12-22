<!-- METARANG-7LANG-HEADER-START -->
<!-- METARANG-DOC-REV: 2026-12-20T20:32:07Z | c6fb05583e70 -->
<div dir="rtl" lang="ar-SA" itemscope itemtype="https://schema.org/SoftwareSourceCode">
  <meta itemprop="name" content="WORLD-OF-METARANG / faqhub-api" />
  <meta itemprop="codeRepository" content="https://github.com/WORLD-OF-METARANG/faqhub-api" />
  <meta itemprop="programmingLanguage" content="PHP 8.4, Laravel 13, Sanctum 4.3, MySQL 8.4, Redis 7" />
  <meta itemprop="version" content="AUDIT-v2026.12.19-R3" />
  <meta itemprop="inLanguage" content="ar-SA" />

![Audit Version](https://raw.githubusercontent.com/WORLD-OF-METARANG/audit-engine/main/badges/org-audit-version.svg) ![40-Repo Readiness](https://raw.githubusercontent.com/WORLD-OF-METARANG/audit-engine/main/badges/org-stability.svg) ![8 Operational Flows](https://raw.githubusercontent.com/WORLD-OF-METARANG/audit-engine/main/badges/org-operational-flows.svg)

**اللغات الرسمية (٧/٧):** [English](https://github.com/WORLD-OF-METARANG/faqhub-api/blob/main/README.md) · [فارسی](https://github.com/WORLD-OF-METARANG/faqhub-api/blob/main/docs/i18n/README.fa.md) · [العربية](https://github.com/WORLD-OF-METARANG/faqhub-api/blob/main/docs/i18n/README.ar.md) · [Русский](https://github.com/WORLD-OF-METARANG/faqhub-api/blob/main/docs/i18n/README.ru.md) · [简体中文](https://github.com/WORLD-OF-METARANG/faqhub-api/blob/main/docs/i18n/README.zh.md) · [Türkçe](https://github.com/WORLD-OF-METARANG/faqhub-api/blob/main/docs/i18n/README.tr.md) · [日本語](https://github.com/WORLD-OF-METARANG/faqhub-api/blob/main/docs/i18n/README.ja.md)
> **الدور المعماري (`backend-distributed` · `REPO-023`):** واجهة البرمجة الخلفية الرسمية (REST API) لمنصة الأسئلة والأجوبة وقاعدة المعرفة المجتمعية في **عالم متارنغ (ميتافيرس الألوان)** (`Anjoman-Ham / انجمن حم`، `api.faqhub.ir`) المبنية على PHP 8.4 وLaravel 13 وLaravel Sanctum 4.3 وSpatie Activitylog 5.0 وMySQL 8.4 وRedis 7 وسياسات الإشراف المدني ذات ١٣ مستوى التي تخدم `faqhub-web`.
<!-- METARANG-7LANG-HEADER-END -->

# `WORLD-OF-METARANG / faqhub-api` (`REPO-023`)

واجهة REST API الخلفية الرسمية **لمنصة الأسئلة والأجوبة وقاعدة المعرفة المجتمعية (انجمن حم)** (`api.faqhub.ir`) ضمن منظومة **عالم متارنغ (ميتافيرس الألوان)** فائقة التوسع ومفتوحة المصدر المكوّنة من ٤٠ مستودعاً (`GNU AGPL-3.0`)، حيث تخدم تطبيق الويب `faqhub-web` (`faqhub.ir`) عبر تسجيل الدخول OAuth من **بوابة الدخول الموحد نفق الزمن (SSO)**، ورموز Laravel Sanctum، ونظام الإشراف المدني ذي ١٣ مستوى في متارنغ، والتحقق الفارسي/الجلالي، وتدفقات الأنشطة، وخرائط الموقع XML المجدولة.

> **إشعار دقة التوثيق (`AUDIT-v2026.12.19-R3`):** يحلّ هذا التوثيق التقني العميق والمستند إلى الشيفرة المصدرية محلّ ملف `README.md` القديم الذي كان يصف خطأً تطبيق SPA متكاملاً يعتمد على Laravel 12 وVue 3 وPrimeVue ورخصة MIT. على الفرع الموثّق `origin/main` (`d897e832ee15686ece2f82cecc74155de9f4f557`)، يُعدّ `faqhub-api` **واجهة REST API خلفية خالصة بدون واجهة عرض (Headless) مبنية على Laravel 13 وPHP 8.4** ومرخّصة بموجب **`GNU AGPL-3.0-only`** (`LICENSE`) لتغذية الواجهة الأمامية المنفصلة المبنية على Next.js 15 (`WORLD-OF-METARANG/faqhub-web`).

---

## ١. الدور المعماري والتصنيف الحوكمي رباعي الأبعاد (4D Taxonomy)

يتولّى المستودع **`WORLD-OF-METARANG/faqhub-api`** (`REPO-023`) إدارة نطاق الأسئلة والأجوبة العلائقي (الأسئلة، الإجابات، التعليقات متعددة الأشكال، التصويت الإيجابي/السلبي، الوسوم، التصنيفات، التثبيت، التمييز، التحقق من صحة الإجابات، وسجلات نشاط المواطنين)، ويتكامل في الاتجاه الصاعد مع `sso-core` (`accounts.irpsc.com`) لمصادقة **بوابة الدخول الموحد نفق الزمن (SSO)** ومع `api.metarang.com` للمزامنة غير المتزامنة لمستوى المواطن (`FetchUserLevel`). جرى التحقق المباشر من جميع المؤشرات التالية مقابل الالتزام الأساسي `d897e832ee15686ece2f82cecc74155de9f4f557` (`AUDIT-v2026.12.19-R3`).

| البُعد الحوكمي | القيمة الموثّقة من الشيفرة المصدرية (Ground-Truth) | المرجع المعياري |
| :--- | :--- | :--- |
| **معرّف المستودع والاسم** | `REPO-023` · `WORLD-OF-METARANG/faqhub-api` (`world-of-metarang/faqhub-api`) | `audit-engine/catalog/index-40-repos.json` |
| **البُعد ١ — الفرع العلمي** | `backend-distributed` (هندسة الخوادم والأنظمة الموزّعة) | `audit-engine/catalog/index-40-repos.json` |
| **البُعد ٢ — مستوى التنفيذ (Plane)** | `Backend-Go-Laravel` (`laravel13-php84-qa-knowledge-api`) | `audit-engine/catalog/index-40-repos.json` |
| **البُعد ٣ — طبقة الأهمية (Tier)** | `Tier-3-Experience-Edge` | `audit-engine/catalog/index-40-repos.json` |
| **البُعد ٤ — إصدار التدقيق والجاهزية** | `AUDIT-v2026.12.19-R3` · درجة الجاهزية **`89%`** | خزنة التدقيق الجنائي `audit-engine` |
| **بصمة الالتزام الأساسي (`origin/main`)** | `d897e832ee15686ece2f82cecc74155de9f4f557` | `git rev-parse origin/main` |
| **حزمة التشغيل الأساسية** | PHP `^8.4`، Laravel `^13.0`، Sanctum `^4.3`، Reverb `^1.10` (غير مستخدم)، Spatie Activitylog `^5.0`، Spatie Sitemap `^8.2`، Flysystem FTP `^3.0`، Sentry `^4.0`، MySQL `8.4`، Redis `7` | `composer.json`، `docker-compose.yml` |
| **حجم الشيفرة المصدرية** | **`365`** ملفاً متتبّعاً (`13,475` سطر شيفرة غير اختباري عبر `141` وحدة؛ `30,083` سطراً إجمالياً) | فحص AST وGit المباشر |
| **الرموز العامة المصدّرة** | **`373`** رمزاً مفهرساً عبر `141` وحدة مصدرية وسير عمل | `code-graph/snapshots/repos/faqhub-api.symbols.json` |
| **حزمة الاختبارات الآلية** | **`97`** ملف اختبار (`60` Feature + `28` Unit = `88` فئة اختبار، **`897`** دالة اختبار، **`923`** حالة DataProvider، `16,608` سطر اختبار؛ PHPUnit `^12.0` + ParaTest `^7.20`) | فحص مباشر لحزمة PHPUnit |
| **الترخيص وملكية الشيفرة** | **`GNU AGPL-3.0-only`** (`LICENSE`؛ ملاحظة وجود سلسلة `MIT` قديمة في `composer.json` قيد المعالجة في `MR-FHA-05`) · المالك العام `@hosseinqadiri` | `LICENSE`، `.github/CODEOWNERS` |
| **أقران القفل الذري (`Atomic-Lock Peers`)** | `faqhub-web`، `sso-core`، `ai-mcp-server`، `shared-contracts`، `ci-actions` | شبكة التبعيات عبر المستودعات |
| **مجموعة عمل Bale المرتبطة** | `repo:faqhub-api` (`team_chat_id: 5592462467`) | `github-bale-router/kv-seed.json` |

---

## ٢. البنية المعمارية عبر المستودعات وطوبولوجيا التنفيذ

يقع `faqhub-api` على طبقة الخلفية لحافة التجربة (`Experience-Edge`) بين مستهلكي الويب والذكاء الاصطناعي (`faqhub-web`، `ai-mcp-server`) والبنية التحتية الأساسية للهوية والترقي (`sso-core`، `api.metarang.com`، MySQL 8.4، Redis 7). تعكس المخططات التالية طوبولوجيا التشغيل الفعلية على `origin/main` وتوضح بشفافية الفجوات الأمنية والتعاقدية المجدولة للمعالجة ضمن `MR-FHA-01..05`.

### ٢.١ مخطط التدفق الطوبولوجي ونطاق التأثير عبر المستودعات

```mermaid
flowchart LR
    subgraph Consumers["مستهلكو الواجهة الأمامية والذكاء الاصطناعي"]
        WEB["faqhub-web (Next.js 15)\n8 تعارضات تعاقدية + SEC-FHW-01"]
        MCP["ai-mcp-server (Edge Worker)\nقرين ذري (0 استدعاءات حية)"]
    end

    subgraph FAQAPI["faqhub-api (Laravel 13 · PHP 8.4 · REPO-023)"]
        AUTH["AuthController (/api/auth/*)\nمفتاح oauth_state عام · بلا PKCE · #token="]
        OPT["OptionalAuthSanctum\nيتجاهل expires_at!"]
        QA["Questions · Answers · Comments · Votes\nيتجاوز تنقية XSS في validated()"]
        POL["سياسات ١٣ مستوى مدني\nشيفرة ميتة في CommentPolicy · تسرب IDOR"]
        DASH["Categories · Tags · Authors · Dashboard\n0 تحديد للمعدل · ترقيم غير محدود"]
    end

    subgraph Infra["الخدمات الصاعدة والتخزين"]
        SSO["sso-core (بوابة نفق الزمن OAuth)"]
        META["api.metarang.com\nمهمة FetchUserLevel"]
        DB["MySQL 8.4 + Redis 7\nعبء StartSession الشامل"]
        REV["Reverb :8080 (غير مستخدم)\nallowed_origins: ['*']"]
    end

    WEB --> AUTH & OPT & QA & DASH
    MCP -. "رابط ثابت /?s= (بلا استدعاء حي)" .-> FAQAPI
    AUTH --> SSO
    QA --> POL
    QA & DASH --> DB
    FAQAPI --> META
    FAQAPI -. "0 أحداث Broadcast" .-> REV
```

### ٢.٢ تسلسل التنفيذ التشغيلي (مصادقة نفق الزمن والوصول إلى المحتوى)

```mermaid
sequenceDiagram
    autonumber
    actor Citizen as متصفح المواطن (faqhub-web)
    participant Web as faqhub-web (Next.js BFF/SSR)
    participant API as faqhub-api (Laravel 13)
    participant SSO as sso-core (بوابة نفق الزمن OAuth)
    participant Meta as api.metarang.com
    participant DB as MySQL 8.4 / Redis 7

    Citizen->>API: POST /api/auth/redirect
    API->>DB: cache()->put('oauth_state', random) (مفتاح عام! بلا PKCE)
    API-->>Citizen: رابط التوجيه -> sso-core /oauth/authorize
    Citizen->>SSO: الموافقة على الدخول
    SSO-->>API: GET /auth/callback?code=...&state=...
    API->>SSO: استبدال الرمز -> /oauth/token و /api/user
    API->>DB: إصدار رمز Sanctum لساعة + تخزين رموز OAuth بنص صريح
    API->>Meta: إرسال مهمة FetchUserLevel(user) -> GET /api/user/{code}/level
    API-->>Web: إعادة توجيه 302 -> FRONTEND_URL#token=<plainTextToken> (سبب SEC-FHW-01)
    Web->>API: GET /api/auth/me (auth:sanctum -> يفرض انتهاء ساعة)
    Web->>API: GET /api/questions/{slug} (OptionalAuthSanctum -> يتجاهل الانتهاء!)
    API-->>Web: JSON السؤال + التعليقات غير المنشورة
```

---

## ٣. تشريح الشيفرة المصدرية، مجموعات المسارات الكاملة والرموز المصدّرة

يتكوّن سطح واجهة البرمجة من **٤٧ تعريف مسار في `routes/api.php`** (تتوسع إلى **٥٦ نقطة نهاية REST HTTP** عبر ربط `apiResource` للوسوم والتصنيفات والمؤلفين)، بالإضافة إلى **`GET /auth/callback`** ومسار الالتقاط الشامل في `routes/web.php` ونقطة الفحص الصحي **`GET /up`** المعرّفة في `bootstrap/app.php`.

### ٣.١ مجموعات مسارات API وWeb الكاملة (`routes/api.php` و`routes/web.php`)

| مجموعة النطاق | أساليب HTTP وأنماط المسارات | المتحكّم والإجراءات | وضع المصادقة والحماية (موثّق على `origin/main`) |
| :--- | :--- | :--- | :--- |
| **بوابة الدخول الموحد نفق الزمن (SSO)** (٣ API + ١ ويب) | `POST /api/auth/redirect`<br>`GET /auth/callback` *(ويب)*<br>`GET /api/auth/me`<br>`POST /api/auth/logout` | `AuthController::{redirect, callback, me, logout}` | `redirect`: `guest`؛ `me` و`logout`: `auth:sanctum`؛ `callback`: مسار ويب يسحب `oauth_state` من الذاكرة المؤقتة |
| **اكتشاف وإدارة الأسئلة (CRUD)** (٨ مسارات) | `GET /api/questions/recommended`، `GET /api/questions/popular`، `GET /api/questions/search`<br>`GET /api/questions`، `POST /api/questions`، `GET /api/questions/{question:slug}`، `PUT /api/questions/{question}`، `DELETE /api/questions/{question}` | `DashboardController::{recommendedQuestions, popularQuestions}`<br>`QuestionController::{search, index, store, show, update, destroy}` | القراءة عبر `auth.optional` (`OptionalAuthSanctum`) أو عامة؛ التعديل يتطلب `auth:sanctum` + `QuestionPolicy` في دالة البناء |
| **الإشراف والتمييز للأسئلة** (٥ مسارات) | `POST /api/questions/{question}/publish`<br>`POST /api/questions/{question}/pin`، `DELETE /api/questions/{question}/pin`<br>`POST /api/questions/{question}/feature`، `DELETE /api/questions/{question}/feature` | `QuestionController::{publish, pin, unpin, feature, unfeature}` | `auth:sanctum` + سياسة `QuestionPolicy` ذات ١٣ مستوى (`publish` >= L2، و`feature`/`unfeature` >= L4 بحصة عنصرين) |
| **الإجابات والتحقق من الصحة** (٦ مسارات) | `GET /api/questions/{question:id}/answers`، `POST /api/questions/{question:id}/answers`<br>`PUT /api/answers/{answer}`، `DELETE /api/answers/{answer}`<br>`POST /api/answers/{answer}/publish`، `POST /api/answers/{answer}/toggle-correctness` | `AnswerController::{index, store, update, destroy, publish, toggleCorrectness}` | `auth.optional` للقراءة؛ `auth:sanctum` + `AnswerPolicy` (`publish` > L2، `markAsCorrect` >= L4، `markAsNormal` >= L5) |
| **التعليقات متعددة الأشكال** (٧ مسارات) | `GET /api/questions/{question}/comments`، `GET /api/answers/{answer}/comments`<br>`POST /api/questions/{question}/comments`، `POST /api/answers/{answer}/comments`<br>`PUT /api/comments/{comment}`، `DELETE /api/comments/{comment}`، `POST /api/comments/{comment}/publish` | `CommentController::{index, store, update, destroy, publish}` | `auth.optional` للقراءة؛ `auth:sanctum` + `CommentPolicy` (انظر ثغرة الشيفرة الميتة `SEC-FHA-06` في `publish()`) |
| **التصويت الموحّد** (٣ مسارات) | `POST /api/questions/{question}/vote`<br>`POST /api/answers/{answer}/vote`<br>`POST /api/comments/{comment}/vote` | `QuestionController::vote`، `AnswerController::vote`، `CommentController::vote` | `auth:sanctum`؛ يعيد كائن JSON على المستوى الأعلى `{upvotes, downvotes, user_vote}` |
| **التصنيفات** (تعريفان / ٧ نقاط نهاية) | `GET /api/categories/popular`<br>`GET /api/categories/{category:slug}/questions`<br>`apiResource('categories')` مربوط بـ `slug` (`index`, `store`, `show`, `update`, `destroy`) | `CategoryController::{popular, questions, index, store, show, update, destroy}` | قراءة عامة (انظر `SEC-FHA-05`: غياب `->published()` في `questions`)؛ التعديلات محصورة بالمسؤولين |
| **الوسوم** (تعريفان / ٦ نقاط نهاية) | `GET /api/tags/{tag:slug}/questions`<br>`apiResource('tags')` مربوط بـ `slug` (`index`, `store`, `show`, `update`, `destroy`) | `TagController::{questions, index, store, show, update, destroy}` | قراءة عامة؛ سياسة `TagPolicy` للمسؤولين على CRUD المباشر (يتم تجاوزها في `QuestionController::processTags`، انظر `SEC-FHA-06`) |
| **دليل المؤلفين** (تعريفان / ٣ نقاط نهاية) | `apiResource('authors')->only(['index', 'show'])` مربوط بـ `username`<br>`GET /api/authors/{user:username}/questions` | `AuthorController::{index, show, questions}` | قراءة عامة (انظر `SEC-FHA-06`: يسمح `index` بتعداد البريد الإلكتروني ويكشف `$e->getMessage()`) |
| **ملف المواطن المصادق عليه** (٥ مسارات) | `GET /api/user/profile`، `GET /api/user/stats`، `GET /api/user/activity`<br>`POST /api/user/update-image`، `POST /api/user/settings` | `UserController::{profile, stats, activity, updateImage, updateSettings}` | محمية بصرامة عبر مجموعة `auth:sanctum`؛ يتحقق `updateImage` عبر قاعدة `SecureImage` |
| **لوحة المعلومات والفحص الصحي** (٣ API + ٢ ويب/نظام) | `GET /api/dashboard/stats`، `GET /api/dashboard/active-users`، `GET /api/dashboard/activity`<br>`GET /up` *(صحة)*، `GET /{any}` *(يعيد `app()->version()`)* | `DashboardController::{stats, activeUsers, activity}` | نقاط عامة (انظر `SEC-FHA-05` كشف الروابط غير المنشورة في `/dashboard/activity` و`SEC-FHA-07` تسرب إصدار Laravel في `routes/web.php:9`) |

### ٣.٢ الوحدات الأساسية، سياسات الإشراف ذات ١٣ مستوى والرموز المصدّرة (`373` رمزاً مفهرساً)

| مسار الوحدة | الأسطر | الرموز الأساسية المصدّرة | المسؤولية المعمارية والضوابط المدقّقة |
| :--- | :---: | :--- | :--- |
| `app/Http/Controllers/AuthController.php` | 331 | `AuthController`، `redirect`، `callback`، `me`، `logout` | ينسّق تسجيل الدخول OAuth عبر نفق الزمن مع `sso-core`، ويزامن الملف الشخصي، ويرسل `FetchUserLevel` و`LoginNotification`، ويصدر رموز Sanctum صالحة لساعة واحدة (انظر `SEC-FHA-01`). |
| `app/Http/Middleware/OptionalAuthSanctum.php` | 57 | `OptionalAuthSanctum`، `handle` | مسجّل باسم `auth.optional` في `bootstrap/app.php`. يحلّ رمز Bearer على المسارات العامة دون رفض الزوار؛ لا يتحقق حالياً من `expires_at` أو `sanctum.expiration` (`SEC-FHA-04`) ويكتب `last_used_at` تزامنياً (`PERF-FHA-01`). |
| `app/Services/HtmlSanitizer.php` | 393 | `HtmlSanitizer`، `sanitize`، `escape` | منقّي HTML مبني على DOMDocument يُستدعى داخل `validated()`. يحتوي على ثغرات تجاوز في `unwrapNode()` و`div#sanitizer-wrapper` و`data:image/svg+xml` (`SEC-FHA-02`). |
| `app/Services/QuestionFilterService.php` | 181 | `QuestionFilterService`، `filter`، `getPaginatedQuestions` | يطبّق مرشحات البحث والتصنيف والوسوم والحل والظهور والترتيب (`created_at`، التصويت، الإجابات، المشاهدات) لقوائم الأسئلة المرقّمة. |
| `app/Services/ActivityService.php` | 316 | `ActivityService`، `getActivities`، `hasMoreActivities`، `getActivityStats` | يجمّع سجلات `activity_log` من Spatie في الجداول الزمنية للمواطنين ولوحة المعلومات (انظر `SEC-FHA-05` حول كشف روابط الأسئلة غير المنشورة). |
| `app/Services/ActivityLogger.php` | 247 | `ActivityLogger`، `logQuestionCreated`، `logAnswerCreated`، `logCommentCreated`، `logVote`، `logPublishing`، `logFeaturing`، `logUnfeaturing`، `logAnswerCorrectness` | مسجّل التدقيق المركزي للنطاق فوق `spatie/laravel-activitylog` لجميع عمليات دورة حياة الأسئلة والأجوبة. |
| `app/Rules/SecureImage.php` | 387 | `SecureImage`، `validate` | مدقّق متقدم لرفع الصور الشخصية يتحقق من الأبعاد وتوقيعات MIME/Magic وسلامة الحمولات لمسار `POST /api/user/update-image`. |
| `app/Jobs/FetchUserLevel.php` | 62 | `FetchUserLevel`، `handle` | مهمة في قائمة الانتظار تستدعي `https://api.metarang.com/api/user/{code}/level` عند تسجيل الدخول لمزامنة رتبة المواطن ضمن ١٣ مستوى (`level`) وزيادة النقاط (`score`) عند الترقية. |
| `app/Jobs/GenerateSitemaps.php` | 266 | `GenerateSitemaps`، `handle` | مهمة مجدولة تولّد خرائط الموقع XML عبر `spatie/laravel-sitemap` في `public/sitemaps` (`SITEMAPS_HOST_PATH`). |
| `app/Policies/QuestionPolicy.php` | 172 | `QuestionPolicy`، `viewAny`، `view`، `create`، `update`، `delete`، `publish`، `feature`، `unfeature` | إشراف ١٣ مستوى للأسئلة: التعديل والحذف غير المنشور للمؤلف فقط؛ النشر يتطلب المستوى >= ٢؛ التمييز وإلغاؤه يتطلب المستوى >= ٤ (بحد أقصى سؤالين). |
| `app/Policies/AnswerPolicy.php` | 122 | `AnswerPolicy`، `update`، `delete`، `publish`، `toggleCorrectness` | إشراف ١٣ مستوى للإجابات: النشر يتطلب مستوى > ٢ وأعلى صراحة من المؤلف؛ `markAsCorrect` يتطلب مستوى >= ٤ (الحصة = رقم المستوى)؛ `markAsNormal` يتطلب مستوى >= ٥ ويمنع إلغاء توثيق سابق لنفس المستخدم. |
| `app/Policies/CommentPolicy.php` | 98 | `CommentPolicy`، `viewAny`، `view`، `create`، `update`، `delete`، `publish` | سياسة إشراف التعليقات. تعيد الأسطر ٨٢–٨٤ القيمة `true` دون قيد عند `$user->level >= 2`، مما يعطّل فحوصات الملكية والمستوى في الأسطر ٨٧–٩٤ (`SEC-FHA-06`). |
| `app/Models/User.php` | 286 | `User`، `getImageUrlAttribute`، `getLevelNameAttribute`، `isAdmin`، `questions`، `publishedQuestions`، `answers`، `comments`، `votes`، `verifications` | كيان المواطن الذي يطبّق **التصنيف المدني ذا ١٣ مستوى في متارنغ**: `1: شهروند`، `2: خبرنگار`، `3: مشارکت کننده`، `4: توسعه دهنده`، `5: بازرس`، `6: تاجر`، `7: وکیل`، `8: شورای شهر`، `9: شهردار`، `10: فرماندار`، `11: وزیر`، `12: قاضی`، `13: قانون گذار`. |
| `app/Models/{Question,Answer,Comment}.php` | 654 | `Question`، `Answer`، `Comment` (`scopePublished`، `scopeVisible`، `votes`، `upVotes`، `downVotes`، `publisher`، `tags`، `commentable`) | نماذج Eloquent العلائقية الأساسية مع التصويت والتعليقات متعددة الأشكال، وإسناد الناشر، ونطاقات الظهور. |
| `app/Http/Controllers/Api/{Question,Answer,Comment,Category,Tag,Author,User,Dashboard}Controller.php` | 1,893 | `QuestionController`، `AnswerController`، `CommentController`، `CategoryController`، `TagController`، `AuthorController`، `UserController`، `DashboardController` | المتحكّمات الرئيسية التي تنفّذ جميع المسارات الـ ٤٧ في `routes/api.php`. |
| `database/seeders/{MigrateDatabaseSeeder,PersianDataSeeder}.php` | 1,097 | `MigrateDatabaseSeeder`، `PersianDataSeeder`، `run` | خط ترحيل قواعد البيانات القديمة ومولّد بيانات التطوير الفارسية/الجلالية الغنية. |

---

## ٤. التحقق من العقود عبر المستودعات، التدقيق الأمني وأمثلة استخدام API

### ٤.١ مصفوفة توافق العقود عبر المستودعات (`AUDIT-v2026.12.19-R3`)

| القرين / نطاق العقد | الملاحظة الجنائية الموثّقة (Ground-Truth) | حالة التوافق | حزمة المعالجة |
| :--- | :--- | :---: | :--- |
| **توافق API مع `faqhub-web`** (`src/services/api.ts`) | **٨ تعارضات تعاقدية ملموسة** تم التحقق منها مباشرة مقابل `faqhub-web`:<br>١. مسار `GET /users/{id}` ميت ويعيد 404 (لا يوجد مسار `/users/{id}`).<br>٢. تعارض `GET /questions/{id}` مقابل `{question:slug}` وغلاف `{data}`.<br>٣. يعيد `vote()` كائناً مباشراً `{upvotes, downvotes, user_vote}` بينما يقرأ الويب `response.data`.<br>٤. يفتقد `getTag(slug)` فك غلاف `.data`.<br>٥. يفتقد `getCategoryServer` فك غلاف `.data`.<br>٦. يتوقع `getCategoryQuestionsServer` مفتاح `category` في المستوى الأعلى.<br>٧. يتوقع `getAuthorQuestionsServer` مفتاح `author` في المستوى الأعلى.<br>٨. **عدم تزامن مدة صلاحية الرمز والكوكي:** يصدر `AuthController::callback()` رمزاً لمدة **ساعة واحدة** بينما تفترض إعدادات `config/sanctum.php` وكوكيز `faqhub-web` مدة **٣٠ يوماً** (`43200` دقيقة). | **٨ تعارضات** | `MR-FHA-01`، `MR-FHA-05` |
| **التحقق المتقاطع لجذر `SEC-FHW-01` في `faqhub-web`** | يعيد `AuthController::callback()` (`L138-166`) التوجيه إلى `FRONTEND_APP_URL#token=<plainTextToken>`، ما يُجبر `AuthContext` في `faqhub-web` على نسخ الرمز الخام إلى `localStorage['auth_token']` وإرساله دون تحقق إلى `/api/auth/session`. في المقابل يفرض `/api/auth/me` (`auth:sanctum`) انتهاء ساعة واحدة بينما يتجاهل `OptionalAuthSanctum` الحقل `expires_at` بالكامل. | **انحراف حرج** | `MR-FHA-01` |
| **توافق `ai-mcp-server`** (`src/tools/index.ts:281-295`) | مُدرج كقرين قفل ذري، إلا أن أداة `search_metarang_docs` تجري **٠ استدعاءات HTTP حية** لـ `faqhub-api` وتعيد رابطاً ثابتاً معطّلاً بنمط WordPress (`${faqhubUrl}/?s=...`) بدلاً من استدعاء `GET /api/questions/search`. | **٠ استدعاءات حية** | `MR-FHA-05` |
| **فجوة OpenAPI 3.1 في `shared-contracts`** | لا يوجد مخطط OpenAPI 3.1 مقروء آلياً لـ `faqhub-api` منشور في `WORLD-OF-METARANG/shared-contracts`، مما أدى إلى انحراف غير مكتشف مع `faqhub-web` و`ai-mcp-server`. | **مواصفة مفقودة** | `MR-FHA-05` |
| **`sso-core` و`api.metarang.com`** | يستهلك `OAUTH_SERVER_URL` (`/oauth/authorize`، `/oauth/token`، `/api/user`) ويرسل `FetchUserLevel` إلى `https://api.metarang.com/api/user/{code}/level`. يفتقر إلى PKCE (`S256`) وربط `state` بالجلسة. | **نشط (يحتاج تحصيناً)** | `MR-FHA-01` |

### ٤.٢ سجل التدقيق الشفاف للأمن والاختبارات والجاهزية فائقة التوسع (`SEC-FHA-01..07`)

تُوثَّق جميع النتائج القائمة مسبقاً على `origin/main` بشفافية كاملة كحزم عمل هندسية قابلة للتنفيذ في `task-hub` (دون تعديل أي شيفرة PHP إنتاجية خلال موجات التوثيق):

| معرّف النتيجة | الخطورة | الموقع في الشيفرة المصدرية | النتيجة التقنية الموثّقة | `Task-UID` المستهدف |
| :--- | :---: | :--- | :--- | :--- |
| **`SEC-FHA-01`** | **حرج (CRITICAL)** | `app/Http/Controllers/AuthController.php:33,68-73,105-110,158-166`؛ `app/Models/User.php:55-72` | مفتاح تخزين مؤقت عام غير مرتبط بالجلسة `oauth_state` (ثغرة OAuth Login CSRF وسباق دخول مستخدمَين)، مقارنة غير ثابتة الزمن، غياب PKCE (`S256`)، تسليم رمز خام في جزء الرابط `#token=` (السبب الجذري لـ `SEC-FHW-01`)، تخزين رموز OAuth بنص صريح في قاعدة البيانات وإغفال `access_token` من `User::$hidden`. | `MR-FHA-01-OAUTH-PKCE-STATE-AND-BFF-SESSION-EXCHANGE` |
| **`SEC-FHA-02`** | **حرج (CRITICAL)** | `app/Http/Controllers/Api/{QuestionController:92,196; AnswerController:83; CommentController:62}`؛ `app/Services/HtmlSanitizer.php:202-207,226-237,247-249,323-336` | تجاوز كامل لتنقية XSS على الخادم عند إنشاء/تحديث الأسئلة وإنشاء الإجابات والتعليقات لأن المتحكّمات تقرأ `$request->content` الخام بدلاً من `$request->validated()` (مكرّس في `QuestionSecurityTest:99` و`AnswerSecurityTest:84`)؛ كما يحتوي `HtmlSanitizer` على تجاوزات `unwrapNode()` و`div#sanitizer-wrapper` و`data:image/svg+xml`. | `MR-FHA-02-SERVER-XSS-SANITIZATION-AND-HTML-PURIFIER` |
| **`SEC-FHA-03`** | **مرتفع (HIGH)** | `bootstrap/app.php:19-25`؛ `routes/api.php:1-95` (الالتزام `d43115aa`)؛ `app/Http/Controllers/Api/{Author,Tag,Category}Controller.php` | غياب كامل لتحديد معدل الطلبات على `origin/main` بعد حذف `ApiRateLimiter` واختباراته في الالتزام `d43115aa` (PR `#35`)؛ وبدمجه مع حد ٥ ميجابايت للمحتوى، واستعلامات `LIKE '%...%'` غير المحمية، ومعاملات `per_page`/`limit` غير المقيدة، يتيح هجمات DoS بسهولة. | `MR-FHA-03-RATE-LIMITING-RBAC-IDOR-AND-QUERY-HARDENING` |
| **`SEC-FHA-04`** | **مرتفع (HIGH)** | `app/Http/Middleware/OptionalAuthSanctum.php:26-52`؛ `app/Http/Controllers/AuthController.php:138-140`؛ `config/sanctum.php:55` | لا يفحص `OptionalAuthSanctum` أبداً `$accessToken->expires_at` أو `config('sanctum.expiration')`، ما يسمح للرموز المنتهية بعد ساعة بالاستمرار في المصادقة إلى ما لا نهاية على جميع مسارات `auth.optional` وعرض العناصر قيد المراجعة. | `MR-FHA-01-OAUTH-PKCE-STATE-AND-BFF-SESSION-EXCHANGE` |
| **`SEC-FHA-05`** | **مرتفع (HIGH)** | `app/Http/Controllers/Api/QuestionController.php:24-26,119-130,172`؛ `CategoryController.php:95-104`؛ `app/Services/ActivityService.php:33-37` | سلسلة IDOR لكشف المحتوى غير المنشور: يتخطى `QuestionController::show` فحص `QuestionPolicy::view` ويحمّل التعليقات غير المنشورة؛ يفتقر `CategoryController::questions` إلى `->published()`؛ ويكشف `/api/dashboard/activity` روابط العناصر غير المنشورة علناً. | `MR-FHA-03-RATE-LIMITING-RBAC-IDOR-AND-QUERY-HARDENING` |
| **`SEC-FHA-06`** | **مرتفع (HIGH)** | `app/Policies/CommentPolicy.php:77-96`؛ `QuestionController.php:414-437`؛ `AuthorController.php:36-42,114-120`؛ `DashboardController.php:47,110,189,255,291` | تجاوز صلاحيات عبر شيفرة ميتة في `CommentPolicy::publish` يتيح لأي مستخدم من المستوى ٢ نشر تعليقاته أو تعليقات مستويات أعلى؛ تجاوز سياسة المسؤول `TagPolicy::create` داخل `QuestionController::processTags`؛ وتعداد البريد الإلكتروني العام عبر `AuthorController::index` (`orWhere('email','like',...)`) مع تسريب `$e->getMessage()` الخام. | `MR-FHA-03-RATE-LIMITING-RBAC-IDOR-AND-QUERY-HARDENING` |
| **`SEC-FHA-07`** | **متوسط (MEDIUM)** | `docker-compose.yml:33,47-48,81,112-144`؛ `config/reverb.php:85`؛ `routes/web.php:8-10`؛ `bootstrap/app.php:20`؛ `.github/workflows/metarang-core.yml:37`؛ `composer.json:3-7,20` | يشغّل `docker-compose.yml` الإنتاجي الأمر `php artisan serve` مع أسرار افتراضية ضعيفة ويعرض Reverb غير المستخدم (`allowed_origins: ['*']`)؛ يكشف `routes/web.php:9` إصدار Laravel؛ يخصّص `StartSession` الشامل جلسات للطلبات عديمة الحالة؛ يفتقد `ai-spec-gate` تبعية `security-gate`؛ يذكر `composer.json` رخصة `MIT` ويضع `ybazli/faker` في الإنتاج؛ وجود `build/junit.xml` متتبّعاً في Git. | `MR-FHA-04`، `MR-FHA-05` |
| **`TEST-FHA-01` / `PERF-FHA-01` / `DEBT-FHA-01`** | **مرتفع / متوسط** | `QuestionSecurityTest.php:99`؛ `QuestionResource.php:58-101`؛ `OptionalAuthSanctum.php:51`؛ `.env.example` | تؤكد الاختبارات الأمنية حفظ وسم `<script>` دون تنقية؛ استعلامات N+1 شديدة للسياسات والتصويت (٢–٦ استعلامات إضافية لكل صف) + كتابة متزامنة لـ `last_used_at` عند كل GET؛ غياب متغيرات OAuth/FTP/Reverb وانقسام `FQHUB_FRONTEND_URL` مقابل `FRONTEND_APP_URL` في `.env.example`. | `MR-FHA-02`، `MR-FHA-04`، `MR-FHA-05` |

### ٤.٣ أمثلة عملية لاستخدام REST API

```bash
# ١. بدء تسجيل الدخول عبر بوابة الدخول الموحد نفق الزمن (SSO)
curl -s -X POST "https://api.faqhub.ir/api/auth/redirect" \
  -H "Accept: application/json" \
  -H "Content-Type: application/json" \
  -d '{"intended_url":"https://faqhub.ir/questions"}'

# ٢. جلب ملف المواطن المصادق عليه (يفرض بصرامة انتهاء صلاحية ساعة عبر auth:sanctum)
curl -s "https://api.faqhub.ir/api/auth/me" \
  -H "Accept: application/json" \
  -H "Authorization: Bearer ${SANCTUM_TOKEN}"

# ٣. البحث في الأسئلة المنشورة (نقطة النهاية المستهدفة لتكامل ai-mcp-server)
curl -s "https://api.faqhub.ir/api/questions/search?q=metarang&per_page=15" \
  -H "Accept: application/json"

# ٤. إنشاء سؤال جديد (مواطن مصادق عليه)
curl -s -X POST "https://api.faqhub.ir/api/questions" \
  -H "Accept: application/json" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer ${SANCTUM_TOKEN}" \
  -d '{"title":"كيف يعمل إشراف مواطني المستوى ٤؟","content":"<p>نص السؤال</p>","category_id":1,"tags":["governance","levels"]}'

# ٥. التصويت الإيجابي على سؤال (يعيد {upvotes, downvotes, user_vote} في المستوى الأعلى)
curl -s -X POST "https://api.faqhub.ir/api/questions/1/vote" \
  -H "Accept: application/json" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer ${SANCTUM_TOKEN}" \
  -d '{"type":"up"}'

# ٦. نشر سؤال معلّق لمواطن ذي مستوى أدنى (مشرف بمستوى >= ٢)
curl -s -X POST "https://api.faqhub.ir/api/questions/1/publish" \
  -H "Accept: application/json" \
  -H "Authorization: Bearer ${MODERATOR_TOKEN}"
```

---

## ٥. أوامر التثبيت والترحيل والتشغيل والتدقيق اللغوي والاختبار الدقيقة

> **متطلب بيئة التشغيل:** يتطلب `composer.json` إصدار **PHP `^8.4`** مع إضافات `pdo_mysql` / `pdo_sqlite` و`mbstring` و`xml` و`dom` و`curl` و`gd` و`redis` بالإضافة إلى Composer 2.x. لا تستطيع المضيفات العاملة بـ PHP 8.3 تثبيت التبعيات أو تشغيل الاختبارات مباشرة دون PHP 8.4 أو حزمة Docker Compose الخاصة بالمستودع.

### ٥.١ التطوير المحلي المباشر (PHP 8.4 + Composer)

```bash
# ١. تثبيت تبعيات PHP بشكل حتمي من ملف القفل
composer install --prefer-dist --no-interaction

# ٢. إنشاء ملف البيئة وتوليد مفتاح تطبيق Laravel
cp .env.example .env
php artisan key:generate

# ٣. تشغيل ترحيلات قاعدة البيانات (والبذر الاختياري لبيانات التطوير الفارسية)
php artisan migrate
php artisan db:seed --class=PersianDataSeeder

# ٤. إنشاء الرابط الرمزي للتخزين العام (الصور الشخصية والملفات المرفوعة)
php artisan storage:link

# ٥. تشغيل خادم التطوير المحلي (المنفذ 8000) أو الحزمة المتزامنة الكاملة
php artisan serve --host=127.0.0.1 --port=8000
# البديل المتكامل المعرّف في composer.json:
composer run dev
```

### ٥.٢ حزمة Docker Compose (التطوير المحلي والتحقق الإنتاجي)

```bash
# تشغيل الحزمة المحلية الكاملة (تطبيق PHP 8.4 وMySQL 8.4 وRedis 7 وعامل قوائم الانتظار والمجدول)
docker compose -f docker-compose.dev.yml up --build -d

# التحقق من صحة ملف Dokploy Compose الإنتاجي (انظر MR-FHA-04 للانتقال إلى PHP-FPM+Nginx)
docker compose config

# تنفيذ الترحيلات والاختبارات داخل حاوية PHP 8.4
docker compose -f docker-compose.dev.yml exec app php artisan migrate --force
docker compose -f docker-compose.dev.yml exec app php artisan test
```

### ٥.٣ أوامر التحقق الإلزامية لأسلوب الشيفرة (Pint) واختبارات PHPUnit

```bash
# ١. التحقق من مطابقة أسلوب Laravel Pint (دون أي فروق مسموحة)
vendor/bin/pint --test

# ٢. تشغيل حزمة PHPUnit 12 الكاملة (٩٧ ملف اختبار / ٨٩٧ دالة / ٩٢٣ حالة)
php artisan test

# ٣. نقطة دخول الاختبار المعيارية في Composer (تمسح ذاكرة الإعدادات ثم تشغّل php artisan test)
composer test

# ٤. تشغيل الاختبارات بالتوازي عبر ParaTest (تسريع اختياري)
php artisan test --parallel
```

---

## ٦. مصفوفة إعدادات البيئة والتشغيل

يقرأ `faqhub-api` إعدادات التشغيل من `.env` عبر `config/{app,database,services,sanctum,filesystems,reverb,sentry}.php` و`docker-compose.yml`. يُلاحظ أن `.env.example` يغفل حالياً بعض مفاتيح `OAUTH_*` و`FTP_*` و`REVERB_*` ويستخدم `FQHUB_FRONTEND_URL` بينما يقرأ `config/services.php:42` المتغير `FRONTEND_APP_URL` (قيد التوحيد ضمن `MR-FHA-05`).

| مجموعة المتغيرات | متغيرات البيئة | القيمة الافتراضية / الصيغة | الغرض والملاحظات الأمنية |
| :--- | :--- | :--- | :--- |
| **نواة التطبيق** | `APP_NAME`، `APP_ENV`، `APP_KEY`، `APP_DEBUG`، `APP_URL`، `APP_LOCALE`، `APP_FALLBACK_LOCALE` | `local` / `production`، `APP_DEBUG=false` في الإنتاج، `APP_URL=https://api.faqhub.ir` | تهيئة Laravel الأساسية؛ يبني `APP_URL` رابط استدعاء OAuth (`APP_URL/auth/callback`) وروابط التخزين العام. |
| **انقسام نطاق الواجهة الأمامية** | `FRONTEND_APP_URL` *(يقرؤه `config/services.php:42`)*<br>`FQHUB_FRONTEND_URL` *(موجود في `.env.example:6`)* | `https://faqhub.ir` (الإنتاج) / `http://localhost:3000` (التطوير) | يحدّد عنوان إعادة التوجيه بعد OAuth. اضبط **كلا المتغيرين** حتى توحيدهما في `MR-FHA-05`. |
| **مصادقة OAuth (نفق الزمن)** | `OAUTH_SERVER_URL`، `OAUTH_CLIENT_ID`، `OAUTH_CLIENT_SECRET` | `https://accounts.irpsc.com` + قيم خزنة الأسرار | يربط `AuthController` مع `WORLD-OF-METARANG/sso-core` (`/oauth/authorize`، `/oauth/token`، `/api/user`). يُمنع إيداع أي أسرار حقيقية. |
| **رموز Sanctum API** | `SANCTUM_TOKEN_EXPIRATION`، `SANCTUM_STATEFUL_DOMAINS`، `SANCTUM_TOKEN_PREFIX` | `43200` (٣٠ يوماً في `config/sanctum.php:55`) | يضبط انتهاء صلاحية رموز Bearer ونطاقات SPA. غير متزامن حالياً مع `now()->addHour()` في `AuthController.php:138` (`SEC-FHA-04`). |
| **قاعدة البيانات العلائقية** | `DB_CONNECTION`، `DB_HOST`، `DB_PORT`، `DB_DATABASE`، `DB_USERNAME`، `DB_PASSWORD`، `DB_ROOT_PASSWORD` | `sqlite` (في `.env.example`) / MySQL `8.4` (`faqhub-mysql:3306` في Docker) | مخزن البيانات الأساسي للأسئلة والإجابات والتعليقات والتصويت والمستخدمين و`activity_log`. استبدل دائماً كلمات المرور الافتراضية في Docker. |
| **Redis والذاكرة المؤقتة والطوابير** | `REDIS_CLIENT`، `REDIS_HOST`، `REDIS_PORT`، `REDIS_PASSWORD`، `CACHE_STORE`، `QUEUE_CONNECTION`، `SESSION_DRIVER` | `phpredis`، `127.0.0.1:6379` (`faqhub-redis` في Docker)، `redis` في الإنتاج | يشغّل الذاكرة المؤقتة (`oauth_state`)، والمهام المجدولة (`FetchUserLevel`، `LoginNotification`، `GenerateSitemaps`)، والجلسات. |
| **التخزين وFTP وخرائط الموقع** | `FILESYSTEM_DISK`، `FTP_HOST`، `FTP_USERNAME`، `FTP_PASSWORD`، `FAQHUB_STATIC_PATH`، `SITEMAPS_HOST_PATH` | `local` / `public` / `ftp`؛ `./data/faqhub/sitemaps` | رفع الصور الشخصية (`storage/app/public/avatars`)، قرص FTP البعيد (`league/flysystem-ftp`)، وخرائط الموقع XML المولّدة. |
| **خادم WebSocket Reverb (غير مستخدم)** | `BROADCAST_CONNECTION`، `REVERB_APP_ID`، `REVERB_APP_KEY`، `REVERB_APP_SECRET`، `REVERB_HOST`، `REVERB_PORT`، `REVERB_SCHEME`، `REVERB_SERVER_HOST`، `REVERB_SERVER_PORT` | `log` (التطوير) / `reverb` (`:8080` في Docker) | يوجد حالياً **٠ أحداث `ShouldBroadcast`**؛ ويضع `config/reverb.php:85` القيمة `allowed_origins: ['*']`. يُعطَّل أو يُقيَّد وفق `MR-FHA-04`. |
| **المراقبة وتتبع الأخطاء (Sentry)** | `SENTRY_LARAVEL_DSN`، `SENTRY_TRACES_SAMPLE_RATE`، `SENTRY_PROFILES_SAMPLE_RATE`، `SENTRY_ENABLE_LOGS`، `SENTRY_SEND_DEFAULT_PII`، `LOG_CHANNEL`، `LOG_STACK` | خادم `sentry.irpsc.com` الذاتي، `SENTRY_SEND_DEFAULT_PII=false` | يلتقط الاستثناءات غير المعالجة عبر `bootstrap/app.php` (`Sentry\Laravel\Integration`) وسجلات `stderr`/`sentry_logs` المهيكلة. |

---

## ٧. حوكمة بوابات الجودة والأمان الأربع `ci-actions@v2`

يمرّ كل طلب سحب (`Pull Request`) يستهدف الفرع `main` أو `staging` عبر ملف `.github/workflows/metarang-core.yml` الذي يستدعي `WORLD-OF-METARANG/ci-actions@v2` عبر **بوابات الجودة والأمان الأربع `ci-actions@v2`** (إضافةً إلى `domain-pr-gates` و`semantic-release` على `main` و`issue-guard` على المشكلات):

1. **`governance` (`reusable-pr-governance.yml@v2`):** تفرض الالتزامات المعيارية (`Conventional Commits`)، وتوقيع DCO (`git commit -s`)، ومعرّف المواطن الصالح (`HM-\d{4,10}`)، وربط `Task-UID` في `WORLD-OF-METARANG/task-hub`، وتحديد مربعات تعهد DCO ورخصة `GNU AGPL-3.0` في قالب PR ثنائي اللغة ذي الأقسام الأربعة.
2. **`auto-ci` (`reusable-auto-ci.yml@v2`) و`domain-pr-gates`:** تنفّذ التحقق الآلي للمستودع، وفحص أسلوب شيفرة PHP (`vendor/bin/pint --test`)، وتشغيل حزمة PHPUnit (`composer test` / `php artisan test`)، والتحقق الصارم من نهايات الأسطر `LF` (`\n`).
3. **`security-gate` (`reusable-security-gate.yml@v2`):** تشغّل فحص الأسرار عبر `Gitleaks`، والتحليل الساكن عبر `Semgrep SAST`، وفحص ثغرات التبعيات والحاويات عبر `Trivy`، وتثبيت إجراءات GitHub الخارجية ببصمة SHA من ٤٠ حرفاً، وتمرير الأسرار صراحةً (منع `secrets: inherit`)، وتحظر تماماً أي توجيهات مضمّنة لتعطيل أدوات التحليل الساكن أو فحص الأسرار.
4. **`ai-spec-gate` (`reusable-ai-spec-gate.yml@v2`):** تتحقق من مطابقة التغييرات لمواصفات المهمة المرتبطة في `task-hub` عبر `gemini-spec-hard-gate`.

> **ملاحظة تحصين CI النشطة (`SEC-FHA-07` / `MR-FHA-05`):** على الفرع الأساسي `origin/main`، يحدّد السطر ٣٧ من `.github/workflows/metarang-core.yml` القيمة `ai-spec-gate.needs: [governance]` بدلاً من `[governance, security-gate]` (مما يعرّض خط الأنابيب لتصادم حد المعدل Gemini `429` مع `agent-redteam`) كما يمنح صلاحيات `write` واسعة على مستوى سير العمل. كلا البندين مجدولان للمعالجة الذرية ضمن `MR-FHA-05-CONTRACT-PARITY-OPENAPI-MCP-AND-CI-SYNC`.

---

## ٨. سير عمل Issue-First في `task-hub` وإسناد نقاط الخبرة XP

الالتزام المباشر على الفرع `main` محظور تماماً. تتّبع جميع المساهمات الهندسية والأمنية والتوثيقية بروتوكول Issue-First في **عالم متارنغ (ميتافيرس الألوان)** لتسجيل الرصيد الموثّق في **سجل نقاط الخبرة XP والسيرة الدولية**:

1. **تحديد المهمة المعتمدة في المركز:** ابدأ من `Task-UID` نشط في [`WORLD-OF-METARANG/task-hub`](https://github.com/WORLD-OF-METARANG/task-hub) — في موجة توثيق الخوادم الثالثة، المهمة الأم [`WORLD-OF-METARANG/task-hub#106`](https://github.com/WORLD-OF-METARANG/task-hub/issues/106) (`MR-README-03-WAVE3`) المرتبطة بالمهمة الفرعية للمستودع [`WORLD-OF-METARANG/faqhub-api#42`](https://github.com/WORLD-OF-METARANG/faqhub-api/issues/42) — أو تولَّ إحدى حزم المعالجة المدقّقة (`MR-FHA-01` إلى `MR-FHA-05`).
2. **التحقق المسبق قبل الدفع ونطاق التأثير:** قبل دفع أي فرع ميزة، تأكّد من تعيين المهمة الفرعية وربطها بمهمة الموجة الأم، وراجع `GEMINI.md` مع `code-graph/snapshots/repos/faqhub-api.symbols.json` لتقييم الأثر عبر المستودعات على `faqhub-web` و`sso-core` و`ai-mcp-server` و`shared-contracts`.
3. **توقيع DCO وتكافؤ اللغات السبع والتسليم ثنائي اللغة:** وقّع كل التزام عبر `git commit -s`، ووثّق المخرجات باللغتين (الإنجليزية والفارسية) في `docs/tasks/<TASK-UID>/README.md`، وحافظ على تزامن `README.md` الجذري مع `docs/i18n/README.{fa,ar,ru,zh,tr,ja}.md`، وأدرج `Task-UID` و`Citizen-ID` (`HM-2000001`) و`Closes WORLD-OF-METARANG/faqhub-api#<issue>` في نص طلب السحب ذي الأقسام الأربعة.
4. **التنسيق عبر مجموعة عمل Bale المرتبطة:** تُوجَّه إشعارات الحوكمة الآلية ونقاط XP إلى `repo:faqhub-api` (`team_chat_id: 5592462467` في `github-bale-router/kv-seed.json`).
5. **الروابط المرجعية لخزنات الحوكمة الخمس (Governance Vaults):**
   - **الخزنة ١ — الملف الجنائي الفني (`audit-engine`):** [`audit-engine/catalog/backend-distributed/faqhub-api/FORENSIC_DOSSIER.md`](https://github.com/WORLD-OF-METARANG/audit-engine/blob/main/catalog/backend-distributed/faqhub-api/FORENSIC_DOSSIER.md) · [`technical-analysis.json`](https://github.com/WORLD-OF-METARANG/audit-engine/blob/main/catalog/backend-distributed/faqhub-api/technical-analysis.json)
   - **الخزنة ٢ — لقطة رموز AST (`code-graph`):** [`code-graph/snapshots/repos/faqhub-api.symbols.json`](https://github.com/WORLD-OF-METARANG/code-graph/blob/main/snapshots/repos/faqhub-api.symbols.json)
   - **الخزنة ٣ — دليل الوكيل المعياري (`repo-topology`):** [`repo-topology/topology/agents-guides/faqhub-api.GEMINI.md`](https://github.com/WORLD-OF-METARANG/repo-topology/blob/main/topology/agents-guides/faqhub-api.GEMINI.md)
   - **الخزنة ٤ — ميثاق المعمارية التنفيذية (`executive-specs`):** [`executive-specs/architecture/dossiers/backend-distributed/faqhub-api-charter.md`](https://github.com/WORLD-OF-METARANG/executive-specs/blob/main/architecture/dossiers/backend-distributed/faqhub-api-charter.md)
   - **الخزنة ٥ — ملف فهرسة GEO وزواحف الذكاء الاصطناعي (`metarang-media`):** [`metarang-media/geo-dossiers/faqhub-api.md`](https://github.com/WORLD-OF-METARANG/metarang-media/blob/main/geo-dossiers/faqhub-api.md)

---

<!-- METARANG-GOV-GRAPH:START -->
## مخطط الحوكمة الحي وطوبولوجيا المستودعات وجدول البيانات المركزي

![GOV-STAGE-11](https://img.shields.io/badge/GOV--STAGE--11-staging_%E2%86%92_Dokploy_%2B_k6_%E2%86%92_main-0ea5e9)

- **الدور المعماري والطبقة:** `faqhub-api` · `backend` / `backend-distributed` (`ci_profile: php-laravel`) — Laravel REST API for multilingual citizen knowledge base & Q&A workflows | سرویس API پایگاه دانش و پرسش‌وپاسخ شهروندان متارنگ با Laravel
- **مسار التسليم GOV-STAGE-11:** `staging -> Dokploy Stage + Grafana k6 (AUD-05) -> main` (`dokploy_stage_enabled: true`)
- **مستودعات مستوى التحكم الحوكمي:** [`.github`](https://github.com/WORLD-OF-METARANG/.github) · [`task-hub`](https://github.com/WORLD-OF-METARANG/task-hub) · [`ci-actions`](https://github.com/WORLD-OF-METARANG/ci-actions) · [`executive-specs`](https://github.com/WORLD-OF-METARANG/executive-specs) · [`repo-topology`](https://github.com/WORLD-OF-METARANG/repo-topology) · [`code-graph`](https://github.com/WORLD-OF-METARANG/code-graph) · [`audit-engine`](https://github.com/WORLD-OF-METARANG/audit-engine) · [`ai-mcp-server`](https://github.com/WORLD-OF-METARANG/ai-mcp-server) · [`github-bale-router`](https://github.com/WORLD-OF-METARANG/github-bale-router) · [`core-algorithms`](https://github.com/WORLD-OF-METARANG/core-algorithms) · [الدستور الحي `v2.3.0`](https://github.com/WORLD-OF-METARANG/executive-specs/blob/main/constitution/governance-constitution.json)
- **المزودون الأعلى (Upstream):** [`ci-actions`](https://github.com/WORLD-OF-METARANG/ci-actions) · [`core-microservices`](https://github.com/WORLD-OF-METARANG/core-microservices)
- **المستهلكون الأدنى (أقران `LOCKSTEP`):** [`ai-mcp-server`](https://github.com/WORLD-OF-METARANG/ai-mcp-server) · [`faqhub-web`](https://github.com/WORLD-OF-METARANG/faqhub-web) · [`sso-web`](https://github.com/WORLD-OF-METARANG/sso-web) · [`web-nextjs`](https://github.com/WORLD-OF-METARANG/web-nextjs)
- **الخوارزميات الأساسية المسجلة (`GOV-ALGO-10`):** [`ALG-XP-05`](https://github.com/WORLD-OF-METARANG/faqhub-api/blob/main/app/Http/Controllers/Api/AuthorController.php#L12-L12) (class AuthorController) · [السجل المركزي](https://github.com/WORLD-OF-METARANG/core-algorithms/blob/main/catalog/algorithms-registry.json)
- **جدول Google المركزي ذو 10 علامات تبويب (روابط مباشرة للتعليق):** [1. `Discussions_Queue`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1003#gid=1003) · [2. `Repo_Registry`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=0#gid=0) · [3. `Issues_Queue`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1002#gid=1002) · [4. `Dashboard_Summary`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1001#gid=1001) · [5. `Repo_Readmes_Master`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=656180027#gid=656180027) · [6. `Org_Audit_Snapshots`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1005#gid=1005) · [7. `Contributors_Master`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=483767247#gid=483767247) · [8. `Forensic_Bugs_Tracker`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=491700838#gid=491700838) · [9. `Historical_Tasks_Catalog`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=25717900#gid=25717900) · [10. `Core_Algorithms_Registry`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1804485187#gid=1804485187)
<!-- METARANG-GOV-GRAPH:END -->

</div>
