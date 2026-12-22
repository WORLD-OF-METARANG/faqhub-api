<!-- METARANG-7LANG-HEADER-START -->
<!-- METARANG-DOC-REV: 2026-12-20T20:32:07Z | c6fb05583e70 -->
<div itemscope itemtype="https://schema.org/SoftwareSourceCode">
  <meta itemprop="name" content="WORLD-OF-METARANG / faqhub-api" />
  <meta itemprop="codeRepository" content="https://github.com/WORLD-OF-METARANG/faqhub-api" />
  <meta itemprop="programmingLanguage" content="PHP 8.4, Laravel 13, Sanctum 4.3, MySQL 8.4, Redis 7" />
  <meta itemprop="version" content="AUDIT-v2026.12.19-R3" />
  <meta itemprop="inLanguage" content="tr-TR" />
</div>

![Audit Version](https://raw.githubusercontent.com/WORLD-OF-METARANG/audit-engine/main/badges/org-audit-version.svg) ![40-Repo Readiness](https://raw.githubusercontent.com/WORLD-OF-METARANG/audit-engine/main/badges/org-stability.svg) ![8 Operational Flows](https://raw.githubusercontent.com/WORLD-OF-METARANG/audit-engine/main/badges/org-operational-flows.svg)

**Resmi Diller (7/7):** [English](https://github.com/WORLD-OF-METARANG/faqhub-api/blob/main/README.md) · [فارسی](https://github.com/WORLD-OF-METARANG/faqhub-api/blob/main/docs/i18n/README.fa.md) · [العربية](https://github.com/WORLD-OF-METARANG/faqhub-api/blob/main/docs/i18n/README.ar.md) · [Русский](https://github.com/WORLD-OF-METARANG/faqhub-api/blob/main/docs/i18n/README.ru.md) · [简体中文](https://github.com/WORLD-OF-METARANG/faqhub-api/blob/main/docs/i18n/README.zh.md) · [Türkçe](https://github.com/WORLD-OF-METARANG/faqhub-api/blob/main/docs/i18n/README.tr.md) · [日本語](https://github.com/WORLD-OF-METARANG/faqhub-api/blob/main/docs/i18n/README.ja.md)
> **Mimari Rol (`backend-distributed` · `REPO-023`):** PHP 8.4, Laravel 13, Laravel Sanctum 4.3, Spatie Activitylog 5.0, MySQL 8.4, Redis 7 ve 13 kademeli vatandaş moderasyon politikaları üzerine kurulu, `faqhub-web` platformuna güç veren resmi **Metarang Açık Kaynak Metaverse** Topluluk Soru-Cevap ve Bilgi Bankası REST API'si (`Anjoman-Ham / انجمن حم`, `api.faqhub.ir`).
<!-- METARANG-7LANG-HEADER-END -->

# WORLD-OF-METARANG / `faqhub-api` (`REPO-023`)

40 depolu **Metarang Açık Kaynak Metaverse** hiper-ölçekli açık kaynak ekosistemi (`GNU AGPL-3.0`) içindeki **Anjoman-Ham (`انجمن حم`) Topluluk Soru-Cevap ve Bilgi Bankası** (`api.faqhub.ir`) resmi arka uç REST API'sidir. `faqhub-web` (`faqhub.ir`) istemcisine **Zaman Tüneli Tekli Oturum Açma (SSO)** OAuth girişi, Laravel Sanctum API belirteçleri, 13 kademeli Metarang vatandaş moderasyonu, Celali/Farsça doğrulama, etkinlik akışları ve zamanlanmış XML site haritaları sunar.

> **Dokümantasyon Doğruluk Bildirimi (`AUDIT-v2026.12.19-R3`):** Kaynak koda dayalı bu tam kapsamlı README, depoda daha önce bulunan ve yanlışlıkla Laravel 12 + Vue 3 + PrimeVue + MIT monolitik SPA tanımlayan eski README belgesinin yerini alır. Doğrulanmış `origin/main` (`d897e832ee15686ece2f82cecc74155de9f4f557`) üzerinde `faqhub-api`, **`GNU AGPL-3.0-only`** (`LICENSE`) lisanslı **saf başlıksız (headless) bir Laravel 13 / PHP 8.4 REST API** olup ayrıştırılmış Next.js 15 ön yüzüne (`WORLD-OF-METARANG/faqhub-web`) hizmet verir.

---

## 1. Mimari Rol ve 4D Yönetişim Taksonomisi

`WORLD-OF-METARANG/faqhub-api` (`REPO-023`), ilişkisel Soru-Cevap alanının (sorular, cevaplar, çok biçimli yorumlar, yukarı/aşağı oylama, etiketler, kategoriler, sabitleme, öne çıkarma, cevap doğruluğu onaylama ve vatandaş etkinlik akışları) sahibidir; üst katmanda **Zaman Tüneli Tekli Oturum Açma (SSO)** kimlik doğrulaması için `sso-core` (`accounts.irpsc.com`) ve eşzamansız vatandaş seviye senkronizasyonu (`FetchUserLevel`) için `api.metarang.com` ile entegre olur. Aşağıdaki her metrik doğrudan `d897e832ee15686ece2f82cecc74155de9f4f557` (`AUDIT-v2026.12.19-R3`) temel commit'i üzerinden doğrulanmıştır.

| Yönetişim Boyutu | Doğrulanmış Kaynak Kod Değeri (Ground-Truth) | Kanonik Referans |
| :--- | :--- | :--- |
| **Depo Kimliği ve Kısa Adı** | `REPO-023` · `WORLD-OF-METARANG/faqhub-api` (`world-of-metarang/faqhub-api`) | `audit-engine/catalog/index-40-repos.json` |
| **Boyut 1 — Bilim Dalı** | `backend-distributed` (dağıtık arka uç mimarisi) | `audit-engine/catalog/index-40-repos.json` |
| **Boyut 2 — Yürütme Düzlemi (Plane)** | `Backend-Go-Laravel` (`laravel13-php84-qa-knowledge-api`) | `audit-engine/catalog/index-40-repos.json` |
| **Boyut 3 — Kritiklik Kademesi (Tier)** | `Tier-3-Experience-Edge` | `audit-engine/catalog/index-40-repos.json` |
| **Boyut 4 — Denetim Sürümü ve Hazırlık** | `AUDIT-v2026.12.19-R3` · **`%89`** Denetim Hazırlık Puanı | `audit-engine` Adli Kasası |
| **Temel Commit SHA (`origin/main`)** | `d897e832ee15686ece2f82cecc74155de9f4f557` | `git rev-parse origin/main` |
| **Ana Çalışma Zamanı Yığını** | PHP `^8.4`, Laravel `^13.0`, Sanctum `^4.3`, Reverb `^1.10` (kullanılmıyor), Spatie Activitylog `^5.0`, Spatie Sitemap `^8.2`, Flysystem FTP `^3.0`, Sentry `^4.0`, MySQL `8.4`, Redis `7` | `composer.json`, `docker-compose.yml` |
| **Kod Tabanı Büyüklüğü** | **`365`** izlenen dosya (`141` modülde `13,475` test dışı kod satırı; toplam `30,083` kod satırı) | Doğrudan AST ve git taraması |
| **Dışa Aktarılan Semboller** | `141` test dışı kaynak ve iş akışı modülünde **`373`** dizinlenmiş sembol | `code-graph/snapshots/repos/faqhub-api.symbols.json` |
| **Otomatik Test Paketi** | **`97`** test dosyası (`60` Feature + `28` Unit = `88` test sınıfı, **`897`** test metodu, **`923`** DataProvider senaryosu, `16,608` test satırı; PHPUnit `^12.0` + ParaTest `^7.20`) | Doğrudan PHPUnit taraması |
| **Lisans ve Kod Sahipliği** | **`GNU AGPL-3.0-only`** (`LICENSE`; `composer.json` içindeki eski `MIT` kaydı `MR-FHA-05` altında izlenmektedir) · Küresel CODEOWNER `@hosseinqadiri` | `LICENSE`, `.github/CODEOWNERS` |
| **Atomik Kilit Eşleri (`Atomic-Lock Peers`)** | `faqhub-web`, `sso-core`, `ai-mcp-server`, `shared-contracts`, `ci-actions` | Depolar arası bağımlılık ağı |
| **Eşlenmiş Bale Çalışma Grubu** | `repo:faqhub-api` (`team_chat_id: 5592462467`) | `github-bale-router/kv-seed.json` |

---

## 2. Depolar Arası Mimari ve Yürütme Topolojisi

`faqhub-api`, web ve yapay zeka tüketicileri (`faqhub-web`, `ai-mcp-server`) ile temel kimlik ve ilerleme altyapısı (`sso-core`, `api.metarang.com`, MySQL 8.4, Redis 7) arasında Deneyim Kenarı (`Experience-Edge`) arka uç düzleminde konumlanır. Aşağıdaki diyagramlar `origin/main` üzerindeki doğrulanmış çalışma topolojisini ve `MR-FHA-01..05` kapsamında giderilmesi planlanan aktif güvenlik/sözleşme açıklarını şeffaf biçimde göstermektedir.

### 2.1 Depolar Arası Topoloji ve Etki Yarıçapı Akış Diyagramı

```mermaid
flowchart LR
    subgraph Consumers["Ön Yüz ve Yapay Zeka Tüketicileri"]
        WEB["faqhub-web (Next.js 15)\n8 Sözleşme Uyumsuzluğu + SEC-FHW-01"]
        MCP["ai-mcp-server (Edge Worker)\nAtomik Eş (0 Canlı API Çağrısı)"]
    end

    subgraph FAQAPI["faqhub-api (Laravel 13 · PHP 8.4 · REPO-023)"]
        AUTH["AuthController (/api/auth/*)\nKüresel oauth_state · PKCE Yok · #token="]
        OPT["OptionalAuthSanctum\nexpires_at Kontrolü Yok!"]
        QA["Questions · Answers · Comments · Votes\nvalidated() XSS Temizlemesi Atlanıyor"]
        POL["13 Kademeli Vatandaş Politikaları\nCommentPolicy Ölü Kod · IDOR Sızıntısı"]
        DASH["Categories · Tags · Authors · Dashboard\n0 Hız Sınırı · Sınırsız Sayfalama"]
    end

    subgraph Infra["Üst Katman ve Depolama"]
        SSO["sso-core (Zaman Tüneli OAuth)"]
        META["api.metarang.com\nFetchUserLevel İşi"]
        DB["MySQL 8.4 + Redis 7\nKüresel StartSession Yükü"]
        REV["Reverb :8080 (Kullanılmıyor)\nallowed_origins: ['*']"]
    end

    WEB --> AUTH & OPT & QA & DASH
    MCP -. "Statik /?s= Bağlantısı (Canlı Çağrı Yok)" .-> FAQAPI
    AUTH --> SSO
    QA --> POL
    QA & DASH --> DB
    FAQAPI --> META
    FAQAPI -. "0 Broadcast Olayı" .-> REV
```

### 2.2 Operasyonel Yürütme Sırası (Zaman Tüneli OAuth ve İçerik Erişimi)

```mermaid
sequenceDiagram
    autonumber
    actor Citizen as Vatandaş Tarayıcısı (faqhub-web)
    participant Web as faqhub-web (Next.js BFF/SSR)
    participant API as faqhub-api (Laravel 13)
    participant SSO as sso-core (Zaman Tüneli OAuth)
    participant Meta as api.metarang.com
    participant DB as MySQL 8.4 / Redis 7

    Citizen->>API: POST /api/auth/redirect
    API->>DB: cache()->put('oauth_state', random) (Küresel Anahtar! PKCE Yok)
    API-->>Citizen: Yönlendirme URL -> sso-core /oauth/authorize
    Citizen->>SSO: Girişi Onayla
    SSO-->>API: GET /auth/callback?code=...&state=...
    API->>SSO: Kod takası -> /oauth/token ve /api/user
    API->>DB: 1 saatlik Sanctum Belirteci + Düz Metin OAuth Belirteçleri Kaydet
    API->>Meta: FetchUserLevel(user) Kuyruğa Al -> GET /api/user/{code}/level
    API-->>Web: 302 Yönlendirme -> FRONTEND_URL#token=<plainTextToken> (SEC-FHW-01 Nedeni)
    Web->>API: GET /api/auth/me (auth:sanctum -> 1s Süre Dolumunu Uygular)
    Web->>API: GET /api/questions/{slug} (OptionalAuthSanctum -> Süreyi Yok Sayar!)
    API-->>Web: Soru JSON + Yayınlanmamış Yorumlar
```

---

## 3. Kod Tabanı Anatomisi, Tam Rota Grupları ve Dışa Aktarılan Semboller

API yüzeyi, **`routes/api.php` içindeki 47 rota bildiriminden** (`tags`, `categories` ve `authors` için `apiResource` bağlamalarıyla **56 HTTP REST uç noktasına** genişler), ayrıca `routes/web.php` içindeki **`GET /auth/callback`** ile genel yakalayıcı rotadan ve `bootstrap/app.php` içinde tanımlanan Laravel **`GET /up`** sağlık uç noktasından oluşur.

### 3.1 Tam API ve Web Rota Grupları (`routes/api.php` ve `routes/web.php`)

| Alan Grubu | HTTP Yöntemleri ve Uç Nokta Kalıpları | Denetleyici ve Eylemler | Kimlik Doğrulama / Koruma Durumu (`origin/main`) |
| :--- | :--- | :--- | :--- |
| **Zaman Tüneli SSO ve Kimlik** (3 API + 1 Web) | `POST /api/auth/redirect`<br>`GET /auth/callback` *(web)*<br>`GET /api/auth/me`<br>`POST /api/auth/logout` | `AuthController::{redirect, callback, me, logout}` | `redirect`: `guest`; `me`, `logout`: `auth:sanctum`; `callback`: önbellekten `oauth_state` çeken web rotası |
| **Soru Keşfi ve CRUD** (8 rota) | `GET /api/questions/recommended`, `GET /api/questions/popular`, `GET /api/questions/search`<br>`GET /api/questions`, `POST /api/questions`, `GET /api/questions/{question:slug}`, `PUT /api/questions/{question}`, `DELETE /api/questions/{question}` | `DashboardController::{recommendedQuestions, popularQuestions}`<br>`QuestionController::{search, index, store, show, update, destroy}` | Okumalar `auth.optional` (`OptionalAuthSanctum`) veya herkese açık; yazmalar `auth:sanctum` + kurucu içinde `QuestionPolicy` gerektirir |
| **Soru Moderasyonu ve Kürasyon** (5 rota) | `POST /api/questions/{question}/publish`<br>`POST /api/questions/{question}/pin`, `DELETE /api/questions/{question}/pin`<br>`POST /api/questions/{question}/feature`, `DELETE /api/questions/{question}/feature` | `QuestionController::{publish, pin, unpin, feature, unfeature}` | `auth:sanctum` + 13 seviyeli `QuestionPolicy` (`publish` >= L2, `feature`/`unfeature` >= L4 ve 2 öğe kotası) |
| **Cevaplar ve Doğruluk Onayı** (6 rota) | `GET /api/questions/{question:id}/answers`, `POST /api/questions/{question:id}/answers`<br>`PUT /api/answers/{answer}`, `DELETE /api/answers/{answer}`<br>`POST /api/answers/{answer}/publish`, `POST /api/answers/{answer}/toggle-correctness` | `AnswerController::{index, store, update, destroy, publish, toggleCorrectness}` | Okumada `auth.optional`; yazmada `auth:sanctum` + `AnswerPolicy` (`publish` > L2, `markAsCorrect` >= L4, `markAsNormal` >= L5) |
| **Çok Biçimli Yorumlar** (7 rota) | `GET /api/questions/{question}/comments`, `GET /api/answers/{answer}/comments`<br>`POST /api/questions/{question}/comments`, `POST /api/answers/{answer}/comments`<br>`PUT /api/comments/{comment}`, `DELETE /api/comments/{comment}`, `POST /api/comments/{comment}/publish` | `CommentController::{index, store, update, destroy, publish}` | Okumada `auth.optional`; yazmada `auth:sanctum` + `CommentPolicy` (`publish()` içindeki `SEC-FHA-06` ölü kod atlamasına dikkat) |
| **Birleşik Oylama** (3 rota) | `POST /api/questions/{question}/vote`<br>`POST /api/answers/{answer}/vote`<br>`POST /api/comments/{comment}/vote` | `QuestionController::vote`, `AnswerController::vote`, `CommentController::vote` | `auth:sanctum`; üst düzey `{upvotes, downvotes, user_vote}` JSON döndürür |
| **Kategoriler** (2 bildirim / 7 uç nokta) | `GET /api/categories/popular`<br>`GET /api/categories/{category:slug}/questions`<br>`slug` kapsamlı `apiResource('categories')` (`index`, `store`, `show`, `update`, `destroy`) | `CategoryController::{popular, questions, index, store, show, update, destroy}` | Herkese açık okuma (`SEC-FHA-05`: `questions` içinde `->published()` eksik); yazmalar yönetici korumalı |
| **Etiketler** (2 bildirim / 6 uç nokta) | `GET /api/tags/{tag:slug}/questions`<br>`slug` kapsamlı `apiResource('tags')` (`index`, `store`, `show`, `update`, `destroy`) | `TagController::{questions, index, store, show, update, destroy}` | Herkese açık okuma; doğrudan CRUD'da yönetici `TagPolicy` (`QuestionController::processTags` bunu atlar, bkz. `SEC-FHA-06`) |
| **Yazar Dizini** (2 bildirim / 3 uç nokta) | `username` kapsamlı `apiResource('authors')->only(['index', 'show'])`<br>`GET /api/authors/{user:username}/questions` | `AuthorController::{index, show, questions}` | Herkese açık okuma (`SEC-FHA-06`: `index` e-posta alt dizgesi aramasına izin verir ve `$e->getMessage()` sızdırır) |
| **Kimliği Doğrulanmış Kullanıcı Profili** (5 rota) | `GET /api/user/profile`, `GET /api/user/stats`, `GET /api/user/activity`<br>`POST /api/user/update-image`, `POST /api/user/settings` | `UserController::{profile, stats, activity, updateImage, updateSettings}` | `auth:sanctum` grubuyla sıkı korumalı; `updateImage`, `SecureImage` kuralıyla doğrulanır |
| **Pano ve Sağlık Kontrolü** (3 API + 2 Web/Sistem) | `GET /api/dashboard/stats`, `GET /api/dashboard/active-users`, `GET /api/dashboard/activity`<br>`GET /up` *(sağlık)*, `GET /{any}` *(`app()->version()` döndürür)* | `DashboardController::{stats, activeUsers, activity}` | Herkese açık uç noktalar (`/dashboard/activity` yayınlanmamış slug sızıntısı `SEC-FHA-05` ve `routes/web.php:9` sürüm ifşası `SEC-FHA-07`) |

### 3.2 Çekirdek Modüller, 13 Kademeli Moderasyon Politikaları ve Dışa Aktarılan Semboller (`373` Sembol)

| Modül Yolu | Satır | Başlıca Dışa Aktarılan Semboller | Mimari Sorumluluk ve Denetlenmiş Koruma Kalkanları |
| :--- | :---: | :--- | :--- |
| `app/Http/Controllers/AuthController.php` | 331 | `AuthController`, `redirect`, `callback`, `me`, `logout` | `sso-core` ile Zaman Tüneli OAuth girişini yönetir, profili senkronize eder, `FetchUserLevel` ve `LoginNotification` tetikler ve 1 saatlik Sanctum belirteci üretir (bkz. `SEC-FHA-01`). |
| `app/Http/Middleware/OptionalAuthSanctum.php` | 57 | `OptionalAuthSanctum`, `handle` | `bootstrap/app.php` içinde `auth.optional` takma adıyla tanımlıdır. Misafirleri reddetmeden Bearer belirtecini çözer; şu anda `expires_at` ve `sanctum.expiration` kontrolünü atlar (`SEC-FHA-04`) ve `last_used_at` alanını senkron yazar (`PERF-FHA-01`). |
| `app/Services/HtmlSanitizer.php` | 393 | `HtmlSanitizer`, `sanitize`, `escape` | FormRequest `validated()` içinde çağrılan DOMDocument tabanlı HTML temizleyici. `unwrapNode()`, `div#sanitizer-wrapper` ve `data:image/svg+xml` atlatma açıklarına sahiptir (`SEC-FHA-02`). |
| `app/Services/QuestionFilterService.php` | 181 | `QuestionFilterService`, `filter`, `getPaginatedQuestions` | Sayfalı soru listeleri için arama, kategori, etiket, çözüldü/cevapsız, görünürlük ve sıralama (`created_at`, oy, cevap, görüntülenme) filtrelerini uygular. |
| `app/Services/ActivityService.php` | 316 | `ActivityService`, `getActivities`, `hasMoreActivities`, `getActivityStats` | Spatie `activity_log` kayıtlarını vatandaş ve pano zaman çizelgelerine derler (`SEC-FHA-05`: yayınlanmamış soru slug'larını açığa çıkarır). |
| `app/Services/ActivityLogger.php` | 247 | `ActivityLogger`, `logQuestionCreated`, `logAnswerCreated`, `logCommentCreated`, `logVote`, `logPublishing`, `logFeaturing`, `logUnfeaturing`, `logAnswerCorrectness` | Tüm Soru-Cevap yaşam döngüsü değişiklikleri için `spatie/laravel-activitylog` üzerine kurulu merkezi alan denetim günlükçüsü. |
| `app/Rules/SecureImage.php` | 387 | `SecureImage`, `validate` | `POST /api/user/update-image` için görsel boyutlarını, MIME/sihirli bayt imzalarını ve yük güvenliğini kontrol eden derin avatar doğrulayıcısı. |
| `app/Jobs/FetchUserLevel.php` | 62 | `FetchUserLevel`, `handle` | OAuth girişinde `https://api.metarang.com/api/user/{code}/level` adresini çağırarak vatandaşın 13 kademeli seviyesini (`level`) senkronize eden ve terfide `score` artıran kuyruk işi. |
| `app/Jobs/GenerateSitemaps.php` | 266 | `GenerateSitemaps`, `handle` | `spatie/laravel-sitemap` ile `public/sitemaps` (`SITEMAPS_HOST_PATH`) dizinine XML site haritaları üreten zamanlanmış iş. |
| `app/Policies/QuestionPolicy.php` | 172 | `QuestionPolicy`, `viewAny`, `view`, `create`, `update`, `delete`, `publish`, `feature`, `unfeature` | Sorular için 13 seviyeli moderasyon: taslak düzenleme/silme yalnızca yazara ait; `publish` Seviye >= 2 gerektirir; `feature`/`unfeature` Seviye >= 4 gerektirir (ömür boyu 2 kota). |
| `app/Policies/AnswerPolicy.php` | 122 | `AnswerPolicy`, `update`, `delete`, `publish`, `toggleCorrectness` | Cevaplar için 13 seviyeli moderasyon: `publish` Seviye > 2 ve yazardan kesinlikle yüksek olmayı gerektirir; `markAsCorrect` Seviye >= 4 (kota = seviye numarası); `markAsNormal` Seviye >= 5 gerektirir ve kendi önceki onayını geri almayı engeller. |
| `app/Policies/CommentPolicy.php` | 98 | `CommentPolicy`, `viewAny`, `view`, `create`, `update`, `delete`, `publish` | Yorum moderasyon politikası. 82–84. satırlar `$user->level >= 2` olduğunda koşulsuz `true` döndürerek 87–94. satırlardaki sahip/seviye kontrollerini ölü koda dönüştürür (`SEC-FHA-06`). |
| `app/Models/User.php` | 286 | `User`, `getImageUrlAttribute`, `getLevelNameAttribute`, `isAdmin`, `questions`, `publishedQuestions`, `answers`, `comments`, `votes`, `verifications` | Metarang'ın **13 kademeli Farsça vatandaş seviyesi hiyerarşisini** uygulayan varlık: `1: شهروند`, `2: خبرنگار`, `3: مشارکت کننده`, `4: توسعه دهنده`, `5: بازرس`, `6: تاجر`, `7: وکیل`, `8: شورای شهر`, `9: شهردار`, `10: فرماندار`, `11: وزیر`, `12: قاضی`, `13: قانون گذار`. |
| `app/Models/{Question,Answer,Comment}.php` | 654 | `Question`, `Answer`, `Comment` (`scopePublished`, `scopeVisible`, `votes`, `upVotes`, `downVotes`, `publisher`, `tags`, `commentable`) | Çok biçimli oylama/yorumlar, yayıncı atıfları ve görünürlük kapsamları içeren temel ilişkisel Eloquent modelleri. |
| `app/Http/Controllers/Api/{Question,Answer,Comment,Category,Tag,Author,User,Dashboard}Controller.php` | 1,893 | `QuestionController`, `AnswerController`, `CommentController`, `CategoryController`, `TagController`, `AuthorController`, `UserController`, `DashboardController` | `routes/api.php` içindeki 47 rota bildiriminin tamamını uygulayan ana REST kaynak denetleyicileri. |
| `database/seeders/{MigrateDatabaseSeeder,PersianDataSeeder}.php` | 1,097 | `MigrateDatabaseSeeder`, `PersianDataSeeder`, `run` | Eski veri geçiş hattı ve zengin Farsça/Celali geliştirme veri kümesi tohumlayıcısı. |

---

## 4. Depolar Arası Sözleşme Doğrulaması, Güvenlik Denetimi ve API Kullanım Örnekleri

### 4.1 Depolar Arası Sözleşme Eşitlik Matrisi (`AUDIT-v2026.12.19-R3`)

| Eş / Sözleşme Alanı | Doğrulanmış Adli Gözlem (Ground-Truth) | Eşitlik Durumu | İyileştirme Paketi |
| :--- | :--- | :---: | :--- |
| **`faqhub-web` API Eşitliği** (`src/services/api.ts`) | `faqhub-web` karşısında doğrudan doğrulanmış **8 somut sözleşme uyumsuzluğu**:<br>1. `GET /users/{id}` — ölü 404 rotası (`/users/{id}` mevcut değil).<br>2. `GET /questions/{id}` ile arka uç `{question:slug}` + `{data}` sarmalayıcı çakışması.<br>3. `vote()` üst düzey `{upvotes, downvotes, user_vote}` döndürürken web `response.data` okur.<br>4. `getTag(slug)` `.data` sarmalayıcısını açmaz.<br>5. `getCategoryServer` `.data` sarmalayıcısını açmaz.<br>6. `getCategoryQuestionsServer` üst düzey `category` anahtarı bekler.<br>7. `getAuthorQuestionsServer` üst düzey `author` anahtarı bekler.<br>8. **Belirteç/Çerez TTL Uyumsuzluğu:** `AuthController::callback()` **1 saatlik** Sanctum belirteci üretirken `config/sanctum.php` ve `faqhub-web` çerezleri **30 gün** (`43200` dk) varsayar. | **8 Uyumsuzluk** | `MR-FHA-01`, `MR-FHA-05` |
| **`faqhub-web` `SEC-FHW-01` Kök Neden Çapraz Kontrolü** | `AuthController::callback()` (`L138-166`) `FRONTEND_APP_URL#token=<plainTextToken>` adresine yönlendirerek `faqhub-web` `AuthContext`'in ham belirteci `localStorage['auth_token']` içine kopyalayıp doğrulamasız `/api/auth/session` uç noktasına göndermesine neden olur. `/api/auth/me` (`auth:sanctum`) 1 saatlik süreyi uygularken `OptionalAuthSanctum` `expires_at` alanını süresiz yok sayar. | **Kritik Sapma** | `MR-FHA-01` |
| **`ai-mcp-server` Eşitliği** (`src/tools/index.ts:281-295`) | Atomik kilit eşi olarak listelenmesine rağmen `search_metarang_docs`, `faqhub-api` sunucusuna **0 canlı HTTP çağrısı** yapar ve `GET /api/questions/search` yerine bozuk statik WordPress tarzı bağlantı (`${faqhubUrl}/?s=...`) döndürür. | **0 Canlı Çağrı** | `MR-FHA-05` |
| **`shared-contracts` OpenAPI 3.1 Boşluğu** | `WORLD-OF-METARANG/shared-contracts` içinde `faqhub-api` için makinece okunabilir OpenAPI 3.1 şeması yayınlanmamıştır; bu durum `faqhub-web` ve `ai-mcp-server` ile fark edilmeyen sözleşme sapmalarına yol açmaktadır. | **Şema Eksik** | `MR-FHA-05` |
| **`sso-core` ve `api.metarang.com`** | `OAUTH_SERVER_URL` (`/oauth/authorize`, `/oauth/token`, `/api/user`) uç noktalarını tüketir ve `https://api.metarang.com/api/user/{code}/level` için `FetchUserLevel` işini kuyruğa alır. PKCE (`S256`) ve oturuma bağlı `state` eksiktir. | **Aktif (Sıkılaştırma Gerekli)** | `MR-FHA-01` |

### 4.2 Şeffaf Güvenlik, Test ve Hiper-Ölçek Denetim Kaydı (`SEC-FHA-01..07`)

`origin/main` üzerindeki tüm mevcut bulgular eyleme dönüştürülebilir `task-hub` iş paketleri olarak şeffafça izlenmektedir (dokümantasyon dalgalarında üretim PHP koduna dokunulmaz):

| Bulgu ID | Önem | Kaynak Konum(lar) | Doğrulanmış Teknik Bulgu | Hedef `Task-UID` |
| :--- | :---: | :--- | :--- | :--- |
| **`SEC-FHA-01`** | **KRİTİK** | `app/Http/Controllers/AuthController.php:33,68-73,105-110,158-166`; `app/Models/User.php:55-72` | Oturuma bağlı olmayan küresel `oauth_state` önbellek anahtarı (OAuth Login CSRF + 2 kullanıcı yarış koşulu), sabit zamanlı olmayan karşılaştırma, eksik PKCE (`S256`), `#token=` parçasında ham belirteç (`SEC-FHW-01` kök nedeni), veritabanında düz metin OAuth belirteçleri ve `User::$hidden` içinde `access_token` eksikliği. | `MR-FHA-01-OAUTH-PKCE-STATE-AND-BFF-SESSION-EXCHANGE` |
| **`SEC-FHA-02`** | **KRİTİK** | `app/Http/Controllers/Api/{QuestionController:92,196; AnswerController:83; CommentController:62}`; `app/Services/HtmlSanitizer.php:202-207,226-237,247-249,323-336` | Denetleyiciler `$request->validated()` yerine ham `$request->content` okuduğu için Soru `store`/`update` ve Cevap/Yorum `store` işlemlerinde sunucu tarafı XSS temizliği tamamen atlanır (`QuestionSecurityTest:99` ve `AnswerSecurityTest:84` içinde onaylanmıştır); `HtmlSanitizer` ayrıca `unwrapNode()`, `div#sanitizer-wrapper` ve `data:image/svg+xml` atlatmalarına sahiptir. | `MR-FHA-02-SERVER-XSS-SANITIZATION-AND-HTML-PURIFIER` |
| **`SEC-FHA-03`** | **YÜKSEK** | `bootstrap/app.php:19-25`; `routes/api.php:1-95` (commit `d43115aa`); `app/Http/Controllers/Api/{Author,Tag,Category}Controller.php` | `ApiRateLimiter` ve testlerinin `d43115aa` (PR `#35`) commit'inde silinmesiyle `origin/main` üzerinde sıfır API hız sınırı; 5 MB içerik sınırı, kaçışsız `LIKE '%...%'` tam tablo taramaları ve sınırsız `per_page`/`limit` ile birleşerek kolay DoS oluşturur. | `MR-FHA-03-RATE-LIMITING-RBAC-IDOR-AND-QUERY-HARDENING` |
| **`SEC-FHA-04`** | **YÜKSEK** | `app/Http/Middleware/OptionalAuthSanctum.php:26-52`; `app/Http/Controllers/AuthController.php:138-140`; `config/sanctum.php:55` | `OptionalAuthSanctum` hiçbir zaman `$accessToken->expires_at` veya `config('sanctum.expiration')` denetlemez; süresi dolmuş 1 saatlik belirteçler tüm `auth.optional` rotalarında süresiz kimlik doğrular ve onay bekleyen içerikleri görür. | `MR-FHA-01-OAUTH-PKCE-STATE-AND-BFF-SESSION-EXCHANGE` |
| **`SEC-FHA-05`** | **YÜKSEK** | `app/Http/Controllers/Api/QuestionController.php:24-26,119-130,172`; `CategoryController.php:95-104`; `app/Services/ActivityService.php:33-37` | Yayınlanmamış içerik IDOR ifşa zinciri: `QuestionController::show`, `QuestionPolicy::view` kontrolünü atlar ve yayınlanmamış yorumları yükler; `CategoryController::questions` `->published()` filtresini atlar; `/api/dashboard/activity` yayınlanmamış öğelerin slug'larını ifşa eder. | `MR-FHA-03-RATE-LIMITING-RBAC-IDOR-AND-QUERY-HARDENING` |
| **`SEC-FHA-06`** | **YÜKSEK** | `app/Policies/CommentPolicy.php:77-96`; `QuestionController.php:414-437`; `AuthorController.php:36-42,114-120`; `DashboardController.php:47,110,189,255,291` | `CommentPolicy::publish` içindeki ölü kod yetkilendirme atlaması herhangi bir Seviye-2 kullanıcının kendi veya üst seviye yorumlarını yayınlamasına izin verir; `QuestionController::processTags` yönetici `TagPolicy::create` kuralını atlar; `AuthorController::index` `orWhere('email','like',...)` ile açık e-posta keşfine izin verir ve ham `$e->getMessage()` sızdırır. | `MR-FHA-03-RATE-LIMITING-RBAC-IDOR-AND-QUERY-HARDENING` |
| **`SEC-FHA-07`** | **ORTA** | `docker-compose.yml:33,47-48,81,112-144`; `config/reverb.php:85`; `routes/web.php:8-10`; `bootstrap/app.php:20`; `.github/workflows/metarang-core.yml:37`; `composer.json:3-7,20` | Üretim `docker-compose.yml` zayıf varsayılan parolalarla `php artisan serve` çalıştırır ve kullanılmayan Reverb'ü (`allowed_origins: ['*']`) açar; `routes/web.php:9` Laravel sürümünü ifşa eder; küresel `StartSession` durumsuz API isteklerinde oturum açar; `ai-spec-gate` `needs` içinde `security-gate` eksiktir; `composer.json` `MIT` yazar ve `ybazli/faker` paketini üretim `require` içinde tutar; `build/junit.xml` git'te izlenmektedir. | `MR-FHA-04`, `MR-FHA-05` |
| **`TEST-FHA-01` / `PERF-FHA-01` / `DEBT-FHA-01`** | **YÜKSEK / ORTA** | `QuestionSecurityTest.php:99`; `QuestionResource.php:58-101`; `OptionalAuthSanctum.php:51`; `.env.example` | Güvenlik testleri temizlenmemiş `<script>` kaydını doğruluyor; ciddi N+1 politika/oy sorguları (satır başına 2–6 ek SQL) + GET isteklerinde senkron `last_used_at` yazımı; `.env.example` içinde eksik OAuth/FTP/Reverb değişkenleri ve `FQHUB_FRONTEND_URL` / `FRONTEND_APP_URL` bölünmesi. | `MR-FHA-02`, `MR-FHA-04`, `MR-FHA-05` |

### 4.3 REST API Kullanım Örnekleri

```bash
# 1. Zaman Tüneli Tekli Oturum Açma (SSO) OAuth girişini başlat (sso-core URL döndürür)
curl -s -X POST "https://api.faqhub.ir/api/auth/redirect" \
  -H "Accept: application/json" \
  -H "Content-Type: application/json" \
  -d '{"intended_url":"https://faqhub.ir/questions"}'

# 2. Kimliği doğrulanmış vatandaş profilini al (auth:sanctum 1 saatlik süreyi zorlar)
curl -s "https://api.faqhub.ir/api/auth/me" \
  -H "Accept: application/json" \
  -H "Authorization: Bearer ${SANCTUM_TOKEN}"

# 3. Yayınlanmış sorularda ara (ai-mcp-server entegrasyonu için hedef uç nokta)
curl -s "https://api.faqhub.ir/api/questions/search?q=metarang&per_page=15" \
  -H "Accept: application/json"

# 4. Yeni soru oluştur (kimliği doğrulanmış vatandaş)
curl -s -X POST "https://api.faqhub.ir/api/questions" \
  -H "Accept: application/json" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer ${SANCTUM_TOKEN}" \
  -d '{"title":"Seviye 4 vatandaş moderasyonu nasıl çalışır?","content":"<p>Soru içeriği</p>","category_id":1,"tags":["governance","levels"]}'

# 5. Bir soruya olumlu oy ver (üst düzey {upvotes, downvotes, user_vote} döndürür)
curl -s -X POST "https://api.faqhub.ir/api/questions/1/vote" \
  -H "Accept: application/json" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer ${SANCTUM_TOKEN}" \
  -d '{"type":"up"}'

# 6. Daha düşük seviyeli bir vatandaşın bekleyen sorusunu yayınla (Seviye >= 2 moderatör)
curl -s -X POST "https://api.faqhub.ir/api/questions/1/publish" \
  -H "Accept: application/json" \
  -H "Authorization: Bearer ${MODERATOR_TOKEN}"
```

---

## 5. Kesin Kurulum, Göç (Migration), Çalıştırma, Biçimlendirme ve Test Komutları

> **Çalışma Zamanı Ön Koşulu:** `composer.json`, `pdo_mysql` / `pdo_sqlite`, `mbstring`, `xml`, `dom`, `curl`, `gd`, `redis` uzantılarıyla birlikte **PHP `^8.4`** ve Composer 2.x gerektirir. PHP 8.3 çalışan sistemler PHP 8.4 veya deponun Docker Compose yığını olmadan bağımlılıkları kuramaz ve testleri çalıştıramaz.

### 5.1 Yerel Doğrudan Geliştirme (PHP 8.4 + Composer)

```bash
# 1. PHP bağımlılıklarını kilit dosyasına göre deterministik kur
composer install --prefer-dist --no-interaction

# 2. Ortam dosyasını oluştur ve Laravel uygulama anahtarını üret
cp .env.example .env
php artisan key:generate

# 3. Veritabanı göçlerini (ve isteğe bağlı Farsça geliştirme verilerini) çalıştır
php artisan migrate
php artisan db:seed --class=PersianDataSeeder

# 4. Herkese açık depolama sembolik bağlantısını oluştur (avatarlar ve yüklemeler)
php artisan storage:link

# 5. Yerel geliştirme sunucusunu (port 8000) veya tüm eşzamanlı geliştirme yığınını başlat
php artisan serve --host=127.0.0.1 --port=8000
# composer.json içindeki alternatif tek komutluk başlatıcı:
composer run dev
```

### 5.2 Docker Compose Yığını (Yerel Geliştirme ve Üretim Doğrulaması)

```bash
# Tam yerel yığını başlat (PHP 8.4 app, MySQL 8.4, Redis 7, kuyruk işçisi, zamanlayıcı)
docker compose -f docker-compose.dev.yml up --build -d

# Üretim Dokploy Compose yapılandırmasını doğrula (PHP-FPM+Nginx geçişi için bkz. MR-FHA-04)
docker compose config

# PHP 8.4 konteyneri içinde göçleri ve test paketini çalıştır
docker compose -f docker-compose.dev.yml exec app php artisan migrate --force
docker compose -f docker-compose.dev.yml exec app php artisan test
```

### 5.3 Zorunlu Kod Stili (Pint) ve PHPUnit Doğrulama Komutları

```bash
# 1. Laravel Pint kod stili uyumluluğunu doğrula (sıfır fark zorunlu)
vendor/bin/pint --test

# 2. Tam PHPUnit 12 test paketini çalıştır (97 dosya / 897 metot / 923 senaryo)
php artisan test

# 3. Kanonik Composer test komutu (yapılandırma önbelleğini temizler ve php artisan test çalıştırır)
composer test

# 4. ParaTest ile paralel test yürütme (isteğe bağlı hızlandırma)
php artisan test --parallel
```

---

## 6. Ortam Değişkenleri ve Çalışma Zamanı Yapılandırma Matrisi

`faqhub-api`, çalışma zamanı ayarlarını `.env` üzerinden `config/{app,database,services,sanctum,filesystems,reverb,sentry}.php` ve `docker-compose.yml` dosyalarında okur. `.env.example` dosyasının şu anda bazı `OAUTH_*`, `FTP_*` ve `REVERB_*` anahtarlarını içermediğini ve `FQHUB_FRONTEND_URL` kullandığını, `config/services.php:42` satırının ise `FRONTEND_APP_URL` okuduğunu unutmayın (`MR-FHA-05` altında birleştirilecektir).

| Değişken Grubu | Ortam Değişken(ler)i | Varsayılan / Biçim | Amaç ve Güvenlik Notları |
| :--- | :--- | :--- | :--- |
| **Çekirdek Uygulama** | `APP_NAME`, `APP_ENV`, `APP_KEY`, `APP_DEBUG`, `APP_URL`, `APP_LOCALE`, `APP_FALLBACK_LOCALE` | `local` / `production`, üretimde `APP_DEBUG=false`, `APP_URL=https://api.faqhub.ir` | Temel Laravel başlatması; `APP_URL`, OAuth geri dönüş adresini (`APP_URL/auth/callback`) ve herkese açık depolama URL'lerini oluşturur. |
| **Ön Yüz Köken Bölünmesi** | `FRONTEND_APP_URL` *(`config/services.php:42` okur)*<br>`FQHUB_FRONTEND_URL` *(`.env.example:6` içinde)* | `https://faqhub.ir` (üretim) / `http://localhost:3000` (geliştirme) | OAuth sonrası yönlendirme temel URL'sini belirler. `MR-FHA-05` birleştirilene kadar **her iki** değişkeni de ayarlayın. |
| **Zaman Tüneli SSO OAuth** | `OAUTH_SERVER_URL`, `OAUTH_CLIENT_ID`, `OAUTH_CLIENT_SECRET` | `https://accounts.irpsc.com` + gizli kasa değerleri | `AuthController`'ı `WORLD-OF-METARANG/sso-core` (`/oauth/authorize`, `/oauth/token`, `/api/user`) ile bağlar. Gerçek sırları asla commit etmeyin. |
| **Sanctum API Belirteçleri** | `SANCTUM_TOKEN_EXPIRATION`, `SANCTUM_STATEFUL_DOMAINS`, `SANCTUM_TOKEN_PREFIX` | `43200` (`config/sanctum.php:55` içinde 30 gün) | Bearer belirteci süresini ve SPA alan adlarını yönetir. Şu anda `AuthController.php:138` içindeki `now()->addHour()` ile uyumsuzdur (`SEC-FHA-04`). |
| **İlişkisel Veritabanı** | `DB_CONNECTION`, `DB_HOST`, `DB_PORT`, `DB_DATABASE`, `DB_USERNAME`, `DB_PASSWORD`, `DB_ROOT_PASSWORD` | `sqlite` (`.env.example`) / MySQL `8.4` (Docker'da `faqhub-mysql:3306`) | Sorular, cevaplar, yorumlar, oylar, kullanıcılar ve `activity_log` ana deposu. Docker varsayılan parolalarını her zaman geçersiz kılın. |
| **Redis, Önbellek ve Kuyruklar** | `REDIS_CLIENT`, `REDIS_HOST`, `REDIS_PORT`, `REDIS_PASSWORD`, `CACHE_STORE`, `QUEUE_CONNECTION`, `SESSION_DRIVER` | `phpredis`, `127.0.0.1:6379` (Docker'da `faqhub-redis`), üretimde `redis` | Önbelleği (`oauth_state`), kuyruk işlerini (`FetchUserLevel`, `LoginNotification`, `GenerateSitemaps`) ve oturumları çalıştırır. |
| **Depolama, FTP ve Site Haritaları** | `FILESYSTEM_DISK`, `FTP_HOST`, `FTP_USERNAME`, `FTP_PASSWORD`, `FAQHUB_STATIC_PATH`, `SITEMAPS_HOST_PATH` | `local` / `public` / `ftp`; `./data/faqhub/sitemaps` | Avatar yüklemeleri (`storage/app/public/avatars`), uzak FTP diski (`league/flysystem-ftp`) ve üretilen XML site haritaları. |
| **Reverb WebSocket (Kullanılmıyor)** | `BROADCAST_CONNECTION`, `REVERB_APP_ID`, `REVERB_APP_KEY`, `REVERB_APP_SECRET`, `REVERB_HOST`, `REVERB_PORT`, `REVERB_SCHEME`, `REVERB_SERVER_HOST`, `REVERB_SERVER_PORT` | `log` (geliştirme) / `reverb` (Docker `:8080`) | Şu anda **0 `ShouldBroadcast` olayı** vardır; `config/reverb.php:85` `allowed_origins: ['*']` tanımlar. `MR-FHA-04` uyarınca devre dışı bırakın veya kısıtlayın. |
| **Gözlemlenebilirlik (Sentry)** | `SENTRY_LARAVEL_DSN`, `SENTRY_TRACES_SAMPLE_RATE`, `SENTRY_PROFILES_SAMPLE_RATE`, `SENTRY_ENABLE_LOGS`, `SENTRY_SEND_DEFAULT_PII`, `LOG_CHANNEL`, `LOG_STACK` | Kendi barındırılan `sentry.irpsc.com`, `SENTRY_SEND_DEFAULT_PII=false` | `bootstrap/app.php` (`Sentry\Laravel\Integration`) aracılığıyla yakalanmayan istisnaları ve yapılandırılmış `stderr`/`sentry_logs` günlüklerini toplar. |

---

## 7. `ci-actions@v2` Dörtlü Zorunlu Kalite Kapısı Yönetişimi

`main` veya `staging` dalını hedefleyen her Pull Request, `.github/workflows/metarang-core.yml` tarafından `WORLD-OF-METARANG/ci-actions@v2` çağrılarak **ci-actions@v2 Dörtlü Zorunlu Kalite Kapısı** (artı `domain-pr-gates`, `main` üzerinde `semantic-release` ve konu olaylarında `issue-guard`) ile denetlenir:

1. **`governance` (`reusable-pr-governance.yml@v2`):** Conventional Commits, `git commit -s` DCO imzası, geçerli `Citizen-ID` (`HM-\d{4,10}`), bağlı `WORLD-OF-METARANG/task-hub` `Task-UID` ve 4 bölümlü iki dilli PR şablonunda işaretli DCO / `GNU AGPL-3.0` yasal onaylarını zorunlu kılar.
2. **`auto-ci` (`reusable-auto-ci.yml@v2`) ve `domain-pr-gates`:** Otomatik depo doğrulaması, PHP stil kontrolü (`vendor/bin/pint --test`), PHPUnit yürütmesi (`composer test` / `php artisan test`) ve katı `LF` (`\n`) satır sonu denetimini çalıştırır.
3. **`security-gate` (`reusable-security-gate.yml@v2`):** `Gitleaks` gizli veri taraması, `Semgrep SAST` statik analizi, `Trivy` bağımlılık/konteyner CVE taraması, üçüncü taraf GitHub Actions için 40 karakterli commit SHA sabitlemesi, açık gizli anahtar aktarımı (`secrets: inherit` yasaktır) uygular ve satır içi statik analiz veya gizli veri tarayıcı bastırma yönergelerini kesinlikle yasaklar.
4. **`ai-spec-gate` (`reusable-ai-spec-gate.yml@v2`):** Bağlı `task-hub` göreviyle teknik şartname uyumunu doğrular (`gemini-spec-hard-gate`).

> **Aktif CI Sıkılaştırma Notu (`SEC-FHA-07` / `MR-FHA-05`):** Temel `origin/main` üzerinde `.github/workflows/metarang-core.yml:37`, `ai-spec-gate.needs` değerini `[governance, security-gate]` yerine `[governance]` olarak tanımlar (`agent-redteam` ile eşzamanlı Gemini `429` oran sınırı çakışma riski) ve üst düzeyde geniş `write` izinleri verir. Her iki madde `MR-FHA-05-CONTRACT-PARITY-OPENAPI-MCP-AND-CI-SYNC` kapsamında atomik olarak giderilecektir.

---

## 8. `task-hub` Issue-First İş Akışı ve XP Katkı Atfı

`main` dalına doğrudan commit kesinlikle yasaktır. Tüm mühendislik, güvenlik ve dokümantasyon katkıları, **XP Katkı Defteri ve Uluslararası Özgeçmiş** içinde doğrulanmış kredi kazanmak için **Metarang Açık Kaynak Metaverse** Issue-First protokolünü izler:

1. **Onaylı Merkez Görevini Çözümleyin:** [`WORLD-OF-METARANG/task-hub`](https://github.com/WORLD-OF-METARANG/task-hub) içindeki aktif bir `Task-UID` ile başlayın — 3. Dalga Arka Uç Dokümantasyonu için Üst Merkez Görevi [`WORLD-OF-METARANG/task-hub#106`](https://github.com/WORLD-OF-METARANG/task-hub/issues/106) (`MR-README-03-WAVE3`) ile bağlı depo alt görevi [`WORLD-OF-METARANG/faqhub-api#42`](https://github.com/WORLD-OF-METARANG/faqhub-api/issues/42) — veya denetlenmiş iyileştirme paketlerinden birini (`MR-FHA-01`..`MR-FHA-05`) üstlenin.
2. **Push Öncesi Alt Görev ve Etki Yarıçapı Kontrolü:** Herhangi bir özellik dalını itmeden önce depo alt görevinin atandığını ve Dalga Merkez görevine bağlandığını doğrulayın; `faqhub-web`, `sso-core`, `ai-mcp-server` ve `shared-contracts` üzerindeki etkiyi incelemek için `GEMINI.md` ve `code-graph/snapshots/repos/faqhub-api.symbols.json` dosyalarını kontrol edin.
3. **DCO İmzası, 7 Dil Eşitliği ve İki Dilli Teslim:** Her commit'i `git commit -s` ile imzalayın, çıktıları `docs/tasks/<TASK-UID>/README.md` dosyasında iki dilli (İngilizce + Farsça) belgeleyin, kök `README.md` ile `docs/i18n/README.{fa,ar,ru,zh,tr,ja}.md` dosyalarını senkron tutun ve 4 bölümlü PR gövdesinde `Task-UID`, `Citizen-ID` (`HM-2000001`) ve `Closes WORLD-OF-METARANG/faqhub-api#<issue>` bilgilerini belirtin.
4. **Eşlenmiş Bale Çalışma Grubu ile Koordinasyon:** Otomatik PR yönetişim ve XP bildirimleri `repo:faqhub-api` grubuna (`github-bale-router/kv-seed.json` içinde `team_chat_id: 5592462467`) yönlendirilir.
5. **Beş Yönetişim Kasası (Governance Vaults) Çapraz Referansları:**
   - **Kasa 1 — Adli Teknik Dosya (`audit-engine`):** [`audit-engine/catalog/backend-distributed/faqhub-api/FORENSIC_DOSSIER.md`](https://github.com/WORLD-OF-METARANG/audit-engine/blob/main/catalog/backend-distributed/faqhub-api/FORENSIC_DOSSIER.md) · [`technical-analysis.json`](https://github.com/WORLD-OF-METARANG/audit-engine/blob/main/catalog/backend-distributed/faqhub-api/technical-analysis.json)
   - **Kasa 2 — AST Sembol Anlık Görüntüsü (`code-graph`):** [`code-graph/snapshots/repos/faqhub-api.symbols.json`](https://github.com/WORLD-OF-METARANG/code-graph/blob/main/snapshots/repos/faqhub-api.symbols.json)
   - **Kasa 3 — Kanonik Ajan Rehberi (`repo-topology`):** [`repo-topology/topology/agents-guides/faqhub-api.GEMINI.md`](https://github.com/WORLD-OF-METARANG/repo-topology/blob/main/topology/agents-guides/faqhub-api.GEMINI.md)
   - **Kasa 4 — Yönetici Mimari Tüzüğü (`executive-specs`):** [`executive-specs/architecture/dossiers/backend-distributed/faqhub-api-charter.md`](https://github.com/WORLD-OF-METARANG/executive-specs/blob/main/architecture/dossiers/backend-distributed/faqhub-api-charter.md)
   - **Kasa 5 — GEO ve Yapay Zeka Tarayıcı Dosyası (`metarang-media`):** [`metarang-media/geo-dossiers/faqhub-api.md`](https://github.com/WORLD-OF-METARANG/metarang-media/blob/main/geo-dossiers/faqhub-api.md)

---

<!-- METARANG-GOV-GRAPH:START -->
## Canlı Yönetişim, Çapraz Depo Topolojisi ve Master Sheet Grafiği

![GOV-STAGE-11](https://img.shields.io/badge/GOV--STAGE--11-staging_%E2%86%92_Dokploy_%2B_k6_%E2%86%92_main-0ea5e9)

- **Resmî Rol ve Mimari Katman:** `faqhub-api` · `backend` / `backend-distributed` (`ci_profile: php-laravel`) — Laravel REST API for multilingual citizen knowledge base & Q&A workflows | سرویس API پایگاه دانش و پرسش‌وپاسخ شهروندان متارنگ با Laravel
- **GOV-STAGE-11 Teslimat Hattı:** `staging -> Dokploy Stage + Grafana k6 (AUD-05) -> main` (`dokploy_stage_enabled: true`)
- **Yönetişim Kontrol Düzlemi Depoları:** [`.github`](https://github.com/WORLD-OF-METARANG/.github) · [`task-hub`](https://github.com/WORLD-OF-METARANG/task-hub) · [`ci-actions`](https://github.com/WORLD-OF-METARANG/ci-actions) · [`executive-specs`](https://github.com/WORLD-OF-METARANG/executive-specs) · [`repo-topology`](https://github.com/WORLD-OF-METARANG/repo-topology) · [`code-graph`](https://github.com/WORLD-OF-METARANG/code-graph) · [`audit-engine`](https://github.com/WORLD-OF-METARANG/audit-engine) · [`ai-mcp-server`](https://github.com/WORLD-OF-METARANG/ai-mcp-server) · [`github-bale-router`](https://github.com/WORLD-OF-METARANG/github-bale-router) · [`core-algorithms`](https://github.com/WORLD-OF-METARANG/core-algorithms) · [Yaşayan Anayasa `v2.3.0`](https://github.com/WORLD-OF-METARANG/executive-specs/blob/main/constitution/governance-constitution.json)
- **Üst Akış Sağlayıcılar:** [`ci-actions`](https://github.com/WORLD-OF-METARANG/ci-actions) · [`core-microservices`](https://github.com/WORLD-OF-METARANG/core-microservices)
- **Alt Akış Tüketiciler (`LOCKSTEP` Eşleri):** [`ai-mcp-server`](https://github.com/WORLD-OF-METARANG/ai-mcp-server) · [`faqhub-web`](https://github.com/WORLD-OF-METARANG/faqhub-web) · [`sso-web`](https://github.com/WORLD-OF-METARANG/sso-web) · [`web-nextjs`](https://github.com/WORLD-OF-METARANG/web-nextjs)
- **Kataloglanmış Çekirdek Algoritmalar (`GOV-ALGO-10`):** [`ALG-XP-05`](https://github.com/WORLD-OF-METARANG/faqhub-api/blob/main/app/Http/Controllers/Api/AuthorController.php#L12-L12) (class AuthorController) · [Merkezî Kayıt Defteri](https://github.com/WORLD-OF-METARANG/core-algorithms/blob/main/catalog/algorithms-registry.json)
- **Canlı 10 Sekmeli Master Google Sheet (Herkese Açık Yorumcu Bağlantıları):** [1. `Discussions_Queue`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1003#gid=1003) · [2. `Repo_Registry`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=0#gid=0) · [3. `Issues_Queue`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1002#gid=1002) · [4. `Dashboard_Summary`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1001#gid=1001) · [5. `Repo_Readmes_Master`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=656180027#gid=656180027) · [6. `Org_Audit_Snapshots`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1005#gid=1005) · [7. `Contributors_Master`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=483767247#gid=483767247) · [8. `Forensic_Bugs_Tracker`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=491700838#gid=491700838) · [9. `Historical_Tasks_Catalog`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=25717900#gid=25717900) · [10. `Core_Algorithms_Registry`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1804485187#gid=1804485187)
<!-- METARANG-GOV-GRAPH:END -->
