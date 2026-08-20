[English](README.md) | [中文](README.zh.md) | [日本語](README.ja.md) | [Français](README.fr.md) | [Español](README.es.md) | [العربية](README.ar.md) | [한국어](README.ko.md) | [Português](README.pt.md) | [Русский](README.ru.md) | [Deutsch](README.de.md)

<div align="center">

<img src=".banner.svg" width="100%" alt="banner">

</div>


# GitHub Stars Analysis

> **Анализ ведущих репозиториев GitHub на основе данных. Тренды звёзд, паттерны роста и факторы вирусного успеха проектов.**

[![CI](https://github.com/liangzhengtao/github-stars-analysis/actions/workflows/ci.yml/badge.svg)](https://github.com/liangzhengtao/github-stars-analysis/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Last Updated](https://img.shields.io/badge/Updated-August%202026-blue)]()

---

## Что это?

Полный аналитический обзор самых популярных репозиториев GitHub на основе данных. Мы отслеживаем тренды звёзд, выявляем паттерны роста и раскрываем, что делает проекты с открытым исходным кодом вирусными. Все данные получены из GitHub API и обновляются ежемесячно.

---

## Краткая статистика (август 2026)

| Показатель | Значение |
|------------|----------|
| Проанализировано репозиториев | 500+ |
| Отслежено звёзд всего | 11.8M+ |
| Категорий | 12 |
| Диапазон данных | 2020–2026 |
| Последнее обновление | 18 августа 2026 |

---

## Ключевые находки

### 1. Инструменты ИИ — крупнейший прорыв
Репозитории ИИ/МЛ выросли с 0 в топ-20 (2022) до **5 в топ-20** (2026). Ollama достигла 145K звёзд всего за 3 года.

### 2. Образовательный контент — лидер
Образовательные репозитории занимают **6 из 10** первых мест за всю историю. FreeCodeCamp лидирует с 415K звёзд.

### 3. TypeScript победил в языковой войне
TypeScript обогнал JavaScript в 2023 году и теперь имеет **2.85M звёзд** в 125 репозиториях.

### 4. «Переписать на Rust» — это реальность
Rust показывает **рост +55%** — самый высокий среди устоявшихся языков. Инструменты вроде ruff и uv подтверждают эту тенденцию.

---

## Аналитические документы

| Документ | Описание | Строк |
|----------|----------|-------|
| [Топ-50 репозиториев 2026](analysis/top-repos-2026.md) | 50 самых популярных репозиториев с подробным разбором | 200+ |
| [Тренды инструментов ИИ](analysis/ai-tools-trends.md) | Как инструменты ИИ взлетели и что дальше | 250+ |
| [Тренды языков](analysis/language-trends.md) | Популярность языков программирования по количеству звёзд | 230+ |
| [Анализ по категориям](analysis/category-breakdown.md) | Звёзды по категориям репозиториев | 250+ |
| [Паттерны роста](analysis/growth-patterns.md) | 7 паттернов, делающих репозитории вирусными | 260+ |
| [Ключевые выводы](insights/key-findings.md) | 10 выводов + 10 прогнозов на 2027 | 250+ |

---

## Файлы данных

| Файл | Описание |
|------|----------|
| [star-history.json](data/star-history.json) | История звёзд топ-20 репозиториев (2020–2026) |
| [category-stats.json](data/category-stats.json) | Статистика по 12 категориям репозиториев |

---

## Ключевые прогнозы на 2027

| Прогноз | Уверенность |
|---------|-------------|
| Инструменты ИИ обгонят образование как категория №1 | 85% |
| Ollama достигнет 200K звёзд | 75% |
| Инструмент ИИ для программирования войдёт в топ-30 | 80% |
| Rust обгонит Go по общему числу звёзд | 70% |
| TypeScript достигнет 3.5M+ звёзд | 90% |

---

## Структура репозитория

```
github-stars-analysis/
├── README.md
├── README.zh.md
├── LICENSE                   # MIT License
├── CONTRIBUTING.md           # How to contribute
├── CODE_OF_CONDUCT.md        # Community guidelines
├── SECURITY.md               # Security policy
├── CHANGELOG.md              # Version history
├── analysis/
│   ├── top-repos-2026.md     # Top 50 repos analysis
│   ├── ai-tools-trends.md   # AI tools growth analysis
│   ├── language-trends.md   # Language popularity trends
│   ├── category-breakdown.md # Category analysis
│   └── growth-patterns.md   # What makes repos go viral
├── data/
│   ├── star-history.json    # Star history data
│   └── category-stats.json  # Category statistics
├── insights/
│   └── key-findings.md      # Key findings and predictions
└── .github/
    ├── workflows/ci.yml     # CI pipeline
    ├── ISSUE_TEMPLATE/       # Issue templates
    └── pull_request_template.md
```

---

## Начало работы

### Чтение анализа

1. Начните с [Ключевых выводов](insights/key-findings.md) для общего понимания.
2. Погрузитесь в конкретные области через аналитические документы выше.
3. Изучите исходные данные в директории `data/`.

### Использование данных

JSON-файлы можно использовать для собственного анализа:

```python
import json

# Load star history
with open('data/star-history.json') as f:
    data = json.load(f)

# Get top repos
for repo in data['repos'][:5]:
    print(f"{repo['name']}: {repo['stars_2026']:,} stars")
```

### Участие

Мы приветствуем вклад! Смотрите [CONTRIBUTING.md](CONTRIBUTING.md) для инструкций.

- **Исправления данных**: Откройте issue с шаблоном "data-correction".
- **Новый анализ**: Отправьте PR с вашими результатами.
- **Отчёты об ошибках**: Используйте шаблон отчёта об ошибке.

---

## Источники данных

- **GitHub API** (REST v3 + GraphQL v4): Метаданные репозиториев и количество звёзд.
- **Star History**: Проверка исторических данных о звёздах.
- **GitHub Trending**: Ежедневные/еженедельные трендовые репозитории.
- **Ручная проверка**: Перекрёстная сверка с несколькими источниками.

---

## Лицензия

Проект распространяется под лицензией MIT — подробности в [LICENSE](LICENSE).

**Автор**: [liangzhengtao](https://github.com/liangzhengtao)
