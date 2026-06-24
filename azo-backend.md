# Backend AZO — технический разбор

> Документ составлен на основе публичного анализа API, инфраструктуры и косвенных источников (urlscan.io, crt.sh, w3techs, документация Platform24).  
> Дата исследования: **11 июня 2026**  
> Сайт: [https://azo.kg/](https://azo.kg/)  
> API: [https://azo.kg/api/](https://azo.kg/api/)

---

## Содержание

1. [Краткое резюме](#краткое-резюме)
2. [Архитектура](#архитектура)
3. [Технологический стек](#технологический-стек)
4. [Домены и инфраструктура](#домены-и-инфраструктура)
5. [REST API](#rest-api)
6. [Модели данных](#модели-данных)
7. [Аутентификация и платежи](#аутентификация-и-платежи)
8. [Медиа и стриминг](#медиа-и-стриминг)
9. [Монетизация](#монетизация)
10. [Смежные сервисы](#смежные-сервисы)
11. [Сравнение с Etnomedia](#сравнение-с-etnomedia)
12. [Эволюция платформы](#эволюция-платформы)
13. [Источники и ограничения](#источники-и-ограничения)

---

## Краткое резюме

**AZO** (ОсОО «Инновационные сервисы», Бишкек) — онлайн-кинотеатр кыргызских фильмов, сериалов и вертикальных мини-сериалов. Продакшен + стриминг-платформа с оригинальным контентом (Шеф, ПСИХ, VIP клиент, Экинчи аял и др.). Каталог: **~73 тайтла** (на момент исследования).

Разработка приложений — **Prosoft.kg** (Temirbek Nuradil uulu). 100K+ загрузок в Google Play.

Backend построен как **кастомный Node.js API + white-label стриминг Platform24 + Bunny Stream**:

| Слой | Технология | Уверенность |
|------|------------|-------------|
| Публичный REST API (каталог, CMS) | **Node.js + Express** | Подтверждено |
| Стриминг-платформа (инфраструктура) | **Platform24** (`api.azo.platform24.tv`) | Высокая (CT-логи) |
| Видео CDN / плеер | **Bunny.net** (`mediadelivery.net`) | Подтверждено |
| Веб-фронтенд | **React + Vite + React Router** | Подтверждено |
| Мобильные приложения | **Flutter** (Prosoft.kg) | Высокая |
| Кастомный backend (альт. домены) | `api.azo.kg`, `backend.azo.kg` | Недоступны (503) |
| Деплой | **Cloudflare** | Подтверждено |

Официальной публичной документации API не существует. Эндпоинты восстановлены reverse engineering.

---

## Архитектура

```
┌──────────────────────────────────────────────────────────────────────┐
│                           Клиенты                                     │
│   Web (azo.kg)  │  iOS (id6642672227)  │  Android (com.prosoft.azo)   │
└───────────────────────────────┬──────────────────────────────────────┘
                                │
                                ▼
                     ┌─────────────────────┐
                     │     Cloudflare      │
                     │  (CDN, WAF, TLS)    │
                     └──────────┬──────────┘
                                │
           ┌────────────────────┼────────────────────┐
           ▼                    ▼                    ▼
 ┌─────────────────┐  ┌─────────────────┐  ┌──────────────────────┐
 │    azo.kg       │  │  dev.azo.kg     │  │ api.azo.platform24.tv│
 │  React/Vite SPA │  │  (staging)      │  │  (Platform24 v2 API) │
 │  + Express /api │  │  + Express /api │  │  стриминг, подписки  │
 └────────┬────────┘  └────────┬────────┘  └──────────┬───────────┘
          │                    │                       │
          │   REST JSON        │                       │
          └───────────────────►│                       │
                               │                       │
          ┌────────────────────┴───────────────────────┘
          ▼
┌─────────────────────────────────────────────────────────────────────┐
│  Express API (azo.kg/api/)                                          │
│  /categories  /collections  /content/{id}  /slider  /storage/...   │
└──────────────────────────────┬──────────────────────────────────────┘
                               │
          ┌────────────────────┼────────────────────┐
          ▼                    ▼                    ▼
┌─────────────────┐  ┌─────────────────┐  ┌──────────────────────┐
│  БД (неизв.)    │  │ Bunny Stream    │  │ PaySelection         │
│                 │  │ mediadelivery   │  │ (веб-платежи)        │
│                 │  │ .net            │  │                      │
└─────────────────┘  └─────────────────┘  └──────────────────────┘

┌─────────────────────────────────────────────────────────────────────┐
│  Google Analytics / Tag Manager  │  Google Sign-In  │  Apple IAP   │
└─────────────────────────────────────────────────────────────────────┘
```

**Два слоя backend:**

1. **Собственный Express API** на `azo.kg/api/` — каталог, коллекции, метаданные, постеры, комментарии (счётчики), рейтинги. Разработан Prosoft.kg.
2. **Platform24** (`api.azo.platform24.tv`) — white-label OTT-платформа (стриминг, device auth, подписки, HLS). Обнаружена в CT-логах; на момент исследования домен отдаёт **503**, но архитектурно присутствует.

---

## Технологический стек

### Подтверждено напрямую

#### Node.js + Express (публичный API)

- Заголовок ответа: `x-powered-by: Express`
- Источник: [urlscan.io — dev.azo.kg](https://urlscan.io/result/019d4872-4108-7125-a75c-779618defb34/)
- Формат: `application/json; charset=utf-8`
- CORS: `Access-Control-Allow-Origin: *`

#### React + Vite (веб-фронтенд)

- Бандлы: `/assets/index-{hash}.js`, `/assets/index-{hash}.css`
- Пример prod: `index-tanByk3b.js`, `index-6v3bAIpH.css`
- Роутер: **React Router** (ошибки `Unexpected Application Error! 404 Not Found`)
- Шрифты: Roboto (Bold, Regular, Medium) — встроены в Vite-бандл
- **Не Next.js** — [w3techs.com/sites/info/azo.kg](https://w3techs.com/sites/info/azo.kg) не детектирует Next.js

#### Cloudflare

- Все домены `*.azo.kg` за Cloudflare (ASN AS13335)
- TLS: WE1 (Google Trust Services via Cloudflare)
- HTTP/3 (QUIC), Brotli/zstd compression

#### Bunny.net Stream (видео)

- Превью/трейлеры: `https://iframe.mediadelivery.net/embed/{library_id}/{stream_uuid}`
- Пример library_id: `284405` (preview), `284406` (trailer)
- Поля в API: `stream_id`, `trailer_stream_id`, `preview_stream_id` (UUID)

#### Bunny Optimizer (изображения)

- Эндпоинт: `GET /api/storage/{filename}?preview`
- Заголовки ответа: `x-bo-version`, `x-bo-server`, `x-bo-compressionratio`, `x-bo-processingtime`
- Конвертация в WebP на лету

#### Platform24 (стриминг-инфраструктура)

- Домены в CT-логах ([crt.sh](https://crt.sh/?q=azo.kg)):
  - `api.azo.platform24.tv`
  - `azo.platform24.tv`
- API Platform24 v2: `https://api.azo.platform24.tv/v2/...`
- Документация платформы: [24tv.atlassian.net](https://24tv.atlassian.net/wiki/spaces/SPC/pages/583008257/VoD)

#### Flutter (мобильные приложения)

- Android: `com.prosoft.azo` — [Google Play](https://play.google.com/store/apps/details?id=com.prosoft.azo)
- iOS: `id6642672227` — [App Store](https://apps.apple.com/ru/app/azo-kg/id6642672227)
- Разработчик: Prosoft.kg (типичный стек: Flutter + Python/Django)

#### Google Analytics / Tag Manager

- Google Ads conversion: `AW-16457200891`
- GTM + gtag.js на всех страницах

#### PaySelection (платежи на вебе)

- Виджет: `widget.payselection.com/lib/pay-widget.js`
- Источник: [urlscan.io — dev.azo.kg](https://urlscan.io/result/019d4872-4108-7125-a75c-779618defb34/)

#### Google Sign-In

- SDK: `accounts.google.com/gsi/client`
- Используется для авторизации на вебе

---

### Высокая вероятность

#### PostgreSQL или MySQL (база данных)

- snake_case в JSON (`ru_title`, `created_at`, `content_id`)
- ISO-даты в UTC (`2026-06-10T18:00:00.136Z`)
- Типичный ORM-стиль для Node.js (Sequelize / TypeORM / Prisma)
- Prosoft.kg в других проектах использует Django + MySQL, но Express API указывает на Node-стек

#### Django (возможно, для админки)

- Prosoft.kg: «Flutter, Python, Django» — стандартный стек
- `backend.azo.kg` — вероятная админка (503 на момент исследования)
- Не подтверждено напрямую

---

## Домены и инфраструктура

| Домен | Назначение | Статус (июнь 2026) |
|-------|------------|-------------------|
| `azo.kg` | Продакшен: SPA + Express API `/api/` | ✅ 200 |
| `dev.azo.kg` | Staging | ✅ 200 |
| `api.azo.kg` | Альтернативный API-домен | ❌ 503 |
| `backend.azo.kg` | Вероятная админка / BFF | ❌ 503 |
| `cdn.azo.kg` | CDN (предположительно) | ❌ 503 |
| `static.azo.kg` | Статика (предположительно) | ❌ 503 |
| `api.azo.platform24.tv` | Platform24 streaming API | ❌ 503 |
| `azo.platform24.tv` | Platform24 web | ❌ 503 |

### TLS / CT-логи

- Wildcard-сертификат `*.azo.kg` — Cloudflare / Let's Encrypt / Google Trust Services
- `dev.azo.kg` — отдельные сертификаты с ~октября 2024
- `api.azo.platform24.tv` — сертификаты с **декабря 2023** (запуск платформы)

### WHOIS

- Зона: `.kg` (реестр AsiaInfo / cctld.kg)
- Домен `azo.kg` зарегистрирован **~ноябрь 2023** (по CT-логам)
- DNS: Cloudflare + Mail.Ru (по w3techs)

---

## REST API

### Базовые параметры

| Параметр | Значение |
|----------|----------|
| Base URL (prod) | `https://azo.kg/api` |
| Base URL (staging) | `https://dev.azo.kg/api` |
| Формат | `application/json; charset=utf-8` |
| Авторизация (публичные эндпоинты) | Не требуется |
| CORS | `Access-Control-Allow-Origin: *` |
| Сервер | Express (`x-powered-by: Express`) |

### Эндпоинты

#### Публичные (подтверждены)

| Метод | Путь | Описание | Пример |
|-------|------|----------|--------|
| `GET` | `/categories` | Список жанров/категорий | `[{id, ru_title, content_count}]` |
| `GET` | `/slider` | Слайдер главной страницы | `[{id, poster_square, content}]` |
| `GET` | `/collections` | Подборки контента | `?expand=true&notEmpty=true&type=MOVIE` |
| `GET` | `/content` | Список контента (пагинация) | `?page=1` → `{items, page, pageSize, totalItems, totalPages}` |
| `GET` | `/content/{id}` | Карточка тайтла (полная) | Объект Content с seasons, episodes |
| `GET` | `/storage/{filename}` | Медиафайл (постер) | `?preview` → WebP |

#### Параметры `/collections`

| Параметр | Значение | Описание |
|----------|----------|----------|
| `expand` | `true` | Включить contents в ответ |
| `notEmpty` | `true` | Только непустые коллекции |
| `type` | `MOVIE` | Только фильмы |
| `type` | `SERIAL,MINISERIAL` | Сериалы и мини-сериалы |

#### Коллекции (примеры)

| ID | Название |
|----|----------|
| 6 | Новинки |
| 5 | Хиты |
| 7 | Только на AZO |
| 1 | Кыргызские фильмы |
| 4 | Узбекские фильмы |
| 9 | Мини-сериалы |

### Пагинация

```
GET /api/content?page=1
```

Ответ:

```json
{
  "items": [ ... ],
  "page": 1,
  "pageSize": 12,
  "totalItems": 73,
  "totalPages": 7
}
```

На момент исследования в каталоге **73 тайтла** на **7 страницах**.

### Platform24 API (стриминг, документация)

Базовый URL: `https://api.azo.platform24.tv/v2/`

| Метод | Путь | Описание |
|-------|------|----------|
| `POST` | `/v2/users` | Регистрация пользователя |
| `GET` | `/v2/packets` | Список пакетов подписок |
| `POST` | `/v2/users/{user_id}/subscriptions` | Подключение подписки |
| `GET` | `/v2/users/{user_id}/subscriptions` | Текущие подписки |
| `DELETE` | `/v2/users/{user_id}/subscriptions/{id}` | Отключение подписки |
| `POST` | `/v2/devices` | Регистрация устройства |
| `POST` | `/v2/auth/device` | Авторизация по device_id |
| `GET` | `/v2/libraries/{library_id}/contents/{id}/stream` | HLS-ссылка на стрим |

Документация: [Platform24 VoD Integration](https://24tv.atlassian.net/wiki/spaces/SPC/pages/583008257/VoD)

---

## Модели данных

### Content (фильм / сериал / мини-сериал)

```json
{
  "id": 127,
  "ru_title": "VIP клиент",
  "ru_description": "...",
  "type": "MINISERIAL",
  "age_limit": 16,
  "date_release": "2026-04-08T18:00:00.000Z",
  "poster_id": "VIP клиент-1775672861049/1775672861741-IMG_2047.PNG",
  "trailer_stream_id": "2fa27b76-0707-447e-a11c-3f6d0481d462",
  "preview_stream_id": "e7397490-a848-4c9c-a0e7-45c5748f7433",
  "ru_countries": ["Кыргызстан"],
  "ru_directors": ["Адилет Оморов"],
  "ru_actors": ["Иман Кубатбек уулу", "..."],
  "ru_language": "кыргызский",
  "hit": true,
  "new": true,
  "public": true,
  "is_deleted": false,
  "views_count": 0,
  "average_rating": 7.1,
  "ratings_count": 132,
  "user_rating": null,
  "is_free": false,
  "available_by_subscription": false,
  "subscription_validity_days": 5,
  "price_kgs": "129",
  "price_usd": "3.29",
  "price_rub": "129",
  "price_kzt": "699",
  "apple_product_id": "Mini.serial",
  "profit_percentage": "100",
  "owner_id": 42624,
  "preview_url": "https://iframe.mediadelivery.net/embed/284405/e7397490-...",
  "trailer_url": "https://iframe.mediadelivery.net/embed/284406/2fa27b76-...",
  "exchangeRates": {
    "updatedAt": "2026-06-10T18:00:00.136Z",
    "currencies": { "RUB": 1.218, "USD": 87.4491, "KZT": 0.1789 }
  },
  "categories": [{ "id": 23, "ru_title": "Драма" }],
  "collections": [{ "id": 6, "ru_title": "Новинки" }],
  "seasons": [{ "id": 9, "content_id": 127, "season_number": 1 }],
  "episodes": [ ... ]
}
```

**Поля `type`:** `MOVIE`, `SERIAL`, `MINISERIAL`

### Episode (эпизод мини-сериала / сериала)

```json
{
  "id": 73,
  "ru_title": " \"VIP клиент\"",
  "episode_number": 1,
  "season_id": 9,
  "content_id": 127,
  "stream_id": "8d78ab9f-efed-4abd-8920-3d795a9652d6",
  "stream_uploaded": true,
  "poster_id": "VIP клиент-1775672861049/1775673536966-IMG_2048.PNG",
  "date_release": "2026-04-08T18:00:00.000Z",
  "date_publish": "2026-04-08T18:00:00.000Z",
  "public": true,
  "free": true,
  "is_free": true,
  "available": true,
  "price_kgs": "0",
  "price_usd": "0"
}
```

### Category (жанр)

```json
{
  "id": 23,
  "ru_title": "Драма",
  "order": 1,
  "content_count": 83,
  "created_at": "2024-08-12T10:44:48.326Z",
  "updated_at": "2024-08-12T10:58:36.404Z"
}
```

### Collection (подборка)

```json
{
  "id": 6,
  "ru_title": "Новинки",
  "order": 1,
  "content_count": 18,
  "contents": [ { "id": 177, "ru_title": "ПСИХ", "type": "MOVIE", ... } ]
}
```

### Краткий список (в каталоге)

```json
{
  "id": 129,
  "ru_title": "Шеф",
  "type": "MOVIE",
  "average_rating": 5.8,
  "ratings_count": 52,
  "comments_count": 37,
  "hit": true,
  "new": true,
  "is_free": false,
  "price_usd": "4.99",
  "apple_product_id": "azo.kg.movies.52"
}
```

---

## Аутентификация и платежи

### Веб-авторизация

- **Google Sign-In** (`accounts.google.com/gsi/client`) — OAuth через Google Identity Services
- Телефон / email — по политике конфиденциальности ([azo.kg/privacy-policy](https://azo.kg/privacy-policy))

### Мобильная авторизация

- Вероятно через Platform24: `POST /v2/auth/device` с `device_id`
- Apple In-App Purchase — `apple_product_id` в контенте

### Платежи

| Канал | Провайдер | Назначение |
|-------|-----------|------------|
| Веб | **PaySelection** | Карточные платежи, виджет |
| iOS | **Apple IAP** | `azo.kg.movies.52`, `Mini.serial` |
| Android | Google Play Billing (предположительно) | — |

### Мультивалютность

Цены хранятся в 4 валютах: **KGS**, **USD**, **RUB**, **KZT**. Курсы обмена отдаются в карточке контента (`exchangeRates`).

---

## Медиа и стриминг

### Bunny Stream (`mediadelivery.net`)

```
# Превью
https://iframe.mediadelivery.net/embed/284405/{preview_stream_id}

# Трейлер
https://iframe.mediadelivery.net/embed/284406/{trailer_stream_id}

# Эпизод (stream_id — UUID, HLS выдаётся авторизованным)
stream_id: "8d78ab9f-efed-4abd-8920-3d795a9652d6"
```

### Постеры и изображения

```
# Оригинал / оптимизированный
GET /api/storage/{poster_id}?preview

# Формат poster_id
"1780305412242-1080x1350.jpg"
"VIP клиент-1775672861049/1775672861741-IMG_2047.PNG"
```

Bunny Optimizer конвертирует в WebP (`content-type: image/webp`), кэш 30 дней (`max-age=2592000`).

### Platform24 Stream (мобильное приложение)

```
GET https://api.azo.platform24.tv/v2/libraries/{library_id}/contents/{id}/stream?access_token=...
→ { "hls": "https://..." }
```

---

## Монетизация

### Типы доступа

| Поле | Значение | Описание |
|------|----------|----------|
| `is_free: true` | Бесплатно | AVOD / freemium |
| `is_free: false` | Платно | TVOD (аренда) |
| `available_by_subscription` | Подписка | SVOD (поле есть, пока `false` у всех) |
| `subscription_validity_days` | Срок аренды | Напр. 5 дней |

### Типичные цены (USD)

| Тип | Цена USD | Цена KGS |
|-----|----------|----------|
| Фильм (MOVIE) | $4.99 | 180 сом |
| Мини-сериал (MINISERIAL) | $3.29 | 129 сом |
| Бесплатный контент | $0 | 0 |

### Freemium-модель мини-сериалов

Эпизоды 1–11 «VIP клиент» — `free: true`, эпизоды 12+ — `free: false` (платный доступ после просмотра начала).

### Рейтинги и отзывы

- `average_rating` / `ratings_count` — пользовательский рейтинг AZO
- `comments_count` — текстовые отзывы (добавлены в марте 2026, по Google Play)
- Бейджи: `hit` (хит), `new` (новинка)

---

## Смежные сервисы

| Сервис | URL / ID | Назначение |
|--------|----------|------------|
| Google Analytics | `AW-16457200891` | Конверсии, аналитика |
| Google Tag Manager | `googletagmanager.com` | Теги |
| Google Sign-In | `accounts.google.com/gsi` | OAuth |
| PaySelection | `widget.payselection.com` | Веб-платежи |
| Bunny Stream | `iframe.mediadelivery.net` | Видео CDN |
| Bunny Optimizer | `/api/storage/?preview` | Оптимизация изображений |
| Platform24 | `api.azo.platform24.tv` | OTT-стриминг |
| Cloudflare Insights | `static.cloudflareinsights.com` | RUM-метрики |
| Instagram | `@azostreaming` | Соцсети |
| YouTube | `@AZOstreaming` | Соцсети |

### Мобильные приложения

| Платформа | Package / ID | Разработчик | Загрузки |
|-----------|--------------|-------------|----------|
| Android | `com.prosoft.azo` | Prosoft.kg | 100K+ |
| iOS | `id6642672227` | INNOVATSIONNYE SERVISY, OSOO | — |

---

## Сравнение с Etnomedia

| Параметр | AZO | Etnomedia |
|----------|-----|-----------|
| Юрлицо | ОсОО «Инновационные сервисы» | ОсОО «Этномедиа Плюс» |
| Разработчик | Prosoft.kg | In-house + стажёры |
| Каталог | ~73 тайтла | ~907 тайтлов |
| API framework | **Express** (Node.js) | **Node.js + Prisma** (публичный) + Django Admin |
| JSON стиль | snake_case | camelCase |
| Фронтенд | React + Vite | Next.js |
| Мобильное | Flutter | Native (kg.etnomedia) |
| Видео CDN | Bunny Stream | CDNvideo |
| OTT-платформа | Platform24 (white-label) | Собственная |
| Платежи | PaySelection + Apple IAP | B2B2C (Beeline, MegaTV) + PVOD |
| Стриминг API | Platform24 v2 + Express | api.etnomedia.ru |
| Общий контент | Шеф, ПСИХ, Берекем, Ойлон | (те же тайтлы) |

---

## Эволюция платформы

| Период | Событие | Стек |
|--------|---------|------|
| 2023-11 | Регистрация домена `azo.kg` | — |
| 2023-12 | Сертификаты `azo.platform24.tv` | Platform24 white-label |
| 2024-07 | Запуск API: категории, коллекции | Express + React |
| 2024-10 | Поддомен `dev.azo.kg` (staging) | — |
| 2024-08 | Коллекции «Новинки», «Хиты», «Только на AZO» | — |
| 2025-08 | Коллекция «Мини-сериалы», вертикальные сериалы | MINISERIAL type |
| 2025 | Мини-сериал «Экинчи аял» — хит (329 оценок) | — |
| 2026-04 | «VIP клиент» — 21 эпизод, freemium-модель | Bunny Stream |
| 2026-05 | Премьеры: Шеф, ПСИХ, Берекем, Ойлон | — |
| 2026-03 | Текстовые отзывы в приложении | comments API |
| 2026-06 | 73 тайтла, Express API на azo.kg/api | Текущее состояние |

---

## Источники и ограничения

### Источники

- Прямые HTTP-запросы к `azo.kg/api/` (июнь 2026)
- [urlscan.io — azo.kg](https://urlscan.io/result/019d6757-7d9d-7788-8a13-0c7a71f8a4be/)
- [urlscan.io — dev.azo.kg](https://urlscan.io/result/019d4872-4108-7125-a75c-779618defb34/)
- [crt.sh — azo.kg](https://crt.sh/?q=azo.kg)
- [w3techs — azo.kg](https://w3techs.com/sites/info/azo.kg)
- [Platform24 VoD docs](https://24tv.atlassian.net/wiki/spaces/SPC/pages/583008257/VoD)
- [Google Play — com.prosoft.azo](https://play.google.com/store/apps/details?id=com.prosoft.azo)
- [App Store — id6642672227](https://apps.apple.com/ru/app/azo-kg/id6642672227)
- [Prosoft.kg](https://prosoft.kg/)
- [weproject.media — интервью команды AZO](https://weproject.media/articles/detail/ya-rabotayu-v-azo-ob-osobennostyakh-raboty-v-vedushchem-prodakshene-kyrgyzstana-i-snimat-kino/)

### Ограничения

1. **Нет официальной документации API** — эндпоинты авторизации, стриминга, оплаты и комментариев не найдены публично
2. **`api.azo.kg` и `backend.azo.kg` недоступны** (503) — возможно, IP-ограничение или миграция на `azo.kg/api`
3. **`api.azo.platform24.tv` недоступен** (503) — стриминг может работать только из мобильного приложения
4. **База данных не определена** — PostgreSQL / MySQL / другое
5. **Django admin не подтверждён** — только косвенно через Prosoft.kg
6. **HLS-манифесты эпизодов** — выдаются только авторизованным пользователям
7. **Версии зависимостей неизвестны** — Node, Express, Flutter, ORM

### Что не удалось подтвердить

- Точная ORM / query builder (Sequelize, TypeORM, Prisma, Knex)
- Эндпоинты `/api/auth/*`, `/api/comments`, `/api/search`
- Android-платёжный провайдер (Google Play Billing — вероятно)
- CI/CD pipeline
- Схема базы данных
- Связь Express API ↔ Platform24 (синхронизация контента)

---

## Контакты

| Поле | Значение |
|------|----------|
| Юрлицо | ОсОО «Инновационные сервисы» / INNOVATSIONNYE SERVISY, OSOO |
| Город | Бишкек, Кыргызстан |
| Email (support) | support@azo.kg |
| Email (dev) | info@prosoft.kg, sydykovm@gmail.com |
| Телефон | +996 555 801 166 |
| Сайт | https://azo.kg |
| Разработчик | [Prosoft.kg](https://prosoft.kg/) — Temirbek Nuradil uulu |

---

*Документ подготовлен для внутреннего использования при разработке аналогичной платформы (niet_media).*
