# Техническое задание на создание АС «NietMedia»

> **Документ:** TZ-TECH (для разработчиков)  
> **Версия:** 4.0  
> **Дата:** 23 июня 2026  
> **Стандарт:** структура по [ГОСТ 34.602-89](https://allgosts.ru/35/080/gost_34.602-89)  
> **Статус:** Утверждение  
> **Сроки:** не регламентируются — работа по стадиям с критериями готовности

**Полное наименование:** Автоматизированная система онлайн-кинотеатра «NietMedia»  
**Условное обозначение:** NietMedia PROD  
**Заказчик / разработчик:** команда NietMedia (уточняется)  
**Связанные документы:** [TZ-INVESTORS.md](./TZ-INVESTORS.md) — для инвесторов; [TZ.md](./TZ.md) — оглавление

### Навигация по ГОСТ 34.602-89

| Раздел ГОСТ | Содержание в документе |
|-------------|------------------------|
| 1. Общие сведения | §1 |
| 2. Назначение и цели | §2 |
| 3. Характеристика объектов автоматизации | §3 |
| 4. Требования к системе | §4 + приложения A–C |
| 5. Состав и содержание работ | §5 |
| 6. Порядок контроля и приёмки | §6 |
| 7. Подготовка к вводу в действие | §7 |
| 8. Требования к документированию | §8 |
| 9. Источники разработки | §9 |

---

## Содержание

1. [Общие сведения](#1-общие-сведения)
2. [Назначение и цели создания системы](#2-назначение-и-цели-создания-системы)
3. [Характеристика объектов автоматизации](#3-характеристика-объектов-автоматизации)
4. [Требования к системе](#4-требования-к-системе)
5. [Состав и содержание работ](#5-состав-и-содержание-работ)
6. [Порядок контроля и приёмки](#6-порядок-контроля-и-приёмки)
7. [Подготовка объекта к вводу в действие](#7-подготовка-объекта-к-вводу-в-действие)
8. [Требования к документированию](#8-требования-к-документированию)
9. [Источники разработки](#9-источники-разработки)
- [Приложение A — Модель данных](#приложение-a--модель-данных)
- [Приложение B — API-контракт](#приложение-b--api-контракт)
- [Приложение C — Архитектура и окружение](#приложение-c--архитектура-и-окружение)
- [Приложение D — Клиенты и Admin CMS](#приложение-d--клиенты-и-admin-cms)
- [Приложение E — Интеграции и FinOps](#приложение-e--интеграции-и-finops)
- [Приложение F — Операционный чеклист](#приложение-f--операционный-чеклист)

---

## 1. Общие сведения

### 1.1. Наименование и область применения

**NietMedia** — автоматизированная система (АС) для доставки легального кыргызского видеоконтента пользователям через web, mobile и TV. Область применения: Кыргызская Республика и диаспора (расширение — по решению заказчика).

### 1.2. Основание для разработки

- Аудит кодовой базы монорепозитория NietMedia (июнь 2026)
- Анализ конкурента [Этномедия](https://etnomedia.tv/) — см. `etnomedia-backend.md`
- Продуктовая цель: PROD с нагрузкой до **100 000+** пользователей

### 1.3. Порядок выполнения работ

Работы выполняются **по стадиям** (раздел 5). Переход к следующей стадии — после выполнения критериев готовности. Календарные сроки в ТЗ **не задаются**.

### 1.4. Целевой стек и состав репозитория

| Компонент | Целевой стек | Статус разработки |
|-----------|--------------|-------------------|
| Backend API (public) | Go 1.24, Echo — REST :8080 | ⚠️ Частично готов (demo/MVP API) |
| Backend API (admin) | Go 1.24, Echo — CMS :8081 | ⚠️ Частично готов |
| Web | Next.js 15, hls.js | ❌ **С нуля** (prod-сайт не существует) |
| Mobile (iOS / Android) | Flutter 3.x, BLoC — `niet_media/` | ⚠️ **MVP готов**, доработка до PROD |
| TV (Android TV / Smart TV) | Отдельный клиент (стек TBD) | ❌ **С нуля** (не prod) |
| Workers *(новый)* | Go — transcode, email, push | ❌ Не реализован |
| Storage / CDN | B2 + CloudFront | ⚠️ Настроено под demo |

> **Mobile:** репозиторий `niet_media/` — рабочая база (auth, каталог, плеер HLS, payment mock/prod DI, profile). Задача — довести до PROD (MBank, stores, OTP, i18n), а не писать заново.  
> **Web:** новый prod-сайт с нуля по Figma; каталог `niet_media_web/` — только референс, не принимается как готовый продукт.  
> **TV:** отдельная разработка с нуля; код в `lib/presentation/tv/` и `main_tv.dart` — прототип, **не** целевой TV для launch.

---

## 2. Назначение и цели создания системы

### 2.1. Назначение

Обеспечить пользователям доступ к каталогу кыргызских фильмов и сериалов: регистрация, поиск, покупка/подписка, просмотр HLS с защитой контента, социальные функции и мультиязычный интерфейс.

### 2.2. Цели

| Цель | Измеримый результат |
|------|---------------------|
| Публичный PROD | HTTPS, реальные платежи, нет mock в prod |
| UX уровня Этномедии | Каталог, поиск, покупка, плеер, профиль |
| Масштабируемость | Архитектура 100k+ DAU, CDN cache > 90% на HLS |
| Монетизация | TVOD → SVOD → операторы B2B2C |
| Локализация | UI и контент: ky / ru / en |

### 2.3. Целевое позиционирование

| Параметр | Launch | Полный PROD |
|----------|--------|-------------|
| Аналог | Базовый UX Этномедии | Паритет + дифференциаторы |
| Монетизация | Free + TVOD (MBank) | + SVOD, IAP, операторы |
| Платформы | Web (с нуля) + mobile (доработка) | + TV (с нуля), Android TV / Smart TV |

### 2.4. Принципы (ограничения для разработчика)

1. Go API — ядро; Next.js и Flutter только клиенты  
2. HLS только через CDN, не напрямую из B2  
3. Контент-наполнение — отдельный трек от техники  
4. **Web и TV — с нуля**; **mobile** — доработка существующего `niet_media/` до PROD  
5. Каждая стадия имеет критерий «готово»

---

## 3. Характеристика объектов автоматизации

### 3.1. Объект автоматизации

**Процесс дистрибуции и потребления легального OTT-контента:** каталог → выбор тайтла → оплата/доступ → стриминг → обратная связь (рейтинг, комментарии).

### 3.2. Участники

| Роль | Действия в системе |
|------|------------------|
| Зритель (B2C) | Регистрация, просмотр, оплата, избранное |
| Администратор | CMS, модерация, аналитика |
| Оператор связи | B2B2C пакеты (Beeline, MegaTV…) |
| Правообладатель | Контент через admin (вне ТЗ) |

### 3.3. Текущее состояние (as-is)

| Область | Статус | Детали |
|---------|--------|--------|
| Auth (backend) | ✅ | JWT access/refresh, bcrypt, Redis blacklist |
| Каталог фильмов (backend) | ✅ | Cursor pagination, жанры, поиск |
| Стриминг MP4 (backend) | ✅ | S3 presigned URL |
| Стриминг HLS (backend) | ⚠️ | CloudFront signed cookies; транскодинг — dev FFmpeg |
| Admin CMS (backend) | ⚠️ | CRUD фильмов, upload; нет `GET /admin/films` |
| **Web-клиент** | ❌ | **С нуля** — Next.js, prod UI, плеер, i18n |
| **Mobile (Flutter)** | ⚠️ MVP | `niet_media/`: auth, home, search, film, player HLS, payment, profile; mock по умолчанию |
| **TV-клиент** | ❌ | **С нуля** — прототип в `lib/presentation/tv/` не является prod |
| Платежи | ❌ | Auto-confirm при первом poll (mock) |
| CI/CD | ⚠️ | Backend частично; CI web — с нуля; Flutter CI — доработать |
| Деплой | ⚠️ | Backend demo на Render; **web не в prod** |
| Локализация UI | ❌ | Клиентов prod нет |
| Социальное | ❌ | Нет комментариев, рейтингов, избранного |
| Сериалы | ❌ | Только films в API |
| OTP / OAuth | ❌ | Только email + пароль в API |
| Новости | ❌ | Нет |
| Push / Analytics | ❌ | Нет |

### 3.4. Критические блокеры PROD

**Backend / инфраструктура**

1. Mock-платежи — нет MBank webhook  
2. CORS `AllowOrigins: ["*"]`  
3. Dev-транскодер не для prod  
4. Нет Sentry, нет prod CORS whitelist  
5. Нет Privacy Policy / Terms  
6. Публичная регистрация на admin API  

**Frontend**

7. Нет prod web-сайта (каталог, auth, payment flow, HLS player)  
8. Нет prod TV-приложения (только прототип в репозитории)  
9. Mobile: `USE_MOCK=true` по умолчанию, bundle ID `com.example.niet_media`, нет релиза в stores  
10. Нет утверждённого design system (Figma) для **web и TV**  
11. Нет e2e-покрытия web/TV; mobile smoke — частично

---

## 4. Требования к системе

### 4.1. Требования к функциям (целевое состояние)

```
┌─────────────────────────────────────────────────────────┐
│  AUTH          │ OTP, OAuth, reset password, sessions   │
├────────────────┼────────────────────────────────────────┤
│  CATALOG       │ Films, series, genres, search, filters │
├────────────────┼────────────────────────────────────────┤
│  DISCOVERY     │ Continue watching, trending, featured  │
├────────────────┼────────────────────────────────────────┤
│  PLAYER        │ HLS ABR, multi-audio, subtitles, resume│
├────────────────┼────────────────────────────────────────┤
│  SOCIAL        │ Comments, ratings, favorites           │
├────────────────┼────────────────────────────────────────┤
│  MONETIZATION  │ AVOD, SVOD, PVOD, EPISODE, operators  │
├────────────────┼────────────────────────────────────────┤
│  NEWS          │ Articles, premieres, calendar          │
├────────────────┼────────────────────────────────────────┤
│  i18n          │ ky / ru / en UI + content              │
├────────────────┼────────────────────────────────────────┤
│  NOTIFICATIONS │ Push, email, in-app                    │
├────────────────┼────────────────────────────────────────┤
│  ADMIN         │ Full CMS + moderation + analytics      │
└────────────────┴────────────────────────────────────────┘
```

### 4.2. Паритет с Этномедией

| Фича Этномедии | NietMedia PROD |
|----------------|----------------|
| Каталог movie/series | ✅ |
| AVOD / SVOD / PVOD / EPISODE | ✅ |
| Операторы (Beeline, MegaTV…) | ✅ |
| Комментарии | ✅ |
| Рейтинг | ✅ |
| Избранное | ✅ |
| «Сейчас смотрят» | ✅ |
| Поиск + history | ✅ |
| Бейджи «Новинка» | ✅ |
| Статус `soon` + release_date | ✅ |
| Актёры / персоны | ✅ |
| Smart TV | Android TV + опц. Tizen/webOS |
| Кинокалендарь | ✅ (опционально) |
| Локализация | ✅ ky/ru/en (шире) |

### 4.3. Требования B2C (идентификаторы F-xx)

| ID | Требование | Приоритет | Критерий приёмки |
|----|------------|-----------|------------------|
| F-01 | Регистрация и вход (email + пароль → OTP) | P0 | Web + mobile |
| F-02 | Каталог с жанрами и пагинацией | P0 | Главная, фильтр |
| F-03 | Поиск по названию | P0 | `GET /films/search` → `/videos/search` |
| F-04 | Карточка тайтла (постеры, описание, цена) | P0 | Vertical + horizontal poster |
| F-05 | Трейлер без авторизации | P0 | Stream trailer |
| F-06 | Покупка через MBank | P0 | redirect → webhook → `paid` |
| F-07 | HLS 720p/1080p, multi-audio | P0 | Web + mobile player |
| F-08 | Список покупок | P1 | `/users/me/purchases` |
| F-09 | Профиль (имя, аватар, locale) | P1 | PATCH `/users/me` |
| F-10 | Logout + blacklist refresh | P0 | Все клиенты |

### 4.4. Требования Admin (идентификаторы A-xx)

| ID | Требование | Приоритет | Критерий приёмки |
|----|------------|-----------|------------------|
| A-01 | Вход admin (role=admin) | P0 | JWT + role guard |
| A-02 | CRUD фильмов / видео | P0 | Admin API |
| A-03 | Upload poster, trailer, video, audio | P0 | B2 upload |
| A-04 | Список пользователей и покупок | P1 | Admin endpoints |
| A-05 | Swagger UI | P1 | `/api/v1/admin/docs` |

### 4.5. Поток оплаты MBank (TVOD)

```
Пользователь → POST /payments/initiate
            → Backend: purchase (pending) + payment_url
            → Клиент: redirect / deeplink MBank
            → MBank → POST /payments/webhook
            → purchase.status = paid
            → Клиент: GET /payments/:id/status → paid
            → GET /videos/:id/stream/hls → 200
```

**Требования:** webhook signature, идемпотентность, pending timeout 30 мин → `failed`, валюта KGS, лог всех событий.

### 4.6. Требования к надёжности и производительности

См. таблицу NF-xx в [приложении C](#c4-нефункциональные-требования-nf-xx).

### 4.7. Требования к безопасности

- CORS whitelist (не `*`)
- JWT + refresh blacklist (Redis)
- CloudFront signed cookies для HLS
- Webhook signature (MBank, операторы)
- Admin API: IP allowlist, без публичной регистрации
- OWASP Top 10, pen-test перед launch
- Secrets только в secret manager

### 4.8. Требования к организационному обеспечению

| Роль | Зона ответственности |
|------|---------------------|
| Backend Go | API, платежи, стриминг, workers |
| Frontend Web | Next.js с нуля, Vercel, i18n |
| Mobile Flutter | Доработка `niet_media/`, stores, player |
| TV | Отдельный клиент с нуля |
| DevOps | Cloudflare, B2, CloudFront, CI/CD |
| Content / Ops | Каталог через admin |
| Product | Приоритеты стадий, legal |

---

## Приложение C — Архитектура и окружение

### C.1. Архитектура PROD

```
┌─────────────────────────────────────────────────────────────┐
│  Клиенты                                                     │
│  nietmedia.kg │ iOS │ Android │ Android TV │ Desktop          │
└────────────────────────────┬────────────────────────────────┘
                             │ HTTPS
                             ▼
                    ┌─────────────────┐
                    │   Cloudflare    │
                    │  DNS + WAF      │
                    └────────┬────────┘
                             │
         ┌───────────────────┼───────────────────┐
         ▼                   ▼                   ▼
┌─────────────────┐ ┌─────────────────┐ ┌─────────────────┐
│ api.nietmedia.kg│ │admin-api.*      │ │ cdn.nietmedia.kg│
│ Go Public :8080 │ │ Go Admin :8081  │ │ CloudFront → B2 │
│ 2+ instances    │ │ IP allowlist    │ │ HLS .ts cache   │
└────────┬────────┘ └────────┬────────┘ └─────────────────┘
         │                   │
         └─────────┬─────────┘
                   ▼
    ┌──────────────────────────────┐
    │ PostgreSQL Primary           │
    │ PostgreSQL Read Replica      │
    │ Redis (cache, RL, queue)     │
    │ Backblaze B2                 │
    └──────────────────────────────┘
                   │
                   ▼
    ┌──────────────────────────────┐
    │ Workers: transcode, email,     │
    │ push, payment webhooks         │
    └──────────────────────────────┘
```

### C.2. Домены

| Домен | Сервис |
|-------|--------|
| `nietmedia.kg` | Next.js (Vercel) |
| `api.nietmedia.kg` | Public API |
| `admin-api.nietmedia.kg` | Admin API |
| `cdn.nietmedia.kg` | CloudFront → B2 |
| `calendar.nietmedia.kg` | Кинокалендарь (опц.) |

### C.3. Переменные окружения PROD

#### Backend

```env
CONFIG_PATH=config/config.yaml

# Database
NIETMEDIA_DB__HOST=
NIETMEDIA_DB__PORT=5432
NIETMEDIA_DB__USER=
NIETMEDIA_DB__PASSWORD=
NIETMEDIA_DB__NAME=nietmedia
NIETMEDIA_DB__SSL_MODE=require
NIETMEDIA_DB__REPLICA_HOST=          # Стадия 13

# Redis
NIETMEDIA_REDIS__ADDR=
NIETMEDIA_REDIS__PASSWORD=
NIETMEDIA_REDIS__DB=0

# JWT
NIETMEDIA_JWT__ACCESS_SECRET=        # 32+ chars
NIETMEDIA_JWT__REFRESH_SECRET=       # 32+ chars
NIETMEDIA_JWT__ACCESS_TTL_MIN=30
NIETMEDIA_JWT__REFRESH_TTL_DAY=7

# Media (B2)
NIETMEDIA_AWS__REGION=
NIETMEDIA_AWS__BUCKET=
NIETMEDIA_AWS__ACCESS_KEY_ID=
NIETMEDIA_AWS__SECRET_ACCESS_KEY=
NIETMEDIA_AWS__ENDPOINT=             # B2 endpoint

# CloudFront HLS
NIETMEDIA_AWS__CLOUDFRONT_DOMAIN=
NIETMEDIA_AWS__CLOUDFRONT_KEY_PAIR_ID=
NIETMEDIA_AWS__CLOUDFRONT_PRIVATE_KEY=

# CORS (Стадия 1)
NIETMEDIA_CORS__ALLOWED_ORIGINS=https://nietmedia.kg,https://www.nietmedia.kg

# Payments (Стадия 2)
NIETMEDIA_PAYMENT__MBANK_API_URL=
NIETMEDIA_PAYMENT__MBANK_MERCHANT_ID=
NIETMEDIA_PAYMENT__MBANK_SECRET=
NIETMEDIA_PAYMENT__WEBHOOK_SECRET=

# Email (Стадия 5)
NIETMEDIA_EMAIL__PROVIDER=resend
NIETMEDIA_EMAIL__API_KEY=
NIETMEDIA_EMAIL__FROM=noreply@nietmedia.kg

# OAuth (Стадия 5)
NIETMEDIA_OAUTH__GOOGLE_CLIENT_ID=
NIETMEDIA_OAUTH__APPLE_CLIENT_ID=

# Sentry (Стадия 1)
NIETMEDIA_SENTRY__DSN=

# MediaConvert (Стадия 3)
NIETMEDIA_TRANSCODE__PROVIDER=mediaconvert
NIETMEDIA_TRANSCODE__QUEUE_ARN=
NIETMEDIA_TRANSCODE__ROLE_ARN=
```

#### Web

```env
NEXT_PUBLIC_API_BASE_URL=https://api.nietmedia.kg
NEXT_PUBLIC_MEDIA_CDN_BASE_URL=https://cdn.nietmedia.kg
NEXT_PUBLIC_SENTRY_DSN=
NEXT_PUBLIC_GA_ID=
```

#### Flutter (release)

```bash
flutter build apk --release \
  --dart-define=USE_MOCK=false \
  --dart-define=API_BASE_URL=https://api.nietmedia.kg \
  --dart-define=MEDIA_CDN_BASE_URL=https://cdn.nietmedia.kg
```

### C.4. Нефункциональные требования (NF-xx)

| ID | Требование | PROD |
|----|------------|------|
| NF-01 | Uptime API | 99.9% |
| NF-02 | Latency API p95 | < 300 ms (каталог, auth) |
| NF-03 | Одновременные HLS-зрители | 5 000+ (CDN несёт нагрузку) |
| NF-04 | DAU | 100 000+ (архитектура) |
| NF-05 | HTTPS | Обязательно везде |
| NF-06 | DB | Managed PG, SSL, daily backup, read replica |
| NF-07 | Secrets | Secret manager, не в git |
| NF-08 | CORS | Whitelist only |
| NF-09 | Rate limit | 100 req/s/IP public, 20 req/s auth |
| NF-10 | Логи | Structured JSON, retention 30 дней |
| NF-11 | Мониторинг | Sentry + uptime + metrics |
| NF-12 | GDPR-like | Delete account, export data |
| NF-13 | OWASP Top 10 | Mitigated |
| NF-14 | CDN cache hit | > 90% на HLS `.ts` |
| NF-15 | Idempotency | Webhooks, payments |

---

## Приложение A — Модель данных

### 7.1. User

```sql
users (
  id              BIGSERIAL PRIMARY KEY,
  name            VARCHAR(100) NOT NULL,
  email           VARCHAR(150) UNIQUE NOT NULL,
  email_verified  BOOLEAN DEFAULT FALSE,
  phone           VARCHAR(20),
  phone_verified  BOOLEAN DEFAULT FALSE,
  password_hash   VARCHAR(255),
  avatar_url      TEXT,
  role            VARCHAR(20) DEFAULT 'user',  -- user | admin | moderator
  locale          VARCHAR(5) DEFAULT 'ru',     -- ru | ky | en
  oauth_provider  VARCHAR(20),                 -- google | apple | null
  oauth_id        VARCHAR(255),
  created_at      TIMESTAMPTZ DEFAULT NOW(),
  deleted_at      TIMESTAMPTZ                  -- soft delete
)
```

### 7.2. Video (фильм / сериал)

```sql
videos (
  id                BIGSERIAL PRIMARY KEY,
  type              VARCHAR(20) NOT NULL,       -- movie | series | miniseries | show
  status            VARCHAR(20) DEFAULT 'draft', -- draft | published | soon
  title             VARCHAR(255) NOT NULL,
  slug              VARCHAR(255) UNIQUE,
  short_description TEXT,
  description       TEXT,
  quote             TEXT,
  year              INT,
  duration_sec      INT,
  age_restrictions  INT,                        -- 0, 6, 12, 16, 18
  paid_type         VARCHAR(20) NOT NULL,       -- AVOD | SVOD | PVOD | EPISODE | FREE
  price             DECIMAL(10,2) DEFAULT 0,
  rental_days       INT DEFAULT 5,              -- для PVOD
  is_free           BOOLEAN DEFAULT FALSE,
  featured          BOOLEAN DEFAULT FALSE,
  views             BIGINT DEFAULT 0,
  rating_avg        DECIMAL(3,1) DEFAULT 0,
  rating_count      INT DEFAULT 0,
  release_date      DATE,
  published_at      TIMESTAMPTZ,
  allowed_on_web    BOOLEAN DEFAULT TRUE,
  allowed_on_mobile BOOLEAN DEFAULT TRUE,
  allowed_on_tv     BOOLEAN DEFAULT TRUE,
  poster_url        TEXT,
  vertical_poster_url TEXT,
  horizontal_poster_url TEXT,
  bg_image_url      TEXT,
  logo_url          TEXT,
  trailer_url       TEXT,
  video_url         TEXT,                       -- legacy MP4
  hls_manifest_url  TEXT,
  genre_id          BIGINT REFERENCES genres(id),
  created_at        TIMESTAMPTZ DEFAULT NOW(),
  updated_at        TIMESTAMPTZ DEFAULT NOW()
)
```

### 7.3. Season / Episode

```sql
seasons (
  id          BIGSERIAL PRIMARY KEY,
  video_id    BIGINT REFERENCES videos(id),
  number      INT NOT NULL,
  title       VARCHAR(255),
  is_free     BOOLEAN DEFAULT FALSE,
  created_at  TIMESTAMPTZ DEFAULT NOW()
)

episodes (
  id            BIGSERIAL PRIMARY KEY,
  season_id     BIGINT REFERENCES seasons(id),
  number        INT NOT NULL,
  title         VARCHAR(255) NOT NULL,
  description   TEXT,
  duration_sec  INT,
  price         DECIMAL(10,2) DEFAULT 0,
  is_free       BOOLEAN DEFAULT FALSE,
  hls_manifest_url TEXT,
  created_at    TIMESTAMPTZ DEFAULT NOW()
)
```

### 7.4. Прочие сущности

```sql
-- Жанры
genres (id, name, poster_url, sort_order)

-- Персоны
persons (id, name, image_url, type)  -- actor | director
video_persons (video_id, person_id, role)

-- Страны, теги
countries (id, code, name)
video_countries (video_id, country_id)
tags (id, title)
video_tags (video_id, tag_id)

-- Бейджи
badges (id, video_id, type, text, color, custom_text, expires_at)

-- Аудиодорожки
audio_tracks (id, video_id, language_code, title, s3_key)

-- Субтитры
subtitles (id, video_id, language_code, s3_key, label)

-- Локализация контента
content_translations (
  id, entity_type, entity_id, locale, field, value
)

-- Комментарии
comments (
  id, video_id, user_id, parent_id, body,
  status,          -- visible | hidden | pending
  created_at, updated_at
)

-- Рейтинги
ratings (user_id, video_id, score, created_at)  -- UNIQUE(user_id, video_id)

-- Избранное
favorites (user_id, video_id, created_at)        -- UNIQUE(user_id, video_id)

-- Прогресс просмотра
watch_progress (
  user_id, video_id, episode_id,
  position_sec, duration_sec, updated_at
)  -- UNIQUE(user_id, video_id, episode_id)

-- Покупки
purchases (
  id, user_id, video_id, episode_id,
  amount, currency, status,          -- pending | paid | failed | refunded
  provider,                          -- mbank | apple | google | operator
  external_tx_id,
  rental_expires_at,
  created_at
)

-- Подписки
subscriptions (
  id, user_id, plan_id, status,      -- active | cancelled | expired
  provider, external_sub_id,
  starts_at, expires_at, cancelled_at
)

subscription_plans (
  id, name, price, currency, period,  -- monthly | yearly
  paid_types                          -- JSON: ["SVOD"]
)

-- Операторские пакеты
packages (
  id, name, description, image_url,
  operator_code,                     -- beeline | megatv | otv
  status
)
user_packages (user_id, package_id, external_subscriber_id, expires_at)

-- Новости
articles (
  id, slug, title, body, image_url,
  locale, status, published_at, created_at
)

-- Подборки
collections (id, slug, title, description, sort_order)
collection_videos (collection_id, video_id, sort_order)

-- OTP
verification_codes (
  id, user_id, email, phone, code,
  type,          -- email_verify | password_reset | phone_login
  expires_at, used_at
)

-- Push tokens
device_tokens (id, user_id, token, platform, created_at)

-- Транскодинг
transcode_jobs (
  id, video_id, status,              -- pending | processing | done | failed
  provider_job_id, error, created_at, completed_at
)
```

---

## Приложение B — API-контракт

### 8.1. Auth

| Метод | Путь | Auth | Описание |
|-------|------|------|----------|
| POST | `/api/v1/auth/register` | — | Регистрация → отправка OTP |
| POST | `/api/v1/auth/verify-email` | — | Подтверждение email кодом |
| POST | `/api/v1/auth/resend-code` | — | Повторная отправка OTP |
| POST | `/api/v1/auth/login` | — | Email + пароль → tokens |
| POST | `/api/v1/auth/login/phone` | — | Телефон + OTP |
| POST | `/api/v1/auth/forgot-password` | — | Запрос сброса |
| POST | `/api/v1/auth/reset-password` | — | Сброс по коду |
| POST | `/api/v1/auth/refresh` | — | Refresh token |
| POST | `/api/v1/auth/logout` | — | Blacklist refresh |
| POST | `/api/v1/auth/oauth/google` | — | Google Sign-In |
| POST | `/api/v1/auth/oauth/apple` | — | Apple Sign-In |

### 8.2. User

| Метод | Путь | Auth | Описание |
|-------|------|------|----------|
| GET | `/api/v1/users/me` | ✅ | Профиль |
| PATCH | `/api/v1/users/me` | ✅ | Обновить имя, locale |
| PATCH | `/api/v1/users/me/password` | ✅ | Смена пароля |
| POST | `/api/v1/users/me/avatar` | ✅ | Upload аватара |
| DELETE | `/api/v1/users/me` | ✅ | Удаление аккаунта |
| GET | `/api/v1/users/me/purchases` | ✅ | Покупки |
| GET | `/api/v1/users/me/subscription` | ✅ | Текущая подписка |
| GET | `/api/v1/users/me/favorites` | ✅ | Избранное |
| GET | `/api/v1/users/me/continue-watching` | ✅ | Продолжить просмотр |
| GET | `/api/v1/users/me/sessions` | ✅ | Активные сессии |
| DELETE | `/api/v1/users/me/sessions/:id` | ✅ | Выйти с устройства |
| POST | `/api/v1/users/me/devices` | ✅ | Register push token |
| POST | `/api/v1/users/me/watch-progress` | ✅ | Сохранить позицию |
| DELETE | `/api/v1/users/me/watch-progress/:videoId` | ✅ | Удалить из continue |

### 8.3. Catalog

| Метод | Путь | Auth | Описание |
|-------|------|------|----------|
| GET | `/api/v1/genres` | — | Жанры |
| GET | `/api/v1/videos` | — | Каталог (cursor) |
| GET | `/api/v1/videos/:id` | — | Карточка |
| GET | `/api/v1/videos/search` | — | Поиск |
| GET | `/api/v1/videos/featured` | — | Hero / featured |
| GET | `/api/v1/videos/watching` | — | «Сейчас смотрят» |
| GET | `/api/v1/videos/trending` | — | Тренды |
| GET | `/api/v1/videos/:id/seasons` | — | Сезоны сериала |
| GET | `/api/v1/seasons/:id/episodes` | — | Эпизоды |
| GET | `/api/v1/videos/:id/trailers` | — | Трейлеры |
| GET | `/api/v1/videos/:id/persons` | — | Актёры |
| GET | `/api/v1/collections/:slug` | — | Подборка |
| GET | `/api/v1/search/suggestions` | — | Автодополнение |
| GET | `/api/v1/search/history` | — | Популярные запросы |

> **Примечание:** текущий API использует `/api/v1/films/*`. Миграция на `/videos` — часть Стадии 4 (алиасы или versioning).

### 8.4. Stream

| Метод | Путь | Auth | Описание |
|-------|------|------|----------|
| GET | `/api/v1/videos/:id/stream/trailer` | — | Трейлер |
| GET | `/api/v1/videos/:id/stream/hls` | ✅ | HLS + signed cookies |
| GET | `/api/v1/episodes/:id/stream/hls` | ✅ | HLS эпизода |
| GET | `/api/v1/videos/:id/audio` | — | Аудиодорожки |

### 8.5. Social

| Метод | Путь | Auth | Описание |
|-------|------|------|----------|
| GET | `/api/v1/videos/:id/comments` | — | Комментарии |
| POST | `/api/v1/videos/:id/comments` | ✅ | Создать |
| PATCH | `/api/v1/comments/:id` | ✅ | Редактировать |
| DELETE | `/api/v1/comments/:id` | ✅ | Удалить |
| POST | `/api/v1/comments/:id/report` | ✅ | Жалоба |
| POST | `/api/v1/videos/:id/rating` | ✅ | Оценить |
| GET | `/api/v1/videos/:id/rating` | — | Средний + мой |
| PUT | `/api/v1/users/me/favorites/:videoId` | ✅ | Toggle избранное |
| GET | `/api/v1/users/me/favorites/:videoId` | ✅ | Статус |

### 8.6. Payments

| Метод | Путь | Auth | Описание |
|-------|------|------|----------|
| POST | `/api/v1/payments/initiate` | ✅ | TVOD / EPISODE |
| GET | `/api/v1/payments/:id/status` | ✅ | Статус |
| POST | `/api/v1/payments/webhook` | — | MBank webhook |
| GET | `/api/v1/payments` | ✅ | История |
| POST | `/api/v1/subscriptions/initiate` | ✅ | SVOD |
| DELETE | `/api/v1/subscriptions` | ✅ | Отмена |
| POST | `/api/v1/payments/apple/verify` | ✅ | Apple IAP receipt |
| POST | `/api/v1/payments/google/verify` | ✅ | Google Play receipt |
| POST | `/api/v1/operators/webhook` | — | Webhook оператора |
| GET | `/api/v1/packages` | — | Пакеты операторов |

### 8.7. News

| Метод | Путь | Auth | Описание |
|-------|------|------|----------|
| GET | `/api/v1/news` | — | Список новостей |
| GET | `/api/v1/news/:slug` | — | Статья |
| GET | `/api/v1/premieres` | — | Скоро в кино |

### 8.8. Admin API (дополнение к существующему)

| Метод | Путь | Описание |
|-------|------|----------|
| GET | `/api/v1/admin/films` | Список видео |
| GET | `/api/v1/admin/films/:id` | Детали |
| CRUD | `/api/v1/admin/seasons`, `/episodes` | Сериалы |
| CRUD | `/api/v1/admin/persons`, `/badges`, `/collections` | Метаданные |
| CRUD | `/api/v1/admin/articles` | Новости |
| CRUD | `/api/v1/admin/plans`, `/packages` | Монетизация |
| GET/PATCH/DELETE | `/api/v1/admin/comments` | Модерация |
| GET | `/api/v1/admin/analytics` | DAU, views, revenue |
| POST | `/api/v1/admin/transcode/:videoId` | Запуск transcode |

### 8.9. Пример: InitiatePaymentResponse (PROD)

```json
{
  "purchase_id": 42,
  "status": "pending",
  "payment_url": "https://pay.mbank.kg/...",
  "expires_at": "2026-06-23T18:30:00Z"
}
```

### 8.10. Пример: MBank Webhook

```
POST /api/v1/payments/webhook
Headers: X-MBank-Signature: ...
Body: {
  "purchase_id": 42,
  "status": "success",
  "transaction_id": "TX-123"
}
Response: 200 OK (идемпотентно)
```

---

## 5. Состав и содержание работ по созданию системы

### СТАДИЯ 0 — Фундамент и деплой

**Цель:** живая инфраструктура, HTTPS, healthcheck.

#### Backend
- [ ] `render.yaml` или VPS + docker compose prod
- [ ] Managed PostgreSQL + Redis
- [ ] Миграции при старте (`docker-entrypoint.sh`)
- [ ] `GET /health` → 200
- [ ] Secrets в secret manager
- [ ] Admin API: IP allowlist / VPN
- [ ] Structured JSON logs

#### Web *(разработка с нуля)*

- [ ] Инициализация Next.js 15 проекта (или новый репозиторий)
- [ ] Design system по Figma: layout, компоненты, токены
- [ ] Страницы launch: `/`, `/search`, `/film/[id]`, `/watch/[id]`, `/auth`, `/payment/[id]`, `/privacy`, `/terms`
- [ ] Интеграция с public API (TanStack Query / fetch)
- [ ] HLS player (hls.js), обработка signed cookies
- [ ] Vercel deploy + prod env vars
- [ ] `error.tsx`, `not-found.tsx`, mobile navigation
- [ ] CI: `next build`, lint, e2e smoke (Playwright)

#### Mobile *(доработка `niet_media/`)*

- [ ] Подключить prod API (`USE_MOCK=false` в release)
- [ ] MBank: реальный `payment_url`, убрать mock payment flow
- [ ] Bundle ID `kg.nietmedia.app`, иконки, splash
- [ ] Доработка под launch: OTP, store metadata
- [ ] CI Flutter: `flutter test`, build apk/ipa
- [ ] Синхронизация UI с утверждённым mobile-дизайном (где отличается от MVP)

#### TV *(разработка с нуля)*

- [ ] Выбор стека (Flutter TV / Tizen / webOS — по решению)
- [ ] Новый проект или модуль — **не** использовать `lib/presentation/tv/` как prod
- [ ] Design system TV по Figma (D-pad, focus, 10-foot UI)
- [ ] Экраны launch: home, search, film, player, auth
- [ ] Интеграция с public API + HLS player

#### CDN
- [ ] B2 bucket prod
- [ ] CloudFront → B2
- [ ] Signed cookies key pair
- [ ] Cloudflare DNS + SSL

#### CI/CD
- [ ] CI backend (есть / доработать)
- [ ] CI web — **с нуля**
- [ ] CI Flutter — доработать (mobile в `niet_media/`)
- [ ] Staging + prod pipelines
- [ ] Rollback plan

**Критерий:** `api.*` health 200; **новый** web грузит каталог с prod API; mobile — prod API без mock; TV — по отдельному плану (стадия 11 / 14).

---

### СТАДИЯ 1 — Безопасность и hardening

**Цель:** закрыть дыры demo.

- [ ] CORS whitelist (убрать `*`)
- [ ] Rate limit проверен
- [ ] Закрыть admin register в prod
- [ ] Sentry: backend, web, flutter
- [ ] DB backup daily + restore test
- [ ] Uptime alerts
- [ ] Privacy Policy + Terms
- [ ] Cookie consent (web)
- [ ] Pen-test: auth, stream URL, IDOR

**Критерий:** CORS `*` убран; Sentry работает; Privacy опубликован.

---

### СТАДИЯ 2 — Платежи MBank

**Цель:** реальный TVOD.

- [ ] `PaymentProvider` interface (mock / mbank)
- [ ] `payment_url`, `expires_at` в initiate
- [ ] `POST /payments/webhook` + signature + idempotency
- [ ] Убрать auto-confirm в `GetStatus`
- [ ] Pending timeout 30 мин → failed
- [ ] Web: redirect на MBank *(новый web-клиент)*
- [ ] Mobile: `url_launcher` + deep link на MBank *(доработка `niet_media/`)*
- [ ] Release-сборки клиентов только на prod API (без mock)

**Критерий:** реальная оплата 10 KGS → stream 200.

---

### СТАДИЯ 3 — Медиа-пайплайн PROD

**Цель:** prod HLS для любого объёма.

- [ ] MediaConvert / worker queue
- [ ] ABR: 360p, 480p, 720p, 1080p
- [ ] Multi-audio ky/ru/en
- [ ] Субтитры VTT в HLS
- [ ] `transcode_jobs` + статусы в admin
- [ ] `GET /admin/films`
- [ ] CDN cache policy для `.ts`
- [ ] CDN cost monitoring

**Критерий:** upload → transcode → HLS на web + mobile.

---

### СТАДИЯ 4 — Расширенная модель контента

**Цель:** data model как у Этномедии.

- [ ] `videos` с полным набором полей (см. §7.2)
- [ ] seasons / episodes
- [ ] persons, countries, tags, badges
- [ ] collections / featured
- [ ] `GET /videos/watching`, `/featured`, `/trending`
- [ ] Admin CRUD для всех сущностей
- [ ] Bulk import metadata

**Критерий:** сериал с сезонами в API; admin управляет без SQL.

---

### СТАДИЯ 5 — Аккаунт и аутентификация

**Цель:** OTP, OAuth, полный профиль.

- [ ] Email OTP при регистрации
- [ ] Forgot / reset password
- [ ] Phone + SMS OTP (опц.)
- [ ] Google + Apple OAuth
- [ ] Avatar upload
- [ ] Delete account
- [ ] Sessions management
- [ ] Email provider integration

**Критерий:** регистрация только после verify email; OAuth на web + mobile.

---

### СТАДИЯ 6 — Локализация (ky / ru / en)

**Цель:** три языка на всех клиентах.

- [ ] `content_translations` в backend
- [ ] `Accept-Language` в API
- [ ] Web: next-intl, все строки в JSON
- [ ] Flutter: `.arb` файлы, подключить к LocaleBloc
- [ ] TV + desktop: те же переводы
- [ ] SEO hreflang

**Критерий:** переключение языка меняет весь UI и контент.

---

### СТАДИЯ 7 — Социальное

**Цель:** комментарии, рейтинги, избранное.

- [ ] Comments CRUD + pagination
- [ ] Ratings
- [ ] Favorites
- [ ] Admin moderation
- [ ] UI на web + flutter

**Критерий:** комментарий + оценка + избранное синхронизируются между клиентами.

---

### СТАДИЯ 8 — Discovery

**Цель:** удержание.

- [ ] Server-side watch progress
- [ ] Continue watching (убрать local-only)
- [ ] Search suggestions + history
- [ ] Recommendations (rule-based)
- [ ] Resume в плеере

**Критерий:** начал на mobile → продолжил на web.

---

### СТАДИЯ 9 — Полная монетизация

**Цель:** AVOD / SVOD / PVOD / EPISODE / операторы.

- [ ] Subscription plans + CRUD
- [ ] SVOD access check
- [ ] PVOD rental expiry
- [ ] EPISODE per-episode purchase
- [ ] AVOD flag
- [ ] Operator packages + webhooks
- [ ] Apple IAP + Google Play Billing
- [ ] Receipt validation

**Критерий:** SVOD даёт доступ; операторский webhook активирует пакет.

---

### СТАДИЯ 10 — Новости

**Цель:** контент-маркетинг.

- [ ] Articles CRUD
- [ ] `GET /news`, `/premieres`
- [ ] Секция на главной
- [ ] Локализация новостей
- [ ] Опц.: `calendar.nietmedia.kg`

**Критерий:** новость в admin → на главной.

---

### СТАДИЯ 11 — App stores (mobile)

**Цель:** iOS + Android в сторах (клиент `niet_media/`).

- [ ] Bundle ID `kg.nietmedia.app`
- [ ] Release keystore / provisioning
- [ ] Icons, splash, брендинг
- [ ] Fastlane / Codemagic
- [ ] TestFlight + Play Internal → Production
- [ ] Store metadata (ky/ru/en)
- [ ] Privacy URL в stores
- [ ] Release: `USE_MOCK=false`, prod API URL

**Критерий:** mobile apps в Production stores.

---

### СТАДИЯ 12 — Уведомления и аналитика

**Цель:** retention + измеримость.

- [ ] FCM + APNs
- [ ] Transactional email
- [ ] GA4 + Metrika + Firebase Analytics
- [ ] Product events funnel
- [ ] Support channel

**Критерий:** push работает; воронка видна в аналитике.

---

### СТАДИЯ 13 — Highload (100k+)

**Цель:** масштаб без деградации.

- [ ] 2+ API instances + load balancer
- [ ] PG read replica
- [ ] Redis cache: catalog, home, video cards
- [ ] PgBouncer
- [ ] Meilisearch / Elasticsearch
- [ ] Worker processes отдельно от API
- [ ] k6 load tests: 100+ RPS, 500+ streams
- [ ] Auto-scaling
- [ ] Cost alerts

**Критерий:** p95 catalog < 300ms @ 100 RPS; 500+ concurrent HLS.

---

### СТАДИЯ 14 — Smart TV (опционально, с нуля)

- [ ] TV-клиент: отдельная кодовая база / проект
- [ ] Tizen (Samsung)
- [ ] webOS (LG)
- [ ] Beeline STB integration
- [ ] Не использовать прототип `niet_media/lib/presentation/tv/` как prod

---

### Зависимости стадий

```
0 → 1 → 2 → 3
         ↓
    4 (параллельно с 5, 6)
         ↓
    5, 6 (параллельно)
         ↓
    7, 8 (параллельно)
         ↓
    9 → 10 → 11 → 12

13 — непрерывно с Стадии 0
14 — после 11
```

---

## Приложение D — Клиенты и Admin CMS

> **Важно:** таблицы ниже — **целевая спецификация**. Web и TV — **с нуля**. Mobile — доработка существующего `niet_media/` (см. §3.3).

### D.1. Web (Next.js) — страницы PROD

| Путь | Описание | Стадия |
|------|----------|--------|
| `/` | Главная: hero, новинки, continue, новости, каталог | 0, 8, 10 |
| `/search` | Поиск + suggestions | 0, 8 |
| `/film/[id]` | Карточка: рейтинг, комментарии, избранное, buy | 4, 7 |
| `/watch/[id]` | HLS player: audio, subtitles, resume | 3, 8 |
| `/series/[id]` | Сериал: сезоны, эпизоды | 4 |
| `/payment/[id]` | MBank redirect | 2 |
| `/subscribe` | Планы SVOD | 9 |
| `/auth` | Login, register, OTP | 5 |
| `/profile` | Профиль, подписка, избранное, настройки | 5, 7, 9 |
| `/purchases` | История покупок | 2 |
| `/favorites` | Избранное | 7 |
| `/news` | Новости | 10 |
| `/news/[slug]` | Статья | 10 |
| `/privacy`, `/terms` | Юридическое | 1 |

### D.2. Mobile (Flutter) — экраны PROD (`niet_media/`)

| Экран | Статус MVP | Стадия доработки |
|-------|------------|------------------|
| Splash / Onboarding | ✅ есть | polish, брендинг |
| Home (catalog, continue) | ✅ есть | 0, 8, 10 |
| Search | ✅ есть | 0, 8 |
| Film detail | ✅ есть | 4, 7 |
| Player (HLS, audio) | ✅ есть | 3, 8 |
| Auth (login/register) | ✅ есть | 5 (OTP) |
| Profile + purchases | ✅ есть | 5, 7, 9 |
| Payment (MBank) | ⚠️ mock | 2 |
| Subscription | ❌ | 9 |
| Favorites | ❌ | 7 |
| News | ❌ | 10 |

### D.3. TV — экраны PROD *(с нуля)*

| Экран | Стадия |
|-------|--------|
| Home | 14 |
| Search | 14 |
| Film detail | 14 |
| Player (HLS) | 14 |
| Auth | 14 |

### D.4. Общие требования к клиентам

- [ ] Нет hardcoded API URL в prod
- [ ] Token refresh автоматический
- [ ] Offline-friendly error states
- [ ] Deep links: `nietmedia.kg/film/123`, `nietmedia://watch/123`
- [ ] Accessibility: TV D-pad, focus management
- [ ] i18n на всех экранах (Стадия 6)

---

### D.5. Admin CMS

| Раздел | Функции |
|--------|---------|
| Videos | CRUD, upload, transcode, publish |
| Series | Seasons, episodes |
| Persons | Actors, directors |
| Genres / Tags / Countries | CRUD |
| Badges / Collections | Промо, подборки |
| News | Статьи |
| Users | Список, роль, блокировка |
| Comments | Модерация |
| Plans / Packages | SVOD, операторы |
| Analytics | DAU, views, revenue |
| Transcode | Очередь, статусы |

### D.5.1. Требования к Admin

- [ ] Swagger UI `/api/v1/admin/docs`
- [ ] Role guard: admin, moderator, editor
- [ ] IP allowlist в prod
- [ ] Audit log критических действий

---

## Приложение E — Интеграции и FinOps

### E.1. Интеграции

| Сервис | Назначение | Стадия |
|--------|------------|--------|
| MBank | TVOD, SVOD | 2, 9 |
| Apple IAP | iOS purchases | 9, 11 |
| Google Play Billing | Android purchases | 9, 11 |
| Beeline / MegaTV / OTV | B2B2C packages | 9 |
| Resend / SES | Email OTP | 5 |
| SMS gateway | Phone OTP | 5 |
| FCM + APNs | Push | 12 |
| Sentry | Errors | 1 |
| GA4 + Metrika | Analytics | 12 |
| AWS MediaConvert | Transcode | 3 |
| Backblaze B2 | Storage | 0 |
| CloudFront | CDN | 0 |
| Cloudflare | DNS, WAF | 0 |
| Meilisearch | Search | 13 |

---

### E.2. Инфраструктура и FinOps

#### E.2.1. Рекомендуемый стек

| Компонент | Решение | Ориентир cost |
|-----------|---------|---------------|
| API | 2× VPS Hetzner или 2× EC2 t4g.medium | $30–150/мес |
| DB | Managed PG + replica | $50–400/мес |
| Redis | Upstash | $10–80/мес |
| Storage | B2 | $6/TB/мес |
| CDN | CloudFront → B2 | $50–800/мес (зависит от трафика) |
| WAF | Cloudflare Free/Pro | $0–20/мес |
| Transcode | MediaConvert | ~$4/час фильма |
| Web | Vercel | $0–20/мес |

### E.2.2. Бюджетные сценарии

| Сценарий | DAU | ~$/мес |
|----------|-----|--------|
| Старт PROD | < 5k | $80–150 |
| Рост | 5k–50k | $400–900 |
| Highload | 50k–100k+ | $1 200–2 000 |

### E.2.3. Правила FinOps

1. **Никогда** не отдавать HLS напрямую из B2 пользователям
2. Cache `.ts` на CloudFront (TTL 24h+)
3. Мониторить CDN bandwidth на регулярной основе
4. Alert при spike > 2× среднего
5. Go API на VPS до 50k DAU — дешевле EC2

---

## 6. Порядок контроля и приёмки системы

### 6.1. Тестирование

| Уровень | Backend | Web | Flutter |
|---------|---------|-----|---------|
| Unit | `go test ./...` | — | `flutter test` |
| Integration | webhook, stream access | API smoke | `integration_test/` |
| E2E | — | Playwright | Patrol |
| Load | k6 100+ RPS | — | — |
| Security | pen-test | — | — |

### 6.2. Smoke path (обязательный)

```
register → verify email → login → browse → search →
watch trailer → buy (MBank) → watch HLS →
rate → comment → add favorite → logout
```

Повторить на: **Chrome, Safari** (web, с нуля). **iOS, Android** — mobile `niet_media/` (стадия 11). **TV** — после стадии 14.

### 6.3. Критерии приёмки

#### Launch (стадии 0–3 + 2 + 5 + 1)

- [ ] HTTPS на всех доменах
- [ ] Реальные платежи MBank
- [ ] HLS prod pipeline
- [ ] Email OTP
- [ ] Sentry everywhere
- [ ] Privacy + Terms
- [ ] Нет mock в prod API и клиентах
- [ ] **Новый** web-клиент: smoke path (Chrome + Safari)
- [ ] Mobile `niet_media/`: smoke path (iOS + Android) — стадия 11

#### Full PROD (стадии 0–13)

- [ ] Паритет с Этномедией по фичам (§4.2)
- [ ] 3 языка UI
- [ ] SVOD + операторы
- [ ] Apps в stores
- [ ] k6 load test passed
- [ ] 100k architecture ready

### 6.4. Риски реализации

| Риск | Вероятность | Влияние | Митигация |
|------|-------------|---------|-----------|
| MBank onboarding | Средняя | Критическое | Начать в Стадии 0 |
| CDN egress cost | Высокая | Высокое | CloudFront cache, мониторинг |
| App Store reject | Средняя | Среднее | Privacy URL, TestFlight до production |
| Операторы B2B2C долго | Высокая | Среднее | Launch с MBank, операторы в Стадии 9 |
| Scope creep | Высокая | Высокое | Строгие стадии + критерии |
| Transcode bottleneck | Средняя | Высокое | MediaConvert + queue |
| Задержка прав на контент | Высокая | Критическое | Параллельно договориться с правообладателями |
| Render cold start | Средняя | Среднее | Paid plan / VPS |

### 6.5. Вне scope ТЗ

- Лицензирование и загрузка каталога (контент-опс)
- Маркетинг и UA
- Зарплаты команды
- DRM Widevine/FairPlay (до требования правообладателей)
- Live streaming / TV channels
- Собственная рекламная сеть (AVOD phase 2)
- Tizen/webOS (Стадия 14, опционально)

---

## 7. Подготовка объекта автоматизации к вводу системы в действие

См. **Приложение F** — операционный чеклист. Дополнительно:

- Домен и SSL настроены до go-live
- Договор с MBank инициирован на Стадии 0
- Privacy Policy и Terms опубликованы до приёма платежей
- Rollback plan (Docker image tag) задокументирован

---

## 8. Требования к документированию

| Артефакт | Расположение | Обновление |
|----------|--------------|------------|
| ТЗ (этот документ) | `MDDocs/TZ-TECH.md` | При изменении scope |
| ТЗ для инвесторов | `MDDocs/TZ-INVESTORS.md` | При изменении бизнес-модели |
| API public + admin | `niet_media_backend/docs/DOCUMENTATION.md` | При каждом новом endpoint |
| Swagger Admin | `/api/v1/admin/docs` | Автогенерация из OpenAPI |
| README компонентов | `niet_media_backend/README.md`, `niet_media_web/`, `niet_media/` | При смене env / build |
| Миграции БД | `niet_media_backend/db/migrations/` | Версионирование, описание в PR |

---

## 9. Источники разработки

| Источник | Путь |
|----------|------|
| Исходный код | монорепозиторий `niet_media_*` |
| [etnomedia-backend.md](./etnomedia-backend.md) | Референс конкурента |
| [backend-comparison.md](./backend-comparison.md) | Сравнение backend |
| [frontend-comparison.md](./frontend-comparison.md) | Сравнение клиентов |
| [niet-media-backend.md](./niet-media-backend.md) | Разбор текущего backend |
| ГОСТ 34.602-89 | Структура ТЗ |

---

## Приложение F — Операционный чеклист запуска

### Стадия 0 — Инфраструктура

**Аккаунты и доступы**
- [ ] Домен `nietmedia.kg` — DNS у Cloudflare
- [ ] Render.com paid plan или VPS
- [ ] Vercel — проект `niet_media_web`
- [ ] Backblaze B2 bucket `NietMedia`
- [ ] CloudFront distribution → B2
- [ ] Managed PostgreSQL + Redis

**Backend**
- [ ] Все `NIETMEDIA_*` secrets в Render (не в git)
- [ ] `NIETMEDIA_DB__SSL_MODE=require`
- [ ] JWT secrets 32+ символов
- [ ] `render.yaml` применён: `niet-media-api`, `niet-media-admin`
- [ ] Миграции при старте контейнера
- [ ] `GET https://api.<domain>/health` → `{"status":"ok"}`
- [ ] Admin API только VPN / IP allowlist

**Web**
- [ ] Vercel env: `NEXT_PUBLIC_API_BASE_URL`, `NEXT_PUBLIC_MEDIA_CDN_BASE_URL`
- [ ] `https://nietmedia.kg` открывается, каталог грузится
- [ ] HTTPS redirect

**CDN / Media**
- [ ] CloudFront signed cookies (key pair в env)
- [ ] Постеры через CDN URL
- [ ] CORS на bucket для admin upload

**CI**
- [ ] GitHub Actions: `go test` (backend)
- [ ] GitHub Actions: `next build` (web)
- [ ] GitHub Actions: `flutter test` (mobile)

### Стадия 1 — Безопасность

- [ ] CORS whitelist
- [ ] Admin register отключён в prod
- [ ] Sentry (backend, web, flutter)
- [ ] Web: `error.tsx`, `not-found.tsx`, mobile nav
- [ ] Rate limiting под нагрузкой
- [ ] DB backup + restore протестирован
- [ ] Privacy Policy + Terms

### Стадия 2 — Платежи MBank

- [ ] Договор / API-ключи MBank
- [ ] `PaymentProvider` в backend
- [ ] `POST /payments/webhook` + verify signature
- [ ] `payment_url` в response initiate
- [ ] Web: redirect MBank (без mock)
- [ ] Flutter: `url_launcher` на payment_url (`niet_media/`)
- [ ] Staging: тестовая оплата → `paid` → stream
- [ ] Prod: тестовая оплата 10 KGS

### Стадия 3 — Медиа-пайплайн

- [ ] HLS transcode pipeline (не dev FFmpeg)
- [ ] Multi-audio (ky, ru, en)
- [ ] Demo seed отключён в prod (`000002_seed_demo` только dev)
- [ ] `GET /admin/films`

### Стадия 11 — Mobile stores (`niet_media/`)

- [ ] Bundle ID `kg.nietmedia.app`
- [ ] Android release keystore
- [ ] iOS App Store Connect + provisioning
- [ ] Release: `USE_MOCK=false`, prod API URL
- [ ] Иконки и splash
- [ ] TestFlight + Play Internal Testing

### Стадия 14 — TV (с нуля)

- [ ] Отдельный TV-проект (не прототип `lib/presentation/tv/`)
- [ ] Публикация в store TV-платформы (Samsung / LG / Google TV)

### Go-Live (минимум: стадии 0–3 + 2 + 5 + 1)

- [ ] Чеклисты стадий launch закрыты
- [ ] Smoke: register → browse → buy → watch (web — Chrome + Safari)
- [ ] Smoke mobile — TestFlight / Internal Testing (`niet_media/`)
- [ ] Алерт на `/health` down
- [ ] Rollback plan: Docker image tag записан
- [ ] Support email / Telegram
- [ ] Privacy Policy + Terms опубликованы

### После запуска

- [ ] Мониторинг Sentry
- [ ] CDN bandwidth / cost tracking
- [ ] Сбор feedback
- [ ] Hotfix pipeline: PR → CI → deploy


*Техническое задание на АС NietMedia. ГОСТ 34.602-89. Аудит кодовой базы, июнь 2026.*
