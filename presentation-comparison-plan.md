# План презентации: NietMedia vs AZO vs Etnomedia

> **Актуальный план (7 слайдов):** [presentation-speaker-script.md](./presentation-speaker-script.md)  
> Этот файл — расширенный план на 18 слайдов, если понадобится полная версия.

> **Формат:** сравнительный pitch / tech review  
> **Аудитория:** инвесторы, партнёры, команда, технические стейкхолдеры  
> **Длительность:** 15–20 мин (+ 5 мин Q&A)  
> **Дата актуализации:** 11 июня 2026  
> **Источники:** [backend-comparison.md](./backend-comparison.md), [frontend-comparison.md](./frontend-comparison.md), [niet-media-backend.md](./niet-media-backend.md), [azo-backend.md](./azo-backend.md), [etnomedia-backend.md](./etnomedia-backend.md)

---

## Цель презентации

1. Показать **рынок OTT** и место NietMedia в контексте KG/ЦА.
2. Честно сравнить **три платформы** по продукту, клиентам, backend и экономике.
3. Объяснить, **почему выбран Go + гибридные клиенты** — без типичных ошибок («Next.js = backend»).
4. Закрыть на **позиционирование NietMedia**: инженерно сильный backend + современные клиенты + фокус на локальный контент.

---

## Структура (18 слайдов)

| # | Слайд | Время | Тип |
|---|-------|-------|-----|
| 1 | Титул | 0:30 | Hook |
| 2 | Проблема и возможность | 1:00 | Context |
| 3 | Три игрока — кто есть кто | 1:30 | Overview |
| 4 | Рынок по странам | 1:30 | Market |
| 5 | Где доступны (платформы) | 1:30 | Comparison |
| 6 | Клиентский стек (web / mobile / TV) | 2:00 | Comparison |
| 7 | Backend — что реально API | 2:00 | Comparison |
| 8 | Архитектура (схема) | 1:30 | Technical |
| 9 | Продуктовые метрики | 1:30 | Metrics |
| 10 | Стриминг и CDN | 1:30 | Technical |
| 11 | Монетизация | 1:00 | Business |
| 12 | Backend: производительность | 1:30 | Technical |
| 13 | Backend: стоимость compute | 1:00 | Business |
| 14 | Сильные / слабые стороны | 1:30 | SWOT |
| 15 | Что часто путают | 1:00 | Myth busting |
| 16 | Позиция NietMedia | 1:30 | Positioning |
| 17 | Roadmap | 1:00 | Close |
| 18 | Итог + Q&A | 0:30 | Close |

**Итого:** ~18–20 мин

---

## Слайд 1 — Титул

**Заголовок:** NietMedia — сравнение с AZO и Etnomedia

**Подзаголовок:** Архитектура, платформы и рынок кыргызского OTT

**Визуал:**
- Логотип NietMedia по центру
- Три иконки конкурентов (или нейтральные «AZO» / «Etnomedia» текстом)
- Дата, имя докладчика

**Заметки докладчика:**
> Не «мы лучше всех», а «мы понимаем рынок и осознанно выбрали стек».

---

## Слайд 2 — Проблема и возможность

**Заголовок:** Кыргызский OTT — маленький рынок, два зрелых игрока

**Контент:**
- Диаспора + локальная аудитория → спрос на кыргызоязычный контент
- **Etnomedia** — лидер по каталогу и охвату платформ
- **AZO** — быстрый рост, оригинальный контент, Flutter + white-label
- **NietMedia** — новый вход: свой backend, полный контроль кода, demo → prod

**Визуал:** три колонки с одной строкой «фокус» у каждого

| | Etnomedia | AZO | NietMedia |
|---|-----------|-----|-----------|
| Фокус | Масштаб, операторы, TV | Скорость, Prosoft, P24 | Архитектура, свой стек |

---

## Слайд 4 — Рынок по странам

**Заголовок:** OTT-ландшафт: где конкурируем за внимание

**Таблица (из вашего слайда, с footnote):**

| Страна | OTT-платформ (оценка) | Локальный контент |
|--------|------------------------|-------------------|
| 🇺🇸 США | 50+ | Огромный |
| 🇷🇺 Россия | 15–25 | Очень большой |
| 🇰🇿 Казахстан | 10–15 | Средний |
| 🇰🇬 **Кыргызстан** | **2–8** | **Небольшой, но растущий** |

**Footnote:** Оценка числа значимых OTT-сервисов, 2026. В KG локальные игроки — **Etnomedia**, **AZO**.

**Визуал:** логотип NietMedia + акцент на строке 🇰🇬

**Заметки:**
> Мы не конкурируем с Netflix в США. Мы боремся за **кыргызскую нишу** и диаспору — там мало игроков, но растёт спрос.

---

## Слайд 5 — Платформы (где доступны)

**Заголовок:** На каких устройствах смотрят

**Таблица (исправленная версия):**

| Платформа | Etnomedia | AZO | NietMedia |
|-----------|:---------:|:---:|:---------:|
| Android | ✅ | ✅ | ✅ |
| iOS | ✅ | ✅ | ✅ |
| Web | ✅ | ✅ | 🔜 |
| Smart TV (Tizen / webOS) | ✅ | ❓ | 🔜 |
| Android TV | ✅ | ❓ | 🔜 (RN) |
| macOS / Windows (native) | macOS* | — | 🔜 (Flutter) |

\* Etnomedia: macOS через App Store (universal iOS app). Windows — только браузер, не native app.

**Визуал:** иконки устройств; легенда ✅ / ❓ / 🔜

**Заметки:**
> Не писать «Apple TV» для NietMedia — в репо есть **Android TV**, не tvOS.  
> AZO Smart TV публично не подтверждён (Platform24 умеет TV, но отдельного AZO-app не видно).

---

## Слайд 6 — Клиентский стек

**Заголовок:** Frontend и mobile — нативно или кроссплатформа?

| | Web | Mobile | TV |
|---|-----|--------|-----|
| **Etnomedia** | Next.js | Native (Android + iOS)* | Tizen, webOS, Android TV |
| **AZO** | React + Vite SPA | **Flutter** | Не подтверждено |
| **NietMedia** | **Next.js 15** *(web с нуля)* | **Flutter** *(mobile MVP в `niet_media/`)* | **TV с нуля** *(стадия 14)* |

\* Etnomedia mobile: ~60–70% уверенность (APK 11.8 MB, без признаков Flutter/RN).

**Ключевой месседж:**
> NietMedia — **три клиента, один API**. Etnomedia — **много нативных** клиентов под каждый экран.

**Визуал:** три блока «Web / Mobile / TV» с цветами стека

---

## Слайд 7 — Backend (только API)

**Заголовок:** Backend ≠ фронтенд

**⚠️ Критично для слайда:** не писать «Etnomedia = Next.js backend».

| | Backend (API) | Не backend |
|---|---------------|------------|
| **Etnomedia** | Node.js + **Prisma**, Django Admin, CDNvideo | Next.js → только сайт |
| **AZO** | **Express** (`azo.kg/api/`) + **Platform24** + Bunny | React + Vite → только web |
| **NietMedia** | **Go + Echo**, PostgreSQL, Redis, S3/B2 + CDN | Next.js / Flutter / RN → клиенты |

**Визуал:** две строки у каждого: «API» (сервер) и «Client» (браузер/приложение)

---

## Слайд 8 — Архитектура (схема)

**Заголовок:** Как устроены три платформы

**Mermaid для слайда (упрощённо):**

```mermaid
flowchart TB
  subgraph NM [NietMedia]
    NM_C[Next.js + Flutter + RN TV] --> NM_API[Go Echo :8080/:8081]
    NM_API --> NM_DB[(PostgreSQL + Redis)]
    NM_API --> NM_CDN[S3/B2 + CloudFront HLS]
  end

  subgraph AZ [AZO]
    AZ_C[React + Flutter] --> AZ_API[Express azo.kg/api]
    AZ_C --> AZ_P24[Platform24 API]
    AZ_API --> AZ_BUN[Bunny Stream]
  end

  subgraph ET [Etnomedia]
    ET_C[Next.js + Native apps] --> ET_API[api.etnomedia.ru Node+Prisma]
    ET_ADMIN[Django Admin] --> ET_DB[(MySQL)]
    ET_API --> ET_CDN[CDNvideo]
  end
```

**Заметки:**
> AZO — **два backend-слоя** (свой Express + white-label). Etnomedia — **два runtime** (Node + Python Django).


## Слайд 10 — Стриминг и CDN

**Заголовок:** 80–95% расходов — не язык API, а видео

| | Video CDN | Transcoding | Защита |
|---|-----------|-------------|--------|
| **Etnomedia** | CDNvideo | CDNvideo pipeline | CDN + apikey |
| **AZO** | Bunny (`mediadelivery.net`) | Platform24 / Bunny | Platform24 tokens |
| **NietMedia** | CloudFront / B2 | FFmpeg (dev) | Signed cookies, presigned URL |

**Месседж:** после старта воспроизведения грузится **CDN**, не Go/Node.

---

## Слайд 12 — Backend: производительность

**Заголовок:** Go vs Node для REST API (ориентиры)

| Параметр | NietMedia (Go) | AZO / Etnomedia (Node) |
|----------|----------------|-------------------------|
| RPS на 1 vCPU | 100% (baseline) | ~40–70% |
| RAM на инстанс | ~30–80 MB + pools | ~150–400 MB |
| Latency p99 под нагрузкой | Ниже | ~1.3–2× |

**Footnote:** Industry benchmarks, не load test prod AZO/Etnomedia.

**Когда важно:** 50k–500k+ DAU, пики каталога/search/auth.

**Когда не важно:** <10k DAU — разница **< $10–30/мес** на compute.

---

## Слайд 13 — Backend: стоимость compute

**Заголовок:** Относительная стоимость API-серверов

| DAU | Go (NietMedia) | Node (AZO/Etnomedia-like) |
|-----|----------------|---------------------------|
| 1K | $7–15/мес | $7–25/мес |
| 10K | $25–50/мес | $35–80/мес |
| 100K | $80–200/мес | $120–350/мес |

**Месседж:** при 1M DAU полный bill **$5k–50k+/мес** — в основном CDN, не runtime.

**AZO caveat:** Platform24 может billed отдельно → TCO выше, чем видно снаружи.

## Слайд 18 — Итог + Q&A

**Заголовок:** Выводы

**3 bullet:**
- **Etnomedia** — зрелый продукт, максимум платформ, тяжёлый hybrid backend.
- **AZO** — быстрый Flutter + white-label, меньше контроля над ядром.
- **NietMedia** — лучшая **инженерная база** для масштаба; нужны контент и монетизация.

**Closing line:**
> Мы не копируем стек конкурентов — мы берём лучшее из каждого и строим свой.

**Q&A**

---

## Приложение A — Готовый текст для слайда «Платформы и стек»

Скопировать на один слайд или разбить на два:

```
Etnomedia
  Платформы: Android · iOS · Web · Smart TV (Tizen / webOS / Android TV)
  Backend:   Node.js + Prisma · Django Admin · CDNvideo
  Клиент:    Next.js · native mobile

AZO
  Платформы: Android · iOS · Web
  Backend:   Express · Platform24 · Bunny Stream
  Клиент:    Flutter · React + Vite

NietMedia
  Платформы: iOS · Android · Web · Android TV
  Backend:   Go (Echo) · PostgreSQL · Redis · S3/B2 + CDN
  Клиент:    Next.js (web, с нуля) · Flutter mobile (MVP) · TV (с нуля)
```

---

## Приложение B — Рекомендации по дизайну

| Элемент | Рекомендация |
|---------|--------------|
| Цвета | NietMedia brand + нейтральный серый для AZO/Etnomedia |
| Таблицы | Не более 4 колонок; на мobile-first слайдах — карточки |
| Логотипы | NietMedia — свой; конкуренты — текстом (без trademark issues) |
| Диаграммы | Mermaid → экспорт PNG/SVG; одна схема на слайд |
| Footnotes | «Оценка», «OSINT», «июнь 2026» — всегда на спорных цифрах |
| Анимация | Появление строк таблицы по одной — для слайдов 5–7 |

---

## Приложение C — Адаптация под аудиторию

### Для инвесторов (12 слайдов, ~12 мин)
Оставить: 1, 2, 4, 5, 9, 11, 14, 16, 17, 18.  
Убрать или в appendix: 7, 8, 12, 13, 15.

### Для технической команды (20+ мин)
Добавить appendix:
- JWT + Redis blacklist (NietMedia)
- Platform24 vs свой HLS
- Flutter vs native mobile (APK size)
- Ссылки на `DOCUMENTATION.md`

### Для партнёров / контент-мейкеров
Акцент на слайдах 4, 5, 9, 11, 16 — рынок, охват, монетизация.

---

## Приложение D — Чеклист перед показом

- [ ] Нигде не написано «Etnomedia backend = Next.js»
- [ ] NietMedia: нет Apple TV без пометки «план»
- [ ] AZO: указан Platform24, не только Express
- [ ] Цифры каталога: 907 / 73 / demo
- [ ] Footnote «оценка» на рыночной таблице стран
- [ ] Источники готовы для Q&A (MDDocs)

---

## Связанные документы

| Документ | Для каких слайдов |
|----------|-------------------|
| [frontend-comparison.md](./frontend-comparison.md) | 5, 6, 15 |
| [backend-comparison.md](./backend-comparison.md) | 7, 8, 12, 13, 14 |
| [etnomedia-backend.md](./etnomedia-backend.md) | 3, 9, 10, 11 |
| [azo-backend.md](./azo-backend.md) | 3, 7, 9, 10 |
| [niet-media-backend.md](./niet-media-backend.md) | 7, 8, 16, 17 |

---

*План можно экспортировать в Keynote/PowerPoint/Google Slides: один `## Слайд N` = один слайд.*
