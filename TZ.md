# NietMedia — документация PROD

> Единая точка входа в техническое задание и продуктовые материалы.  
> **Сроки в документах не задаются** — только стадии, зависимости и критерии готовности.

---

## Какой документ читать

| Аудитория | Документ | Содержание |
|-----------|----------|------------|
| **Разработчики, DevOps, QA** | [TZ-TECH.md](./TZ-TECH.md) | Полное ТЗ по структуре [ГОСТ 34.602-89](https://allgosts.ru/35/080/gost_34.602-89): API, БД, стадии, приёмка, чеклист |
| **Инвесторы, партнёры, продукт** | [TZ-INVESTORS.md](./TZ-INVESTORS.md) | Продукт, рынок, бизнес-модель, план, риски — без технического жаргона |
| **Бюджет партнёрства** | [BUDGET-PARTNERSHIP.md](./BUDGET-PARTNERSHIP.md) | Смета для студии: домены, Figma, Apple/Google, infra, SaaS |
| **Анализ конкурентов** | [etnomedia-backend.md](./etnomedia-backend.md), [backend-comparison.md](./backend-comparison.md), [frontend-comparison.md](./frontend-comparison.md) | OSINT и сравнение с Этномедией / AZO |
| **Презентация** | [presentation-comparison-plan.md](./presentation-comparison-plan.md) | Слайды и narrative для питча |

---

## Правила оформления ТЗ (кратко)

Документ **TZ-TECH** следует [ГОСТ 34.602-89](https://allgosts.ru/35/080/gost_34.602-89):

1. **Общие сведения** — наименование АС, основание, состав репозитория  
2. **Назначение и цели** — зачем система, измеримые цели  
3. **Характеристика объектов автоматизации** — as-is, участники, блокеры  
4. **Требования к системе** — функции (F-xx, A-xx), NF-xx, безопасность  
5. **Состав работ** — 14 стадий разработки  
6. **Контроль и приёмка** — тесты, smoke path, критерии launch / full PROD  
7. **Подготовка к вводу** — чеклист go-live (приложение F)  
8. **Документирование** — API docs, Swagger, миграции  
9. **Источники** — код, анализ конкурентов, ГОСТ  

**Приложения TZ-TECH:** модель данных, API, архитектура, клиенты, FinOps, операционный чеклист.

---

## Текущий статус проекта (кратко)

| Готово | Не готово |
|--------|-----------|
| Backend API (частично), **mobile Flutter MVP** (`niet_media/`) | **Web и TV — с нуля** |
| Auth, каталог, HLS player, profile в mobile | MBank prod, OTP, stores, prod web |
| CI backend | CI web, Flutter release, bundle ID |

Подробно: раздел 3 в [TZ-TECH.md](./TZ-TECH.md).

---

## Стадии (навигация)

```
0 Инфра → 1 Security → 2 MBank → 3 Transcode → 4 Content model
    → 5 Auth/OTP → 6 i18n → 7 Social → 8 Discovery
    → 9 Monetization → 10 News → 11 Stores → 12 Analytics → 13 Highload
```

Детали и критерии каждой стадии — [TZ-TECH.md §5](./TZ-TECH.md#5-состав-и-содержание-работ-по-созданию-системы).

---

*Обновлено: 23 июня 2026*
