[English](README.md) | [中文](README.zh.md) | [日本語](README.ja.md) | [Français](README.fr.md) | [Español](README.es.md) | [العربية](README.ar.md) | [한국어](README.ko.md) | [Português](README.pt.md) | [Русский](README.ru.md) | [Deutsch](README.de.md)

<div align="center">

<img src=".banner.svg" width="100%" alt="banner">

</div>


# GitHub Stars Analysis

> **Data-driven analysis of GitHub's top repositories. Star trends, growth patterns, and what makes repos go viral.**

[![CI](https://github.com/liangzhengtao/github-stars-analysis/actions/workflows/ci.yml/badge.svg)](https://github.com/liangzhengtao/github-stars-analysis/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Last Updated](https://img.shields.io/badge/Updated-August%202026-blue)]()

---

## What Is This?

A complete, data-driven analysis of GitHub's most-starred repositories. We track star trends, identify growth patterns, and uncover what makes open-source projects go viral. All data comes from the GitHub API and is refreshed monthly.

---

## Quick Stats (August 2026)

| Metric | Value |
|--------|-------|
| Repos Analyzed | 500+ |
| Total Stars Tracked | 11.8M+ |
| Categories | 12 |
| Data Range | 2020–2026 |
| Last Updated | August 18, 2026 |

---

## Featured Findings

### 1. AI Tools Are the Biggest Disruption
AI/ML repos went from 0 in the top 20 (2022) to **5 in the top 20** (2026). Ollama reached 145K stars in just 3 years.

### 2. Education Content Is King
Education repos hold **6 of the top 10** all-time positions. FreeCodeCamp leads with 415K stars.

### 3. TypeScript Won the Language War
TypeScript surpassed JavaScript in 2023 and now has **2.85M total stars** across 125 repos.

### 4. "Rewrite in Rust" Is Real
Rust shows **+55% growth** — the highest among established languages. Tools like ruff and uv prove the pattern.

---

## Analysis Files

| Document | Description | Lines |
|----------|-------------|-------|
| [Top 50 Repos 2026](analysis/top-repos-2026.md) | The 50 most-starred repositories with detailed breakdowns | 200+ |
| [AI Tools Trends](analysis/ai-tools-trends.md) | How AI tools exploded and what's next | 250+ |
| [Language Trends](analysis/language-trends.md) | Programming language popularity by star count | 230+ |
| [Category Breakdown](analysis/category-breakdown.md) | Stars organized by repository category | 250+ |
| [Growth Patterns](analysis/growth-patterns.md) | The 7 patterns that make repos go viral | 260+ |
| [Key Findings](insights/key-findings.md) | 10 findings + 10 predictions for 2027 | 250+ |

---

## Data Files

| File | Description |
|------|-------------|
| [star-history.json](data/star-history.json) | Star history for top 20 repos (2020–2026) |
| [category-stats.json](data/category-stats.json) | Statistics for 12 repository categories |

---

## Key Predictions for 2027

| Prediction | Confidence |
|-----------|------------|
| AI tools will surpass Education as #1 category | 85% |
| Ollama will reach 200K stars | 75% |
| An AI coding tool will enter the top 30 | 80% |
| Rust will surpass Go in total stars | 70% |
| TypeScript will reach 3.5M+ total stars | 90% |

---

## Repository Structure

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

## Getting Started

### Reading the Analysis

1. Start with [Key Findings](insights/key-findings.md) for the big picture.
2. Dive into specific areas via the analysis files above.
3. Explore raw data in the `data/` directory.

### Using the Data

The JSON data files can be used for your own analysis:

```python
import json

# Load star history
with open('data/star-history.json') as f:
    data = json.load(f)

# Get top repos
for repo in data['repos'][:5]:
    print(f"{repo['name']}: {repo['stars_2026']:,} stars")
```

### Contributing

We welcome contributions! See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

- **Data corrections**: Open an issue with the "data-correction" template.
- **New analysis**: Submit a PR with your findings.
- **Bug reports**: Use the bug report issue template.

---

## Data Sources

- **GitHub API** (REST v3 + GraphQL v4): Repository metadata and star counts.
- **Star History**: Historical star data verification.
- **GitHub Trending**: Daily/weekly trending repos.
- **Manual Verification**: Cross-referenced against multiple sources.

---

## License

This project is licensed under the MIT License — see [LICENSE](LICENSE) for details.

**Author**: [liangzhengtao](https://github.com/liangzhengtao)
