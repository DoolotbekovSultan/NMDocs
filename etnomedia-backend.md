# Backend Etnomedia — технический разбор

> Документ составлен на основе публичного анализа API, инфраструктуры и косвенных источников (резюме разработчиков, urlscan.io, w3techs).  
> Дата исследования: **11 июня 2026**  
> Сайт: [https://etnomedia.tv/](https://etnomedia.tv/)  
> API: [https://api.etnomedia.ru](https://api.etnomedia.ru)

---

## Содержание

1. [Краткое резюме](#краткое-резюме)
2. [Архитектура](#архитектура)
3. [Технологический стек](#технологический-стек)
4. [Домены и инфраструктура](#домены-и-инфраструктура)
5. [REST API](#rest-api)
6. [Модели данных](#модели-данных)
7. [Аутентификация](#аутентификация)
8. [Медиа и CDN](#медиа-и-cdn)
9. [Монетизация](#монетизация)
10. [Смежные сервисы](#смежные-сервисы)
11. [Эволюция платформы](#эволюция-платформы)
12. [Источники и ограничения](#источники-и-ограничения)

---

## Краткое резюме

**Etnomedia** (ОсОО «Этномедиа Плюс», Бишкек) — крупнейший онлайн-кинотеатр кыргызских фильмов, сериалов и шоу. Каталог: **900+ тайтлов**.

Backend построен как **гибридная архитектура**:

| Слой | Технология | Уверенность |
|------|------------|-------------|
| Публичный REST API | **Node.js (TypeScript) + Prisma ORM** | Высокая |
| Админка / CMS | **Django Admin** | Подтверждено |
| База данных | **MySQL** | Средняя (резюме разработчика) |
| Деплой | **Docker** + **Cloudflare** | Высокая |
| Фронтенд (не backend) | **Next.js** | Подтверждено |

Официальной публичной документации API не существует. Все выводы — из reverse engineering публичных эндпоинтов.

---

## Архитектура

```
┌─────────────────────────────────────────────────────────────────┐
│                        Клиенты                                   │
│   Web (etnomedia.tv)  │  iOS  │  Android  │  Smart TV           │
└──────────────────────────────┬──────────────────────────────────┘
                               │
                               ▼
                    ┌─────────────────────┐
                    │     Cloudflare      │
                    │  (CDN, WAF, TLS)    │
                    └──────────┬──────────┘
                               │
              ┌────────────────┼────────────────┐
              ▼                ▼                ▼
    ┌─────────────────┐ ┌──────────────┐ ┌──────────────────┐
    │  etnomedia.tv   │ │api.etnomedia │ │ calendar.        │
    │  Next.js        │ │    .ru       │ │ etnomedia.tv     │
    │  (фронтенд)     │ │              │ │ (кинокалендарь)  │
    └────────┬────────┘ └──────┬───────┘ └──────────────────┘
             │                 │
             │    REST JSON    │
             └────────────────►│
                               │
              ┌────────────────┴────────────────┐
              ▼                                 ▼
    ┌─────────────────────┐           ┌─────────────────────┐
    │  Node.js API        │           │  Django             │
    │  (Prisma ORM?)      │           │  Admin + Static     │
    │                     │           │                     │
    │  /videos            │           │  /admin/            │
    │  /genres            │           │  /static/           │
    │  /search            │           │                     │
    │  /me                │           │                     │
    │  /payments          │           │                     │
    └──────────┬──────────┘           └──────────┬──────────┘
               │                                   │
               └──────────────┬────────────────────┘
                              ▼
                    ┌─────────────────────┐
                    │       MySQL         │
                    └─────────────────────┘

    ┌─────────────────────────────────────────────────────────┐
    │  etnomedia-cache.cdnvideo.ru  —  видео, постеры, HLS  │
    │  Sentry                       —  мониторинг ошибок    │
    │  Yandex.Metrika               —  аналитика            │
    │  app.tezchat.live             —  виджет чата          │
    └─────────────────────────────────────────────────────────┘
```

---

## Технологический стек

### Подтверждёно напрямую

#### Django (админка)

- URL: `https://api.etnomedia.ru/admin/`
- Отображает стандартную **Django Admin** на русском: «Панель управления», «Войти»
- Статика Django: `https://api.etnomedia.ru/static/lottery` — промо-страница лотереи

#### Next.js (фронтенд, не backend)

- Заголовок ответа: `x-powered-by: Next.js`
- Источник: [w3techs.com/sites/info/etnomedia.tv](https://w3techs.com/sites/info/etnomedia.tv), [urlscan.io](https://urlscan.io/result/019cc59f-90c5-7744-9220-493eeaec1c87)

#### Cloudflare

- Все домены за Cloudflare (ASN AS13335)
- TLS-сертификаты: WE1 (Let's Encrypt via Cloudflare)

#### CDNvideo

- Домен: `etnomedia-cache.cdnvideo.ru`
- Сервер: nginx (CDNvideo LLC, RU)
- Хранение видео, постеров, превью

#### Sentry

- DSN: `o337600.ingest.us.sentry.io`
- SDK: `sentry.javascript.nextjs/8.3.0`

#### Yandex.Metrika

- ID счётчика: `69486871`

---

### Высокая вероятность: Node.js + Prisma (публичный API)

Признаки в JSON-ответах API:

**1. Поле `_count` — сигнатура Prisma ORM**

```json
// GET /videos/2201
"_count": {"seasons": 0, "comments": 9}

// GET /videos/21356/seasons
"_count": {"episodes": 12}
```

В Prisma это стандартный вывод `include: { _count: { select: { ... } } }`. Django REST Framework так не отдаёт данные по умолчанию.

**2. camelCase в JSON**

```json
{
  "bgImage": "...",
  "createdAt": "2026-06-03T14:07:02.761Z",
  "paidType": "PVOD",
  "ageRestrictions": 16,
  "ratingEtnomedia": "7.8",
  "allowedOnWeb": true
}
```

Типично для TypeScript/Node. Django по умолчанию использует `snake_case`.

**3. Кастомная пагинация (не DRF)**

```json
{
  "items": [...],
  "currentPage": 1,
  "totalPage": 38,
  "totalCount": 907
}
```

Django REST Framework по умолчанию: `{ count, next, previous, results }`.

**4. Разные обёртки ответов**

| Эндпоинт | Формат обёртки |
|----------|----------------|
| `GET /genres` | `[...]` (массив) |
| `GET /videos` | `{ items, currentPage, totalPage, totalCount }` |
| `GET /search` | `{ results: [...] }` |
| `GET /packages` | `{ items: [...] }` |

---

### Косвенные подтверждения (резюме разработчика)

[Резюме стажёра Etnomedia](https://bishkek.careerist.ru/resume/sattarov-abdulla-6359026.html) (январь — октябрь 2024):

- **Backend Python (Django, aiogram, docker, mysql)**
- Задачи: разработка сайта, Telegram-ботов, автоматизация процессов
- Образование: GeekTech, Backend Python

Это подтверждает Django + MySQL + Docker, но не объясняет Prisma-подписи в API — вероятна миграция API на Node или параллельные сервисы.

---

## Домены и инфраструктура

| Домен | Назначение | Регистратор / DNS |
|-------|------------|-------------------|
| `etnomedia.tv` | Основной сайт (Next.js) | Cloudflare |
| `etnomedia.kg` | Редирект на etnomedia.tv | — |
| `etnomedia.ru` | Домен API | Beget-RU + Cloudflare |
| `api.etnomedia.ru` | REST API + Django Admin | Cloudflare |
| `calendar.etnomedia.tv` | Кинокалендарь релизов 2026–2027 | Cloudflare |
| `etnomedia-cache.cdnvideo.ru` | CDN для медиафайлов | CDNvideo |

### WHOIS `etnomedia.ru`

```
domain:        ETNOMEDIA.RU
registrar:     BEGET-RU
created:       2023-11-08
nserver:       adrian.ns.cloudflare.com
               joel.ns.cloudflare.com
```

---

## REST API

### Базовые параметры

| Параметр | Значение |
|----------|----------|
| Base URL | `https://api.etnomedia.ru` |
| Формат | `application/json; charset=utf-8` |
| API-ключ (веб) | `web_weybg3w3ell` (передаётся как `?apikey=...`) |
| CORS | `Access-Control-Allow-Origin: https://etnomedia.tv` |
| Протокол | HTTP/3 (QUIC) через Cloudflare |

### Эндпоинты

#### Публичные (без авторизации пользователя)

| Метод | Путь | Описание | Пример ответа |
|-------|------|----------|---------------|
| `GET` | `/genres?apikey=` | Список жанров | `[{id, name, posters}]` |
| `GET` | `/videos?apikey=` | Каталог (пагинация) | `{items, currentPage, totalPage, totalCount}` |
| `GET` | `/videos/{id}?apikey=` | Карточка видео | Объект Video |
| `GET` | `/videos/watching?apikey=` | «Сейчас смотрят» | `{items: [...]}` |
| `GET` | `/videos/{id}/trailers?apikey=` | Трейлеры | `[]` или массив |
| `GET` | `/videos/{id}/seasons?apikey=` | Сезоны сериала | `{items, currentPage, totalPage, totalCount}` |
| `GET` | `/search?q=&apikey=` | Поиск | `{results: [...]}` |
| `GET` | `/search/history?apikey=` | Популярные поисковые запросы | `[{id, title, poster, count}]` |
| `GET` | `/packages?apikey=` | Пакеты подписок (операторы) | `{items: [...]}` |

#### Требуют авторизации пользователя (HTTP 401)

| Метод | Путь | Описание |
|-------|------|----------|
| `GET` | `/me?apikey=` | Профиль текущего пользователя |
| `GET` | `/me/favorites/{videoId}?apikey=` | Статус избранного для видео |
| `GET` | `/payments?apikey=` | Платежи пользователя |

#### Django (не REST API)

| Путь | Описание |
|------|----------|
| `/admin/` | Django Admin — панель управления контентом |
| `/admin/login/` | Страница входа в админку |
| `/static/lottery` | Статическая промо-страница лотереи |

### Пагинация

```
GET /videos?apikey=web_weybg3w3ell&limit=2&page=1
```

Ответ:

```json
{
  "items": [ ... ],
  "currentPage": 1,
  "totalPage": 38,
  "totalCount": 907
}
```

На момент исследования в каталоге **907 видео** на **38 страницах**.

### Коды ответов

| Код | Ситуация |
|-----|----------|
| `200` | Успех |
| `400` | Невалидный ID видео |
| `401` | Требуется авторизация (`/me`, `/payments`) |
| `404` | Несуществующий путь |

---

## Модели данных

### Video (фильм / сериал)

```json
{
  "id": 2201,
  "status": "published",
  "title": "С любовью в Америку",
  "type": "movie",
  "ageRestrictions": 12,
  "year": 2018,
  "ratingEtnomedia": "7.2",
  "ratingCount": 24,
  "shortDescription": "",
  "description": "...",
  "quote": "",
  "duration": 8149.02,
  "poster": "https://etnomedia-cache.cdnvideo.ru/...",
  "bgImage": "https://etnomedia-cache.cdnvideo.ru/...",
  "logo": null,
  "paidType": "AVOD",
  "featured": false,
  "views": 15475,
  "allowedOnWeb": true,
  "promo": null,
  "publishedAt": null,
  "releaseDate": null,
  "packages": [{"packageId": 1}, {"packageId": 3}],
  "badge": null,
  "trailer": null,
  "persons": {
    "actors": [
      {"id": 610, "name": "Айжан Ыргалиева", "image": "...", "role": null}
    ]
  },
  "genres": [{"isMain": false, "id": 1, "name": "Драма", "featured": false}],
  "tags": [{"title": "Драма"}, {"title": "мелодрама"}],
  "countries": [{"countryCode": "KG"}],
  "seasons": [],
  "_count": {"seasons": 0, "comments": 9}
}
```

**Поля `status`:** `published`, `soon`

**Поля `type`:** `movie`, `series`

### Season (сезон)

```json
{
  "id": 1055,
  "title": "Чоочун киши - 3 сезон",
  "videoId": 21356,
  "number": 3,
  "isFree": false,
  "createdAt": "2025-12-26T09:36:31.146Z",
  "_count": {"episodes": 12}
}
```

### Genre (жанр)

```json
{
  "id": 1,
  "name": "Драма",
  "posters": [
    "https://etnomedia-cache.cdnvideo.ru/etnomedia/test/videos/1986/21433/images/822542551.jpg"
  ]
}
```

### Package (пакет подписки)

```json
{
  "status": "published",
  "id": 1,
  "name": "Абонемент Beeline",
  "description": "С подключенной услугой Etnomedia",
  "image": null
}
```

Известные пакеты: Beeline, skynet, megaline, Lime, otv_stream (OTV), megatv_stream (MegaTV), aknet, iTV.KG.

### Badge (бейдж на карточке)

```json
{
  "id": 657,
  "videoId": 21429,
  "type": "new",
  "expiresAt": "2026-06-14T12:00:00.017Z",
  "craetedAt": "2026-06-07T12:00:00.018Z",
  "updatedAt": "2026-06-07T12:00:00.018Z",
  "customText": null,
  "color": "#ff0000",
  "text": "Новинка"
}
```

> Примечание: опечатка `craetedAt` (вместо `createdAt`) сохранена в продакшен-схеме.

### SearchResult (результат поиска)

```json
{
  "id": 21293,
  "title": "Чак түштө түшкөн чагылган",
  "label": "Чак туштo тушкoн чагылган",
  "type": "series",
  "typeLabel": "сериал",
  "poster": "...",
  "bgImage": "...",
  "year": 2014,
  "duration": 2694,
  "ageRestrictions": 12,
  "paidType": "SVOD",
  "status": "published",
  "genres": [{"name": "Драма"}],
  "countries": []
}
```

---

## Аутентификация

### API-ключ клиента

Все запросы с фронтенда содержат query-параметр:

```
?apikey=web_weybg3w3ell
```

Ключ встроен в Next.js-бандл (`_app-*.js`). Отдельные ключи, вероятно, используются для мобильных приложений (`kg.etnomedia` на Android, iOS).

### Пользовательская авторизация

Эндпоинты `/me/*` и `/payments` возвращают **401 Unauthorized** без сессии/токена.

Точный механизм (JWT, session cookie, Bearer) публично не задокументирован. Вероятные варианты:
- Cookie-based session после логина
- Bearer token в заголовке `Authorization`

Эндпоинты регистрации/логина (`/auth/*`, `/login`) в публичном API не обнаружены — возможно, обрабатываются через другой путь или только из мобильных клиентов.

---

## Медиа и CDN

### CDNvideo (`etnomedia-cache.cdnvideo.ru`)

Структура путей:

```
# Новый контент (2024+)
/etnomedia/test/videos/{год}/{videoId}/images/{filename}.jpg

# Старый контент (2020–2023)
/etnomedia/images/posters/2020/{timestamp}{hash}.jpg
/etnomedia/images/thumbs/2020/{timestamp}{hash}-4.jpg
/etnomedia/images/persons/{personId}.jpg

# Фильмы по slug
/etnomedia/movies/2024/mest/poster.jpg
/etnomedia/movies/2024/mest/thumb.jpg

# Сериалы по slug
/etnomedia/series/2024/chochun-kishi/poster.jpg
```

### Типы изображений

| Поле | Назначение |
|------|------------|
| `poster` | Постер (вертикальный) |
| `bgImage` | Фоновое изображение (горизонтальное) |
| `logo` | Логотип тайтла (PNG с прозрачностью) |
| `persons[].image` | Фото актёра |

---

## Монетизация

### Типы доступа (`paidType`)

| Значение | Описание |
|----------|----------|
| `AVOD` | Бесплатно (с рекламой) |
| `SVOD` | По подписке (абонемент) |
| `PVOD` | Платная аренда |
| `EPISODE` | Оплата за эпизод (сериалы) |

### Интеграции с операторами

Пакеты (`/packages`) указывают на B2B2C-модель через кыргызских провайдеров:

- **Beeline** — «Абонемент Beeline»
- **MegaTV** — `megatv_stream`
- **OTV** — `otv_stream`
- **iTV.KG**
- **skynet**, **megaline**, **Lime**, **aknet**

### Промо-механики

- Лотерея при покупке PVOD-контента (`/static/lottery`)
- Бейджи «Новинка» с датой истечения
- Статус `soon` с `releaseDate` для предстоящих релизов

---

## Смежные сервисы

| Сервис | URL | Назначение |
|--------|-----|------------|
| Tezchat | `app.tezchat.live` | Виджет онлайн-чата на сайте |
| Sentry | `o337600.ingest.us.sentry.io` | Мониторинг ошибок (frontend) |
| Yandex.Metrika | `mc.yandex.ru` | Веб-аналитика |
| Google Fonts | `fonts.googleapis.com` | Шрифты (Roboto Condensed) |
| Кинокалендарь | `calendar.etnomedia.tv` | Расписание премьер 2026–2027 |

### Мобильные приложения

| Платформа | Package / ID | Разработчик |
|-----------|--------------|-------------|
| Android | `kg.etnomedia` | Etnomedia |
| iOS | `id1549141080` | ETNOMEDIA PLYUS, OSOO |

Приложения используют тот же API (`api.etnomedia.ru`) с собственным `apikey`.

---

## Эволюция платформы

| Период | Событие | Стек |
|--------|---------|------|
| 2017 | Запуск YouTube-канала Этномедиа | — |
| 2020 | Запуск `etnomedia.kg` | Начальный веб-стек |
| 2020 | Старые пути медиа `/images/posters/2020/` | — |
| 2023-03 | Репозиторий [doskuulov/etnomedia-2.0](https://github.com/doskuulov/etnomedia-2.0) | Create React App (фронт) |
| 2023-11 | Регистрация домена `etnomedia.ru` | — |
| 2024 | Стажёр на Django + MySQL + Docker | Python backend |
| 2024–2025 | Новые пути `/test/videos/{год}/` | Миграция медиа-структуры |
| 2025–2026 | Запуск `etnomedia.tv` | Next.js фронтенд |
| 2026 | API с Prisma-подписями (`_count`, camelCase) | Вероятно Node.js API |
| 2026 | 907 тайтлов, интеграции MegaTV/Beeline | Текущее состояние |

---

## Источники и ограничения

### Источники

- Прямые HTTP-запросы к `api.etnomedia.ru` (июнь 2026)
- [urlscan.io — etnomedia.tv](https://urlscan.io/result/019cc59f-90c5-7744-9220-493eeaec1c87)
- [urlscan.io — api.etnomedia.ru](https://urlscan.io/domain/api.etnomedia.ru)
- [w3techs — etnomedia.tv](https://w3techs.com/sites/info/etnomedia.tv)
- [Резюме стажёра Etnomedia](https://bishkek.careerist.ru/resume/sattarov-abdulla-6359026.html)
- [Google Play — kg.etnomedia](https://play.google.com/store/apps/details?id=kg.etnomedia)
- [GitHub — doskuulov/etnomedia-2.0](https://github.com/doskuulov/etnomedia-2.0)

### Ограничения

1. **Нет официальной документации API** — эндпоинты стриминга, авторизации и оплаты частично скрыты
2. **Заголовки `X-Powered-By` скрыты** Cloudflare — фреймворк API не виден в HTTP-заголовках
3. **Гибридная архитектура** — Django Admin и Node API могут использовать разные кодовые базы
4. **Версии зависимостей неизвестны** — Django, Node, Prisma, MySQL версии не определены
5. **Эндпоинты эпизодов** — путь к списку эпизодов сезона публично не найден (возможно, только для авторизованных)
6. **Стриминг URL** — HLS/DASH-манифесты выдаются только авторизованным пользователям

### Что не удалось подтвердить

- Точный фреймворк Node.js (NestJS / Express / Fastify)
- Версия Django
- Использование Redis, Celery, RabbitMQ
- Схема базы данных (Prisma schema)
- Платёжные провайдеры (кроме B2B-интеграций с операторами)
- CI/CD pipeline

---

## Контакты компании

| Поле | Значение |
|------|----------|
| Юрлицо | ОсОО «Этномедиа Плюс» / ETNOMEDIA PLYUS, OSOO |
| Город | Бишкек, Кыргызстан |
| Email | etnomedia2020@gmail.com |
| Телефон | +996 551 409 060 |
| Сайт | https://etnomedia.tv |

---

*Документ подготовлен для внутреннего использования при разработке аналогичной платформы (niet_media).*
