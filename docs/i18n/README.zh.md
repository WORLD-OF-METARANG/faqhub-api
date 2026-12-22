<!-- METARANG-7LANG-HEADER-START -->
<!-- METARANG-DOC-REV: 2026-12-20T20:32:07Z | c6fb05583e70 -->
<div itemscope itemtype="https://schema.org/SoftwareSourceCode">
  <meta itemprop="name" content="WORLD-OF-METARANG / faqhub-api" />
  <meta itemprop="codeRepository" content="https://github.com/WORLD-OF-METARANG/faqhub-api" />
  <meta itemprop="programmingLanguage" content="PHP 8.4, Laravel 13, Sanctum 4.3, MySQL 8.4, Redis 7" />
  <meta itemprop="version" content="AUDIT-v2026.12.19-R3" />
  <meta itemprop="inLanguage" content="zh-CN" />
</div>

![Audit Version](https://raw.githubusercontent.com/WORLD-OF-METARANG/audit-engine/main/badges/org-audit-version.svg) ![40-Repo Readiness](https://raw.githubusercontent.com/WORLD-OF-METARANG/audit-engine/main/badges/org-stability.svg) ![8 Operational Flows](https://raw.githubusercontent.com/WORLD-OF-METARANG/audit-engine/main/badges/org-operational-flows.svg)

**官方语言 (7/7):** [English](https://github.com/WORLD-OF-METARANG/faqhub-api/blob/main/README.md) · [فارسی](https://github.com/WORLD-OF-METARANG/faqhub-api/blob/main/docs/i18n/README.fa.md) · [العربية](https://github.com/WORLD-OF-METARANG/faqhub-api/blob/main/docs/i18n/README.ar.md) · [Русский](https://github.com/WORLD-OF-METARANG/faqhub-api/blob/main/docs/i18n/README.ru.md) · [简体中文](https://github.com/WORLD-OF-METARANG/faqhub-api/blob/main/docs/i18n/README.zh.md) · [Türkçe](https://github.com/WORLD-OF-METARANG/faqhub-api/blob/main/docs/i18n/README.tr.md) · [日本語](https://github.com/WORLD-OF-METARANG/faqhub-api/blob/main/docs/i18n/README.ja.md)
> **架构角色 (`backend-distributed` · `REPO-023`):** **Metarang 国际开源元宇宙**官方社区问答与知识库 REST API（`Anjoman-Ham / انجمن حم`，`api.faqhub.ir`），基于 PHP 8.4、Laravel 13、Laravel Sanctum 4.3、Spatie Activitylog 5.0、MySQL 8.4、Redis 7 与 13 级公民审核策略构建，为 `faqhub-web` 提供核心后端服务。
<!-- METARANG-7LANG-HEADER-END -->

# WORLD-OF-METARANG / `faqhub-api` (`REPO-023`)

**Metarang 国际开源元宇宙** 40 仓库超大规模开源生态（`GNU AGPL-3.0`）中的 **Anjoman-Ham（`انجمن حم`）社区问答与知识库**官方后端 REST API（`api.faqhub.ir`），通过 **时间隧道统一身份认证 (Time-Tunnel SSO)** OAuth 登录、Laravel Sanctum API 令牌、13 级 Metarang 公民审核机制、波斯语/伊朗历（Jalali）校验、活动动态流及定时 XML 站点地图，为 `faqhub-web`（`faqhub.ir`）提供全面支持。

> **文档准确性声明 (`AUDIT-v2026.12.19-R3`):** 本份基于源码深度审计的完整 README 正式替代仓库中原先严重过时的 README（旧文档错误地将其描述为 Laravel 12 + Vue 3 + PrimeVue + MIT 单体 SPA）。在已验证的 `origin/main`（`d897e832ee15686ece2f82cecc74155de9f4f557`）上，`faqhub-api` 是一个采用 **`GNU AGPL-3.0-only`** 协议（`LICENSE`）的**纯无头（Headless）Laravel 13 / PHP 8.4 REST API**，专门服务于解耦的 Next.js 15 前端（`WORLD-OF-METARANG/faqhub-web`）。

---

## 1. 架构角色与四维治理分类法 (4D Taxonomy)

`WORLD-OF-METARANG/faqhub-api`（`REPO-023`）负责关系型问答领域模型（问题、回答、多态评论、赞踩投票、标签、分类、置顶、精选、答案正确性认证与公民活动流），上游对接 `sso-core`（`accounts.irpsc.com`）实现 **时间隧道统一身份认证 (Time-Tunnel SSO)**，并对接 `api.metarang.com` 异步同步公民等级（`FetchUserLevel`）。以下所有指标均基于基线提交 `d897e832ee15686ece2f82cecc74155de9f4f557`（`AUDIT-v2026.12.19-R3`）直接核验。

| 治理维度 | 源码核验真值 (Ground-Truth) | 权威依据 |
| :--- | :--- | :--- |
| **仓库 ID 与标识** | `REPO-023` · `WORLD-OF-METARANG/faqhub-api` (`world-of-metarang/faqhub-api`) | `audit-engine/catalog/index-40-repos.json` |
| **维度 1 — 学科分支** | `backend-distributed`（分布式后端架构） | `audit-engine/catalog/index-40-repos.json` |
| **维度 2 — 执行平面 (Plane)** | `Backend-Go-Laravel` (`laravel13-php84-qa-knowledge-api`) | `audit-engine/catalog/index-40-repos.json` |
| **维度 3 — 关键等级 (Tier)** | `Tier-3-Experience-Edge` | `audit-engine/catalog/index-40-repos.json` |
| **维度 4 — 审计版本与就绪度** | `AUDIT-v2026.12.19-R3` · **`89%`** 审计就绪度评分 | `audit-engine` 取证档案库 |
| **基线提交 SHA (`origin/main`)** | `d897e832ee15686ece2f82cecc74155de9f4f557` | `git rev-parse origin/main` |
| **核心运行时技术栈** | PHP `^8.4`、Laravel `^13.0`、Sanctum `^4.3`、Reverb `^1.10`（未使用）、Spatie Activitylog `^5.0`、Spatie Sitemap `^8.2`、Flysystem FTP `^3.0`、Sentry `^4.0`、MySQL `8.4`、Redis `7` | `composer.json`、`docker-compose.yml` |
| **代码库规模** | **`365`** 个受控文件（`141` 个模块共 `13,475` 行非测试代码；总代码 `30,083` 行） | 直接 AST 与 Git 扫描 |
| **导出公共符号** | 覆盖 `141` 个源码与工作流模块的 **`373`** 个已索引符号 | `code-graph/snapshots/repos/faqhub-api.symbols.json` |
| **自动化测试套件** | **`97`** 个测试文件（`60` Feature + `28` Unit = `88` 个测试类、**`897`** 个测试方法、**`923`** 个 DataProvider 用例、`16,608` 行测试代码；PHPUnit `^12.0` + ParaTest `^7.20`） | PHPUnit 套件直接扫描 |
| **开源协议与代码所有者** | **`GNU AGPL-3.0-only`**（`LICENSE`；`composer.json` 中过时的 `MIT` 字段已在 `MR-FHA-05` 跟踪修复） · 全局 CODEOWNER `@hosseinqadiri` | `LICENSE`、`.github/CODEOWNERS` |
| **原子锁对等节点 (`Atomic-Lock Peers`)** | `faqhub-web`、`sso-core`、`ai-mcp-server`、`shared-contracts`、`ci-actions` | 跨仓库拓扑依赖网格 |
| **映射 Bale 工作组** | `repo:faqhub-api` (`team_chat_id: 5592462467`) | `github-bale-router/kv-seed.json` |

---

## 2. 跨仓库架构与执行拓扑

`faqhub-api` 位于体验边缘（`Experience-Edge`）后端平面，承接前端与 AI 消费方（`faqhub-web`、`ai-mcp-server`）的流量，并连接核心身份与等级基础设施（`sso-core`、`api.metarang.com`、MySQL 8.4、Redis 7）。以下图表如实呈现 `origin/main` 上的实际运行拓扑，并透明标注已排入 `MR-FHA-01..05` 整改计划的跨仓库安全与契约缺陷。

### 2.1 跨仓库拓扑与影响半径流程图

```mermaid
flowchart LR
    subgraph Consumers["前端与 AI 消费端"]
        WEB["faqhub-web (Next.js 15)\n8 项契约不匹配 + SEC-FHW-01"]
        MCP["ai-mcp-server (Edge Worker)\n原子对等节点 (0 次实时 API 调用)"]
    end

    subgraph FAQAPI["faqhub-api (Laravel 13 · PHP 8.4 · REPO-023)"]
        AUTH["AuthController (/api/auth/*)\n全局 oauth_state · 无 PKCE · #token="]
        OPT["OptionalAuthSanctum\n忽略 expires_at!"]
        QA["Questions · Answers · Comments · Votes\n绕过 validated() XSS 净化"]
        POL["13 级公民审核策略\nCommentPolicy 死代码 · IDOR 泄露"]
        DASH["Categories · Tags · Authors · Dashboard\n0 速率限制 · 无上限分页"]
    end

    subgraph Infra["上游服务与存储层"]
        SSO["sso-core (时间隧道 OAuth)"]
        META["api.metarang.com\nFetchUserLevel 队列任务"]
        DB["MySQL 8.4 + Redis 7\n全局 StartSession 开销"]
        REV["Reverb :8080 (未使用)\nallowed_origins: ['*']"]
    end

    WEB --> AUTH & OPT & QA & DASH
    MCP -. "静态 /?s= 链接 (无实时调用)" .-> FAQAPI
    AUTH --> SSO
    QA --> POL
    QA & DASH --> DB
    FAQAPI --> META
    FAQAPI -. "0 个 Broadcast 事件" .-> REV
```

### 2.2 运行时执行时序图（时间隧道 OAuth 与内容访问）

```mermaid
sequenceDiagram
    autonumber
    actor Citizen as 公民浏览器 (faqhub-web)
    participant Web as faqhub-web (Next.js BFF/SSR)
    participant API as faqhub-api (Laravel 13)
    participant SSO as sso-core (时间隧道 OAuth)
    participant Meta as api.metarang.com
    participant DB as MySQL 8.4 / Redis 7

    Citizen->>API: POST /api/auth/redirect
    API->>DB: cache()->put('oauth_state', random) (全局键! 无 PKCE)
    API-->>Citizen: 重定向 URL -> sso-core /oauth/authorize
    Citizen->>SSO: 批准登录授权
    SSO-->>API: GET /auth/callback?code=...&state=...
    API->>SSO: 交换授权码 -> /oauth/token 与 /api/user
    API->>DB: 签发 1 小时 Sanctum 令牌 + 明文存储 OAuth 令牌
    API->>Meta: 派发 FetchUserLevel(user) -> GET /api/user/{code}/level
    API-->>Web: 302 重定向 -> FRONTEND_URL#token=<plainTextToken> (导致 SEC-FHW-01)
    Web->>API: GET /api/auth/me (auth:sanctum -> 强制 1 小时过期)
    Web->>API: GET /api/questions/{slug} (OptionalAuthSanctum -> 忽略过期!)
    API-->>Web: 返回问题 JSON + 未发布评论
```

---

## 3. 代码库解剖、完整路由分组与导出符号表

API 接口层包含 **`routes/api.php` 中的 47 条路由声明**（通过 `tags`、`categories`、`authors` 的 `apiResource` 绑定共展开为 **56 个 HTTP REST 端点**），外加 `routes/web.php` 中的 **`GET /auth/callback`** 及兜底路由，以及 `bootstrap/app.php` 中配置的 Laravel **`GET /up`** 健康检查端点。

### 3.1 完整 API 与 Web 路由分组（`routes/api.php` 与 `routes/web.php`）

| 领域分组 | HTTP 方法与端点模式 | 控制器与动作方法 | 认证与守卫态势（`origin/main` 实测） |
| :--- | :--- | :--- | :--- |
| **时间隧道统一身份认证 (SSO)**（3 API + 1 Web） | `POST /api/auth/redirect`<br>`GET /auth/callback` *(web)*<br>`GET /api/auth/me`<br>`POST /api/auth/logout` | `AuthController::{redirect, callback, me, logout}` | `redirect`: `guest`；`me`、`logout`: `auth:sanctum`；`callback`: Web 路由（从缓存拉取 `oauth_state`） |
| **问题发现与 CRUD**（8 条路由） | `GET /api/questions/recommended`、`GET /api/questions/popular`、`GET /api/questions/search`<br>`GET /api/questions`、`POST /api/questions`、`GET /api/questions/{question:slug}`、`PUT /api/questions/{question}`、`DELETE /api/questions/{question}` | `DashboardController::{recommendedQuestions, popularQuestions}`<br>`QuestionController::{search, index, store, show, update, destroy}` | 读取使用 `auth.optional`（`OptionalAuthSanctum`）或公开访问；写操作要求 `auth:sanctum` + 构造函数中的 `QuestionPolicy` |
| **问题审核与策展**（5 条路由） | `POST /api/questions/{question}/publish`<br>`POST /api/questions/{question}/pin`、`DELETE /api/questions/{question}/pin`<br>`POST /api/questions/{question}/feature`、`DELETE /api/questions/{question}/feature` | `QuestionController::{publish, pin, unpin, feature, unfeature}` | `auth:sanctum` + 13 级 `QuestionPolicy`（`publish` >= L2，`feature`/`unfeature` >= L4 且终身限额 2 项） |
| **回答与正确性认证**（6 条路由） | `GET /api/questions/{question:id}/answers`、`POST /api/questions/{question:id}/answers`<br>`PUT /api/answers/{answer}`、`DELETE /api/answers/{answer}`<br>`POST /api/answers/{answer}/publish`、`POST /api/answers/{answer}/toggle-correctness` | `AnswerController::{index, store, update, destroy, publish, toggleCorrectness}` | 读取使用 `auth.optional`；写操作使用 `auth:sanctum` + `AnswerPolicy`（`publish` > L2、`markAsCorrect` >= L4、`markAsNormal` >= L5） |
| **多态评论**（7 条路由） | `GET /api/questions/{question}/comments`、`GET /api/answers/{answer}/comments`<br>`POST /api/questions/{question}/comments`、`POST /api/answers/{answer}/comments`<br>`PUT /api/comments/{comment}`、`DELETE /api/comments/{comment}`、`POST /api/comments/{comment}/publish` | `CommentController::{index, store, update, destroy, publish}` | 读取使用 `auth.optional`；写操作使用 `auth:sanctum` + `CommentPolicy`（注意 `SEC-FHA-06` 在 `publish()` 中的死代码绕过） |
| **统一投票**（3 条路由） | `POST /api/questions/{question}/vote`<br>`POST /api/answers/{answer}/vote`<br>`POST /api/comments/{comment}/vote` | `QuestionController::vote`、`AnswerController::vote`、`CommentController::vote` | `auth:sanctum`；返回顶层 JSON `{upvotes, downvotes, user_vote}` |
| **分类管理**（2 条声明 / 7 个端点） | `GET /api/categories/popular`<br>`GET /api/categories/{category:slug}/questions`<br>`apiResource('categories')` 按 `slug` 绑定（`index`, `store`, `show`, `update`, `destroy`） | `CategoryController::{popular, questions, index, store, show, update, destroy}` | 公开读取（注意 `SEC-FHA-05`：`questions` 缺少 `->published()`）；写操作受管理员策略保护 |
| **标签管理**（2 条声明 / 6 个端点） | `GET /api/tags/{tag:slug}/questions`<br>`apiResource('tags')` 按 `slug` 绑定（`index`, `store`, `show`, `update`, `destroy`） | `TagController::{questions, index, store, show, update, destroy}` | 公开读取；直接 CRUD 受管理员 `TagPolicy` 保护（但在 `QuestionController::processTags` 中被绕过，见 `SEC-FHA-06`） |
| **作者目录**（2 条声明 / 3 个端点） | `apiResource('authors')->only(['index', 'show'])` 按 `username` 绑定<br>`GET /api/authors/{user:username}/questions` | `AuthorController::{index, show, questions}` | 公开读取（注意 `SEC-FHA-06`：`index` 支持邮箱子串枚举且泄露 `$e->getMessage()`） |
| **已认证公民个人中心**（5 条路由） | `GET /api/user/profile`、`GET /api/user/stats`、`GET /api/user/activity`<br>`POST /api/user/update-image`、`POST /api/user/settings` | `UserController::{profile, stats, activity, updateImage, updateSettings}` | 严格受 `auth:sanctum` 路由组保护；`updateImage` 由 `SecureImage` 规则校验 |
| **仪表盘与健康检查**（3 API + 2 Web/系统） | `GET /api/dashboard/stats`、`GET /api/dashboard/active-users`、`GET /api/dashboard/activity`<br>`GET /up` *(健康检查)*、`GET /{any}` *(返回 `app()->version()`)* | `DashboardController::{stats, activeUsers, activity}` | 公开端点（注意 `SEC-FHA-05` 在 `/dashboard/activity` 泄露未发布 slug，以及 `SEC-FHA-07` 在 `routes/web.php:9` 泄露 Laravel 版本） |

### 3.2 核心模块、13 级审核策略与导出符号表（共 `373` 个索引符号）

| 模块路径 | 代码行数 | 主要导出符号 | 架构职责与审计护栏说明 |
| :--- | :---: | :--- | :--- |
| `app/Http/Controllers/AuthController.php` | 331 | `AuthController`、`redirect`、`callback`、`me`、`logout` | 编排对接 `sso-core` 的时间隧道 OAuth 登录、同步用户资料、派发 `FetchUserLevel`、发送 `LoginNotification` 并签发 1 小时 Sanctum Bearer 令牌（见 `SEC-FHA-01`）。 |
| `app/Http/Middleware/OptionalAuthSanctum.php` | 57 | `OptionalAuthSanctum`、`handle` | 在 `bootstrap/app.php` 中注册别名为 `auth.optional`。在公开端点解析 Sanctum 令牌而不拒绝访客；当前遗漏了 `expires_at` 与 `sanctum.expiration` 校验（`SEC-FHA-04`），并同步写入 `last_used_at`（`PERF-FHA-01`）。 |
| `app/Services/HtmlSanitizer.php` | 393 | `HtmlSanitizer`、`sanitize`、`escape` | 在 FormRequest `validated()` 中调用的 DOMDocument HTML 净化器，存在 `unwrapNode()` 子节点跳过、`div#sanitizer-wrapper` 与 `data:image/svg+xml` 绕过缺陷（`SEC-FHA-02`）。 |
| `app/Services/QuestionFilterService.php` | 181 | `QuestionFilterService`、`filter`、`getPaginatedQuestions` | 为分页问题列表执行关键词搜索、分类、标签、已解决/未回答、可见性及排序（`created_at`、票数、回答数、浏览量）过滤。 |
| `app/Services/ActivityService.php` | 316 | `ActivityService`、`getActivities`、`hasMoreActivities`、`getActivityStats` | 聚合 Spatie `activity_log` 记录并生成公民及全局仪表盘动态流（注意 `SEC-FHA-05` 暴露未发布问题 slug）。 |
| `app/Services/ActivityLogger.php` | 247 | `ActivityLogger`、`logQuestionCreated`、`logAnswerCreated`、`logCommentCreated`、`logVote`、`logPublishing`、`logFeaturing`、`logUnfeaturing`、`logAnswerCorrectness` | 基于 `spatie/laravel-activitylog` 封装的统一领域审计日志器，覆盖问答全生命周期变更。 |
| `app/Rules/SecureImage.php` | 387 | `SecureImage`、`validate` | 面向 `POST /api/user/update-image` 的深度头像上传校验器，校验图片尺寸、MIME/魔数签名与安全负载。 |
| `app/Jobs/FetchUserLevel.php` | 62 | `FetchUserLevel`、`handle` | OAuth 登录后派发的队列任务，调用 `https://api.metarang.com/api/user/{code}/level` 同步公民 13 级头衔（`level`）并在晋级时累加 `score`。 |
| `app/Jobs/GenerateSitemaps.php` | 266 | `GenerateSitemaps`、`handle` | 定时调度任务，使用 `spatie/laravel-sitemap` 生成 XML 站点地图至 `public/sitemaps`（`SITEMAPS_HOST_PATH`）。 |
| `app/Policies/QuestionPolicy.php` | 172 | `QuestionPolicy`、`viewAny`、`view`、`create`、`update`、`delete`、`publish`、`feature`、`unfeature` | 问题 13 级公民审核策略：未发布草稿仅作者可编辑/删除；`publish` 要求等级 >= 2（本人自动发布或更高阶审核他人）；`feature`/`unfeature` 要求等级 >= 4（终身配额 2 项）。 |
| `app/Policies/AnswerPolicy.php` | 122 | `AnswerPolicy`、`update`、`delete`、`publish`、`toggleCorrectness` | 回答 13 级审核策略：`publish` 要求等级 > 2 且严格高于作者；`markAsCorrect` 要求等级 >= 4（配额等于等级数）；`markAsNormal` 要求等级 >= 5 且禁止撤销本人先前认证。 |
| `app/Policies/CommentPolicy.php` | 98 | `CommentPolicy`、`viewAny`、`view`、`create`、`update`、`delete`、`publish` | 评论审核策略。第 82–84 行在 `$user->level >= 2` 时无条件返回 `true`，导致第 87–94 行的本人/高阶限制成为不可达死代码（`SEC-FHA-06`）。 |
| `app/Models/User.php` | 286 | `User`、`getImageUrlAttribute`、`getLevelNameAttribute`、`isAdmin`、`questions`、`publishedQuestions`、`answers`、`comments`、`votes`、`verifications` | 实现 Metarang **13 级波斯语公民体系**的实体模型：`1: شهروند`、`2: خبرنگار`、`3: مشارکت کننده`、`4: توسعه دهنده`、`5: بازرس`、`6: تاجر`、`7: وکیل`、`8: شورای شهر`、`9: شهردار`、`10: فرماندار`、`11: وزیر`、`12: قاضی`、`13: قانون گذار`。 |
| `app/Models/{Question,Answer,Comment}.php` | 654 | `Question`、`Answer`、`Comment`（`scopePublished`、`scopeVisible`、`votes`、`upVotes`、`downVotes`、`publisher`、`tags`、`commentable`） | 核心关系型 Eloquent 模型，提供多态投票/评论、审核发布者归属及可见性作用域。 |
| `app/Http/Controllers/Api/{Question,Answer,Comment,Category,Tag,Author,User,Dashboard}Controller.php` | 1,893 | `QuestionController`、`AnswerController`、`CommentController`、`CategoryController`、`TagController`、`AuthorController`、`UserController`、`DashboardController` | 实现 `routes/api.php` 全部 47 条路由声明的核心 REST 资源控制器。 |
| `database/seeders/{MigrateDatabaseSeeder,PersianDataSeeder}.php` | 1,097 | `MigrateDatabaseSeeder`、`PersianDataSeeder`、`run` | 历史数据迁移管道与丰富的波斯语/Jalali 开发种子数据填充器。 |

---

## 4. 跨仓库契约核验、安全审计与 API 调用示例

### 4.1 跨仓库契约一致性矩阵（`AUDIT-v2026.12.19-R3`）

| 对等节点 / 契约域 | 取证核验实情 (Ground-Truth) | 一致性状态 | 整改任务包 |
| :--- | :--- | :---: | :--- |
| **`faqhub-web` API 一致性** (`src/services/api.ts`) | 直接对照 `faqhub-web` 核验出 **8 项明确契约不匹配**：<br>1. `GET /users/{id}` 为 404 死路由（后端无此路径）。<br>2. `GET /questions/{id}` 与后端 `{question:slug}` 及 `{data}` 包装层不匹配。<br>3. `vote()` 返回顶层 `{upvotes, downvotes, user_vote}`，而前端读取 `response.data`。<br>4. `getTag(slug)` 缺少 `.data` 解包。<br>5. `getCategoryServer` 缺少 `.data` 解包。<br>6. `getCategoryQuestionsServer` 期望顶层 `category` 键。<br>7. `getAuthorQuestionsServer` 期望顶层 `author` 键。<br>8. **令牌与 Cookie 生命周期脱节：** `AuthController::callback()` 签发 **1 小时** Sanctum 令牌，而 `config/sanctum.php` 与 `faqhub-web` Cookie 按 **30 天**（`43200` 分钟）配置。 | **8 项不匹配** | `MR-FHA-01`、`MR-FHA-05` |
| **`faqhub-web` `SEC-FHW-01` 根因交叉核验** | `AuthController::callback()`（`L138-166`）重定向至 `FRONTEND_APP_URL#token=<plainTextToken>`，迫使 `faqhub-web` `AuthContext` 将原始令牌写入 `localStorage['auth_token']` 并未经校验 POST 至 `/api/auth/session`。同时 `/api/auth/me`（`auth:sanctum`）强制 1 小时过期，而 `OptionalAuthSanctum` 永久忽略 `expires_at`。 | **严重漂移** | `MR-FHA-01` |
| **`ai-mcp-server` 一致性** (`src/tools/index.ts:281-295`) | 虽登记为原子锁对等节点，但 `search_metarang_docs` 对 `faqhub-api` 的实时 HTTP 调用为 **0 次**，仅返回失效的静态 WordPress 风格链接（`${faqhubUrl}/?s=...`），而非请求 `GET /api/questions/search`。 | **0 次实时调用** | `MR-FHA-05` |
| **`shared-contracts` OpenAPI 3.1 缺口** | `WORLD-OF-METARANG/shared-contracts` 中尚未发布 `faqhub-api` 的机读 OpenAPI 3.1 规范，导致与 `faqhub-web`、`ai-mcp-server` 之间的契约漂移无法被自动拦截。 | **规范缺失** | `MR-FHA-05` |
| **`sso-core` 与 `api.metarang.com`** | 消费 `OAUTH_SERVER_URL`（`/oauth/authorize`、`/oauth/token`、`/api/user`）并派发 `FetchUserLevel` 请求 `https://api.metarang.com/api/user/{code}/level`。缺少 PKCE（`S256`）与会话绑定 `state`。 | **运行中（待加固）** | `MR-FHA-01` |

### 4.2 安全、测试与超大规模审计透明登记表（`SEC-FHA-01..07`）

所有 `origin/main` 既有问题均已公开透明地转化为 `task-hub` 工程整改包（文档同步波次不修改生产 PHP 代码）：

| 问题编号 | 严重度 | 源码位置 | 核验技术发现 | 目标 `Task-UID` |
| :--- | :---: | :--- | :--- | :--- |
| **`SEC-FHA-01`** | **严重 (CRITICAL)** | `app/Http/Controllers/AuthController.php:33,68-73,105-110,158-166`；`app/Models/User.php:55-72` | 全局非会话绑定 `oauth_state` 缓存键（OAuth 登录 CSRF + 双用户并发登录竞态）、非常量时间校验、缺少 PKCE（`S256`）、通过 URL 片段 `#token=` 传递明文令牌（`SEC-FHW-01` 根因）、数据库明文保存 OAuth 令牌，以及 `User::$hidden` 遗漏 `access_token`。 | `MR-FHA-01-OAUTH-PKCE-STATE-AND-BFF-SESSION-EXCHANGE` |
| **`SEC-FHA-02`** | **严重 (CRITICAL)** | `app/Http/Controllers/Api/{QuestionController:92,196; AnswerController:83; CommentController:62}`；`app/Services/HtmlSanitizer.php:202-207,226-237,247-249,323-336` | 问题 `store`/`update` 与回答/评论 `store` 直接读取原始 `$request->content` 而非 `$request->validated()`，导致服务端 XSS 净化被完全绕过（且被 `QuestionSecurityTest:99` 与 `AnswerSecurityTest:84` 固化为测试断言）；`HtmlSanitizer` 本身亦存在 `unwrapNode()`、`div#sanitizer-wrapper` 与 `data:image/svg+xml` 绕过。 | `MR-FHA-02-SERVER-XSS-SANITIZATION-AND-HTML-PURIFIER` |
| **`SEC-FHA-03`** | **高危 (HIGH)** | `bootstrap/app.php:19-25`；`routes/api.php:1-95`（提交 `d43115aa`）；`app/Http/Controllers/Api/{Author,Tag,Category}Controller.php` | `ApiRateLimiter` 及对应测试在提交 `d43115aa`（PR `#35`）中被删除后，`origin/main` 上 API 速率限制完全缺失；叠加 5 MB 正文上限、未转义 `LIKE '%...%'` 全表扫描与无上限 `per_page`/`limit`，极易引发 DoS。 | `MR-FHA-03-RATE-LIMITING-RBAC-IDOR-AND-QUERY-HARDENING` |
| **`SEC-FHA-04`** | **高危 (HIGH)** | `app/Http/Middleware/OptionalAuthSanctum.php:26-52`；`app/Http/Controllers/AuthController.php:138-140`；`config/sanctum.php:55` | `OptionalAuthSanctum` 从未检查 `$accessToken->expires_at` 或 `config('sanctum.expiration')`，导致过期 1 小时令牌在所有 `auth.optional` 路由上无限期有效并可查看待审内容。 | `MR-FHA-01-OAUTH-PKCE-STATE-AND-BFF-SESSION-EXCHANGE` |
| **`SEC-FHA-05`** | **高危 (HIGH)** | `app/Http/Controllers/Api/QuestionController.php:24-26,119-130,172`；`CategoryController.php:95-104`；`app/Services/ActivityService.php:33-37` | 未发布内容 IDOR 泄露链：`QuestionController::show` 跳过 `QuestionPolicy::view` 并预加载未发布评论；`CategoryController::questions` 遗漏 `->published()`；`/api/dashboard/activity` 公开暴露未发布条目的 slug。 | `MR-FHA-03-RATE-LIMITING-RBAC-IDOR-AND-QUERY-HARDENING` |
| **`SEC-FHA-06`** | **高危 (HIGH)** | `app/Policies/CommentPolicy.php:77-96`；`QuestionController.php:414-437`；`AuthorController.php:36-42,114-120`；`DashboardController.php:47,110,189,255,291` | `CommentPolicy::publish` 死代码授权绕过允许任意 2 级用户发布自己或更高等级用户的评论；`QuestionController::processTags` 绕过管理员专属 `TagPolicy::create`；`AuthorController::index` 通过 `orWhere('email','like',...)` 暴露公开邮箱枚举并泄露原始 `$e->getMessage()`。 | `MR-FHA-03-RATE-LIMITING-RBAC-IDOR-AND-QUERY-HARDENING` |
| **`SEC-FHA-07`** | **中危 (MEDIUM)** | `docker-compose.yml:33,47-48,81,112-144`；`config/reverb.php:85`；`routes/web.php:8-10`；`bootstrap/app.php:20`；`.github/workflows/metarang-core.yml:37`；`composer.json:3-7,20` | 生产 `docker-compose.yml` 使用弱默认密钥运行 `php artisan serve` 并暴露未使用的 Reverb（`allowed_origins: ['*']`）；`routes/web.php:9` 泄露 Laravel 版本；全局 `StartSession` 为无状态 API 分配会话；`ai-spec-gate` 的 `needs` 缺少 `security-gate`；`composer.json` 声明 `MIT` 且将 `ybazli/faker` 放在生产 `require`；Git 跟踪了 `build/junit.xml`。 | `MR-FHA-04`、`MR-FHA-05` |
| **`TEST-FHA-01` / `PERF-FHA-01` / `DEBT-FHA-01`** | **高 / 中** | `QuestionSecurityTest.php:99`；`QuestionResource.php:58-101`；`OptionalAuthSanctum.php:51`；`.env.example` | 安全测试反向断言未过滤 `<script>` 的持久化；严重 N+1 策略与投票查询（每行 2–6 次额外 SQL）+ GET 请求同步写入 `last_used_at`；`.env.example` 缺失 OAuth/FTP/Reverb 变量并存在 `FQHUB_FRONTEND_URL` 与 `FRONTEND_APP_URL` 分裂。 | `MR-FHA-02`、`MR-FHA-04`、`MR-FHA-05` |

### 4.3 REST API 调用示例

```bash
# 1. 发起时间隧道统一身份认证 (Time-Tunnel SSO) OAuth 登录
curl -s -X POST "https://api.faqhub.ir/api/auth/redirect" \
  -H "Accept: application/json" \
  -H "Content-Type: application/json" \
  -d '{"intended_url":"https://faqhub.ir/questions"}'

# 2. 获取已认证公民资料（严格执行 auth:sanctum 1 小时过期校验）
curl -s "https://api.faqhub.ir/api/auth/me" \
  -H "Accept: application/json" \
  -H "Authorization: Bearer ${SANCTUM_TOKEN}"

# 3. 搜索已发布问题（ai-mcp-server 集成的目标端点）
curl -s "https://api.faqhub.ir/api/questions/search?q=metarang&per_page=15" \
  -H "Accept: application/json"

# 4. 发布新问题（已认证公民）
curl -s -X POST "https://api.faqhub.ir/api/questions" \
  -H "Accept: application/json" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer ${SANCTUM_TOKEN}" \
  -d '{"title":"4 级公民审核机制如何运作？","content":"<p>问题正文</p>","category_id":1,"tags":["governance","levels"]}'

# 5. 对问题投赞成票（返回顶层 {upvotes, downvotes, user_vote}）
curl -s -X POST "https://api.faqhub.ir/api/questions/1/vote" \
  -H "Accept: application/json" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer ${SANCTUM_TOKEN}" \
  -d '{"type":"up"}'

# 6. 审核发布低等级公民的待审问题（等级 >= 2 的审核员）
curl -s -X POST "https://api.faqhub.ir/api/questions/1/publish" \
  -H "Accept: application/json" \
  -H "Authorization: Bearer ${MODERATOR_TOKEN}"
```

---

## 5. 精确安装、迁移、启动、代码风格检查与测试命令

> **运行时前提条件：** `composer.json` 要求 **PHP `^8.4`** 及 `pdo_mysql` / `pdo_sqlite`、`mbstring`、`xml`、`dom`、`curl`、`gd`、`redis` 扩展，外加 Composer 2.x。运行 PHP 8.3 的宿主机无法直接安装依赖或执行测试，需升级至 PHP 8.4 或使用本仓库 Docker Compose 栈。

### 5.1 本地裸机开发（PHP 8.4 + Composer）

```bash
# 1. 基于锁文件确定性安装 PHP 依赖
composer install --prefer-dist --no-interaction

# 2. 创建环境变量文件并生成 Laravel 应用密钥
cp .env.example .env
php artisan key:generate

# 3. 执行数据库迁移（及可选的波斯语开发种子数据）
php artisan migrate
php artisan db:seed --class=PersianDataSeeder

# 4. 创建公共存储软链接（头像与上传资源）
php artisan storage:link

# 5. 启动本地开发服务器（端口 8000）或完整并发开发栈
php artisan serve --host=127.0.0.1 --port=8000
# composer.json 内置的一体化开发启动命令：
composer run dev
```

### 5.2 Docker Compose 栈（本地开发与生产编排校验）

```bash
# 启动完整本地开发栈（PHP 8.4 app、MySQL 8.4、Redis 7、队列 Worker、调度器）
docker compose -f docker-compose.dev.yml up --build -d

# 校验生产 Dokploy Compose 配置（PHP-FPM + Nginx 迁移计划见 MR-FHA-04）
docker compose config

# 在 PHP 8.4 容器内执行迁移与测试套件
docker compose -f docker-compose.dev.yml exec app php artisan migrate --force
docker compose -f docker-compose.dev.yml exec app php artisan test
```

### 5.3 强制代码风格（Pint）与 PHPUnit 验证命令

```bash
# 1. 验证 Laravel Pint 代码风格合规（要求零差异）
vendor/bin/pint --test

# 2. 运行完整 PHPUnit 12 测试套件（97 个测试文件 / 897 个测试方法 / 923 个用例）
php artisan test

# 3. Composer 标准测试入口（清除配置缓存后运行 php artisan test）
composer test

# 4. 使用 ParaTest 并行执行测试（可选加速）
php artisan test --parallel
```

---

## 6. 环境变量与运行时配置矩阵

`faqhub-api` 通过 `config/{app,database,services,sanctum,filesystems,reverb,sentry}.php` 与 `docker-compose.yml` 读取 `.env` 配置。请注意 `.env.example` 目前缺少部分 `OAUTH_*`、`FTP_*`、`REVERB_*` 键，且使用 `FQHUB_FRONTEND_URL`，而 `config/services.php:42` 读取的是 `FRONTEND_APP_URL`（统一修复已归入 `MR-FHA-05`）。

| 变量分组 | 环境变量键 | 默认值 / 格式 | 用途与安全说明 |
| :--- | :--- | :--- | :--- |
| **核心应用配置** | `APP_NAME`、`APP_ENV`、`APP_KEY`、`APP_DEBUG`、`APP_URL`、`APP_LOCALE`、`APP_FALLBACK_LOCALE` | `local` / `production`，生产 `APP_DEBUG=false`，`APP_URL=https://api.faqhub.ir` | Laravel 核心引导；`APP_URL` 用于构造 OAuth 回调地址（`APP_URL/auth/callback`）与公共文件 URL。 |
| **前端源站变量分裂** | `FRONTEND_APP_URL` *（由 `config/services.php:42` 读取）*<br>`FQHUB_FRONTEND_URL` *（位于 `.env.example:6`）* | `https://faqhub.ir`（生产）/ `http://localhost:3000`（开发） | 控制 OAuth 登录后的重定向基础地址。在 `MR-FHA-05` 合并前需同时配置**两个**变量。 |
| **时间隧道 SSO OAuth** | `OAUTH_SERVER_URL`、`OAUTH_CLIENT_ID`、`OAUTH_CLIENT_SECRET` | `https://accounts.irpsc.com` + 密钥库注入值 | 连接 `AuthController` 与 `WORLD-OF-METARANG/sso-core`（`/oauth/authorize`、`/oauth/token`、`/api/user`）。严禁提交真实密钥。 |
| **Sanctum API 令牌** | `SANCTUM_TOKEN_EXPIRATION`、`SANCTUM_STATEFUL_DOMAINS`、`SANCTUM_TOKEN_PREFIX` | `43200`（`config/sanctum.php:55` 中为 30 天） | 控制 Bearer 令牌有效期与 SPA 域名。当前与 `AuthController.php:138` 硬编码的 `now()->addHour()` 存在脱节（`SEC-FHA-04`）。 |
| **关系型数据库** | `DB_CONNECTION`、`DB_HOST`、`DB_PORT`、`DB_DATABASE`、`DB_USERNAME`、`DB_PASSWORD`、`DB_ROOT_PASSWORD` | `sqlite`（`.env.example`）/ MySQL `8.4`（Docker 中 `faqhub-mysql:3306`） | 存储问题、回答、评论、投票、用户与 `activity_log` 的主数据库。务必覆盖 Docker 默认弱口令。 |
| **Redis、缓存与队列** | `REDIS_CLIENT`、`REDIS_HOST`、`REDIS_PORT`、`REDIS_PASSWORD`、`CACHE_STORE`、`QUEUE_CONNECTION`、`SESSION_DRIVER` | `phpredis`，`127.0.0.1:6379`（Docker 中 `faqhub-redis`），生产使用 `redis` | 支撑缓存（`oauth_state`）、异步队列任务（`FetchUserLevel`、`LoginNotification`、`GenerateSitemaps`）与会话。 |
| **存储、FTP 与站点地图** | `FILESYSTEM_DISK`、`FTP_HOST`、`FTP_USERNAME`、`FTP_PASSWORD`、`FAQHUB_STATIC_PATH`、`SITEMAPS_HOST_PATH` | `local` / `public` / `ftp`；`./data/faqhub/sitemaps` | 头像存储（`storage/app/public/avatars`）、远程 FTP 磁盘（`league/flysystem-ftp`）与 XML 站点地图输出目录。 |
| **Reverb WebSocket（未使用）** | `BROADCAST_CONNECTION`、`REVERB_APP_ID`、`REVERB_APP_KEY`、`REVERB_APP_SECRET`、`REVERB_HOST`、`REVERB_PORT`、`REVERB_SCHEME`、`REVERB_SERVER_HOST`、`REVERB_SERVER_PORT` | `log`（开发）/ `reverb`（Docker `:8080`） | 当前代码存在 **0 个 `ShouldBroadcast` 事件**；`config/reverb.php:85` 设为 `allowed_origins: ['*']`。按 `MR-FHA-04` 停用或收紧。 |
| **可观测性 (Sentry)** | `SENTRY_LARAVEL_DSN`、`SENTRY_TRACES_SAMPLE_RATE`、`SENTRY_PROFILES_SAMPLE_RATE`、`SENTRY_ENABLE_LOGS`、`SENTRY_SEND_DEFAULT_PII`、`LOG_CHANNEL`、`LOG_STACK` | 自托管 `sentry.irpsc.com`，`SENTRY_SEND_DEFAULT_PII=false` | 通过 `bootstrap/app.php`（`Sentry\Laravel\Integration`）捕获未处理异常并输出结构化 `stderr`/`sentry_logs` 日志。 |

---

## 7. `ci-actions@v2` 四重零妥协质量门禁

所有指向 `main` 或 `staging` 的 Pull Request 均由 `.github/workflows/metarang-core.yml` 调用 `WORLD-OF-METARANG/ci-actions@v2` 执行 **ci-actions@v2 四重零妥协质量门禁**（外加 `domain-pr-gates`、`main` 分支 `semantic-release` 以及 Issue `issue-guard`）：

1. **`governance` (`reusable-pr-governance.yml@v2`):** 强制执行 Conventional Commits、`git commit -s` DCO 签署、有效 `Citizen-ID`（`HM-\d{4,10}`）、关联 `WORLD-OF-METARANG/task-hub` `Task-UID`，以及在四段式双语 PR 模板中勾选 DCO 与 `GNU AGPL-3.0` 法律声明。
2. **`auto-ci` (`reusable-auto-ci.yml@v2`) 与 `domain-pr-gates`:** 执行自动化仓库校验、PHP 代码风格检查（`vendor/bin/pint --test`）、PHPUnit 测试（`composer test` / `php artisan test`）以及严格 `LF`（`\n`）换行符检查。
3. **`security-gate` (`reusable-security-gate.yml@v2`):** 运行 `Gitleaks` 密钥扫描、`Semgrep SAST` 静态安全分析、`Trivy` 依赖与容器漏洞扫描、第三方 GitHub Actions 40 位 Commit SHA 锁定、显式密钥传递（禁止 `secrets: inherit`），并严禁任何内联静态分析或密钥扫描器绕过指令。
4. **`ai-spec-gate` (`reusable-ai-spec-gate.yml@v2`):** 通过 `gemini-spec-hard-gate` 校验改动与关联 `task-hub` 规范的一致性。

> **活跃 CI 加固说明 (`SEC-FHA-07` / `MR-FHA-05`):** 在基线 `origin/main` 上，`.github/workflows/metarang-core.yml:37` 将 `ai-spec-gate.needs` 设为 `[governance]` 而非 `[governance, security-gate]`（存在与 `agent-redteam` 并发触发 Gemini `429` 限流冲突的风险），且顶层授予过宽 `write` 权限。两项均已纳入 `MR-FHA-05-CONTRACT-PARITY-OPENAPI-MCP-AND-CI-SYNC` 原子修复。

---

## 8. `task-hub` Issue-First 工作流与 XP 贡献归属

严禁直接向 `main` 分支提交。所有工程、安全与文档贡献均须遵循 **Metarang 国际开源元宇宙** Issue-First 协议，以便在 **XP 贡献积分账本与国际工程履历** 中获得可验证记录：

1. **认领已批准的枢纽任务：** 从 [`WORLD-OF-METARANG/task-hub`](https://github.com/WORLD-OF-METARANG/task-hub) 中的活跃 `Task-UID` 启动工作——第三波后端文档对应父枢纽任务 [`WORLD-OF-METARANG/task-hub#106`](https://github.com/WORLD-OF-METARANG/task-hub/issues/106)（`MR-README-03-WAVE3`）及仓库子任务 [`WORLD-OF-METARANG/faqhub-api#42`](https://github.com/WORLD-OF-METARANG/faqhub-api/issues/42)——或认领已审计的安全与契约整改包（`MR-FHA-01` 至 `MR-FHA-05`）。
2. **推送前子任务挂载与影响半径核查：** 推送任何特性分支前，确保仓库子任务已指派并挂载至波次父任务，同时查阅 `GEMINI.md` 与 `code-graph/snapshots/repos/faqhub-api.symbols.json`，评估对 `faqhub-web`、`sso-core`、`ai-mcp-server` 与 `shared-contracts` 的跨仓库影响。
3. **DCO 签署、7 语言同步与双语交接：** 所有提交使用 `git commit -s` 签署，在 `docs/tasks/<TASK-UID>/README.md` 记录英/波双语交接文档，保持根目录 `README.md` 与 `docs/i18n/README.{fa,ar,ru,zh,tr,ja}.md` 全深度一致，并在四段式 PR 正文中填写 `Task-UID`、`Citizen-ID`（`HM-2000001`）与 `Closes WORLD-OF-METARANG/faqhub-api#<issue>`。
4. **通过映射 Bale 工作组协同：** 自动化 PR 治理与 XP 通知路由至 `repo:faqhub-api`（`github-bale-router/kv-seed.json` 中 `team_chat_id: 5592462467`）。
5. **五大治理金库 (Governance Vaults) 交叉索引：**
   - **金库 1 — 深度取证审计档案 (`audit-engine`):** [`audit-engine/catalog/backend-distributed/faqhub-api/FORENSIC_DOSSIER.md`](https://github.com/WORLD-OF-METARANG/audit-engine/blob/main/catalog/backend-distributed/faqhub-api/FORENSIC_DOSSIER.md) · [`technical-analysis.json`](https://github.com/WORLD-OF-METARANG/audit-engine/blob/main/catalog/backend-distributed/faqhub-api/technical-analysis.json)
   - **金库 2 — AST 符号快照 (`code-graph`):** [`code-graph/snapshots/repos/faqhub-api.symbols.json`](https://github.com/WORLD-OF-METARANG/code-graph/blob/main/snapshots/repos/faqhub-api.symbols.json)
   - **金库 3 — 标准智能体上下文指南 (`repo-topology`):** [`repo-topology/topology/agents-guides/faqhub-api.GEMINI.md`](https://github.com/WORLD-OF-METARANG/repo-topology/blob/main/topology/agents-guides/faqhub-api.GEMINI.md)
   - **金库 4 — 执行级架构宪章 (`executive-specs`):** [`executive-specs/architecture/dossiers/backend-distributed/faqhub-api-charter.md`](https://github.com/WORLD-OF-METARANG/executive-specs/blob/main/architecture/dossiers/backend-distributed/faqhub-api-charter.md)
   - **金库 5 — GEO 与 AI 爬虫知识档案 (`metarang-media`):** [`metarang-media/geo-dossiers/faqhub-api.md`](https://github.com/WORLD-OF-METARANG/metarang-media/blob/main/geo-dossiers/faqhub-api.md)

---

<!-- METARANG-GOV-GRAPH:START -->
## 实时治理、跨仓库拓扑与主表（Master Sheet）图谱

![GOV-STAGE-11](https://img.shields.io/badge/GOV--STAGE--11-staging_%E2%86%92_Dokploy_%2B_k6_%E2%86%92_main-0ea5e9)

- **规范角色与架构层:** `faqhub-api` · `backend` / `backend-distributed` (`ci_profile: php-laravel`) — Laravel REST API for multilingual citizen knowledge base & Q&A workflows | سرویس API پایگاه دانش و پرسش‌وپاسخ شهروندان متارنگ با Laravel
- **GOV-STAGE-11 交付路径:** `staging -> Dokploy Stage + Grafana k6 (AUD-05) -> main` (`dokploy_stage_enabled: true`)
- **治理控制平面仓库:** [`.github`](https://github.com/WORLD-OF-METARANG/.github) · [`task-hub`](https://github.com/WORLD-OF-METARANG/task-hub) · [`ci-actions`](https://github.com/WORLD-OF-METARANG/ci-actions) · [`executive-specs`](https://github.com/WORLD-OF-METARANG/executive-specs) · [`repo-topology`](https://github.com/WORLD-OF-METARANG/repo-topology) · [`code-graph`](https://github.com/WORLD-OF-METARANG/code-graph) · [`audit-engine`](https://github.com/WORLD-OF-METARANG/audit-engine) · [`ai-mcp-server`](https://github.com/WORLD-OF-METARANG/ai-mcp-server) · [`github-bale-router`](https://github.com/WORLD-OF-METARANG/github-bale-router) · [`core-algorithms`](https://github.com/WORLD-OF-METARANG/core-algorithms) · [动态治理宪章 `v2.3.0`](https://github.com/WORLD-OF-METARANG/executive-specs/blob/main/constitution/governance-constitution.json)
- **上游提供方:** [`ci-actions`](https://github.com/WORLD-OF-METARANG/ci-actions) · [`core-microservices`](https://github.com/WORLD-OF-METARANG/core-microservices)
- **下游消费方（`LOCKSTEP` 协同节点）:** [`ai-mcp-server`](https://github.com/WORLD-OF-METARANG/ai-mcp-server) · [`faqhub-web`](https://github.com/WORLD-OF-METARANG/faqhub-web) · [`sso-web`](https://github.com/WORLD-OF-METARANG/sso-web) · [`web-nextjs`](https://github.com/WORLD-OF-METARANG/web-nextjs)
- **已编目核心算法（`GOV-ALGO-10`）:** [`ALG-XP-05`](https://github.com/WORLD-OF-METARANG/faqhub-api/blob/main/app/Http/Controllers/Api/AuthorController.php#L12-L12) (class AuthorController) · [中央注册表](https://github.com/WORLD-OF-METARANG/core-algorithms/blob/main/catalog/algorithms-registry.json)
- **10 标签页主 Google Sheet 实时公开链接（Commenter 权限）:** [1. `Discussions_Queue`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1003#gid=1003) · [2. `Repo_Registry`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=0#gid=0) · [3. `Issues_Queue`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1002#gid=1002) · [4. `Dashboard_Summary`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1001#gid=1001) · [5. `Repo_Readmes_Master`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=656180027#gid=656180027) · [6. `Org_Audit_Snapshots`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1005#gid=1005) · [7. `Contributors_Master`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=483767247#gid=483767247) · [8. `Forensic_Bugs_Tracker`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=491700838#gid=491700838) · [9. `Historical_Tasks_Catalog`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=25717900#gid=25717900) · [10. `Core_Algorithms_Registry`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1804485187#gid=1804485187)
<!-- METARANG-GOV-GRAPH:END -->
