# Сравнение frontend и mobile: NietMedia vs AZO vs Etnomedia

> Дата: **11 июня 2026**  
> Метод: публичные источники (w3techs, urlscan.io, AppBrain, Play/App Store, сайты разработчиков) + исходный код NietMedia  
> Связанные документы: [presentation-comparison-plan.md](./presentation-comparison-plan.md), [backend-comparison.md](./backend-comparison.md), [niet-media-backend.md](./niet-media-backend.md), [azo-backend.md](./azo-backend.md), [etnomedia-backend.md](./etnomedia-backend.md)

---

## Краткий ответ: нативно или нет?

| Платформа | Web | Мобилка (iOS/Android) | Smart TV / прочее |
|-----------|-----|------------------------|-------------------|
| **NietMedia** | Next.js 15 (не нативный web) | **Flutter** (кроссплатформа) | **React Native** (Android TV) |
| **AZO** | React + Vite SPA | **Flutter** (кроссплатформа) | Не подтверждено публично |
| **Etnomedia** | Next.js | **Скорее нативно** (отдельные Android + iOS) | Отдельные приложения под Tizen / webOS / Android TV |

**Вывод:** из трёх сервисов только **Etnomedia** по косвенным признакам ближе к **нативной** мобильной разработке (или как минимум не Flutter/React Native). **AZO** и **NietMedia mobile** — **Flutter**. Веб у всех трёх — **JavaScript SPA/SSR**, не «нативный» desktop.

---

## 1. NietMedia — подтверждено исходным кодом

| Клиент | Стек | Путь в монорепо | Уверенность |
|--------|------|-----------------|-------------|
| Web | Next.js 15, React 19, Tailwind, TanStack Query, hls.js | `niet_media_web/` | 100% |
| Mobile | Flutter (Dart 3.11+, BLoC, injectable, freezed) | `niet_media/` | 100% |
| Android TV | React Native 0.76, react-native-video | `niet_media_tv/` | 100% |

Это **гибридная клиентская архитектура**: один Go backend, три разных UI-стека под разные экраны.

---

## 2. AZO — Flutter mobile + React web

### Web (azo.kg)

| Сигнал | Источник |
|--------|----------|
| JavaScript SPA, **без Next.js** | [w3techs.com/sites/info/azo.kg](https://w3techs.com/sites/info/azo.kg) |
| Бандл `/assets/index-*.js`, React Router | Reverse engineering (см. [azo-backend.md](./azo-backend.md)) |
| Cloudflare на edge | w3techs, HTTP-заголовки |

**Стек:** React + Vite + React Router — классический SPA, не SSR.

### Mobile (com.prosoft.azo)

| Сигнал | Источник | Вывод |
|--------|----------|-------|
| Разработчик **Prosoft.kg** | [Google Play](https://play.google.com/store/apps/details?id=com.prosoft.azo) | — |
| На сайте Prosoft: «**Flutter**, Python, Django» | [prosoft.kg](https://prosoft.kg/) | Flutter в стандартном стеке студии |
| Co-founder Temirbek — «Mobile (**Flutter**)» | [LinkedIn](https://linkedin.com/in/temirbeknuradil), [GitHub @temirfe](https://github.com/temirfe) | — |
| APK **56.7 MB** | [AppBrain](https://www.appbrain.com/app/azo/com.prosoft.azo) | Типичный размер Flutter-приложения |
| AppBrain: библиотеки не детектированы | AppBrain | Нейтрально (часто не видит Flutter) |

**Уверенность: высокая (~85–90%)** — Flutter, не нативный Kotlin/Swift.

### Smart TV

- Backend AZO частично на **Platform24** ([platform24.tv](https://platform24.tv/) — white-label с apps «для всех устройств»).
- Отдельного публичного приложения «AZO для Samsung/LG» в открытых источниках **не найдено**.
- **Уверенность:** TV-клиент AZO **не подтверждён** (возможно только web + mobile).

---

## 3. Etnomedia — Next.js web, mobile скорее нативный

### Web (etnomedia.tv)

| Сигнал | Источник |
|--------|----------|
| **Next.js** | [w3techs.com/sites/info/etnomedia.tv](https://w3techs.com/sites/info/etnomedia.tv) |
| `x-powered-by: Next.js`, `/_next/static/...` | [urlscan.io](https://urlscan.io/result/019cc59f-90c5-7744-9220-493eeaec1c87) |
| API с web-ключом из `_app-*.js` → `api.etnomedia.ru` | urlscan |

**Next.js здесь — только фронтенд**, не backend (см. [backend-comparison.md](./backend-comparison.md)).

### Mobile (kg.etnomedia / iOS 1549141080)

| Сигнал | Значение | Интерпретация |
|--------|----------|---------------|
| Android APK **11.8 MB** | [AppBrain](https://www.appbrain.com/app/etnomedia/kg.etnomedia) | Слишком мало для типичного Flutter (движок ~10–15 MB + libapp.so) |
| iOS размер **66.1 MB** | [MWM / App Store metadata](https://mwm.ai/apps/etnomedia/1549141080) | Отдельная iOS-сборка |
| AppBrain: **нет** Flutter/RN библиотек | AppBrain | Нет признаков кроссплатформы |
| macOS + Apple Vision в App Store | App Store listing | Часто у нативных iOS-приложений с universal binary |
| `FOREGROUND_SERVICE_MEDIA_PLAYBACK` | AppBrain permissions | Типично для нативного Android video player |
| 500K+ установок, с Jan 2021 | Google Play | Зрелое отдельное mobile-приложение |
| Публичный repo `doskuulov/etnomedia-2.0` — **Create React App** | GitHub 2023 | Старый **web**-прототип, не текущая mobile |

**Что НЕ подтверждено:**

- Flutter — **нет** надёжных признаков (MWM/агрегаторы иногда ошибаются; AppBrain не видит `libflutter.so`).
- React Native — **нет** (маленький APK, нет типичных 15–25 MB+ с Hermes/bundle).
- Capacitor/Ionic WebView — **маловероятно** (UI в отзывах описывают как «нативное приложение», не web-wrapper).

**Наиболее вероятно:** **нативный Android (Kotlin/Java) + нативный iOS (Swift/Objective-C)** — отдельные кодовые базы под каждую платформу.

**Уверенность: умеренная (~60–70%)** без декомпиляции APK. Для 100% нужен анализ APK/IPA (`libflutter.so`, `libreactnativejni.so`, `classes.dex` vs `libapp.so`).

### Smart TV

| Платформа | Подтверждение |
|-----------|---------------|
| **Samsung Tizen** (Smart Hub) | [Beeline KG](https://beeline.kg/products/services/etnomedia.html), FAQ партнёров |
| **LG webOS** (Content Store) | FAQ установки Smart TV |
| **Android TV** / приставки | Beeline: «Smart TV на базе Android»; отдельный `.apk` для TV в FAQ партнёров |

TV-приложения Etnomedia — **отдельные клиенты** под каждую ОС телевизора (не тот же Flutter/RN бинарник, что mobile).

---

## 4. Сводная таблица: кроссплатформа vs натив

| Критерий | NietMedia | AZO | Etnomedia |
|----------|-----------|-----|-----------|
| **Один mobile codebase** | Да (Flutter) | Да (Flutter) | **Нет** (скорее 2 нативных) |
| **Web framework** | Next.js 15 | React + Vite | Next.js |
| **TV клиент** | React Native (Android TV) | ? | Tizen + webOS + Android TV |
| **Размер Android APK** | dev build | ~57 MB | **~12 MB** |
| **Разработчик mobile** | In-house | Prosoft.kg (Flutter-студия) | ETNOMEDIA PLYUS in-house |
| **Источник данных** | Git repo | OSINT + Play Store | OSINT + Play/App Store |

---

## 5. Почему размер APK важен

| Тип приложения | Типичный размер Android APK |
|----------------|----------------------------|
| Flutter release | ~25–60+ MB (libflutter.so + libapp.so) |
| React Native | ~20–50+ MB (Hermes + native modules) |
| Native Kotlin (streaming) | ~10–25 MB |
| **Etnomedia** | **11.8 MB** ← ближе к native |
| **AZO** | **56.7 MB** ← ближе к Flutter |

Это эвристика, не доказательство — но согласуется с другими сигналами.

---

## 6. Что часто путают (ChatGPT и аналоги)

| Ошибка | Реальность |
|--------|------------|
| «Etnomedia = Next.js backend» | Next.js только **сайт**; API — Node + Prisma |
| «Etnomedia mobile = Flutter» | Нет подтверждения; APK слишком мал |
| «AZO web = Next.js» | w3techs: обычный JS SPA, React + Vite |
| «Один стек на все платформы у всех» | Только AZO близок к «Flutter everywhere»; NietMedia — 3 стека; Etnomedia — много нативных клиентов |

---

## 7. Рекомендация для NietMedia (если сравниваете с конкурентами)

| Цель | Что делать |
|------|------------|
| Быстрее выйти на iOS + Android | **Flutter** — MVP в `niet_media/`, доработка до PROD |
| Максимум perf на mobile | Рассмотреть **натив** (как Etnomedia), но дороже в поддержке |
| Smart TV как у Etnomedia | **TV с нуля** (Tizen/webOS / отдельный Flutter TV) |
| Web SEO / SSR | **Next.js** — **web с нуля** |

Целевой стек: Next.js (web) + Flutter (mobile в `niet_media/`) + отдельный TV-клиент.

---

## 8. Источники

### NietMedia (код)
- `niet_media_web/package.json` — Next.js 15, React 19
- `niet_media/pubspec.yaml` — Flutter
- `niet_media_tv/package.json` — React Native 0.76

### AZO
- [w3techs — azo.kg](https://w3techs.com/sites/info/azo.kg)
- [Google Play — com.prosoft.azo](https://play.google.com/store/apps/details?id=com.prosoft.azo)
- [AppBrain — AZO](https://www.appbrain.com/app/azo/com.prosoft.azo)
- [prosoft.kg](https://prosoft.kg/)

### Etnomedia
- [w3techs — etnomedia.tv](https://w3techs.com/sites/info/etnomedia.tv)
- [urlscan — etnomedia.tv](https://urlscan.io/result/019cc59f-90c5-7744-9220-493eeaec1c87)
- [AppBrain — kg.etnomedia](https://www.appbrain.com/app/etnomedia/kg.etnomedia)
- [Google Play — kg.etnomedia](https://play.google.com/store/apps/details?id=kg.etnomedia)
- [App Store — id1549141080](https://apps.apple.com/app/id1549141080)
- [Beeline KG — Etnomedia Smart TV](https://beeline.kg/products/services/etnomedia.html)

---

## 9. Ограничения исследования

1. **APK не декомпилировался** — зеркала (APKPure и др.) вернули 403 из среды выполнения.
2. **AppBrain** не детектирует Flutter/RN у AZO и Etnomedia — это нормально для AOT-сборок.
3. **Platform24** может давать скрытые TV/mobile white-label компоненты AZO — без доступа к их контракту не видно.
4. Версии Next.js/React/Flutter у конкурентов **не известны** точно (только у NietMedia из package.json).

Для финального вердикта по Etnomedia mobile: скачать APK с устройства и проверить наличие `libflutter.so` / `libreactnativejni.so` / объём `classes.dex`.
