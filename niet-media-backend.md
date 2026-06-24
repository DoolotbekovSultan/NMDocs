# Backend NietMedia — технический разбор

> Документ составлен на основе **исходного кода** репозитория `niet_media_backend` и клиентских приложений монорепозитория.  
> Дата исследования: **11 июня 2026**  
> Путь в репозитории: [`niet_media_backend/`](../niet_media_backend/)  
> Продакшен (деплой): `https://niet-media-backend.onrender.com`  
> Локально: `http://localhost:8080` (public), `http://localhost:8081` (admin)

---

## Содержание

1. [Краткое резюме](#краткое-резюме)
2. [Монорепозиторий](#монорепозиторий)
3. [Архитектура](#архитектура)
4. [Технологический стек](#технологический-стек)
5. [REST API](#rest-api)
6. [Модели данных](#модели-данных)
7. [Аутентификация и безопасность](#аутентификация-и-безопасность)
8. [Медиа и стриминг](#медиа-и-стриминг)
9. [Монетизация](#монетизация)
10. [Конфигурация и деплой](#конфигурация-и-деплой)
11. [Сравнение с AZO и Etnomedia](#сравнение-с-azo-и-etnomedia)
12. [Источники](#источники)

---

## Краткое резюме

**NietMedia** — демо/продуктовый бэкенд для кыргызского онлайн-кинотеатра. Написан на **Go** как **modular monolith** с двумя HTTP-серверами: публичный API и admin API.

| Слой | Технология | Уверенность |
|------|------------|-------------|
| Публичный API | **Go 1.24 + Echo v4** (:8080) | 100% (исходники) |
| Admin API | **Go + Echo v4** (:8081) | 100% |
| База данных | **PostgreSQL 15** | 100% |
| Кэш / блэклист JWT | **Redis 7** | 100% |
| Медиа-хранилище | **AWS S3** (совместимо с MinIO / Backblaze B2) | 100% |
| HLS CDN | **CloudFront Signed Cookies** | 100% |
| Платежи | **Mock** (симуляция без банка) | 100% |
| Деплой | **Docker** + **Render.com** | 100% |

Полная внутренняя документация API уже есть в [`niet_media_backend/docs/DOCUMENTATION.md`](../niet_media_backend/docs/DOCUMENTATION.md) (~1200 строк). Этот файл — обзор для сравнения с AZO/Etnomedia и навигации по монорепо.

---

## Монорепозиторий

```
niet_media/
├── niet_media_backend/   ← Go API (частично готов)
├── niet_media/           ← Flutter mobile MVP (доработка до PROD)
├── niet_media_web/       ← референс; prod web — с нуля
└── MDDocs/               ← ТЗ, бюджет, разборы конкурентов
```

### Клиенты (целевое состояние)

| Клиент | Стек | Статус |
|--------|------|--------|
| Mobile | Flutter (`niet_media/`) | ⚠️ MVP, доработка |
| Web | Next.js 15 | ❌ С нуля |
| TV | TBD (отдельный проект) | ❌ С нуля |

Все клиенты обращаются к API с префиксом **`/api/v1`**.

### CDN медиа (клиенты)

Публичный bucket для постеров/трейлеров (относительные S3-ключи с API):

```
https://s3.ca-east-006.backblazeb2.com/NietMedia
```

Настраивается через `NEXT_PUBLIC_MEDIA_CDN_BASE_URL` (web) или `MEDIA_CDN_BASE_URL` (Flutter).

---

## Архитектура

```
┌─────────────────────────────────────────────────────────────────────┐
│  Клиенты: Next.js  │  Flutter  │  React Native TV                     │
└────────────────────────────┬────────────────────────────────────────┘
                             │  HTTPS  /api/v1
                             ▼
              ┌──────────────────────────────┐
              │  Render.com (prod)           │
              │  localhost:8080 / :8081      │
              └──────────────┬───────────────┘
                             │
        ┌────────────────────┴────────────────────┐
        ▼                                         ▼
┌───────────────────┐                   ┌───────────────────┐
│  Public API :8080 │                   │  Admin API :8081  │
│  cmd/api/main.go  │                   │  cmd/admin/main.go│
└─────────┬─────────┘                   └─────────┬─────────┘
          │                                         │
          └──────────────────┬──────────────────────┘
                             ▼
┌────────────────────────────────────────────────────────────────────┐
│  Handler → Service → Repository (interface-driven)                  │
│  internal/handler/public/   internal/handler/admin/                 │
│  internal/service/          internal/repository/                    │
└────────────────────────────┬───────────────────────────────────────┘
                             │
     ┌───────────────────────┼───────────────────────┐
     ▼                       ▼                       ▼
┌─────────────┐      ┌─────────────┐      ┌─────────────────────┐
│ PostgreSQL  │      │ Redis       │      │ S3 + CloudFront     │
│ users       │      │ trailer     │      │ posters, videos,    │
│ films       │      │ cache       │      │ HLS segments        │
│ purchases   │      │ JWT blacklist│     │ presigned URLs      │
│ genres      │      │             │      │                     │
│ audio_tracks│      │             │      │                     │
└─────────────┘      └─────────────┘      └─────────────────────┘
```

### Ключевые решения

- **Modular Monolith** — слои через интерфейсы в `internal/domain/domain.go`, готов к распилу на микросервисы.
- **Два процесса** — публичный и admin API изолированы (разные порты, admin требует `role=admin`).
- **Cursor pagination** — каталог фильмов по `id`, без OFFSET.
- **Sentinel errors** — доменные ошибки в `internal/domain/errors.go`, маппинг в HTTP в хендлерах.

---

## Технологический стек

| Компонент | Библиотека / версия |
|-----------|---------------------|
| Язык | Go 1.24+ |
| HTTP | Echo v4 (`github.com/labstack/echo/v4`) |
| БД | PostgreSQL 15 (`github.com/lib/pq`) |
| Кэш | Redis 7 (`github.com/redis/go-redis/v9`) |
| S3 | AWS SDK v2 (`service/s3`) |
| CloudFront | Signed Cookies (`feature/cloudfront/sign`) |
| JWT | `github.com/golang-jwt/jwt/v5` |
| Валидация | `go-playground/validator/v10` |
| Конфиг | Viper + godotenv (`NIETMEDIA_*`) |
| Миграции | SQL-файлы `db/migrations/` (golang-migrate style) |
| Тесты | `testify` — unit-тесты сервисного слоя |
| Контейнеры | Docker multi-stage, docker-compose |

### Entrypoints

| Бинарник | Файл | Порт |
|----------|------|------|
| Public API | `cmd/api/main.go` | 8080 |
| Admin API | `cmd/admin/main.go` | 8081 |
| Migrate | `cmd/migrate/main.go` | — |
| Transcode (dev-only) | `cmd/transcode/main.go` | — |

---

## REST API

### Базовые параметры

| Параметр | Значение |
|----------|----------|
| Base URL (prod) | `https://niet-media-backend.onrender.com` |
| Base URL (local) | `http://localhost:8080` |
| Префикс | `/api/v1` |
| Формат | `application/json` |
| Ошибки | `{ "error": "описание" }` |
| Health | `GET /health` → `{ "status": "ok" }` |

### Публичный API (`:8080`)

#### Без авторизации

| Метод | Путь | Описание |
|-------|------|----------|
| `GET` | `/api/v1/genres` | Список жанров |
| `POST` | `/api/v1/auth/register` | Регистрация |
| `POST` | `/api/v1/auth/login` | Вход |
| `POST` | `/api/v1/auth/refresh` | Ротация refresh-токена |
| `POST` | `/api/v1/auth/logout` | Logout (blacklist) |
| `GET` | `/api/v1/films` | Каталог (`cursor`, `limit`, `genre_id`, `home`) |
| `GET` | `/api/v1/films/search` | Поиск (`q`) |
| `GET` | `/api/v1/films/:id` | Карточка фильма |
| `GET` | `/api/v1/films/:id/stream/trailer` | Presigned URL трейлера |
| `GET` | `/api/v1/films/:id/audio` | Аудиодорожки |

#### С JWT (`Authorization: Bearer`)

| Метод | Путь | Описание |
|-------|------|----------|
| `GET` | `/api/v1/users/me` | Профиль |
| `PATCH` | `/api/v1/users/me` | Обновление имени / аватара |
| `GET` | `/api/v1/users/me/purchases` | Покупки (только `paid`) |
| `GET` | `/api/v1/films/:id/stream/video` | Presigned URL видео (3 мин) |
| `GET` | `/api/v1/films/:id/stream/hls` | HLS manifest + CloudFront cookies |
| `POST` | `/api/v1/payments/initiate` | Начать покупку |
| `GET` | `/api/v1/payments/:id/status` | Статус (mock auto-confirm) |

### Admin API (`:8081`)

- **Swagger UI:** `GET /api/v1/admin/docs` (без JWT для HTML)
- CRUD фильмов, загрузка в S3, аудиодорожки, управление пользователями
- Требует JWT с `role = admin`

Основные маршруты:

| Метод | Путь |
|-------|------|
| `POST` | `/api/v1/admin/films` |
| `PATCH` | `/api/v1/admin/films/:id` |
| `DELETE` | `/api/v1/admin/films/:id` |
| `POST` | `/api/v1/admin/films/:id/upload/poster?type=vertical\|horizontal` |
| `POST` | `/api/v1/admin/films/:id/upload/trailer` |
| `POST` | `/api/v1/admin/films/:id/upload/video` |
| `POST` | `/api/v1/admin/films/:id/audio` |
| `GET` | `/api/v1/admin/users` |
| `PATCH` | `/api/v1/admin/users/:id/role` |

### Пагинация каталога

```
GET /api/v1/films?cursor=42&limit=20&genre_id=1
```

Ответ:

```json
{
  "films": [ ... ],
  "next_cursor": 62,
  "total": 150
}
```

Home feed:

```
GET /api/v1/films?home=true&limit=100
```

```json
{
  "new_releases": [ ... ],
  "all_films": [ ... ],
  "next_cursor": 62,
  "total": 150
}
```

---

## Модели данных

### Film

```json
{
  "id": 1,
  "title": "Курманжан Датка",
  "description": "Историческая драма...",
  "year": 2014,
  "genre_id": { "Int64": 1, "Valid": true },
  "duration_sec": 8100,
  "price": 0.00,
  "is_free": true,
  "director": "Режиссёр",
  "poster_url": "posters/1_vertical.jpg",
  "vertical_poster_url": "posters/1_vertical.jpg",
  "horizontal_poster_url": "posters/1_horizontal.jpg",
  "trailer_url": "trailers/1/trailer.mp4",
  "video_url": "videos/1/video.mp4",
  "hls_manifest_url": "https://cdn.../films/1/master.m3u8",
  "created_at": "2025-01-01T00:00:00Z"
}
```

### User

```json
{
  "id": 1,
  "name": "Айдар Бекенов",
  "email": "aidar@example.com",
  "avatar_url": "avatars/1/avatar.jpg",
  "role": "user",
  "created_at": "2025-01-15T10:00:00Z"
}
```

Роли: `user`, `admin`.

### Purchase

```json
{
  "id": 5,
  "user_id": 1,
  "film_id": 2,
  "amount": 150.00,
  "currency": "KGS",
  "status": "paid",
  "created_at": "2025-01-20T14:30:00Z"
}
```

Статусы: `pending`, `paid`, `failed`. Уникальность `(user_id, film_id)`.

### AudioTrack

```json
{
  "id": 1,
  "film_id": 1,
  "language_code": "ky",
  "title": "Кыргызча",
  "s3_key": "films/1/audio_ky/track.m4a",
  "created_at": "2025-01-01T00:00:00Z"
}
```

### Genre (предустановленные)

Драма, Комедия, Боевик, Триллер, Документальный, Романтика, Анимация.

### Схема БД (таблицы)

| Таблица | Назначение |
|---------|------------|
| `users` | Пользователи, bcrypt-пароли |
| `genres` | Жанры |
| `films` | Каталог |
| `purchases` | Покупки |
| `film_audio_tracks` | Мультиязычные дорожки (migration 003) |

Миграции: `000001_init_schema`, `000002_seed_demo` (4 демо-фильма), `000003_hls_support`, `000004_add_director_and_posters`.

---

## Аутентификация и безопасность

| Механизм | Детали |
|----------|--------|
| Пароли | bcrypt, cost **12** |
| Access token | HS256, **30 мин**, секрет `NIETMEDIA_JWT__ACCESS_SECRET` |
| Refresh token | HS256, **7 дней**, отдельный секрет |
| Logout / refresh | Старый refresh → Redis blacklist до истечения TTL |
| Admin | Middleware `RequireAdmin` → `403` без роли `admin` |
| Rate limit | Middleware на public API |
| CORS | Настроен в `internal/middleware` |

JWT payload:

```json
{
  "uid": 1,
  "role": "user",
  "type": "access",
  "iat": 1700000000,
  "exp": 1700001800
}
```

---

## Медиа и стриминг

### S3-ключи

| Тип | Путь в bucket |
|-----|---------------|
| Постер vertical | `posters/{id}_vertical.jpg` |
| Постер horizontal | `posters/{id}_horizontal.jpg` |
| Трейлер | `trailers/{id}/trailer.mp4` |
| Видео | `videos/{id}/video.mp4` |
| HLS master | `films/{id}/master.m3u8` |
| HLS 720p/1080p | `films/{id}/720p/`, `films/{id}/1080p/` |
| Аудио | `films/{id}/audio_{lang}/` |

### Доступ к контенту

| Тип | Механизм | TTL |
|-----|----------|-----|
| Трейлер | S3 Presigned URL | 1 ч (кэш Redis) |
| MP4 видео | S3 Presigned URL | 3 мин |
| HLS | CloudFront Signed Cookies + manifest URL | 1 ч |

HLS-ответ:

```json
{
  "manifest_url": "https://cdn.../films/1/master.m3u8",
  "expires_in_seconds": 3600,
  "cookies": {
    "CloudFront-Policy": "...",
    "CloudFront-Signature": "...",
    "CloudFront-Key-Pair-Id": "..."
  }
}
```

### Локальный транскодер (dev-only)

`cmd/transcode/main.go` — FFmpeg → 720p/1080p HLS в S3. **Не для продакшена** (в проде — MediaConvert или воркеры).

---

## Монетизация

| Модель | Реализация |
|--------|------------|
| Бесплатно | `is_free: true` — стрим без покупки |
| TVOD (аренда) | `price` в KGS, mock-платёж |
| Подписка | Не реализована |

### Mock payment flow

1. `POST /payments/initiate` → `status: pending`
2. `GET /payments/:id/status` → автоматически `paid`
3. `GET /films/:id/stream/video` → проверка `purchase.status == paid`

Ошибка без покупки: **402 Payment Required**.

---

## Конфигурация и деплой

### Запуск локально

```bash
cd niet_media_backend
cp .env.example .env
docker-compose up -d --build
go run ./cmd/migrate/main.go up
```

Или без Docker:

```bash
go run cmd/api/main.go    # :8080
go run cmd/admin/main.go  # :8081
```

### Переменные окружения (префикс `NIETMEDIA_`)

| Переменная | Назначение |
|------------|------------|
| `NIETMEDIA_DB__PASSWORD` | PostgreSQL |
| `NIETMEDIA_JWT__ACCESS_SECRET` | JWT access |
| `NIETMEDIA_JWT__REFRESH_SECRET` | JWT refresh |
| `NIETMEDIA_AWS__BUCKET` | S3 bucket |
| `NIETMEDIA_AWS__ENDPOINT` | MinIO/B2 (опционально) |
| `NIETMEDIA_AWS__CLOUDFRONT_*` | HLS signed cookies |

### docker-compose сервисы

| Сервис | Порт |
|--------|------|
| `postgres` | 5432 |
| `redis` | 6379 |
| `public-api` | 8080 |
| `admin-api` | 8081 |

### Продакшен

- **Render.com:** `niet-media-backend.onrender.com`
- Клиенты web/TV по умолчанию указывают на этот URL
- Медиа: **Backblaze B2** (`s3.ca-east-006.backblazeb2.com/NietMedia`)

---

## Сравнение с AZO и Etnomedia

| Параметр | NietMedia | AZO | Etnomedia |
|----------|-----------|-----|-----------|
| Источник | **Свой код** | Reverse engineering | Reverse engineering |
| Язык API | **Go** | Node.js Express | Node.js + Prisma |
| БД | **PostgreSQL** | Неизвестно | MySQL |
| Кэш | **Redis** | — | — |
| Видео CDN | **S3 + CloudFront HLS** | Bunny Stream | CDNvideo |
| OTT-платформа | Собственная | Platform24 white-label | Собственная + Django Admin |
| Auth | **JWT access+refresh** | Google Sign-In | apikey + user session |
| Платежи | **Mock** | PaySelection + Apple IAP | B2B2C операторы + PVOD |
| Пагинация | **Cursor** | `page/pageSize` | `currentPage/totalPage` |
| JSON | snake_case | snake_case | camelCase |
| Веб-клиент | Next.js | React + Vite | Next.js |
| Мобильное | Flutter | Flutter (Prosoft) | Native |
| Admin | Отдельный :8081 + Swagger | Не найден публично | Django Admin |
| Мультиязычное аудио | **Да** (HLS tracks) | Не подтверждено | Не подтверждено |
| Сериалы | Нет (только films) | MOVIE/SERIAL/MINISERIAL | movie/series |

### Что есть у NietMedia, чего нет у конкурентов (в открытом виде)

- Явная **HLS-адаптивность** (720p/1080p) с раздельными аудиодорожками (`ky`, `ru`, `en`)
- **CloudFront Signed Cookies** для защиты сегментов
- **Refresh token rotation** + Redis blacklist
- **Отдельный admin-сервис** со Swagger
- Полная **документация в репозитории**

### Что есть у конкурентов, чего нет в NietMedia v1

- Реальные платежи (PaySelection, Apple IAP, операторы)
- Сериалы / мини-сериалы / эпизоды
- Социальные функции (рейтинги, комментарии — у AZO)
- Масштаб каталога (73–900+ тайтлов vs демо-seed)
- Smart TV интеграции операторов (MegaTV, Beeline)

---

## Источники

### Первичные (исходный код)

- [`niet_media_backend/README.md`](../niet_media_backend/README.md)
- [`niet_media_backend/docs/DOCUMENTATION.md`](../niet_media_backend/docs/DOCUMENTATION.md)
- [`niet_media_backend/internal/handler/public/handler.go`](../niet_media_backend/internal/handler/public/handler.go) — маршруты public API
- [`niet_media_backend/internal/domain/models.go`](../niet_media_backend/internal/domain/models.go) — модели
- [`niet_media_backend/db/migrations/`](../niet_media_backend/db/migrations/) — схема БД
- [`niet_media_web/src/lib/config.ts`](../niet_media_web/src/lib/config.ts) — URL prod API
- [`niet_media/lib/core/config.dart`](../niet_media/lib/core/config.dart) — Flutter config

### Смежные документы

- [AZO backend](./azo-backend.md)
- [Etnomedia backend](./etnomedia-backend.md)

---

*Документ подготовлен для внутреннего использования при разработке платформы NietMedia.*
