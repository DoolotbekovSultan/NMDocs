# Сравнение backend: NietMedia vs AZO vs Etnomedia

> Дата: **11 июня 2026**  
> Основано на разборах: [niet-media-backend.md](./niet-media-backend.md), [azo-backend.md](./azo-backend.md), [etnomedia-backend.md](./etnomedia-backend.md)  
> Клиенты (web/mobile/TV): [frontend-comparison.md](./frontend-comparison.md)

---

## Важная поправка к типичным сравнениям

ChatGPT и подобные ответы часто пишут **«Etnomedia = Next.js backend»** — это **неточно**.

| Платформа | Что реально является backend | Что не backend |
|-----------|------------------------------|----------------|
| **NietMedia** | Go (Echo) :8080 + :8081 | Next.js / Flutter — только клиенты |
| **AZO** | Node.js (Express) на `azo.kg/api/` + Platform24 для стриминга | React + Vite — только веб-клиент |
| **Etnomedia** | Node.js (TypeScript, Prisma) на `api.etnomedia.ru` + Django Admin | **Next.js — только фронтенд** `etnomedia.tv` |

Сравнивать нужно **API-слой**, а не фронтенд-фреймворк.

---

## 1. Реальный стек backend (подтверждённый)

| Параметр | NietMedia | AZO | Etnomedia |
|----------|-----------|-----|-----------|
| **Язык API** | Go 1.24 | JavaScript (Node.js) | TypeScript (Node.js) |
| **HTTP-фреймворк** | Echo v4 | Express | Не подтверждено (вероятно Express/Fastify/Nest) |
| **ORM / DB layer** | sql + repository | Не подтверждено | Prisma |
| **База данных** | PostgreSQL 15 | Не подтверждено | MySQL (косвенно) |
| **Кэш** | Redis 7 | Не подтверждено | Не подтверждено |
| **Admin / CMS** | Отдельный Go-сервис :8081 + Swagger | Не найден публично | Django Admin |
| **Стриминг-ядро** | S3 + CloudFront HLS (своё) | Bunny Stream + **Platform24** white-label | CDNvideo (своё CDN) |
| **Видео CDN** | CloudFront / Backblaze B2 | Bunny (`mediadelivery.net`) | `etnomedia-cache.cdnvideo.ru` |
| **Edge / WAF** | Cloudflare (клиенты) | Cloudflare | Cloudflare |
| **Auth** | JWT access + refresh, Redis blacklist | Google Sign-In + Platform24 device auth | apikey + user JWT |
| **Платежи** | Mock | PaySelection + Apple IAP | B2B2C операторы + PVOD |
| **Каталог (июнь 2026)** | ~демо (seed) | ~73 тайтла | ~907 тайтлов |
| **Источник данных** | Исходный код | Reverse engineering | Reverse engineering |

---

## 2. Сводная таблица: производительность и масштабирование

Оценки **относительные** (NietMedia Go = 100% как baseline для API-слоя).  
Это инженерные ориентиры для **одинаковой нагрузки на REST API** (каталог, auth, метаданные), не бенчмарки в prod.

| Параметр | NietMedia (Go) | AZO (Node Express) | Etnomedia (Node API) |
|----------|----------------|--------------------|-----------------------|
| **RPS на 1 vCPU** (REST JSON) | 100% | ~40–70% | ~40–70% |
| **Latency p99 под нагрузкой** | 100% (ниже) | ~1.3–2× | ~1.3–2× |
| **RAM на инстанс** | ~30–80 MB binary + conn pools | ~150–400 MB (V8 heap) | ~150–400 MB |
| **CPU на idle** | Очень низкий | Средний (event loop + GC) | Средний |
| **Cold start** (serverless/PaaS) | Средний (бинарник) | Быстрее (Node на Render) | Быстрее |
| **Горизонтальное масштабирование** | Отличное (stateless + Redis) | Хорошее | Хорошее |
| **WebSocket / realtime** | Отлично (goroutines) | Хорошо | Хорошо |
| **Сложность кодовой базы** | Средняя (явные слои) | Ниже (JS ecosystem) | Выше (гибрид Node + Django) |
| **Time-to-market** | Средний | Быстрый | Быстрый (уже в prod) |

### Звёздочки (субъективно, для API-слоя)

| | Go | Node (AZO) | Node (Etnomedia) |
|---|:---:|:---:|:---:|
| Производительность REST | ⭐⭐⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐ |
| Экономия RAM/CPU | ⭐⭐⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐ |
| Простота найма dev (KG) | ⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ |
| Зрелость продукта | ⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ |
| Качество архитектуры (видимое) | ⭐⭐⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐ |

---

## 3. Стоимость инфраструктуры backend (относительно)

Baseline: **NietMedia Go API = 100%** при одинаковом RPS и регионе.

| Статья | NietMedia | AZO | Etnomedia |
|--------|-----------|-----|-----------|
| **Compute (API-серверы)** | 100% | 120–160% | 120–160% |
| **БД** | PostgreSQL (managed) | ? | MySQL (managed) |
| **Redis** | Да (явно) | ? | ? |
| **Admin отдельно** | 2-й инстанс :8081 | В том же Express? | Django (отдельный процесс) |
| **White-label OTT** | Нет | **Platform24** (лицензия/хостинг) | Нет |

### Итоговая оценка compute-only (API + auth + metadata)

| Стек | Относительная стоимость compute |
|------|--------------------------------|
| NietMedia (Go) | **100%** |
| AZO (Node + Express) | **120–150%** |
| Etnomedia (Node API + Django admin) | **130–170%** (два runtime: Node + Python) |

> ⚠️ AZO может быть **дороже по total cost of ownership**, если Platform24 billed отдельно — это не видно снаружи.

---

## 4. Где backend почти не влияет на деньги

Для **любой** из трёх платформ **80–95%** расходов при росте — **не язык API**:

| Статья | NietMedia | AZO | Etnomedia |
|--------|-----------|-----|-----------|
| **CDN egress** (видео трафик) | CloudFront | Bunny | CDNvideo |
| **Storage** | S3 / B2 | Bunny / Platform24 | CDNvideo origin |
| **Transcoding** | FFmpeg dev / MediaConvert prod | Platform24 / Bunny | CDNvideo pipeline |
| **Платежи** | — (mock) | PaySelection + Apple 30% | Операторы B2B2C |

Backend влияет в основном на:

- каталог, поиск, профиль
- авторизацию и выдачу signed URL / cookies
- платежные webhook'и
- комментарии, рейтинги, realtime-чат

**Smart TV и мобильные приложения** после старта воспроизведения грузят CDN, а не ваш Go/Node процесс.

---

## 5. Архитектура: что лучше для чего

| Критерий | Лучший вариант | Почему |
|----------|----------------|--------|
| **Минимальный compute на API** | NietMedia (Go) | Компиляция, низкий RAM, Echo |
| **Быстрый запуск MVP** | AZO-подобный (Node + Express) | Экосистема, Prosoft-стек |
| **Большой каталог + CMS** | Etnomedia-подход | Django Admin + отдельный JSON API |
| **Стриминг без своей команды** | AZO (Platform24) | White-label OTT из коробки |
| **Контроль HLS + multi-audio** | NietMedia | Свой master.m3u8, CloudFront cookies |
| **Защита видео** | NietMedia ≈ Etnomedia | Presigned / signed cookies vs CDNvideo |
| **Прозрачность кода** | NietMedia | Полный репозиторий |
| **Продакшен-ready продукт** | Etnomedia > AZO > NietMedia demo | Каталог, платежи, операторы |

---

## 6. Нагрузка по типам клиентов

| Клиент | Доля нагрузки на backend | Доля на CDN | Кто «чувствительнее» к стеку API |
|--------|--------------------------|-------------|----------------------------------|
| **Android / iOS app** | Средняя (старт + метаданные) | Высокая (HLS) | Средняя |
| **Web (SPA/Next)** | Высокая (много API при навигации) | Высокая при play | **Высокая** |
| **Smart TV** | Низкая после auth | Очень высокая | **Низкая** (CDN важнее) |
| **Desktop app** | Как mobile | Как mobile | Средняя |

---

## 7. Когда разница Go vs Node становится заметной

| Масштаб | Что происходит | Кто выигрывает |
|---------|----------------|----------------|
| **< 1 000 DAU** | Backend дешёвый на любом стеке | **Скорость разработки** (Node/Django) |
| **1k–50k DAU** | Redis, CDN, БД важнее runtime | Почти **равны** |
| **50k–500k DAU** | RPS каталога, search, auth | **Go** экономит 1–3 инстанса |
| **500k+ DAU, пики** | Нужны read replicas, CDN, очереди | **Go** + архитектура важнее языка |
| **Realtime (чат, live)** | Много долгих соединений | **Go** / отдельный WS-сервис |

До **~10–50k DAU** разница Go vs Node в **счёте облака** часто **< 10–20 USD/мес** — меньше, чем один CDN spike.

---

## 8. Ориентир стоимости (грубо, только backend compute)

> Не оферта. Порядок величин для **REST API** в EU/US region, без видео-трафика.

| DAU | NietMedia Go | Node (AZO/Etnomedia-like) | Разница |
|-----|--------------|----------------------------|---------|
| 1 000 | $7–15/мес (1 small instance) | $7–25/мес | ~0–$10 |
| 10 000 | $25–50/мес | $35–80/мес | ~$10–30 |
| 100 000 | $80–200/мес (2–4 instances) | $120–350/мес | ~$40–150 |
| 1 000 000 | $400–1 200/мес + Redis + PG | $600–2 000/мес | ~$200–800 |

При **1M DAU** полный bill платформы скорее **$5k–50k+/мес** из‑за **CDN + storage + transcoding**, не из‑за Go vs Node.

---

## 9. Слабые места каждого backend

| Платформа | Сильные стороны | Слабые места |
|-----------|-----------------|--------------|
| **NietMedia** | Чистые слои, JWT+Redis, HLS, admin split, тесты | Mock payments, нет сериалов, demo scale, Render single region |
| **AZO** | Быстрая разработка (Prosoft), Platform24, Bunny, 100K+ users | Два backend-слоя (Express + P24), api.azo.kg 503, зависимость от white-label |
| **Etnomedia** | 907 titles, операторы, зрелый prod | Гибрид Node + Django, два стека, Prisma+MySQL сложнее ops |

---

## 10. Идеальный hybrid (рекомендация для NietMedia)

Если цель — **продукт как Etnomedia**, **экономика как Go**, без ошибки «Next.js = backend»:

```
┌─────────────────────────────────────────────────────────┐
│  Next.js / Flutter / TV  —  только клиенты               │
└────────────────────────────┬────────────────────────────┘
                             │
                             ▼
┌─────────────────────────────────────────────────────────┐
│  Go API (как сейчас)  —  catalog, auth, payments, stream │
└────────────┬───────────────────────┬────────────────────┘
             │                       │
             ▼                       ▼
     PostgreSQL + Redis        S3 + CloudFront
             │
             ▼
     Optional: Django/Admin UI  OR  keep Go admin :8081
             │
             ▼
     Async workers (transcode, email, webhooks)
```

**Не переносить бизнес-логику в Next.js API Routes** — только BFF при необходимости.

---

## 11. Финальный вывод (честно)

| | NietMedia | AZO | Etnomedia |
|---|-----------|-----|-----------|
| **Backend быстрее (API)** | Да | Нет | Нет |
| **Backend дешевле (compute)** | Да | Нет | Нет |
| **Проще разрабатывать** | Нет | Да | Да (команда уже есть) |
| **Продукт зрелее** | Нет | Средне | Да |
| **Архитектура прозрачнее** | Да | Частично | Частично |

**Go (NietMedia)** — лучший **инженерный** выбор для API и масштабирования compute.  
**Node (AZO / Etnomedia API)** — нормальный **продуктовый** выбор, проверенный в KG.  
**Next.js у Etnomedia** — это **фронтенд**, не аргумент против или за backend; сравнивать с Go нужно **api.etnomedia.ru**, а не etnomedia.tv.

Разница в деньгах от языка **реальна, но вторична** до тех пор, пока не упираетесь в **десятки тысяч RPS** или **сотни инстансов**. До этого побеждает **скорость фич и CDN-стратегия**.

---

## Связанные документы

- [presentation-comparison-plan.md](./presentation-comparison-plan.md) — план презентации (18 слайдов)
- [frontend-comparison.md](./frontend-comparison.md)
- [niet-media-backend.md](./niet-media-backend.md)
- [azo-backend.md](./azo-backend.md)
- [etnomedia-backend.md](./etnomedia-backend.md)

---

*Оценки производительности — industry benchmarks (Go vs Node HTTP JSON), не load test конкретных продакшенов AZO/Etnomedia.*
