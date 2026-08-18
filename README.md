# GitHub Stars Analysis

> **Data-driven analysis of GitHub's top repositories. Star trends, growth patterns, and what makes repos go viral.**

[![CI](https://github.com/liangzhengtao/github-stars-analysis/actions/workflows/ci.yml/badge.svg)](https://github.com/liangzhengtao/github-stars-analysis/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Last Updated](https://img.shields.io/badge/Updated-August%202026-blue)]()

---

## What Is This?

A comprehensive, data-driven analysis of GitHub's most-starred repositories. We track star trends, identify growth patterns, and uncover what makes open-source projects go viral. All data comes from the GitHub API and is refreshed monthly.

**[中文版本](#中文版本) | English**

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
├── README.md                 # This file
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

---

## 中文版本

### GitHub星标分析

> **数据驱动的GitHub顶级仓库分析。星标趋势、增长模式，以及什么让仓库走红。**

### 这是什么？

对GitHub最受星标仓库的全面数据驱动分析。我们追踪星标趋势、识别增长模式、揭示开源项目走红的原因。所有数据来自GitHub API，每月更新。

### 核心数据（2026年8月）

| 指标 | 数值 |
|------|------|
| 分析仓库数 | 500+ |
| 追踪总星标 | 1180万+ |
| 类别数 | 12 |
| 数据范围 | 2020-2026 |
| 最后更新 | 2026年8月18日 |

### 主要发现

1. **AI工具是最大的颠覆** — AI/ML仓库从2022年前20名零存在增长到2026年的5个。
2. **教育内容为王** — 教育仓库占据前10名中的6席。
3. **TypeScript赢得语言战争** — 2023年超越JavaScript，现拥有285万总星标。
4. **"用Rust重写"是真实的** — Rust增长55%，是成熟语言中最高的。

### 2027年预测

| 预测 | 置信度 |
|------|--------|
| AI工具将超越教育成为第一大类别 | 85% |
| Ollama将达到20万星标 | 75% |
| AI编码工具将进入前30 | 80% |
| Rust将超越Go的总星标 | 70% |
| TypeScript将达350万+总星标 | 90% |

### 分析文档

| 文档 | 描述 |
|------|------|
| [2026年前50名仓库](analysis/top-repos-2026.md) | 50个最受星标仓库的详细分析 |
| [AI工具趋势](analysis/ai-tools-trends.md) | AI工具如何爆发及未来趋势 |
| [语言趋势](analysis/language-trends.md) | 编程语言按星标数的流行度 |
| [类别分析](analysis/category-breakdown.md) | 按仓库类别组织的星标分析 |
| [增长模式](analysis/growth-patterns.md) | 让仓库走红的7种模式 |
| [关键发现](insights/key-findings.md) | 10个发现 + 10个2027年预测 |

### 数据文件

| 文件 | 描述 |
|------|------|
| [star-history.json](data/star-history.json) | 前20个仓库的星标历史（2020-2026） |
| [category-stats.json](data/category-stats.json) | 12个仓库类别的统计数据 |

### 许可证

本项目采用MIT许可证，详见 [LICENSE](LICENSE)。

**作者**：[liangzhengtao](https://github.com/liangzhengtao)
