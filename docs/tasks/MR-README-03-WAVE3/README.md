# MR-README-03-WAVE3 — Full-Depth 7-Language `README.md` & Forensic Sync (`faqhub-api`)

## English Architecture & Handoff Summary

- **Task-UID:** `MR-README-03-WAVE3`
- **Citizen-ID:** `HM-2000001` (`@hosseinqadiri`)
- **Parent Hub Issue:** [`WORLD-OF-METARANG/task-hub#106`](https://github.com/WORLD-OF-METARANG/task-hub/issues/106)
- **Linked Sub-Issue:** [`WORLD-OF-METARANG/faqhub-api#42`](https://github.com/WORLD-OF-METARANG/faqhub-api/issues/42)
- **Target Repository:** `WORLD-OF-METARANG/faqhub-api` (`REPO-023` · `backend-distributed` · `Tier-3-Experience-Edge`)
- **Audit Baseline:** `AUDIT-v2026.12.19-R3` · Baseline Commit `d897e832ee15686ece2f82cecc74155de9f4f557` (`origin/main`) · Readiness `89%`

### Deliverables
1. **Root English `README.md` (`en-US`, LTR):** Replaced the stale Laravel 12 + Vue 3 + PrimeVue + MIT monolithic SPA README with a full-depth, code-grounded 8-section enterprise README synthesized from the Stage 6 Forensic Dossier (`audit-engine/catalog/backend-distributed/faqhub-api/FORENSIC_DOSSIER.md`) and `technical-analysis.json`. Includes `<!-- METARANG-7LANG-HEADER-START --> ... <!-- METARANG-7LANG-HEADER-END -->`, Schema.org `SoftwareSourceCode` microdata (`version="AUDIT-v2026.12.19-R3"`), 3 live `audit-engine` SVG badges, 7-locale switcher, `mermaid` topology flowchart and OAuth/Sanctum execution sequence diagrams, all 47 `routes/api.php` declarations (56 HTTP endpoints) + `routes/web.php` + 373 indexed symbols & 13-tier citizen moderation policies, transparent cross-repo contract parity (`faqhub-web` 8 mismatches + `SEC-FHW-01`, `ai-mcp-server`, `shared-contracts`) and security findings (`SEC-FHA-01..07` & `MR-FHA-01..05`), PHP 8.4/Composer/Docker/Pint/PHPUnit commands, full environment configuration matrix, 4-gate `ci-actions@v2` governance, and `task-hub` XP workflow with all 5 Governance Vault links.
2. **Full-Depth 6-Language Translations (`docs/i18n/`):** Complete 8-section translations with zero omitted sections, tables, `mermaid` diagrams, or CLI blocks using the canonical MetaRang glossary:
   - `docs/i18n/README.fa.md` (`dir="rtl" lang="fa-IR"`, closed `</div>` at EOF)
   - `docs/i18n/README.ar.md` (`dir="rtl" lang="ar-SA"`, closed `</div>` at EOF)
   - `docs/i18n/README.ru.md` (`ru-RU`, LTR)
   - `docs/i18n/README.zh.md` (`zh-CN`, LTR)
   - `docs/i18n/README.tr.md` (`tr-TR`, LTR)
   - `docs/i18n/README.ja.md` (`ja-JP`, LTR)
3. **Documentation-Only Scope Guard:** Zero PHP runtime code, CI workflow, or dependency mutations were introduced during this documentation wave; pre-existing security and contract findings (`SEC-FHA-01..07`) remain cleanly tracked in `MR-FHA-01..05`.

### Verification Commands
```bash
# Repository native verification (requires PHP 8.4 + vendor/ or Docker Compose PHP 8.4 runtime)
vendor/bin/pint --test
php artisan test
composer test

# Documentation integrity checks (LF line endings, zero inline SAST suppression directives, header/RTL parity)
! grep -rn $'\r' README.md docs/i18n/README.*.md docs/tasks/MR-README-03-WAVE3/README.md
wc -w README.md docs/i18n/README.fa.md docs/i18n/README.ar.md docs/i18n/README.ru.md docs/i18n/README.zh.md docs/i18n/README.tr.md docs/i18n/README.ja.md
```

---

<div dir="rtl" lang="fa-IR">

## خلاصه معماری و تحویل تسک (نسخه فارسی)

- **شناسه تسک (`Task-UID`):** `MR-README-03-WAVE3`
- **شناسه شهروندی (`Citizen-ID`):** `HM-2000001` (`@hosseinqadiri`)
- **ایشوی والد هاب:** [`WORLD-OF-METARANG/task-hub#106`](https://github.com/WORLD-OF-METARANG/task-hub/issues/106)
- **زیر‌ایشوی مخزن:** [`WORLD-OF-METARANG/faqhub-api#42`](https://github.com/WORLD-OF-METARANG/faqhub-api/issues/42)
- **مخزن هدف:** `WORLD-OF-METARANG/faqhub-api` (`REPO-023` · `backend-distributed` · `Tier-3-Experience-Edge`)
- **نسخه بازرسی:** `AUDIT-v2026.12.19-R3` · کامیت پایه `d897e832ee15686ece2f82cecc74155de9f4f557` (`origin/main`) · آمادگی `89%`

### تحویل‌دادنی‌ها
1. **بازنویسی کامل `README.md` انگلیسی (`en-US`):** جایگزینی مستند منسوخ Laravel 12 + Vue 3 + PrimeVue + MIT با مستند ۸ بخشی کدبنیان و هم‌عمق برگرفته از پرونده کالبدشکافی فنی مرحله ۶ (`audit-engine/catalog/backend-distributed/faqhub-api/FORENSIC_DOSSIER.md` و `technical-analysis.json`)؛ شامل بلوک استاندارد `METARANG-7LANG-HEADER`، میکرودیتای `Schema.org SoftwareSourceCode`، سه نشان زنده `audit-engine`، سوییچر ۷ زبان، دو دیاگرام `mermaid` (توپولوژی و توالی اجرای OAuth/Sanctum)، پوشش کامل ۴۷ تعریف مسیر `routes/api.php` (۵۶ نقطه پایانی REST)، ۳۷۳ نماد نمایه‌سازی‌شده و سیاست‌های نظارت ۱۳ سطحی شهروندی، ماتریس تطابق قراردادها با `faqhub-web` (۸ عدم تطابق و ریشه `SEC-FHW-01`) و `ai-mcp-server` و `shared-contracts`، ثبت شفاف یافته‌های `SEC-FHA-01..07` و بسته‌های `MR-FHA-01..05`، دستورات PHP 8.4/Composer/Docker/Pint/PHPUnit، ماتریس متغیرهای محیطی، دروازه‌های چهارگانه `ci-actions@v2` و پیوند هر ۵ خزانه حاکمیتی.
2. **ترجمه کامل و هم‌عمق ۶ زبان (`docs/i18n/`):** ترجمه کامل هر ۸ بخش بدون هیچ‌گونه خلاصه‌سازی یا حذف جدول، دیاگرام یا بلوک دستور در فایل‌های `README.{fa,ar,ru,zh,tr,ja}.md` با رعایت قالب استاندارد `RTL` برای فارسی (`fa-IR`) و عربی (`ar-SA`) و واژه‌نامه رسمی **متاورس رنگ (متارنگ)**.
3. **حفظ حصار مستندسازی:** هیچ تغییری در کدهای PHP، ورک‌فلوهای CI یا سایر مخازن اعمال نشده و یافته‌های امنیتی و قراردادی از پیش موجود برای پیگیری در `MR-FHA-01..05` ثبت شده‌اند.

### دستورات اعتبارسنجی
```bash
vendor/bin/pint --test
php artisan test
composer test
```

</div>
