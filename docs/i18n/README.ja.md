<!-- METARANG-7LANG-HEADER-START -->
<!-- METARANG-DOC-REV: 2026-12-20T20:32:07Z | c6fb05583e70 -->
<div itemscope itemtype="https://schema.org/SoftwareSourceCode">
  <meta itemprop="name" content="WORLD-OF-METARANG / faqhub-api" />
  <meta itemprop="codeRepository" content="https://github.com/WORLD-OF-METARANG/faqhub-api" />
  <meta itemprop="programmingLanguage" content="PHP 8.4, Laravel 13, Sanctum 4.3, MySQL 8.4, Redis 7" />
  <meta itemprop="version" content="AUDIT-v2026.12.19-R3" />
  <meta itemprop="inLanguage" content="ja-JP" />
</div>

![Audit Version](https://raw.githubusercontent.com/WORLD-OF-METARANG/audit-engine/main/badges/org-audit-version.svg) ![40-Repo Readiness](https://raw.githubusercontent.com/WORLD-OF-METARANG/audit-engine/main/badges/org-stability.svg) ![8 Operational Flows](https://raw.githubusercontent.com/WORLD-OF-METARANG/audit-engine/main/badges/org-operational-flows.svg)

**公式言語 (7/7):** [English](https://github.com/WORLD-OF-METARANG/faqhub-api/blob/main/README.md) · [فارسی](https://github.com/WORLD-OF-METARANG/faqhub-api/blob/main/docs/i18n/README.fa.md) · [العربية](https://github.com/WORLD-OF-METARANG/faqhub-api/blob/main/docs/i18n/README.ar.md) · [Русский](https://github.com/WORLD-OF-METARANG/faqhub-api/blob/main/docs/i18n/README.ru.md) · [简体中文](https://github.com/WORLD-OF-METARANG/faqhub-api/blob/main/docs/i18n/README.zh.md) · [Türkçe](https://github.com/WORLD-OF-METARANG/faqhub-api/blob/main/docs/i18n/README.tr.md) · [日本語](https://github.com/WORLD-OF-METARANG/faqhub-api/blob/main/docs/i18n/README.ja.md)
> **アーキテクチャ上の役割 (`backend-distributed` · `REPO-023`):** PHP 8.4、Laravel 13、Laravel Sanctum 4.3、Spatie Activitylog 5.0、MySQL 8.4、Redis 7、および 13 段階の市民モデレーションポリシーで構築され、`faqhub-web` を支える **Metarang オープンソースメタバース**公式コミュニティ Q&A・ナレッジベース REST API（`Anjoman-Ham / انجمن حم`、`api.faqhub.ir`）。
<!-- METARANG-7LANG-HEADER-END -->

# WORLD-OF-METARANG / `faqhub-api` (`REPO-023`)

40 リポジトリ構成のハイパースケール・オープンソースエコシステム **Metarang オープンソースメタバース**（`GNU AGPL-3.0`）における **Anjoman-Ham（`انجمن حم`）コミュニティ Q&A・ナレッジベース**（`api.faqhub.ir`）の公式バックエンド REST API です。**タイムトンネル統合認証 (Time-Tunnel SSO)** OAuth ログイン、Laravel Sanctum API トークン、13 段階の Metarang 市民モデレーション、ペルシア語／ジャラーリー暦バリデーション、アクティビティフィード、定期 XML サイトマップ生成を備え、`faqhub-web`（`faqhub.ir`）へサービスを提供します。

> **ドキュメント正確性に関する注記 (`AUDIT-v2026.12.19-R3`):** 本ソースコード準拠の完全版 README は、Laravel 12 + Vue 3 + PrimeVue + MIT のモノリシック SPA と誤って記述していた旧 README を完全に置き換えます。検証済み `origin/main`（`d897e832ee15686ece2f82cecc74155de9f4f557`）上の `faqhub-api` は、**`GNU AGPL-3.0-only`**（`LICENSE`）でライセンスされた**純粋なヘッドレス Laravel 13 / PHP 8.4 REST API** であり、分離された Next.js 15 フロントエンド（`WORLD-OF-METARANG/faqhub-web`）を支えています。

---

## 1. アーキテクチャ上の役割と 4D ガバナンス分類 (4D Taxonomy)

`WORLD-OF-METARANG/faqhub-api`（`REPO-023`）はリレーショナル Q&A ドメイン（質問、回答、ポリモーフィックコメント、賛否投票、タグ、カテゴリ、ピン留め、注目設定、回答の正当性認証、市民アクティビティフィード）を所管し、上流の `sso-core`（`accounts.irpsc.com`）と連携して **タイムトンネル統合認証 (Time-Tunnel SSO)** を実行するとともに、`api.metarang.com` と連携して非同期の市民レベル同期（`FetchUserLevel`）を行います。以下の全指標はベースラインコミット `d897e832ee15686ece2f82cecc74155de9f4f557`（`AUDIT-v2026.12.19-R3`）から直接検証されています。

| ガバナンス次元 | ソースコード検証済み実測値 (Ground-Truth) | 公式根拠 |
| :--- | :--- | :--- |
| **リポジトリ ID とスラッグ** | `REPO-023` · `WORLD-OF-METARANG/faqhub-api` (`world-of-metarang/faqhub-api`) | `audit-engine/catalog/index-40-repos.json` |
| **次元 1 — 技術領域ブランチ** | `backend-distributed`（分散バックエンド設計） | `audit-engine/catalog/index-40-repos.json` |
| **次元 2 — 実行プレーン (Plane)** | `Backend-Go-Laravel` (`laravel13-php84-qa-knowledge-api`) | `audit-engine/catalog/index-40-repos.json` |
| **次元 3 — 重要度ティア (Tier)** | `Tier-3-Experience-Edge` | `audit-engine/catalog/index-40-repos.json` |
| **次元 4 — 監査版と成熟度** | `AUDIT-v2026.12.19-R3` · 監査成熟度スコア **`89%`** | `audit-engine` フォレンジック保管庫 |
| **ベースラインコミット SHA (`origin/main`)** | `d897e832ee15686ece2f82cecc74155de9f4f557` | `git rev-parse origin/main` |
| **主要ランタイムスタック** | PHP `^8.4`、Laravel `^13.0`、Sanctum `^4.3`、Reverb `^1.10`（未使用）、Spatie Activitylog `^5.0`、Spatie Sitemap `^8.2`、Flysystem FTP `^3.0`、Sentry `^4.0`、MySQL `8.4`、Redis `7` | `composer.json`、`docker-compose.yml` |
| **コードベース規模** | **`365`** 追跡ファイル（`141` モジュールに `13,475` 非テストコード行、総コード `30,083` 行） | 直接 AST・Git スキャン |
| **公開エクスポートシンボル** | `141` 非テストソース・ワークフローモジュール全体で **`373`** インデックス済みシンボル | `code-graph/snapshots/repos/faqhub-api.symbols.json` |
| **自動テストスイート** | **`97`** テストファイル（`60` Feature + `28` Unit = `88` テストクラス、**`897`** テストメソッド、**`923`** DataProvider ケース、`16,608` テスト行；PHPUnit `^12.0` + ParaTest `^7.20`） | PHPUnit スイート直接スキャン |
| **ライセンスとコード所有者** | **`GNU AGPL-3.0-only`**（`LICENSE`；`composer.json` 内の古い `MIT` 表記は `MR-FHA-05` で追跡） · グローバル CODEOWNER `@hosseinqadiri` | `LICENSE`、`.github/CODEOWNERS` |
| **アトミックロック連携先 (`Atomic-Lock Peers`)** | `faqhub-web`、`sso-core`、`ai-mcp-server`、`shared-contracts`、`ci-actions` | リポジトリ間依存メッシュ |
| **対応 Bale ワーキンググループ** | `repo:faqhub-api` (`team_chat_id: 5592462467`) | `github-bale-router/kv-seed.json` |

---

## 2. リポジトリ間アーキテクチャと実行トポロジー

`faqhub-api` は、Web および AI コンシューマー（`faqhub-web`、`ai-mcp-server`）とコア認証・レベル基盤（`sso-core`、`api.metarang.com`、MySQL 8.4、Redis 7）の間のエクスペリエンス・エッジ（`Experience-Edge`）バックエンド層に位置します。以下の図は `origin/main` の実測ランタイムトポロジーを示し、`MR-FHA-01..05` で改修予定のリポジトリ間セキュリティおよび契約ギャップを透明に可視化しています。

### 2.1 リポジトリ間トポロジーと影響範囲フローチャート

```mermaid
flowchart LR
    subgraph Consumers["フロントエンドおよび AI コンシューマー"]
        WEB["faqhub-web (Next.js 15)\n8件の契約不一致 + SEC-FHW-01"]
        MCP["ai-mcp-server (Edge Worker)\nアトミック連携先 (ライブ API 呼出 0件)"]
    end

    subgraph FAQAPI["faqhub-api (Laravel 13 · PHP 8.4 · REPO-023)"]
        AUTH["AuthController (/api/auth/*)\nグローバル oauth_state · PKCE なし · #token="]
        OPT["OptionalAuthSanctum\nexpires_at を未検証!"]
        QA["Questions · Answers · Comments · Votes\nvalidated() の XSS 無害化を迂回"]
        POL["13段階市民ポリシー\nCommentPolicy デッドコード · IDOR 漏洩"]
        DASH["Categories · Tags · Authors · Dashboard\nレート制限 0 · 無制限ページネーション"]
    end

    subgraph Infra["上流基盤・ストレージ"]
        SSO["sso-core (タイムトンネル OAuth)"]
        META["api.metarang.com\nFetchUserLevel ジョブ"]
        DB["MySQL 8.4 + Redis 7\nグローバル StartSession 負荷"]
        REV["Reverb :8080 (未使用)\nallowed_origins: ['*']"]
    end

    WEB --> AUTH & OPT & QA & DASH
    MCP -. "静的 /?s= リンク (ライブ呼出なし)" .-> FAQAPI
    AUTH --> SSO
    QA --> POL
    QA & DASH --> DB
    FAQAPI --> META
    FAQAPI -. "Broadcast イベント 0件" .-> REV
```

### 2.2 運用実行シーケンス（タイムトンネル OAuth とコンテンツ参照）

```mermaid
sequenceDiagram
    autonumber
    actor Citizen as 市民ブラウザ (faqhub-web)
    participant Web as faqhub-web (Next.js BFF/SSR)
    participant API as faqhub-api (Laravel 13)
    participant SSO as sso-core (タイムトンネル OAuth)
    participant Meta as api.metarang.com
    participant DB as MySQL 8.4 / Redis 7

    Citizen->>API: POST /api/auth/redirect
    API->>DB: cache()->put('oauth_state', random) (グローバルキー! PKCE なし)
    API-->>Citizen: リダイレクト URL -> sso-core /oauth/authorize
    Citizen->>SSO: ログイン承認
    SSO-->>API: GET /auth/callback?code=...&state=...
    API->>SSO: 認可コード交換 -> /oauth/token および /api/user
    API->>DB: 1時間有効の Sanctum トークン発行 + OAuth トークン平文保存
    API->>Meta: FetchUserLevel(user) をキュー投入 -> GET /api/user/{code}/level
    API-->>Web: 302 リダイレクト -> FRONTEND_URL#token=<plainTextToken> (SEC-FHW-01 の原因)
    Web->>API: GET /api/auth/me (auth:sanctum -> 1時間失効を厳格適用)
    Web->>API: GET /api/questions/{slug} (OptionalAuthSanctum -> 失効を無視!)
    API-->>Web: 質問 JSON + 未公開コメント
```

---

## 3. コードベース解剖、全ルート群およびエクスポートシンボル一覧

API サーフェスは **`routes/api.php` 内の 47 ルート宣言**（`tags`、`categories`、`authors` の `apiResource` 展開により合計 **56 HTTP REST エンドポイント**）に加え、`routes/web.php` の **`GET /auth/callback`** およびキャッチオールルート、`bootstrap/app.php` で設定された Laravel ヘルスチェック **`GET /up`** で構成されます。

### 3.1 完全 API・Web ルート群（`routes/api.php` および `routes/web.php`）

| ドメイン群 | HTTP メソッドとエンドポイントパターン | コントローラとアクション | 認証・ガード態勢（`origin/main` 検証済み） |
| :--- | :--- | :--- | :--- |
| **タイムトンネル統合認証 (SSO)**（3 API + 1 Web） | `POST /api/auth/redirect`<br>`GET /auth/callback` *(web)*<br>`GET /api/auth/me`<br>`POST /api/auth/logout` | `AuthController::{redirect, callback, me, logout}` | `redirect`: `guest`、`me`/`logout`: `auth:sanctum`、`callback`: キャッシュから `oauth_state` を取得する Web ルート |
| **質問検索・CRUD**（8 ルート） | `GET /api/questions/recommended`、`GET /api/questions/popular`、`GET /api/questions/search`<br>`GET /api/questions`、`POST /api/questions`、`GET /api/questions/{question:slug}`、`PUT /api/questions/{question}`、`DELETE /api/questions/{question}` | `DashboardController::{recommendedQuestions, popularQuestions}`<br>`QuestionController::{search, index, store, show, update, destroy}` | 参照は `auth.optional`（`OptionalAuthSanctum`）または公開、更新系はコンストラクタで `auth:sanctum` + `QuestionPolicy` |
| **質問モデレーション・キュレーション**（5 ルート） | `POST /api/questions/{question}/publish`<br>`POST /api/questions/{question}/pin`、`DELETE /api/questions/{question}/pin`<br>`POST /api/questions/{question}/feature`、`DELETE /api/questions/{question}/feature` | `QuestionController::{publish, pin, unpin, feature, unfeature}` | `auth:sanctum` + 13 段階 `QuestionPolicy`（`publish` >= L2、`feature`/`unfeature` >= L4・上限 2 件） |
| **回答および正当性認証**（6 ルート） | `GET /api/questions/{question:id}/answers`、`POST /api/questions/{question:id}/answers`<br>`PUT /api/answers/{answer}`、`DELETE /api/answers/{answer}`<br>`POST /api/answers/{answer}/publish`、`POST /api/answers/{answer}/toggle-correctness` | `AnswerController::{index, store, update, destroy, publish, toggleCorrectness}` | 参照は `auth.optional`、更新は `auth:sanctum` + `AnswerPolicy`（`publish` > L2、`markAsCorrect` >= L4、`markAsNormal` >= L5） |
| **ポリモーフィックコメント**（7 ルート） | `GET /api/questions/{question}/comments`、`GET /api/answers/{answer}/comments`<br>`POST /api/questions/{question}/comments`、`POST /api/answers/{answer}/comments`<br>`PUT /api/comments/{comment}`、`DELETE /api/comments/{comment}`、`POST /api/comments/{comment}/publish` | `CommentController::{index, store, update, destroy, publish}` | 参照は `auth.optional`、更新は `auth:sanctum` + `CommentPolicy`（`publish()` 内のデッドコード迂回 `SEC-FHA-06` に注意） |
| **統合投票**（3 ルート） | `POST /api/questions/{question}/vote`<br>`POST /api/answers/{answer}/vote`<br>`POST /api/comments/{comment}/vote` | `QuestionController::vote`、`AnswerController::vote`、`CommentController::vote` | `auth:sanctum`、トップレベル JSON `{upvotes, downvotes, user_vote}` を返却 |
| **カテゴリ**（2 宣言 / 7 エンドポイント） | `GET /api/categories/popular`<br>`GET /api/categories/{category:slug}/questions`<br>`slug` スコープの `apiResource('categories')`（`index`, `store`, `show`, `update`, `destroy`） | `CategoryController::{popular, questions, index, store, show, update, destroy}` | 公開参照（`SEC-FHA-05`: `questions` で `->published()` 欠落）、更新は管理者保護 |
| **タグ**（2 宣言 / 6 エンドポイント） | `GET /api/tags/{tag:slug}/questions`<br>`slug` スコープの `apiResource('tags')`（`index`, `store`, `show`, `update`, `destroy`） | `TagController::{questions, index, store, show, update, destroy}` | 公開参照、直接 CRUD は管理者 `TagPolicy`（`QuestionController::processTags` で迂回、詳細は `SEC-FHA-06`） |
| **著者ディレクトリ**（2 宣言 / 3 エンドポイント） | `username` スコープの `apiResource('authors')->only(['index', 'show'])`<br>`GET /api/authors/{user:username}/questions` | `AuthorController::{index, show, questions}` | 公開参照（`SEC-FHA-06`: `index` がメール部分一致検索を許可し `$e->getMessage()` を露出） |
| **認証済み市民プロフィール**（5 ルート） | `GET /api/user/profile`、`GET /api/user/stats`、`GET /api/user/activity`<br>`POST /api/user/update-image`、`POST /api/user/settings` | `UserController::{profile, stats, activity, updateImage, updateSettings}` | `auth:sanctum` グループで厳格保護、`updateImage` は `SecureImage` ルールで検証 |
| **ダッシュボードとヘルスチェック**（3 API + 2 Web/System） | `GET /api/dashboard/stats`、`GET /api/dashboard/active-users`、`GET /api/dashboard/activity`<br>`GET /up` *(ヘルス)*、`GET /{any}` *(`app()->version()` を返却)* | `DashboardController::{stats, activeUsers, activity}` | 公開エンドポイント（`/dashboard/activity` 未公開スラッグ漏洩 `SEC-FHA-05`、`routes/web.php:9` バージョン露出 `SEC-FHA-07`） |

### 3.2 コアモジュール、13 段階モデレーションポリシーおよびエクスポートシンボル（`373` シンボル）

| モジュールパス | 行数 | 主なエクスポートシンボル | アーキテクチャ責務と監査済みガードレール |
| :--- | :---: | :--- | :--- |
| `app/Http/Controllers/AuthController.php` | 331 | `AuthController`、`redirect`、`callback`、`me`、`logout` | `sso-core` とのタイムトンネル OAuth ログイン、ユーザー同期、`FetchUserLevel` 投入、`LoginNotification` 通知、1 時間有効の Sanctum トークン発行を制御（`SEC-FHA-01` 参照）。 |
| `app/Http/Middleware/OptionalAuthSanctum.php` | 57 | `OptionalAuthSanctum`、`handle` | `bootstrap/app.php` で `auth.optional` として登録。ゲストを拒否せず Bearer トークンを解決するが、現在 `expires_at` / `sanctum.expiration` 検証を欠き（`SEC-FHA-04`）、`last_used_at` を同期書き込みする（`PERF-FHA-01`）。 |
| `app/Services/HtmlSanitizer.php` | 393 | `HtmlSanitizer`、`sanitize`、`escape` | FormRequest の `validated()` 内で呼び出される DOMDocument ベースの HTML サニタイザ。`unwrapNode()` 子ノードスキップ、`div#sanitizer-wrapper`、`data:image/svg+xml` 迂回を含む（`SEC-FHA-02`）。 |
| `app/Services/QuestionFilterService.php` | 181 | `QuestionFilterService`、`filter`、`getPaginatedQuestions` | ページネーション付き質問一覧に対し、検索語・カテゴリ・タグ・解決/未回答・公開範囲・並び順（`created_at`、票数、回答数、閲覧数）を適用。 |
| `app/Services/ActivityService.php` | 316 | `ActivityService`、`getActivities`、`hasMoreActivities`、`getActivityStats` | Spatie `activity_log` を市民・ダッシュボードのアクティビティタイムラインへ集約（`SEC-FHA-05`: 未公開質問スラッグを露出）。 |
| `app/Services/ActivityLogger.php` | 247 | `ActivityLogger`、`logQuestionCreated`、`logAnswerCreated`、`logCommentCreated`、`logVote`、`logPublishing`、`logFeaturing`、`logUnfeaturing`、`logAnswerCorrectness` | 全 Q&A ライフサイクル変更に対して `spatie/laravel-activitylog` をラップする集中ドメイン監査ロガー。 |
| `app/Rules/SecureImage.php` | 387 | `SecureImage`、`validate` | `POST /api/user/update-image` 向けに画像解像度・MIME/マジックバイト署名・ペイロード安全性を検証する高度なアバターバリデータ。 |
| `app/Jobs/FetchUserLevel.php` | 62 | `FetchUserLevel`、`handle` | OAuth ログイン時に `https://api.metarang.com/api/user/{code}/level` を呼び出し、13 段階市民ランク（`level`）同期と昇格時の `score` 加算を実行するキュージョブ。 |
| `app/Jobs/GenerateSitemaps.php` | 266 | `GenerateSitemaps`、`handle` | `spatie/laravel-sitemap` を用いて `public/sitemaps`（`SITEMAPS_HOST_PATH`）へ XML サイトマップを定期生成するジョブ。 |
| `app/Policies/QuestionPolicy.php` | 172 | `QuestionPolicy`、`viewAny`、`view`、`create`、`update`、`delete`、`publish`、`feature`、`unfeature` | 質問の 13 段階市民モデレーション：未公開編集/削除は投稿者のみ、`publish` はレベル >= 2、`feature`/`unfeature` はレベル >= 4（生涯枠 2 件）。 |
| `app/Policies/AnswerPolicy.php` | 122 | `AnswerPolicy`、`update`、`delete`、`publish`、`toggleCorrectness` | 回答の 13 段階モデレーション：`publish` はレベル > 2 かつ投稿者より厳密上位、`markAsCorrect` はレベル >= 4（枠 = レベル値）、`markAsNormal` はレベル >= 5 で自身が認証した回答の取消を禁止。 |
| `app/Policies/CommentPolicy.php` | 98 | `CommentPolicy`、`viewAny`、`view`、`create`、`update`、`delete`、`publish` | コメントモデレーションポリシー。82–84 行目が `$user->level >= 2` で無条件に `true` を返すため、87–94 行目の所有者/上位チェックが到達不能デッドコード化（`SEC-FHA-06`）。 |
| `app/Models/User.php` | 286 | `User`、`getImageUrlAttribute`、`getLevelNameAttribute`、`isAdmin`、`questions`、`publishedQuestions`、`answers`、`comments`、`votes`、`verifications` | Metarang の **13 段階ペルシア語市民レベル体系**を実装：`1: شهروند`、`2: خبرنگار`、`3: مشارکت کننده`、`4: توسعه دهنده`、`5: بازرس`、`6: تاجر`、`7: وکیل`、`8: شورای شهر`、`9: شهردار`、`10: فرماندار`、`11: وزیر`、`12: قاضی`、`13: قانون گذار`。 |
| `app/Models/{Question,Answer,Comment}.php` | 654 | `Question`、`Answer`、`Comment`（`scopePublished`、`scopeVisible`、`votes`、`upVotes`、`downVotes`、`publisher`、`tags`、`commentable`） | ポリモーフィック投票/コメント、公開承認者属性、可視性スコープを備える中核リレーショナル Eloquent モデル。 |
| `app/Http/Controllers/Api/{Question,Answer,Comment,Category,Tag,Author,User,Dashboard}Controller.php` | 1,893 | `QuestionController`、`AnswerController`、`CommentController`、`CategoryController`、`TagController`、`AuthorController`、`UserController`、`DashboardController` | `routes/api.php` の全 47 ルート宣言を実装する主要 REST コントローラ群。 |
| `database/seeders/{MigrateDatabaseSeeder,PersianDataSeeder}.php` | 1,097 | `MigrateDatabaseSeeder`、`PersianDataSeeder`、`run` | レガシーデータベース移行パイプラインおよび豊富なペルシア語／ジャラーリー暦開発用シーダー。 |

---

## 4. リポジトリ間契約検証、セキュリティ監査および API 利用スニペット

### 4.1 リポジトリ間契約パリティマトリクス（`AUDIT-v2026.12.19-R3`）

| 連携先 / 契約領域 | フォレンジック実測所見 (Ground-Truth) | パリティ状態 | 改修タスクパッケージ |
| :--- | :--- | :---: | :--- |
| **`faqhub-web` API パリティ** (`src/services/api.ts`) | `faqhub-web` との突合により **8 件の具体的な契約不一致**を検証済み：<br>1. `GET /users/{id}` は 404 のデッドルート（バックエンド未定義）。<br>2. `GET /questions/{id}` とバックエンド `{question:slug}` + `{data}` ラッパーの不一致。<br>3. `vote()` がトップレベル `{upvotes, downvotes, user_vote}` を返す一方、Web は `response.data` を参照。<br>4. `getTag(slug)` が `.data` アンラップを欠落。<br>5. `getCategoryServer` が `.data` アンラップを欠落。<br>6. `getCategoryQuestionsServer` がトップレベル `category` キーを期待。<br>7. `getAuthorQuestionsServer` がトップレベル `author` キーを期待。<br>8. **トークン／Cookie TTL 不整合：** `AuthController::callback()` が **1 時間**の Sanctum トークンを発行する一方、`config/sanctum.php` と `faqhub-web` Cookie は **30 日**（`43200` 分）を前提。 | **8 件不一致** | `MR-FHA-01`、`MR-FHA-05` |
| **`faqhub-web` `SEC-FHW-01` 根本原因クロスチェック** | `AuthController::callback()`（`L138-166`）が `FRONTEND_APP_URL#token=<plainTextToken>` へリダイレクトするため、`faqhub-web` の `AuthContext` が生トークンを `localStorage['auth_token']` へ保存し未検証のまま `/api/auth/session` へ POST する構造となっている。一方 `/api/auth/me`（`auth:sanctum`）は 1 時間失効を強制するが、`OptionalAuthSanctum` は `expires_at` を無期限に無視する。 | **重大ドリフト** | `MR-FHA-01` |
| **`ai-mcp-server` パリティ** (`src/tools/index.ts:281-295`) | アトミックロック連携先として登録されているが、`search_metarang_docs` は `faqhub-api` へ **0 件のライブ HTTP 呼び出し**しか行わず、`GET /api/questions/search` の代わりに壊れた WordPress 風静的リンク（`${faqhubUrl}/?s=...`）を返却する。 | **ライブ呼出 0 件** | `MR-FHA-05` |
| **`shared-contracts` OpenAPI 3.1 欠落** | `WORLD-OF-METARANG/shared-contracts` に `faqhub-api` の機械可読 OpenAPI 3.1 スキーマが未公開であり、`faqhub-web`・`ai-mcp-server` との契約ドリフト検出が機能していない。 | **仕様未公開** | `MR-FHA-05` |
| **`sso-core` および `api.metarang.com`** | `OAUTH_SERVER_URL`（`/oauth/authorize`、`/oauth/token`、`/api/user`）を利用し、`https://api.metarang.com/api/user/{code}/level` へ `FetchUserLevel` を投入。PKCE（`S256`）およびセッション紐付け `state` が欠落。 | **稼働中（要強化）** | `MR-FHA-01` |

### 4.2 セキュリティ・テスト・ハイパースケール監査透明レジストリ（`SEC-FHA-01..07`）

`origin/main` 上の既存課題はすべて実行可能な `task-hub` 改修ワークパッケージとして公開追跡されています（ドキュメント同期ウェーブでは本番 PHP コードを変更しません）：

| 指摘 ID | 深刻度 | ソース箇所 | 検証済み技術所見 | 対象 `Task-UID` |
| :--- | :---: | :--- | :--- | :--- |
| **`SEC-FHA-01`** | **CRITICAL** | `app/Http/Controllers/AuthController.php:33,68-73,105-110,158-166`、`app/Models/User.php:55-72` | セッション非紐付けのグローバル `oauth_state` キャッシュキー（OAuth Login CSRF＋2 ユーザー同時ログイン競合）、非定数時間比較、PKCE（`S256`）欠如、`#token=` フラグメントでの生トークン送出（`SEC-FHW-01` 根本原因）、DB への OAuth トークン平文保存、および `User::$hidden` からの `access_token` 漏れ。 | `MR-FHA-01-OAUTH-PKCE-STATE-AND-BFF-SESSION-EXCHANGE` |
| **`SEC-FHA-02`** | **CRITICAL** | `app/Http/Controllers/Api/{QuestionController:92,196; AnswerController:83; CommentController:62}`、`app/Services/HtmlSanitizer.php:202-207,226-237,247-249,323-336` | コントローラが `$request->validated()` ではなく生の `$request->content` を参照するため、質問 `store`/`update` および回答・コメント `store` でサーバ側 XSS サニタイズが完全迂回（`QuestionSecurityTest:99` と `AnswerSecurityTest:84` が未除去保存をアサート）。`HtmlSanitizer` 自体にも `unwrapNode()`、`div#sanitizer-wrapper`、`data:image/svg+xml` 迂回あり。 | `MR-FHA-02-SERVER-XSS-SANITIZATION-AND-HTML-PURIFIER` |
| **`SEC-FHA-03`** | **HIGH** | `bootstrap/app.php:19-25`、`routes/api.php:1-95`（コミット `d43115aa`）、`app/Http/Controllers/Api/{Author,Tag,Category}Controller.php` | コミット `d43115aa`（PR `#35`）で `ApiRateLimiter` とテストが削除された結果、`origin/main` 上で API レート制限が完全欠如。5 MB コンテンツ上限、未エスケープ `LIKE '%...%'` 全表走査、無制限 `per_page`/`limit` と合わさり容易な DoS を引き起こす。 | `MR-FHA-03-RATE-LIMITING-RBAC-IDOR-AND-QUERY-HARDENING` |
| **`SEC-FHA-04`** | **HIGH** | `app/Http/Middleware/OptionalAuthSanctum.php:26-52`、`app/Http/Controllers/AuthController.php:138-140`、`config/sanctum.php:55` | `OptionalAuthSanctum` が `$accessToken->expires_at` および `config('sanctum.expiration')` を一切確認しないため、期限切れの 1 時間トークンが全 `auth.optional` ルートで永続認証し承認待ちコンテンツを閲覧可能。 | `MR-FHA-01-OAUTH-PKCE-STATE-AND-BFF-SESSION-EXCHANGE` |
| **`SEC-FHA-05`** | **HIGH** | `app/Http/Controllers/Api/QuestionController.php:24-26,119-130,172`、`CategoryController.php:95-104`、`app/Services/ActivityService.php:33-37` | 未公開コンテンツ IDOR 漏洩連鎖：`QuestionController::show` が `QuestionPolicy::view` をスキップし未公開コメントを先読み、`CategoryController::questions` が `->published()` を欠落、`/api/dashboard/activity` が未公開項目のスラッグを公開露出。 | `MR-FHA-03-RATE-LIMITING-RBAC-IDOR-AND-QUERY-HARDENING` |
| **`SEC-FHA-06`** | **HIGH** | `app/Policies/CommentPolicy.php:77-96`、`QuestionController.php:414-437`、`AuthorController.php:36-42,114-120`、`DashboardController.php:47,110,189,255,291` | `CommentPolicy::publish` のデッドコード認可迂回により任意のレベル 2 ユーザーが自身や上位ユーザーのコメントを公開可能、`QuestionController::processTags` が管理者専用 `TagPolicy::create` を迂回、`AuthorController::index` が `orWhere('email','like',...)` による公開メール列挙と生 `$e->getMessage()` 漏洩を発生。 | `MR-FHA-03-RATE-LIMITING-RBAC-IDOR-AND-QUERY-HARDENING` |
| **`SEC-FHA-07`** | **MEDIUM** | `docker-compose.yml:33,47-48,81,112-144`、`config/reverb.php:85`、`routes/web.php:8-10`、`bootstrap/app.php:20`、`.github/workflows/metarang-core.yml:37`、`composer.json:3-7,20` | 本番 `docker-compose.yml` が脆弱なデフォルト秘密鍵で `php artisan serve` を起動し未使用 Reverb（`allowed_origins: ['*']`）を公開、`routes/web.php:9` が Laravel バージョンを露出、グローバル `StartSession` がステートレス API にセッション割当、`ai-spec-gate` の `needs` に `security-gate` 欠落、`composer.json` が `MIT` 表記かつ本番 `require` に `ybazli/faker` を配置、`build/junit.xml` が Git 追跡済み。 | `MR-FHA-04`、`MR-FHA-05` |
| **`TEST-FHA-01` / `PERF-FHA-01` / `DEBT-FHA-01`** | **HIGH / MED** | `QuestionSecurityTest.php:99`、`QuestionResource.php:58-101`、`OptionalAuthSanctum.php:51`、`.env.example` | セキュリティテストが未無害化 `<script>` の永続化を検証、深刻な N+1 ポリシー/投票クエリ（行あたり 2–6 追加 SQL）＋GET 毎の同期 `last_used_at` 書込、`.env.example` の OAuth/FTP/Reverb 変数欠落と `FQHUB_FRONTEND_URL` 対 `FRONTEND_APP_URL` の分裂。 | `MR-FHA-02`、`MR-FHA-04`、`MR-FHA-05` |

### 4.3 REST API 利用スニペット

```bash
# 1. タイムトンネル統合認証 (Time-Tunnel SSO) OAuth ログインを開始
curl -s -X POST "https://api.faqhub.ir/api/auth/redirect" \
  -H "Accept: application/json" \
  -H "Content-Type: application/json" \
  -d '{"intended_url":"https://faqhub.ir/questions"}'

# 2. 認証済み市民プロフィールを取得（auth:sanctum の 1 時間失効を厳格適用）
curl -s "https://api.faqhub.ir/api/auth/me" \
  -H "Accept: application/json" \
  -H "Authorization: Bearer ${SANCTUM_TOKEN}"

# 3. 公開済み質問を検索（ai-mcp-server 統合の対象エンドポイント）
curl -s "https://api.faqhub.ir/api/questions/search?q=metarang&per_page=15" \
  -H "Accept: application/json"

# 4. 新規質問を作成（認証済み市民）
curl -s -X POST "https://api.faqhub.ir/api/questions" \
  -H "Accept: application/json" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer ${SANCTUM_TOKEN}" \
  -d '{"title":"市民レベル4のモデレーションはどのように機能しますか？","content":"<p>質問本文</p>","category_id":1,"tags":["governance","levels"]}'

# 5. 質問に賛成投票（トップレベル {upvotes, downvotes, user_vote} を返却）
curl -s -X POST "https://api.faqhub.ir/api/questions/1/vote" \
  -H "Accept: application/json" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer ${SANCTUM_TOKEN}" \
  -d '{"type":"up"}'

# 6. 下位レベル市民の保留中質問を公開承認（レベル >= 2 モデレータ）
curl -s -X POST "https://api.faqhub.ir/api/questions/1/publish" \
  -H "Accept: application/json" \
  -H "Authorization: Bearer ${MODERATOR_TOKEN}"
```

---

## 5. 正確なインストール、マイグレーション、起動、Lint およびテストコマンド

> **ランタイム前提条件:** `composer.json` は **PHP `^8.4`**（`pdo_mysql` / `pdo_sqlite`、`mbstring`、`xml`、`dom`、`curl`、`gd`、`redis` 拡張）および Composer 2.x を必須とします。PHP 8.3 ホストでは PHP 8.4 へのアップグレードまたは本リポジトリの Docker Compose スタックなしに依存関係導入・テスト実行はできません。

### 5.1 ローカル直接開発（PHP 8.4 + Composer）

```bash
# 1. ロックファイルに基づく決定論的な PHP 依存関係インストール
composer install --prefer-dist --no-interaction

# 2. 環境ファイル作成および Laravel アプリケーションキー生成
cp .env.example .env
php artisan key:generate

# 3. データベースマイグレーション実行（および任意のペルシア語開発シード投入）
php artisan migrate
php artisan db:seed --class=PersianDataSeeder

# 4. 公開ストレージのシンボリックリンク作成（アバター・アップロード資産）
php artisan storage:link

# 5. ローカル開発サーバ（ポート 8000）または統合並列開発スタック起動
php artisan serve --host=127.0.0.1 --port=8000
# composer.json 定義のオールインワン起動コマンド:
composer run dev
```

### 5.2 Docker Compose スタック（ローカル開発および本番構成検証）

```bash
# 完全ローカルスタックを起動（PHP 8.4 app、MySQL 8.4、Redis 7、キューワーカー、スケジューラ）
docker compose -f docker-compose.dev.yml up --build -d

# 本番 Dokploy Compose マニフェストを検証（PHP-FPM+Nginx 移行は MR-FHA-04 参照）
docker compose config

# PHP 8.4 コンテナ内でマイグレーションとテストスイートを実行
docker compose -f docker-compose.dev.yml exec app php artisan migrate --force
docker compose -f docker-compose.dev.yml exec app php artisan test
```

### 5.3 必須コードスタイル（Pint）および PHPUnit 検証コマンド

```bash
# 1. Laravel Pint コードスタイル準拠検証（差分ゼロ必須）
vendor/bin/pint --test

# 2. PHPUnit 12 全テストスイート実行（97 ファイル / 897 メソッド / 923 ケース）
php artisan test

# 3. Composer 標準テストコマンド（設定キャッシュ削除後に php artisan test 実行）
composer test

# 4. ParaTest による並列テスト実行（任意高速化）
php artisan test --parallel
```

---

## 6. 環境変数およびランタイム設定マトリクス

`faqhub-api` は `config/{app,database,services,sanctum,filesystems,reverb,sentry}.php` および `docker-compose.yml` を通じて `.env` を読み込みます。現在 `.env.example` には一部の `OAUTH_*`、`FTP_*`、`REVERB_*` キーが未記載であり、さらに `.env.example` が `FQHUB_FRONTEND_URL` を用いるのに対し `config/services.php:42` は `FRONTEND_APP_URL` を読み込む分裂が存在します（`MR-FHA-05` で統一予定）。

| 変数グループ | 環境変数名 | デフォルト値 / 形式 | 用途およびセキュリティ上の注意 |
| :--- | :--- | :--- | :--- |
| **コアアプリケーション** | `APP_NAME`、`APP_ENV`、`APP_KEY`、`APP_DEBUG`、`APP_URL`、`APP_LOCALE`、`APP_FALLBACK_LOCALE` | `local` / `production`、本番は `APP_DEBUG=false`、`APP_URL=https://api.faqhub.ir` | Laravel コア起動設定。`APP_URL` は OAuth コールバック URI（`APP_URL/auth/callback`）と公開ファイル URL を生成。 |
| **フロントエンドオリジン分裂** | `FRONTEND_APP_URL` *（`config/services.php:42` が参照）*<br>`FQHUB_FRONTEND_URL` *（`.env.example:6` に記載）* | `https://faqhub.ir`（本番）/ `http://localhost:3000`（開発） | OAuth 完了後のリダイレクト先ベース URL。`MR-FHA-05` で統一されるまで**両方**を設定してください。 |
| **タイムトンネル SSO OAuth** | `OAUTH_SERVER_URL`、`OAUTH_CLIENT_ID`、`OAUTH_CLIENT_SECRET` | `https://accounts.irpsc.com` + シークレット保管庫値 | `AuthController` と `WORLD-OF-METARANG/sso-core`（`/oauth/authorize`、`/oauth/token`、`/api/user`）を接続。実秘密鍵のコミット厳禁。 |
| **Sanctum API トークン** | `SANCTUM_TOKEN_EXPIRATION`、`SANCTUM_STATEFUL_DOMAINS`、`SANCTUM_TOKEN_PREFIX` | `43200`（`config/sanctum.php:55` で 30 日） | Bearer トークン有効期限と SPA ドメインを制御。現在 `AuthController.php:138` の `now()->addHour()` と不整合（`SEC-FHA-04`）。 |
| **リレーショナル DB** | `DB_CONNECTION`、`DB_HOST`、`DB_PORT`、`DB_DATABASE`、`DB_USERNAME`、`DB_PASSWORD`、`DB_ROOT_PASSWORD` | `sqlite`（`.env.example`）/ MySQL `8.4`（Docker 内 `faqhub-mysql:3306`） | 質問・回答・コメント・投票・ユーザー・`activity_log` の主データストア。Docker のデフォルトパスワードは必ず上書きすること。 |
| **Redis・キャッシュ・キュー** | `REDIS_CLIENT`、`REDIS_HOST`、`REDIS_PORT`、`REDIS_PASSWORD`、`CACHE_STORE`、`QUEUE_CONNECTION`、`SESSION_DRIVER` | `phpredis`、`127.0.0.1:6379`（Docker 内 `faqhub-redis`）、本番は `redis` | キャッシュ（`oauth_state`）、キュージョブ（`FetchUserLevel`、`LoginNotification`、`GenerateSitemaps`）、セッションを支える。 |
| **ストレージ・FTP・サイトマップ** | `FILESYSTEM_DISK`、`FTP_HOST`、`FTP_USERNAME`、`FTP_PASSWORD`、`FAQHUB_STATIC_PATH`、`SITEMAPS_HOST_PATH` | `local` / `public` / `ftp`、`./data/faqhub/sitemaps` | アバター保存（`storage/app/public/avatars`）、外部 FTP ディスク（`league/flysystem-ftp`）、XML サイトマップ出力先。 |
| **Reverb WebSocket（未使用）** | `BROADCAST_CONNECTION`、`REVERB_APP_ID`、`REVERB_APP_KEY`、`REVERB_APP_SECRET`、`REVERB_HOST`、`REVERB_PORT`、`REVERB_SCHEME`、`REVERB_SERVER_HOST`、`REVERB_SERVER_PORT` | `log`（開発）/ `reverb`（Docker `:8080`） | 現在 **`ShouldBroadcast` イベントは 0 件**、`config/reverb.php:85` が `allowed_origins: ['*']` を設定。`MR-FHA-04` に従い無効化または制限。 |
| **可観測性 (Sentry)** | `SENTRY_LARAVEL_DSN`、`SENTRY_TRACES_SAMPLE_RATE`、`SENTRY_PROFILES_SAMPLE_RATE`、`SENTRY_ENABLE_LOGS`、`SENTRY_SEND_DEFAULT_PII`、`LOG_CHANNEL`、`LOG_STACK` | セルフホスト `sentry.irpsc.com`、`SENTRY_SEND_DEFAULT_PII=false` | `bootstrap/app.php`（`Sentry\Laravel\Integration`）で未処理例外を捕捉し構造化 `stderr`/`sentry_logs` へ出力。 |

---

## 7. `ci-actions@v2` 4段階ゼロオーバーライド品質ゲートガバナンス

`main` または `staging` を対象とする全 Pull Request は、`.github/workflows/metarang-core.yml` から `WORLD-OF-METARANG/ci-actions@v2` を呼び出す **ci-actions@v2 4段階ゼロオーバーライド品質ゲート**（および `domain-pr-gates`、`main` 上の `semantic-release`、Issue 時の `issue-guard`）により強制検証されます：

1. **`governance` (`reusable-pr-governance.yml@v2`):** Conventional Commits、`git commit -s` による DCO 署名、有効な `Citizen-ID`（`HM-\d{4,10}`）、連携 `WORLD-OF-METARANG/task-hub` `Task-UID`、および 4 セクション二言語 PR テンプレート内の DCO／`GNU AGPL-3.0` 法的同意チェックを必須化。
2. **`auto-ci` (`reusable-auto-ci.yml@v2`) および `domain-pr-gates`:** リポジトリ自動検証、PHP コードスタイルチェック（`vendor/bin/pint --test`）、PHPUnit 実行（`composer test` / `php artisan test`）、厳格な `LF`（`\n`）改行コード検査を実施。
3. **`security-gate` (`reusable-security-gate.yml@v2`):** `Gitleaks` シークレット検出、`Semgrep SAST` 静的解析、`Trivy` 依存関係／コンテナ CVE スキャン、サードパーティ GitHub Actions の 40 文字コミット SHA 固定、明示的シークレット受け渡し（`secrets: inherit` 禁止）を適用し、静的解析やシークレットスキャナに対するインライン抑止ディレクティブを一切禁止。
4. **`ai-spec-gate` (`reusable-ai-spec-gate.yml@v2`):** 連携 `task-hub` Issue 仕様との整合性を自動検証（`gemini-spec-hard-gate`）。

> **現行 CI 強化注記 (`SEC-FHA-07` / `MR-FHA-05`):** ベースライン `origin/main` の `.github/workflows/metarang-core.yml:37` は `ai-spec-gate.needs` を `[governance, security-gate]` ではなく `[governance]` としており（`agent-redteam` との Gemini `429` レート制限衝突リスク）、またトップレベルに広範な `write` 権限を付与しています。両項目とも `MR-FHA-05-CONTRACT-PARITY-OPENAPI-MCP-AND-CI-SYNC` にて原子的修正が予定されています。

---

## 8. `task-hub` Issue-First ワークフローと XP 貢献帰属

`main` ブランチへの直接コミットは厳禁です。すべてのエンジニアリング・セキュリティ・ドキュメント貢献は、**XP貢献台帳および国際エンジニア実績**に検証済み実績を記録するため **Metarang オープンソースメタバース** の Issue-First プロトコルに従います：

1. **承認済みハブタスクの特定:** [`WORLD-OF-METARANG/task-hub`](https://github.com/WORLD-OF-METARANG/task-hub) 上のアクティブな `Task-UID` から着手します。第 3 波バックエンドドキュメントでは親ハブ Issue [`WORLD-OF-METARANG/task-hub#106`](https://github.com/WORLD-OF-METARANG/task-hub/issues/106)（`MR-README-03-WAVE3`）およびリポジトリ子 Issue [`WORLD-OF-METARANG/faqhub-api#42`](https://github.com/WORLD-OF-METARANG/faqhub-api/issues/42) を使用するか、監査済み改修パッケージ（`MR-FHA-01`〜`MR-FHA-05`）を担当してください。
2. **プッシュ前サブ Issue 紐付けと影響範囲確認:** ブランチをプッシュする前に、子 Issue の担当者設定と親ウェーブ Issue への紐付けを完了し、`GEMINI.md` および `code-graph/snapshots/repos/faqhub-api.symbols.json` を確認して `faqhub-web`・`sso-core`・`ai-mcp-server`・`shared-contracts` への影響を精査します。
3. **DCO 署名・7 言語同期・二言語引き継ぎ:** 全コミットを `git commit -s` で署名し、`docs/tasks/<TASK-UID>/README.md` に英語・ペルシア語の二言語引き継ぎ記録を作成、ルート `README.md` と `docs/i18n/README.{fa,ar,ru,zh,tr,ja}.md` を完全同期し、4 セクション PR 本文へ `Task-UID`・`Citizen-ID`（`HM-2000001`）・`Closes WORLD-OF-METARANG/faqhub-api#<issue>` を明記します。
4. **対応 Bale ワーキンググループでの連携:** 自動 PR ガバナンスおよび XP 通知は `repo:faqhub-api`（`github-bale-router/kv-seed.json` の `team_chat_id: 5592462467`）へ配信されます。
5. **5 つのガバナンス保管庫 (Governance Vaults) クロスリファレンス:**
   - **保管庫 1 — フォレンジック技術調書 (`audit-engine`):** [`audit-engine/catalog/backend-distributed/faqhub-api/FORENSIC_DOSSIER.md`](https://github.com/WORLD-OF-METARANG/audit-engine/blob/main/catalog/backend-distributed/faqhub-api/FORENSIC_DOSSIER.md) · [`technical-analysis.json`](https://github.com/WORLD-OF-METARANG/audit-engine/blob/main/catalog/backend-distributed/faqhub-api/technical-analysis.json)
   - **保管庫 2 — AST シンボルスナップショット (`code-graph`):** [`code-graph/snapshots/repos/faqhub-api.symbols.json`](https://github.com/WORLD-OF-METARANG/code-graph/blob/main/snapshots/repos/faqhub-api.symbols.json)
   - **保管庫 3 — 標準エージェントガイド (`repo-topology`):** [`repo-topology/topology/agents-guides/faqhub-api.GEMINI.md`](https://github.com/WORLD-OF-METARANG/repo-topology/blob/main/topology/agents-guides/faqhub-api.GEMINI.md)
   - **保管庫 4 — エグゼクティブ設計憲章 (`executive-specs`):** [`executive-specs/architecture/dossiers/backend-distributed/faqhub-api-charter.md`](https://github.com/WORLD-OF-METARANG/executive-specs/blob/main/architecture/dossiers/backend-distributed/faqhub-api-charter.md)
   - **保管庫 5 — GEO・AI クローラ向け調書 (`metarang-media`):** [`metarang-media/geo-dossiers/faqhub-api.md`](https://github.com/WORLD-OF-METARANG/metarang-media/blob/main/geo-dossiers/faqhub-api.md)

---

<!-- METARANG-GOV-GRAPH:START -->
## ライブ・ガバナンス、リポジトリ間トポロジー＆マスターシート・グラフ

![GOV-STAGE-11](https://img.shields.io/badge/GOV--STAGE--11-staging_%E2%86%92_Dokploy_%2B_k6_%E2%86%92_main-0ea5e9)

- **標準ロールとアーキテクチャ層:** `faqhub-api` · `backend` / `backend-distributed` (`ci_profile: php-laravel`) — Laravel REST API for multilingual citizen knowledge base & Q&A workflows | سرویس API پایگاه دانش و پرسش‌وپاسخ شهروندان متارنگ با Laravel
- **GOV-STAGE-11 デリバリー経路:** `staging -> Dokploy Stage + Grafana k6 (AUD-05) -> main` (`dokploy_stage_enabled: true`)
- **ガバナンス制御プレーン:** [`.github`](https://github.com/WORLD-OF-METARANG/.github) · [`task-hub`](https://github.com/WORLD-OF-METARANG/task-hub) · [`ci-actions`](https://github.com/WORLD-OF-METARANG/ci-actions) · [`executive-specs`](https://github.com/WORLD-OF-METARANG/executive-specs) · [`repo-topology`](https://github.com/WORLD-OF-METARANG/repo-topology) · [`code-graph`](https://github.com/WORLD-OF-METARANG/code-graph) · [`audit-engine`](https://github.com/WORLD-OF-METARANG/audit-engine) · [`ai-mcp-server`](https://github.com/WORLD-OF-METARANG/ai-mcp-server) · [`github-bale-router`](https://github.com/WORLD-OF-METARANG/github-bale-router) · [`core-algorithms`](https://github.com/WORLD-OF-METARANG/core-algorithms) · [リビング憲法 `v2.3.0`](https://github.com/WORLD-OF-METARANG/executive-specs/blob/main/constitution/governance-constitution.json)
- **上流プロバイダー:** [`ci-actions`](https://github.com/WORLD-OF-METARANG/ci-actions) · [`core-microservices`](https://github.com/WORLD-OF-METARANG/core-microservices)
- **下流コンシューマー（`LOCKSTEP` ピア）:** [`ai-mcp-server`](https://github.com/WORLD-OF-METARANG/ai-mcp-server) · [`faqhub-web`](https://github.com/WORLD-OF-METARANG/faqhub-web) · [`sso-web`](https://github.com/WORLD-OF-METARANG/sso-web) · [`web-nextjs`](https://github.com/WORLD-OF-METARANG/web-nextjs)
- **登録済みコアアルゴリズム（`GOV-ALGO-10`）:** [`ALG-XP-05`](https://github.com/WORLD-OF-METARANG/faqhub-api/blob/main/app/Http/Controllers/Api/AuthorController.php#L12-L12) (class AuthorController) · [中央レジストリ](https://github.com/WORLD-OF-METARANG/core-algorithms/blob/main/catalog/algorithms-registry.json)
- **ライブ 10 タブ Master Google Sheet（公開コメント権限ディープリンク）:** [1. `Discussions_Queue`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1003#gid=1003) · [2. `Repo_Registry`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=0#gid=0) · [3. `Issues_Queue`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1002#gid=1002) · [4. `Dashboard_Summary`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1001#gid=1001) · [5. `Repo_Readmes_Master`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=656180027#gid=656180027) · [6. `Org_Audit_Snapshots`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1005#gid=1005) · [7. `Contributors_Master`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=483767247#gid=483767247) · [8. `Forensic_Bugs_Tracker`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=491700838#gid=491700838) · [9. `Historical_Tasks_Catalog`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=25717900#gid=25717900) · [10. `Core_Algorithms_Registry`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1804485187#gid=1804485187)
<!-- METARANG-GOV-GRAPH:END -->
