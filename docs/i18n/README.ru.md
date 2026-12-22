<!-- METARANG-7LANG-HEADER-START -->
<!-- METARANG-DOC-REV: 2026-12-20T20:32:07Z | c6fb05583e70 -->
<div itemscope itemtype="https://schema.org/SoftwareSourceCode">
  <meta itemprop="name" content="WORLD-OF-METARANG / faqhub-api" />
  <meta itemprop="codeRepository" content="https://github.com/WORLD-OF-METARANG/faqhub-api" />
  <meta itemprop="programmingLanguage" content="PHP 8.4, Laravel 13, Sanctum 4.3, MySQL 8.4, Redis 7" />
  <meta itemprop="version" content="AUDIT-v2026.12.19-R3" />
  <meta itemprop="inLanguage" content="ru-RU" />
</div>

![Audit Version](https://raw.githubusercontent.com/WORLD-OF-METARANG/audit-engine/main/badges/org-audit-version.svg) ![40-Repo Readiness](https://raw.githubusercontent.com/WORLD-OF-METARANG/audit-engine/main/badges/org-stability.svg) ![8 Operational Flows](https://raw.githubusercontent.com/WORLD-OF-METARANG/audit-engine/main/badges/org-operational-flows.svg)

**Официальные языки (7/7):** [English](https://github.com/WORLD-OF-METARANG/faqhub-api/blob/main/README.md) · [فارسی](https://github.com/WORLD-OF-METARANG/faqhub-api/blob/main/docs/i18n/README.fa.md) · [العربية](https://github.com/WORLD-OF-METARANG/faqhub-api/blob/main/docs/i18n/README.ar.md) · [Русский](https://github.com/WORLD-OF-METARANG/faqhub-api/blob/main/docs/i18n/README.ru.md) · [简体中文](https://github.com/WORLD-OF-METARANG/faqhub-api/blob/main/docs/i18n/README.zh.md) · [Türkçe](https://github.com/WORLD-OF-METARANG/faqhub-api/blob/main/docs/i18n/README.tr.md) · [日本語](https://github.com/WORLD-OF-METARANG/faqhub-api/blob/main/docs/i18n/README.ja.md)
> **Архитектурная роль (`backend-distributed` · `REPO-023`):** Официальный REST API платформы вопросов-ответов и базы знаний сообщества **Метавселенная Метаранг** (`Anjoman-Ham / انجمن حم`, `api.faqhub.ir`), построенный на PHP 8.4, Laravel 13, Laravel Sanctum 4.3, Spatie Activitylog 5.0, MySQL 8.4, Redis 7 и 13-уровневых политиках гражданской модерации для обслуживания `faqhub-web`.
<!-- METARANG-7LANG-HEADER-END -->

# WORLD-OF-METARANG / `faqhub-api` (`REPO-023`)

Официальный серверный REST API платформы вопросов-ответов и базы знаний сообщества **Anjoman-Ham (`انجمن حم`)** (`api.faqhub.ir`) в рамках гипермасштабной экосистемы с открытым исходным кодом **Метавселенная Метаранг** из 40 репозиториев (`GNU AGPL-3.0`), обслуживающий фронтенд `faqhub-web` (`faqhub.ir`) через OAuth-вход **Единый вход «Туннель времени» (SSO)**, API-токены Laravel Sanctum, 13-уровневую систему модерации граждан Метаранга, персидскую/джалалийскую валидацию, ленты активности и плановые XML-карты сайта.

> **Уведомление о достоверности документации (`AUDIT-v2026.12.19-R3`):** Данный полномасштабный README, основанный на исходном коде, заменяет устаревший README репозитория, который ошибочно описывал монолитное SPA-приложение на Laravel 12 + Vue 3 + PrimeVue под лицензией MIT. На верифицированной ветке `origin/main` (`d897e832ee15686ece2f82cecc74155de9f4f557`) репозиторий `faqhub-api` является **чистым headless REST API на Laravel 13 / PHP 8.4** с лицензией **`GNU AGPL-3.0-only`** (`LICENSE`), обслуживающим отдельный фронтенд на Next.js 15 (`WORLD-OF-METARANG/faqhub-web`).

---

## 1. Архитектурная роль и 4D-таксономия управления

Репозиторий **`WORLD-OF-METARANG/faqhub-api`** (`REPO-023`) отвечает за реляционный домен Q&A (вопросы, ответы, полиморфные комментарии, голосование «за/против», теги, категории, закрепление, выделение, подтверждение правильности ответов и ленты активности граждан) и интегрируется с вышестоящими сервисами `sso-core` (`accounts.irpsc.com`) для **Единый вход «Туннель времени» (SSO)** и `api.metarang.com` для асинхронной синхронизации уровня гражданина (`FetchUserLevel`). Все показатели ниже верифицированы напрямую по базовому коммиту `d897e832ee15686ece2f82cecc74155de9f4f557` (`AUDIT-v2026.12.19-R3`).

| Измерение управления | Верифицированное фактическое значение (Ground-Truth) | Канонический источник |
| :--- | :--- | :--- |
| **ID и слаг репозитория** | `REPO-023` · `WORLD-OF-METARANG/faqhub-api` (`world-of-metarang/faqhub-api`) | `audit-engine/catalog/index-40-repos.json` |
| **Измерение 1 — Научная ветвь** | `backend-distributed` (бэкенд-архитектура и распределённые системы) | `audit-engine/catalog/index-40-repos.json` |
| **Измерение 2 — Плоскость исполнения (Plane)** | `Backend-Go-Laravel` (`laravel13-php84-qa-knowledge-api`) | `audit-engine/catalog/index-40-repos.json` |
| **Измерение 3 — Уровень критичности (Tier)** | `Tier-3-Experience-Edge` | `audit-engine/catalog/index-40-repos.json` |
| **Измерение 4 — Версия аудита и готовность** | `AUDIT-v2026.12.19-R3` · Оценка готовности **`89%`** | Хранилище аудита `audit-engine` |
| **Базовый коммит SHA (`origin/main`)** | `d897e832ee15686ece2f82cecc74155de9f4f557` | `git rev-parse origin/main` |
| **Основной стек исполнения** | PHP `^8.4`, Laravel `^13.0`, Sanctum `^4.3`, Reverb `^1.10` (не используется), Spatie Activitylog `^5.0`, Spatie Sitemap `^8.2`, Flysystem FTP `^3.0`, Sentry `^4.0`, MySQL `8.4`, Redis `7` | `composer.json`, `docker-compose.yml` |
| **Объём кодовой базы** | **`365`** отслеживаемых файлов (`13,475` строк нетестового кода в `141` модуле; `30,083` строк кода всего) | Прямой AST- и git-скан |
| **Экспортируемые публичные символы** | **`373`** проиндексированных символа в `141` исходном модуле и рабочем процессе | `code-graph/snapshots/repos/faqhub-api.symbols.json` |
| **Автоматизированный набор тестов** | **`97`** тестовых файлов (`60` Feature + `28` Unit = `88` тестовых классов, **`897`** тестовых методов, **`923`** кейса DataProvider, `16,608` строк тестов; PHPUnit `^12.0` + ParaTest `^7.20`) | Прямой скан набора PHPUnit |
| **Лицензия и владелец кода** | **`GNU AGPL-3.0-only`** (`LICENSE`; устаревшее поле `MIT` в `composer.json` отслеживается в `MR-FHA-05`) · Глобальный CODEOWNER `@hosseinqadiri` | `LICENSE`, `.github/CODEOWNERS` |
| **Атомарно-связанные узлы (`Atomic-Lock Peers`)** | `faqhub-web`, `sso-core`, `ai-mcp-server`, `shared-contracts`, `ci-actions` | Межрепозиторный граф зависимостей |
| **Привязанная рабочая группа Bale** | `repo:faqhub-api` (`team_chat_id: 5592462467`) | `github-bale-router/kv-seed.json` |

---

## 2. Межрепозиторная архитектура и топология исполнения

Репозиторий `faqhub-api` расположен на пограничной бэкенд-плоскости пользовательского опыта (`Experience-Edge`) между веб- и ИИ-потребителями (`faqhub-web`, `ai-mcp-server`) и базовой инфраструктурой идентичности и прогрессии (`sso-core`, `api.metarang.com`, MySQL 8.4, Redis 7). Приведённые ниже диаграммы отражают фактическую топологию на `origin/main` и прозрачно фиксируют активные межрепозиторные проблемы безопасности и контрактов, запланированные к исправлению в `MR-FHA-01..05`.

### 2.1 Блок-схема межрепозиторной топологии и радиуса поражения

```mermaid
flowchart LR
    subgraph Consumers["Фронтенд и ИИ-потребители"]
        WEB["faqhub-web (Next.js 15)\n8 расхождений контрактов + SEC-FHW-01"]
        MCP["ai-mcp-server (Edge Worker)\nАтомарный узел (0 живых вызовов API)"]
    end

    subgraph FAQAPI["faqhub-api (Laravel 13 · PHP 8.4 · REPO-023)"]
        AUTH["AuthController (/api/auth/*)\nГлобальный oauth_state · Нет PKCE · #token="]
        OPT["OptionalAuthSanctum\nИгнорирует expires_at!"]
        QA["Questions · Answers · Comments · Votes\nОбход XSS-очистки validated()"]
        POL["13-уровневые политики граждан\nМёртвый код CommentPolicy · Утечки IDOR"]
        DASH["Categories · Tags · Authors · Dashboard\n0 Rate Limiting · Неограниченная пагинация"]
    end

    subgraph Infra["Вышестоящие сервисы и хранилища"]
        SSO["sso-core (OAuth «Туннель времени»)"]
        META["api.metarang.com\nЗадача FetchUserLevel"]
        DB["MySQL 8.4 + Redis 7\nНакладные расходы глобального StartSession"]
        REV["Reverb :8080 (Не используется)\nallowed_origins: ['*']"]
    end

    WEB --> AUTH & OPT & QA & DASH
    MCP -. "Статическая ссылка /?s= (Нет живого вызова)" .-> FAQAPI
    AUTH --> SSO
    QA --> POL
    QA & DASH --> DB
    FAQAPI --> META
    FAQAPI -. "0 событий Broadcast" .-> REV
```

### 2.2 Последовательность операционного исполнения (OAuth «Туннель времени» и доступ к контенту)

```mermaid
sequenceDiagram
    autonumber
    actor Citizen as Браузер гражданина (faqhub-web)
    participant Web as faqhub-web (Next.js BFF/SSR)
    participant API as faqhub-api (Laravel 13)
    participant SSO as sso-core (OAuth «Туннель времени»)
    participant Meta as api.metarang.com
    participant DB as MySQL 8.4 / Redis 7

    Citizen->>API: POST /api/auth/redirect
    API->>DB: cache()->put('oauth_state', random) (Глобальный ключ! Без PKCE)
    API-->>Citizen: URL перенаправления -> sso-core /oauth/authorize
    Citizen->>SSO: Подтверждение входа
    SSO-->>API: GET /auth/callback?code=...&state=...
    API->>SSO: Обмен кода -> /oauth/token и /api/user
    API->>DB: Выпуск 1ч токена Sanctum + сохранение OAuth-токенов открытым текстом
    API->>Meta: Постановка в очередь FetchUserLevel(user) -> GET /api/user/{code}/level
    API-->>Web: 302 Редирект -> FRONTEND_URL#token=<plainTextToken> (Причина SEC-FHW-01)
    Web->>API: GET /api/auth/me (auth:sanctum -> Проверяет 1ч срок действия)
    Web->>API: GET /api/questions/{slug} (OptionalAuthSanctum -> Игнорирует срок действия!)
    API-->>Web: JSON вопроса + неопубликованные комментарии
```

---

## 3. Анатомия кодовой базы, полные группы маршрутов и экспортируемые символы

Поверхность API включает **47 объявлений маршрутов в `routes/api.php`** (раскрывающихся в **56 REST HTTP-эндпоинтов** за счёт привязок `apiResource` для `tags`, `categories` и `authors`), а также **`GET /auth/callback`** и catch-all маршрут в `routes/web.php` и системный health-эндпоинт Laravel **`GET /up`** в `bootstrap/app.php`.

### 3.1 Полные группы маршрутов API и Web (`routes/api.php` и `routes/web.php`)

| Доменная группа | HTTP-методы и шаблоны маршрутов | Контроллер и действия | Режим аутентификации и защиты (факт на `origin/main`) |
| :--- | :--- | :--- | :--- |
| **Единый вход «Туннель времени» (SSO)** (3 API + 1 Web) | `POST /api/auth/redirect`<br>`GET /auth/callback` *(web)*<br>`GET /api/auth/me`<br>`POST /api/auth/logout` | `AuthController::{redirect, callback, me, logout}` | `redirect`: `guest`; `me`, `logout`: `auth:sanctum`; `callback`: веб-маршрут с извлечением `oauth_state` из кэша |
| **Поиск и CRUD вопросов** (8 маршрутов) | `GET /api/questions/recommended`, `GET /api/questions/popular`, `GET /api/questions/search`<br>`GET /api/questions`, `POST /api/questions`, `GET /api/questions/{question:slug}`, `PUT /api/questions/{question}`, `DELETE /api/questions/{question}` | `DashboardController::{recommendedQuestions, popularQuestions}`<br>`QuestionController::{search, index, store, show, update, destroy}` | Чтение через `auth.optional` (`OptionalAuthSanctum`) или публично; мутации требуют `auth:sanctum` + `QuestionPolicy` в конструкторе |
| **Модерация и курирование вопросов** (5 маршрутов) | `POST /api/questions/{question}/publish`<br>`POST /api/questions/{question}/pin`, `DELETE /api/questions/{question}/pin`<br>`POST /api/questions/{question}/feature`, `DELETE /api/questions/{question}/feature` | `QuestionController::{publish, pin, unpin, feature, unfeature}` | `auth:sanctum` + 13-уровневая `QuestionPolicy` (`publish` >= L2, `feature`/`unfeature` >= L4 с квотой 2 элемента) |
| **Ответы и проверка правильности** (6 маршрутов) | `GET /api/questions/{question:id}/answers`, `POST /api/questions/{question:id}/answers`<br>`PUT /api/answers/{answer}`, `DELETE /api/answers/{answer}`<br>`POST /api/answers/{answer}/publish`, `POST /api/answers/{answer}/toggle-correctness` | `AnswerController::{index, store, update, destroy, publish, toggleCorrectness}` | `auth.optional` на чтение; `auth:sanctum` + `AnswerPolicy` (`publish` > L2, `markAsCorrect` >= L4, `markAsNormal` >= L5) |
| **Полиморфные комментарии** (7 маршрутов) | `GET /api/questions/{question}/comments`, `GET /api/answers/{answer}/comments`<br>`POST /api/questions/{question}/comments`, `POST /api/answers/{answer}/comments`<br>`PUT /api/comments/{comment}`, `DELETE /api/comments/{comment}`, `POST /api/comments/{comment}/publish` | `CommentController::{index, store, update, destroy, publish}` | `auth.optional` на чтение; `auth:sanctum` + `CommentPolicy` (см. обход через мёртвый код `SEC-FHA-06` в `publish()`) |
| **Унифицированное голосование** (3 маршрута) | `POST /api/questions/{question}/vote`<br>`POST /api/answers/{answer}/vote`<br>`POST /api/comments/{comment}/vote` | `QuestionController::vote`, `AnswerController::vote`, `CommentController::vote` | `auth:sanctum`; возвращает корневой JSON `{upvotes, downvotes, user_vote}` |
| **Категории** (2 объявления / 7 эндпоинтов) | `GET /api/categories/popular`<br>`GET /api/categories/{category:slug}/questions`<br>`apiResource('categories')` по `slug` (`index`, `store`, `show`, `update`, `destroy`) | `CategoryController::{popular, questions, index, store, show, update, destroy}` | Публичное чтение (см. `SEC-FHA-05`: в `questions` отсутствует `->published()`); запись только для администраторов |
| **Теги** (2 объявления / 6 эндпоинтов) | `GET /api/tags/{tag:slug}/questions`<br>`apiResource('tags')` по `slug` (`index`, `store`, `show`, `update`, `destroy`) | `TagController::{questions, index, store, show, update, destroy}` | Публичное чтение; `TagPolicy` администратора на прямой CRUD (обходится в `QuestionController::processTags`, см. `SEC-FHA-06`) |
| **Каталог авторов** (2 объявления / 3 эндпоинта) | `apiResource('authors')->only(['index', 'show'])` по `username`<br>`GET /api/authors/{user:username}/questions` | `AuthorController::{index, show, questions}` | Публичное чтение (см. `SEC-FHA-06`: `index` позволяет поиск по подстроке email и раскрывает `$e->getMessage()`) |
| **Профиль аутентифицированного гражданина** (5 маршрутов) | `GET /api/user/profile`, `GET /api/user/stats`, `GET /api/user/activity`<br>`POST /api/user/update-image`, `POST /api/user/settings` | `UserController::{profile, stats, activity, updateImage, updateSettings}` | Строго защищено группой `auth:sanctum`; `updateImage` проверяется правилом `SecureImage` |
| **Дашборд и проверка работоспособности** (3 API + 2 Web/System) | `GET /api/dashboard/stats`, `GET /api/dashboard/active-users`, `GET /api/dashboard/activity`<br>`GET /up` *(health)*, `GET /{any}` *(возвращает `app()->version()`)* | `DashboardController::{stats, activeUsers, activity}` | Публичные маршруты (см. `SEC-FHA-05` — утечка неопубликованных слагов в `/dashboard/activity` и `SEC-FHA-07` — утечка версии Laravel в `routes/web.php:9`) |

### 3.2 Ключевые модули, 13-уровневые политики модерации и экспортируемые символы (`373` символа)

| Путь к модулю | Строк | Основные экспортируемые символы | Архитектурная ответственность и проверенные ограничения |
| :--- | :---: | :--- | :--- |
| `app/Http/Controllers/AuthController.php` | 331 | `AuthController`, `redirect`, `callback`, `me`, `logout` | Оркестрирует OAuth-вход «Туннель времени» с `sso-core`, синхронизирует профиль, ставит в очередь `FetchUserLevel`, отправляет `LoginNotification` и выдаёт 1-часовые Sanctum-токены (см. `SEC-FHA-01`). |
| `app/Http/Middleware/OptionalAuthSanctum.php` | 57 | `OptionalAuthSanctum`, `handle` | Зарегистрирован как `auth.optional` в `bootstrap/app.php`. Разрешает Bearer-токен на публичных маршрутах без отклонения гостей; в настоящее время не проверяет `expires_at` и `sanctum.expiration` (`SEC-FHA-04`) и синхронно обновляет `last_used_at` (`PERF-FHA-01`). |
| `app/Services/HtmlSanitizer.php` | 393 | `HtmlSanitizer`, `sanitize`, `escape` | HTML-санитайзер на базе DOMDocument, вызываемый внутри `validated()` FormRequest. Содержит обходы `unwrapNode()`, `div#sanitizer-wrapper` и `data:image/svg+xml` (`SEC-FHA-02`). |
| `app/Services/QuestionFilterService.php` | 181 | `QuestionFilterService`, `filter`, `getPaginatedQuestions` | Применяет фильтры поиска, категории, тегов, статуса решения, видимости и сортировки (`created_at`, голоса, ответы, просмотры) для постраничных списков вопросов. |
| `app/Services/ActivityService.php` | 316 | `ActivityService`, `getActivities`, `hasMoreActivities`, `getActivityStats` | Агрегирует записи Spatie `activity_log` в ленты активности граждан и дашборда (см. `SEC-FHA-05` об утечке слагов неопубликованных вопросов). |
| `app/Services/ActivityLogger.php` | 247 | `ActivityLogger`, `logQuestionCreated`, `logAnswerCreated`, `logCommentCreated`, `logVote`, `logPublishing`, `logFeaturing`, `logUnfeaturing`, `logAnswerCorrectness` | Централизованный доменный журнал аудита поверх `spatie/laravel-activitylog` для всех мутаций жизненного цикла Q&A. |
| `app/Rules/SecureImage.php` | 387 | `SecureImage`, `validate` | Глубокий валидатор загрузки аватаров, проверяющий размеры изображения, MIME/магические байты и безопасность содержимого для `POST /api/user/update-image`. |
| `app/Jobs/FetchUserLevel.php` | 62 | `FetchUserLevel`, `handle` | Фоновая задача, вызывающая `https://api.metarang.com/api/user/{code}/level` при OAuth-входе для синхронизации 13-уровневого ранга гражданина (`level`) и начисления `score` при повышении. |
| `app/Jobs/GenerateSitemaps.php` | 266 | `GenerateSitemaps`, `handle` | Плановая задача генерации XML-карт сайта через `spatie/laravel-sitemap` в каталог `public/sitemaps` (`SITEMAPS_HOST_PATH`). |
| `app/Policies/QuestionPolicy.php` | 172 | `QuestionPolicy`, `viewAny`, `view`, `create`, `update`, `delete`, `publish`, `feature`, `unfeature` | 13-уровневая гражданская модерация вопросов: редактирование/удаление черновика только автором; `publish` требует уровень >= 2; `feature`/`unfeature` требует уровень >= 4 (пожизненная квота 2). |
| `app/Policies/AnswerPolicy.php` | 122 | `AnswerPolicy`, `update`, `delete`, `publish`, `toggleCorrectness` | 13-уровневая модерация ответов: `publish` требует уровень > 2 и строго выше автора; `markAsCorrect` требует уровень >= 4 (квота = номер уровня); `markAsNormal` требует уровень >= 5 и запрещает снимать собственную отметку. |
| `app/Policies/CommentPolicy.php` | 98 | `CommentPolicy`, `viewAny`, `view`, `create`, `update`, `delete`, `publish` | Политика модерации комментариев. Строки 82–84 безусловно возвращают `true` при `$user->level >= 2`, делая проверки автора и уровня в строках 87–94 недостижимым мёртвым кодом (`SEC-FHA-06`). |
| `app/Models/User.php` | 286 | `User`, `getImageUrlAttribute`, `getLevelNameAttribute`, `isAdmin`, `questions`, `publishedQuestions`, `answers`, `comments`, `votes`, `verifications` | Сущность гражданина с **13-уровневой персидской иерархией Метаранга**: `1: شهروند`, `2: خبرنگار`, `3: مشارکت کننده`, `4: توسعه دهنده`, `5: بازرس`, `6: تاجر`, `7: وکیل`, `8: شورای شهر`, `9: شهردار`, `10: فرماندار`, `11: وزیر`, `12: قاضی`, `13: قانون گذار`. |
| `app/Models/{Question,Answer,Comment}.php` | 654 | `Question`, `Answer`, `Comment` (`scopePublished`, `scopeVisible`, `votes`, `upVotes`, `downVotes`, `publisher`, `tags`, `commentable`) | Базовые реляционные модели Eloquent с полиморфными голосами и комментариями, атрибуцией публикатора и скоупами видимости. |
| `app/Http/Controllers/Api/{Question,Answer,Comment,Category,Tag,Author,User,Dashboard}Controller.php` | 1,893 | `QuestionController`, `AnswerController`, `CommentController`, `CategoryController`, `TagController`, `AuthorController`, `UserController`, `DashboardController` | Основные REST-контроллеры, реализующие все 47 объявлений маршрутов `routes/api.php`. |
| `database/seeders/{MigrateDatabaseSeeder,PersianDataSeeder}.php` | 1,097 | `MigrateDatabaseSeeder`, `PersianDataSeeder`, `run` | Конвейер миграции устаревшей БД и сидер богатых персидских/джалалийских тестовых данных для разработки. |

---

## 4. Верификация межрепозиторных контрактов, аудит безопасности и примеры вызовов API

### 4.1 Матрица паритета межрепозиторных контрактов (`AUDIT-v2026.12.19-R3`)

| Партнёр / Домен контракта | Верифицированное фактическое наблюдение (Ground-Truth) | Статус паритета | Пакет исправления |
| :--- | :--- | :---: | :--- |
| **Паритет API с `faqhub-web`** (`src/services/api.ts`) | Подтверждено **8 конкретных несоответствий контрактов** с `faqhub-web`:<br>1. `GET /users/{id}` — мёртвый маршрут 404 (такого эндпоинта не существует).<br>2. Конфликт `GET /questions/{id}` против `{question:slug}` и обёртки `{data}` на бэкенде.<br>3. `vote()` возвращает корневой `{upvotes, downvotes, user_vote}`, тогда как веб читает `response.data`.<br>4. `getTag(slug)` не распаковывает обёртку `.data`.<br>5. `getCategoryServer` не распаковывает обёртку `.data`.<br>6. `getCategoryQuestionsServer` ожидает корневой ключ `category`.<br>7. `getAuthorQuestionsServer` ожидает корневой ключ `author`.<br>8. **Рассинхронизация TTL токена и cookie:** `AuthController::callback()` выпускает **1-часовой** токен Sanctum, тогда как `config/sanctum.php` и cookie `faqhub-web` рассчитаны на **30 дней** (`43200` мин). | **8 расхождений** | `MR-FHA-01`, `MR-FHA-05` |
| **Перекрёстная проверка первопричины `SEC-FHW-01` в `faqhub-web`** | `AuthController::callback()` (`L138-166`) перенаправляет на `FRONTEND_APP_URL#token=<plainTextToken>`, вынуждая `AuthContext` в `faqhub-web` копировать сырой токен в `localStorage['auth_token']` и отправлять его без проверки в `/api/auth/session`. При этом `/api/auth/me` (`auth:sanctum`) соблюдает 1ч срок действия, а `OptionalAuthSanctum` полностью игнорирует `expires_at`. | **Критическое расхождение** | `MR-FHA-01` |
| **Паритет с `ai-mcp-server`** (`src/tools/index.ts:281-295`) | Указан как атомарный партнёр, однако инструмент `search_metarang_docs` совершает **0 живых HTTP-запросов** к `faqhub-api` и возвращает нерабочую статическую ссылку в стиле WordPress (`${faqhubUrl}/?s=...`) вместо вызова `GET /api/questions/search`. | **0 живых вызовов** | `MR-FHA-05` |
| **Пробел OpenAPI 3.1 в `shared-contracts`** | В `WORLD-OF-METARANG/shared-contracts` отсутствует машиночитаемая спецификация OpenAPI 3.1 для `faqhub-api`, что допускает незамеченный дрейф контрактов с `faqhub-web` и `ai-mcp-server`. | **Спецификация отсутствует** | `MR-FHA-05` |
| **`sso-core` и `api.metarang.com`** | Использует `OAUTH_SERVER_URL` (`/oauth/authorize`, `/oauth/token`, `/api/user`) и отправляет задачу `FetchUserLevel` на `https://api.metarang.com/api/user/{code}/level`. Отсутствуют PKCE (`S256`) и привязка `state` к сессии. | **Активен (требует усиления)** | `MR-FHA-01` |

### 4.2 Прозрачный реестр аудита безопасности, тестов и гипермасштаба (`SEC-FHA-01..07`)

Все существующие находки на `origin/main` открыто зафиксированы как рабочие пакеты в `task-hub` (в рамках документационных волн производственный PHP-код не изменяется):

| ID находки | Критичность | Расположение в коде | Верифицированная техническая находка | Целевой `Task-UID` |
| :--- | :---: | :--- | :--- | :--- |
| **`SEC-FHA-01`** | **CRITICAL** | `app/Http/Controllers/AuthController.php:33,68-73,105-110,158-166`; `app/Models/User.php:55-72` | Глобальный не привязанный к сессии ключ кэша `oauth_state` (OAuth Login CSRF + гонка при одновременном входе двух пользователей), сравнение за непостоянное время, отсутствие PKCE (`S256`), передача сырого токена во фрагменте `#token=` (первопричина `SEC-FHW-01`), хранение OAuth-токенов открытым текстом в БД и отсутствие `access_token` в `User::$hidden`. | `MR-FHA-01-OAUTH-PKCE-STATE-AND-BFF-SESSION-EXCHANGE` |
| **`SEC-FHA-02`** | **CRITICAL** | `app/Http/Controllers/Api/{QuestionController:92,196; AnswerController:83; CommentController:62}`; `app/Services/HtmlSanitizer.php:202-207,226-237,247-249,323-336` | Полный обход серверной XSS-очистки при `store`/`update` вопросов и `store` ответов/комментариев, так как контроллеры читают сырой `$request->content` вместо `$request->validated()` (закреплено в `QuestionSecurityTest:99` и `AnswerSecurityTest:84`); также `HtmlSanitizer` содержит обходы `unwrapNode()`, `div#sanitizer-wrapper` и `data:image/svg+xml`. | `MR-FHA-02-SERVER-XSS-SANITIZATION-AND-HTML-PURIFIER` |
| **`SEC-FHA-03`** | **HIGH** | `bootstrap/app.php:19-25`; `routes/api.php:1-95` (коммит `d43115aa`); `app/Http/Controllers/Api/{Author,Tag,Category}Controller.php` | Полное отсутствие ограничения частоты запросов (rate limiting) на `origin/main` после удаления `ApiRateLimiter` и его тестов в коммите `d43115aa` (PR `#35`); в сочетании с лимитом контента 5 МБ, неэкранированным поиском `LIKE '%...%'` и неограниченными `per_page`/`limit` открывает тривиальный вектор DoS. | `MR-FHA-03-RATE-LIMITING-RBAC-IDOR-AND-QUERY-HARDENING` |
| **`SEC-FHA-04`** | **HIGH** | `app/Http/Middleware/OptionalAuthSanctum.php:26-52`; `app/Http/Controllers/AuthController.php:138-140`; `config/sanctum.php:55` | `OptionalAuthSanctum` никогда не проверяет `$accessToken->expires_at` и `config('sanctum.expiration')`, позволяя истёкшим 1-часовым токенам бесконечно аутентифицироваться на всех маршрутах `auth.optional` и просматривать ожидающие модерации материалы. | `MR-FHA-01-OAUTH-PKCE-STATE-AND-BFF-SESSION-EXCHANGE` |
| **`SEC-FHA-05`** | **HIGH** | `app/Http/Controllers/Api/QuestionController.php:24-26,119-130,172`; `CategoryController.php:95-104`; `app/Services/ActivityService.php:33-37` | Цепочка IDOR-утечки неопубликованного контента: `QuestionController::show` пропускает `QuestionPolicy::view` и жадно подгружает неопубликованные комментарии; `CategoryController::questions` опускает `->published()`; `/api/dashboard/activity` публично раскрывает слаги неопубликованных записей. | `MR-FHA-03-RATE-LIMITING-RBAC-IDOR-AND-QUERY-HARDENING` |
| **`SEC-FHA-06`** | **HIGH** | `app/Policies/CommentPolicy.php:77-96`; `QuestionController.php:414-437`; `AuthorController.php:36-42,114-120`; `DashboardController.php:47,110,189,255,291` | Обход авторизации из-за мёртвого кода в `CommentPolicy::publish` позволяет любому гражданину уровня 2 публиковать собственные или более высокоуровневые комментарии; `QuestionController::processTags` обходит административную `TagPolicy::create`; `AuthorController::index` допускает публичный перебор email через `orWhere('email','like',...)` и утечку сырого `$e->getMessage()`. | `MR-FHA-03-RATE-LIMITING-RBAC-IDOR-AND-QUERY-HARDENING` |
| **`SEC-FHA-07`** | **MEDIUM** | `docker-compose.yml:33,47-48,81,112-144`; `config/reverb.php:85`; `routes/web.php:8-10`; `bootstrap/app.php:20`; `.github/workflows/metarang-core.yml:37`; `composer.json:3-7,20` | Продакшен-файл `docker-compose.yml` запускает `php artisan serve` со слабыми паролями по умолчанию и публикует неиспользуемый Reverb (`allowed_origins: ['*']`); `routes/web.php:9` раскрывает версию Laravel; глобальный `StartSession` создаёт сессии на stateless API-запросах; в `ai-spec-gate` отсутствует `security-gate` в `needs`; `composer.json` указывает `MIT` и содержит `ybazli/faker` в prod `require`; в git отслеживается `build/junit.xml`. | `MR-FHA-04`, `MR-FHA-05` |
| **`TEST-FHA-01` / `PERF-FHA-01` / `DEBT-FHA-01`** | **HIGH / MED** | `QuestionSecurityTest.php:99`; `QuestionResource.php:58-101`; `OptionalAuthSanctum.php:51`; `.env.example` | Тесты безопасности закрепляют сохранение неочищенного `<script>`; тяжёлые N+1-запросы политик и голосов (2–6 лишних SQL-запросов на строку) + синхронная запись `last_used_at` на GET; отсутствие переменных OAuth/FTP/Reverb и раскол `FQHUB_FRONTEND_URL` против `FRONTEND_APP_URL` в `.env.example`. | `MR-FHA-02`, `MR-FHA-04`, `MR-FHA-05` |

### 4.3 Примеры использования REST API

```bash
# 1. Инициировать OAuth-вход через Единый вход «Туннель времени» (SSO)
curl -s -X POST "https://api.faqhub.ir/api/auth/redirect" \
  -H "Accept: application/json" \
  -H "Content-Type: application/json" \
  -d '{"intended_url":"https://faqhub.ir/questions"}'

# 2. Получить профиль аутентифицированного гражданина (строго проверяет 1ч срок auth:sanctum)
curl -s "https://api.faqhub.ir/api/auth/me" \
  -H "Accept: application/json" \
  -H "Authorization: Bearer ${SANCTUM_TOKEN}"

# 3. Поиск опубликованных вопросов (целевой эндпоинт для интеграции ai-mcp-server)
curl -s "https://api.faqhub.ir/api/questions/search?q=metarang&per_page=15" \
  -H "Accept: application/json"

# 4. Создать новый вопрос (аутентифицированный гражданин)
curl -s -X POST "https://api.faqhub.ir/api/questions" \
  -H "Accept: application/json" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer ${SANCTUM_TOKEN}" \
  -d '{"title":"Как работает модерация граждан уровня 4?","content":"<p>Текст вопроса</p>","category_id":1,"tags":["governance","levels"]}'

# 5. Проголосовать «за» вопрос (возвращает корневой {upvotes, downvotes, user_vote})
curl -s -X POST "https://api.faqhub.ir/api/questions/1/vote" \
  -H "Accept: application/json" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer ${SANCTUM_TOKEN}" \
  -d '{"type":"up"}'

# 6. Опубликовать ожидающий вопрос гражданина более низкого уровня (модератор уровня >= 2)
curl -s -X POST "https://api.faqhub.ir/api/questions/1/publish" \
  -H "Accept: application/json" \
  -H "Authorization: Bearer ${MODERATOR_TOKEN}"
```

---

## 5. Точные команды установки, миграций, запуска, линтинга и тестирования

> **Требования к среде исполнения:** Файл `composer.json` требует **PHP `^8.4`** с расширениями `pdo_mysql` / `pdo_sqlite`, `mbstring`, `xml`, `dom`, `curl`, `gd` и `redis`, а также Composer 2.x. Хосты с PHP 8.3 не могут напрямую устанавливать зависимости или запускать набор тестов без PHP 8.4 или контейнеров Docker Compose репозитория.

### 5.1 Локальная разработка (PHP 8.4 + Composer)

```bash
# 1. Детерминированная установка PHP-зависимостей по lock-файлу
composer install --prefer-dist --no-interaction

# 2. Создание файла окружения и генерация ключа приложения Laravel
cp .env.example .env
php artisan key:generate

# 3. Применение миграций БД (и опциональный сидинг персидских тестовых данных)
php artisan migrate
php artisan db:seed --class=PersianDataSeeder

# 4. Создание символической ссылки публичного хранилища (аватары и загрузки)
php artisan storage:link

# 5. Запуск локального сервера разработки (порт 8000) или полного конкурентного стека
php artisan serve --host=127.0.0.1 --port=8000
# Альтернативный единый запуск из composer.json:
composer run dev
```

### 5.2 Стек Docker Compose (локальная разработка и проверка продакшена)

```bash
# Запуск полного локального стека (PHP 8.4 app, MySQL 8.4, Redis 7, queue worker, scheduler)
docker compose -f docker-compose.dev.yml up --build -d

# Проверка продакшен-манифеста Dokploy Compose (см. MR-FHA-04 о переходе на PHP-FPM+Nginx)
docker compose config

# Выполнение миграций и тестов внутри контейнера PHP 8.4
docker compose -f docker-compose.dev.yml exec app php artisan migrate --force
docker compose -f docker-compose.dev.yml exec app php artisan test
```

### 5.3 Обязательные команды проверки стиля (Pint) и тестов PHPUnit

```bash
# 1. Проверка соответствия стилю Laravel Pint (нулевые расхождения)
vendor/bin/pint --test

# 2. Запуск полного набора PHPUnit 12 (97 файлов / 897 методов / 923 кейса)
php artisan test

# 3. Каноническая точка запуска тестов Composer (очищает кэш конфигурации и запускает php artisan test)
composer test

# 4. Параллельный запуск тестов через ParaTest (опциональное ускорение)
php artisan test --parallel
```

---

## 6. Матрица переменных окружения и конфигурации времени исполнения

Сервис `faqhub-api` считывает конфигурацию из `.env` через `config/{app,database,services,sanctum,filesystems,reverb,sentry}.php` и `docker-compose.yml`. Обратите внимание, что `.env.example` в настоящее время опускает часть ключей `OAUTH_*`, `FTP_*`, `REVERB_*` и задаёт `FQHUB_FRONTEND_URL`, тогда как `config/services.php:42` читает `FRONTEND_APP_URL` (унификация запланирована в `MR-FHA-05`).

| Группа переменных | Переменные окружения | Значение по умолчанию / формат | Назначение и замечания по безопасности |
| :--- | :--- | :--- | :--- |
| **Ядро приложения** | `APP_NAME`, `APP_ENV`, `APP_KEY`, `APP_DEBUG`, `APP_URL`, `APP_LOCALE`, `APP_FALLBACK_LOCALE` | `local` / `production`, `APP_DEBUG=false` в prod, `APP_URL=https://api.faqhub.ir` | Базовая загрузка Laravel; `APP_URL` формирует OAuth redirect URI (`APP_URL/auth/callback`) и URL публичных файлов. |
| **Раскол домена фронтенда** | `FRONTEND_APP_URL` *(читается в `config/services.php:42`)*<br>`FQHUB_FRONTEND_URL` *(присутствует в `.env.example:6`)* | `https://faqhub.ir` (prod) / `http://localhost:3000` (dev) | Задаёт базовый URL редиректа после OAuth. Задавайте **обе** переменные до унификации в `MR-FHA-05`. |
| **OAuth «Туннель времени»** | `OAUTH_SERVER_URL`, `OAUTH_CLIENT_ID`, `OAUTH_CLIENT_SECRET` | `https://accounts.irpsc.com` + секреты из хранилища | Связывает `AuthController` с `WORLD-OF-METARANG/sso-core` (`/oauth/authorize`, `/oauth/token`, `/api/user`). Никогда не коммитьте реальные секреты. |
| **API-токены Sanctum** | `SANCTUM_TOKEN_EXPIRATION`, `SANCTUM_STATEFUL_DOMAINS`, `SANCTUM_TOKEN_PREFIX` | `43200` (30 дней в `config/sanctum.php:55`) | Управляет сроком жизни Bearer-токенов и доменами SPA. Сейчас рассинхронизирован с `now()->addHour()` в `AuthController.php:138` (`SEC-FHA-04`). |
| **Реляционная БД** | `DB_CONNECTION`, `DB_HOST`, `DB_PORT`, `DB_DATABASE`, `DB_USERNAME`, `DB_PASSWORD`, `DB_ROOT_PASSWORD` | `sqlite` (`.env.example`) / MySQL `8.4` (`faqhub-mysql:3306` в Docker) | Основное хранилище вопросов, ответов, комментариев, голосов, пользователей и `activity_log`. Всегда переопределяйте пароли Docker по умолчанию. |
| **Redis, кэш и очереди** | `REDIS_CLIENT`, `REDIS_HOST`, `REDIS_PORT`, `REDIS_PASSWORD`, `CACHE_STORE`, `QUEUE_CONNECTION`, `SESSION_DRIVER` | `phpredis`, `127.0.0.1:6379` (`faqhub-redis` в Docker), `redis` в prod | Обеспечивает кэш (`oauth_state`), фоновые задачи (`FetchUserLevel`, `LoginNotification`, `GenerateSitemaps`) и сессии. |
| **Хранилище, FTP и карты сайта** | `FILESYSTEM_DISK`, `FTP_HOST`, `FTP_USERNAME`, `FTP_PASSWORD`, `FAQHUB_STATIC_PATH`, `SITEMAPS_HOST_PATH` | `local` / `public` / `ftp`; `./data/faqhub/sitemaps` | Загрузка аватаров (`storage/app/public/avatars`), удалённый FTP-диск (`league/flysystem-ftp`) и сгенерированные XML-карты сайта. |
| **WebSocket Reverb (не используется)** | `BROADCAST_CONNECTION`, `REVERB_APP_ID`, `REVERB_APP_KEY`, `REVERB_APP_SECRET`, `REVERB_HOST`, `REVERB_PORT`, `REVERB_SCHEME`, `REVERB_SERVER_HOST`, `REVERB_SERVER_PORT` | `log` (dev) / `reverb` (`:8080` в Docker) | В коде **0 событий `ShouldBroadcast`**; `config/reverb.php:85` задаёт `allowed_origins: ['*']`. Отключить или ограничить согласно `MR-FHA-04`. |
| **Наблюдаемость (Sentry)** | `SENTRY_LARAVEL_DSN`, `SENTRY_TRACES_SAMPLE_RATE`, `SENTRY_PROFILES_SAMPLE_RATE`, `SENTRY_ENABLE_LOGS`, `SENTRY_SEND_DEFAULT_PII`, `LOG_CHANNEL`, `LOG_STACK` | Self-hosted `sentry.irpsc.com`, `SENTRY_SEND_DEFAULT_PII=false` | Перехватывает необработанные исключения через `bootstrap/app.php` (`Sentry\Laravel\Integration`) и структурированные логи `stderr`/`sentry_logs`. |

---

## 7. Четыре обязательных шлюза `ci-actions@v2`

Каждый Pull Request в ветки `main` или `staging` контролируется файлом `.github/workflows/metarang-core.yml`, вызывающим `WORLD-OF-METARANG/ci-actions@v2` через **Четыре обязательных шлюза `ci-actions@v2`** (плюс `domain-pr-gates`, `semantic-release` на `main` и `issue-guard` для задач):

1. **`governance` (`reusable-pr-governance.yml@v2`):** Требует Conventional Commits, подпись DCO (`git commit -s`), валидный `Citizen-ID` (`HM-\d{4,10}`), привязанный `Task-UID` из `WORLD-OF-METARANG/task-hub` и отмеченные чекбоксы DCO / `GNU AGPL-3.0` в двуязычном 4-секционном шаблоне PR.
2. **`auto-ci` (`reusable-auto-ci.yml@v2`) и `domain-pr-gates`:** Выполняет автоматическую валидацию репозитория, проверку стиля PHP (`vendor/bin/pint --test`), запуск PHPUnit (`composer test` / `php artisan test`) и строгий контроль окончаний строк `LF` (`\n`).
3. **`security-gate` (`reusable-security-gate.yml@v2`):** Запускает сканирование секретов `Gitleaks`, статический анализ `Semgrep SAST`, проверку CVE зависимостей и контейнеров `Trivy`, пиннинг сторонних GitHub Actions по 40-символьному SHA коммита, явную передачу секретов (запрет `secrets: inherit`) и строгий запрет на встроенные директивы подавления сканеров статического анализа или поиска секретов.
4. **`ai-spec-gate` (`reusable-ai-spec-gate.yml@v2`):** Проверяет соответствие изменений спецификации связанной задачи `task-hub` через `gemini-spec-hard-gate`.

> **Заметка по активному усилению CI (`SEC-FHA-07` / `MR-FHA-05`):** На базовой ветке `origin/main` строка 37 `.github/workflows/metarang-core.yml` указывает `ai-spec-gate.needs: [governance]` вместо `[governance, security-gate]` (риск коллизий лимитов Gemini `429` с `agent-redteam`) и задаёт широкие права `write` на верхнем уровне workflow. Оба пункта запланированы к атомарному исправлению в `MR-FHA-05-CONTRACT-PARITY-OPENAPI-MCP-AND-CI-SYNC`.

---

## 8. Процесс Issue-First в `task-hub` и учёт XP

Прямые коммиты в `main` строго запрещены. Все инженерные, защитные и документационные изменения следуют протоколу Issue-First экосистемы **Метавселенная Метаранг** для начисления верифицированного вклада в **Реестр опыта XP и международного резюме**:

1. **Начните с утверждённой задачи хаба:** Используйте активный `Task-UID` в [`WORLD-OF-METARANG/task-hub`](https://github.com/WORLD-OF-METARANG/task-hub) — для 3-й волны бэкенд-документации это родительская задача [`WORLD-OF-METARANG/task-hub#106`](https://github.com/WORLD-OF-METARANG/task-hub/issues/106) (`MR-README-03-WAVE3`), связанная с подзадачей репозитория [`WORLD-OF-METARANG/faqhub-api#42`](https://github.com/WORLD-OF-METARANG/faqhub-api/issues/42) — либо возьмите в работу один из аудированных пакетов исправлений (`MR-FHA-01`..`MR-FHA-05`).
2. **Проверка подзадачи и радиуса поражения до `git push`:** Перед отправкой ветки убедитесь, что подзадача репозитория назначена и прикреплена к родительской задаче волны, а также изучите `GEMINI.md` и `code-graph/snapshots/repos/faqhub-api.symbols.json` для оценки влияния на `faqhub-web`, `sso-core`, `ai-mcp-server` и `shared-contracts`.
3. **Подпись DCO, паритет 7 языков и двуязычная передача:** Подписывайте каждый коммит (`git commit -s`), фиксируйте результаты на двух языках (английский + персидский) в `docs/tasks/<TASK-UID>/README.md`, синхронизируйте корневой `README.md` с `docs/i18n/README.{fa,ar,ru,zh,tr,ja}.md` и указывайте `Task-UID`, `Citizen-ID` (`HM-2000001`) и `Closes WORLD-OF-METARANG/faqhub-api#<issue>` в 4-секционном описании PR.
4. **Координация через рабочую группу Bale:** Автоматические уведомления о статусе PR и начислении XP маршрутизируются в `repo:faqhub-api` (`team_chat_id: 5592462467` в `github-bale-router/kv-seed.json`).
5. **Ссылки на все 5 хранилищ управления (Governance Vaults):**
   - **Хранилище 1 — Техническое досье аудита (`audit-engine`):** [`audit-engine/catalog/backend-distributed/faqhub-api/FORENSIC_DOSSIER.md`](https://github.com/WORLD-OF-METARANG/audit-engine/blob/main/catalog/backend-distributed/faqhub-api/FORENSIC_DOSSIER.md) · [`technical-analysis.json`](https://github.com/WORLD-OF-METARANG/audit-engine/blob/main/catalog/backend-distributed/faqhub-api/technical-analysis.json)
   - **Хранилище 2 — Снимок AST-символов (`code-graph`):** [`code-graph/snapshots/repos/faqhub-api.symbols.json`](https://github.com/WORLD-OF-METARANG/code-graph/blob/main/snapshots/repos/faqhub-api.symbols.json)
   - **Хранилище 3 — Каноническое руководство агента (`repo-topology`):** [`repo-topology/topology/agents-guides/faqhub-api.GEMINI.md`](https://github.com/WORLD-OF-METARANG/repo-topology/blob/main/topology/agents-guides/faqhub-api.GEMINI.md)
   - **Хранилище 4 — Исполнительная архитектурная хартия (`executive-specs`):** [`executive-specs/architecture/dossiers/backend-distributed/faqhub-api-charter.md`](https://github.com/WORLD-OF-METARANG/executive-specs/blob/main/architecture/dossiers/backend-distributed/faqhub-api-charter.md)
   - **Хранилище 5 — GEO-досье для ИИ-краулеров (`metarang-media`):** [`metarang-media/geo-dossiers/faqhub-api.md`](https://github.com/WORLD-OF-METARANG/metarang-media/blob/main/geo-dossiers/faqhub-api.md)

---

<!-- METARANG-GOV-GRAPH:START -->
## Живой граф управления, межрепозиторной топологии и Master Sheet

![GOV-STAGE-11](https://img.shields.io/badge/GOV--STAGE--11-staging_%E2%86%92_Dokploy_%2B_k6_%E2%86%92_main-0ea5e9)

- **Каноническая роль и слой:** `faqhub-api` · `backend` / `backend-distributed` (`ci_profile: php-laravel`) — Laravel REST API for multilingual citizen knowledge base & Q&A workflows | سرویس API پایگاه دانش و پرسش‌وپاسخ شهروندان متارنگ با Laravel
- **Маршрут доставки GOV-STAGE-11:** `staging -> Dokploy Stage + Grafana k6 (AUD-05) -> main` (`dokploy_stage_enabled: true`)
- **Репозитории плоскости управления:** [`.github`](https://github.com/WORLD-OF-METARANG/.github) · [`task-hub`](https://github.com/WORLD-OF-METARANG/task-hub) · [`ci-actions`](https://github.com/WORLD-OF-METARANG/ci-actions) · [`executive-specs`](https://github.com/WORLD-OF-METARANG/executive-specs) · [`repo-topology`](https://github.com/WORLD-OF-METARANG/repo-topology) · [`code-graph`](https://github.com/WORLD-OF-METARANG/code-graph) · [`audit-engine`](https://github.com/WORLD-OF-METARANG/audit-engine) · [`ai-mcp-server`](https://github.com/WORLD-OF-METARANG/ai-mcp-server) · [`github-bale-router`](https://github.com/WORLD-OF-METARANG/github-bale-router) · [`core-algorithms`](https://github.com/WORLD-OF-METARANG/core-algorithms) · [Живая Конституция `v2.3.0`](https://github.com/WORLD-OF-METARANG/executive-specs/blob/main/constitution/governance-constitution.json)
- **Поставщики вверх по потоку (Upstream):** [`ci-actions`](https://github.com/WORLD-OF-METARANG/ci-actions) · [`core-microservices`](https://github.com/WORLD-OF-METARANG/core-microservices)
- **Потребители вниз по потоку (`LOCKSTEP`):** [`ai-mcp-server`](https://github.com/WORLD-OF-METARANG/ai-mcp-server) · [`faqhub-web`](https://github.com/WORLD-OF-METARANG/faqhub-web) · [`sso-web`](https://github.com/WORLD-OF-METARANG/sso-web) · [`web-nextjs`](https://github.com/WORLD-OF-METARANG/web-nextjs)
- **Каталогизированные алгоритмы ядра (`GOV-ALGO-10`):** [`ALG-XP-05`](https://github.com/WORLD-OF-METARANG/faqhub-api/blob/main/app/Http/Controllers/Api/AuthorController.php#L12-L12) (class AuthorController) · [Центральный реестр](https://github.com/WORLD-OF-METARANG/core-algorithms/blob/main/catalog/algorithms-registry.json)
- **Единая таблица Master Google Sheet (10 вкладок, публичные ссылки):** [1. `Discussions_Queue`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1003#gid=1003) · [2. `Repo_Registry`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=0#gid=0) · [3. `Issues_Queue`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1002#gid=1002) · [4. `Dashboard_Summary`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1001#gid=1001) · [5. `Repo_Readmes_Master`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=656180027#gid=656180027) · [6. `Org_Audit_Snapshots`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1005#gid=1005) · [7. `Contributors_Master`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=483767247#gid=483767247) · [8. `Forensic_Bugs_Tracker`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=491700838#gid=491700838) · [9. `Historical_Tasks_Catalog`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=25717900#gid=25717900) · [10. `Core_Algorithms_Registry`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1804485187#gid=1804485187)
<!-- METARANG-GOV-GRAPH:END -->
