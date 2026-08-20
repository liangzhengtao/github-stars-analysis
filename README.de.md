[English](README.md) | [中文](README.zh.md) | [日本語](README.ja.md) | [Français](README.fr.md) | [Español](README.es.md) | [العربية](README.ar.md) | [한국어](README.ko.md) | [Português](README.pt.md) | [Русский](README.ru.md) | [Deutsch](README.de.md)

<div align="center">

<img src=".banner.svg" width="100%" alt="banner">

</div>


# GitHub Stars Analysis

> **Datenbasierte Analyse der meistgestarren GitHub-Repositories. Stern-Trends, Wachstumsmuster und was Repos viral macht.**

[![CI](https://github.com/liangzhengtao/github-stars-analysis/actions/workflows/ci.yml/badge.svg)](https://github.com/liangzhengtao/github-stars-analysis/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Last Updated](https://img.shields.io/badge/Updated-August%202026-blue)]()

---

## Was ist das?

Eine umfassende, datenbasierte Analyse der meistgestarren Repositories auf GitHub. Wir verfolgen Stern-Trends, identifizieren Wachstumsmuster und decken auf, was Open-Source-Projekte viral werden lässt. Alle Daten stammen von der GitHub API und werden monatlich aktualisiert.

---

## Kurzstatistik (August 2026)

| Metrik | Wert |
|--------|------|
| Analysierte Repositories | 500+ |
| Verfolgte Sterne gesamt | 11.8M+ |
| Kategorien | 12 |
| Datenzeitraum | 2020–2026 |
| Letztes Update | 18. August 2026 |

---

## Wichtige Erkenntnisse

### 1. KI-Werkzeuge sind die größte Disruption
KI/ML-Repositories stiegen von 0 in den Top 20 (2022) auf **5 in den Top 20** (2026). Ollama erreichte 145K Sterne in nur 3 Jahren.

### 2. Bildungsinhalte sind führend
Bildungs-Repositories belegen **6 der Top-10**-Plätze aller Zeiten. FreeCodeCamp führt mit 415K Sternen.

### 3. TypeScript hat den Sprachenkrieg gewonnen
TypeScript überholte JavaScript im Jahr 2023 und hat nun **2.85M Sterne** über 125 Repositories hinweg.

### 4. „Rewrite in Rust" ist real
Rust zeigt **+55% Wachstum** — das höchste unter etablierten Sprachen. Tools wie ruff und uv belegen diesen Trend.

---

## Analysedokumente

| Dokument | Beschreibung | Zeilen |
|----------|--------------|--------|
| [Top 50 Repositories 2026](analysis/top-repos-2026.md) | Die 50 meistgestarren Repositories mit detaillierten Analysen | 200+ |
| [KI-Tool-Trends](analysis/ai-tools-trends.md) | Wie KI-Tools explodierten und was als nächstes kommt | 250+ |
| [Sprachentrends](analysis/language-trends.md) | Popularität von Programmiersprachen nach Sternanzahl | 230+ |
| [Kategorie-Übersicht](analysis/category-breakdown.md) | Sterne nach Repository-Kategorie sortiert | 250+ |
| [Wachstumsmuster](analysis/growth-patterns.md) | Die 7 Muster, die Repos viral machen | 260+ |
| [Wichtige Erkenntnisse](insights/key-findings.md) | 10 Erkenntnisse + 10 Prognosen für 2027 | 250+ |

---

## Datendateien

| Datei | Beschreibung |
|-------|--------------|
| [star-history.json](data/star-history.json) | Stern-Verlauf der Top-20-Repositories (2020–2026) |
| [category-stats.json](data/category-stats.json) | Statistiken für 12 Repository-Kategorien |

---

## Wichtige Prognosen für 2027

| Prognose | Konfidenz |
|----------|-----------|
| KI-Werkzeuge überholen Bildung als #1-Kategorie | 85% |
| Ollama erreicht 200K Sterne | 75% |
| Ein KI-Coding-Tool tritt in die Top 30 ein | 80% |
| Rust überholt Go bei der Gesamtsternanzahl | 70% |
| TypeScript erreicht 3.5M+ Sterne | 90% |

---

## Repository-Struktur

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

## Erste Schritte

### Analyse lesen

1. Beginnen Sie mit den [Wichtigen Erkenntnissen](insights/key-findings.md) für den Überblick.
2. Tauchen Sie über die Analysedokumente oben in spezifische Bereiche ein.
3. Erkunden Sie die Rohdaten im Verzeichnis `data/`.

### Daten nutzen

Die JSON-Dateien können für eigene Analysen verwendet werden:

```python
import json

# Load star history
with open('data/star-history.json') as f:
    data = json.load(f)

# Get top repos
for repo in data['repos'][:5]:
    print(f"{repo['name']}: {repo['stars_2026']:,} stars")
```

### Mitwirken

Wir begrüßen Beiträge! Siehe [CONTRIBUTING.md](CONTRIBUTING.md) für Richtlinien.

- **Datenkorrekturen**: Eröffnen Sie ein Issue mit der „data-correction"-Vorlage.
- **Neue Analyse**: Reichen Sie einen PR mit Ihren Ergebnissen ein.
- **Fehlermeldungen**: Nutzen Sie die Bug-Report-Vorlage.

---

## Datenquellen

- **GitHub API** (REST v3 + GraphQL v4): Repository-Metadaten und Sternanzahlen.
- **Star History**: Verifizierung historischer Sterndaten.
- **GitHub Trending**: Tägliche/wöchentliche Trending-Repositories.
- **Manuelle Verifizierung**: Kreuzvergleich mit mehreren Quellen.

---

## Lizenz

Dieses Projekt steht unter der MIT-Lizenz — siehe [LICENSE](LICENSE) für Details.

**Autor**: [liangzhengtao](https://github.com/liangzhengtao)
