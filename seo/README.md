# Доказательное SEO 2026 — Knowledge Hub

> База знаний по доказательному SEO на основе книги **«Доказательное SEO 2026»** (Максим Храповицкий / DrMax). Книга основана на утечке **Google Content Warehouse API (2024)** и материалах антимонопольного дела **DOJ vs Google (2020–2025)**.

Доказательное SEO — это подход, в котором рекомендации опираются не на «мнения» и мифы, а на подтверждённые источники: реальные имена атрибутов из ранжирующих систем Google, показания в суде, документация. Ниже — структурированный конспект.

---

## Часть 1. Системы и сигналы Google

### Архитектура и ранжирование
- [01 — Архитектура ранжирования Google](./01-arhitektura-ranzhirovaniya.md) — конвейер: Alexandria → Mustang → NavBoost → Twiddlers
- [02 — Качество Q\* и Популярность P\*](./02-kachestvo-q-populyarnost-p.md) — два столпа ранжирования, siteAuthority, chromeInTotal
- [03 — Краулинг и индексация](./03-craulling-i-indexaciya.md) — robots.txt, Sitemap.xml, каноникализация, тиры индекса, песочница, URL

### Технические факторы
- [04 — Core Web Vitals](./04-core-web-vitals.md) — LCP, INP, CLS, TTFB, влияние на NavBoost

### On-Page SEO
- [05 — Title и система Goldmine](./05-title-i-goldmine.md) — конкурс кандидатов на заголовок, sourceHeadingTag, H1–H6
- [06 — Контент и contentEffort](./06-kontent-i-contenteffort.md) — усилие, OriginalContentScore, anti-replicability
- [07 — Семантическая оптимизация](./07-semanticheskaya-optimizaciya.md) — сущности, QBST, topicAuthority, кластеры

### Ссылки и авторитет
- [08 — Ссылки и NavBoost](./08-ssylki-i-navboost.md) — goodClicks, badClicks, lastLongestClicks, PageRank-NearestSeeds
- [09 — Брендовые сигналы и SERM](./09-brendovye-signaly-i-serm.md) — queriesForWhichOfficial, Chrome Memory Bias, репутация

### Качество и доверие
- [10 — E-E-A-T и структурированные данные](./10-eeat-i-strukturirovannye-dannye.md) — Experience, Expertise, Authoritativeness, Trust, Schema.org, Mobile SEO

### Стратегия
- [11 — SEO-аудит чек-лист 2026](./11-seo-audit-checklist-2026.md) — T-E-E-A секции, полный чек-лист с атрибутами из утечки

---

## Часть 2. LLM + SEO

- [12 — Промпт-инжиниринг для SEO](./12-prompt-engineering-dlya-seo.md) — RGC-F, токены, temperature, системные инструкции
- [13 — Семантический кокон](./13-semanticheskiy-kokon.md) — матриарх, support pages, перелинковка, E-E-A-T на уровне кода
- [14 — LLM-агенты и RAG для SEO](./14-llm-agenty-i-rag-dlya-seo.md) — аналитика, мультимодальный промптинг, агенты, этика AI

---

## Ключевые атрибуты Google (шпаргалка)

| Атрибут | Модуль | Что делает |
|---------|--------|-----------|
| `siteAuthority` | CompressedQualitySignals | Авторитет домена |
| `pandaDemotion` | CompressedQualitySignals | Штраф за низкое качество |
| `clutterScore` | CompressedQualitySignals | Замусоренность рекламой |
| `navDemotion` | CompressedQualitySignals | Плохой UX |
| `contentEffort` | PerDocData | Усилие, вложенное в контент |
| `OriginalContentScore` | PerDocData | Оригинальность контента |
| `goodClicks` / `badClicks` | NavBoost | Поведение пользователей |
| `lastLongestClicks` | NavBoost | Завершающий клик сессии |
| `chromeInTotal` | PerDocData | Популярность через Chrome |
| `scaledSelectionTierRank` | PerDocData | Тир индексации (Base/Zeppelins/Landfills) |
| `predictedDefaultNsr` | PerDocData | Базовый рейтинг доверия (версионированный) |
| `hostAge` | PerDocData | Возраст домена (песочница) |
| `documentHistory` | PerDocData | История URL |
| `syntacticDate` | PerDocData | Дата из URL (неизменяемая) |
| `isSmartphoneOptimized` | SmartphonePerDocData | Мобильная оптимизация |
| `queriesForWhichOfficial` | PerDocData | Официальный ответ на запрос |
| `anchorMismatchDemotion` | PerDocData | Штраф за нерелевантные анкоры |
| `topicEmbeddings` | PerDocData | Тематическая близость страниц |

---

## Источник

- **Книга:** «Доказательное SEO 2026», Максим Храповицкий (DrMax)
- **Основа:** Google Content Warehouse API leak (2024), DOJ vs Google (2020–2025)

> Это конспект для самообразования. Имена атрибутов приведены так, как они фигурируют в утечке и материалах дела; интерпретация механики — авторская реконструкция, а не официальная документация Google.
