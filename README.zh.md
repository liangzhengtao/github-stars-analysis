[English](README.md) | [中文](README.zh.md) | [日本語](README.ja.md) | [Français](README.fr.md) | [Español](README.es.md) | [العربية](README.ar.md) | [한국어](README.ko.md) | [Português](README.pt.md) | [Русский](README.ru.md) | [Deutsch](README.de.md)

# GitHub 星标分析 — GitHub Stars Analysis

> **数据驱动的 GitHub 顶级仓库分析。星标趋势、增长模式，以及什么让仓库走红。**

[![CI](https://github.com/liangzhengtao/github-stars-analysis/actions/workflows/ci.yml/badge.svg)](https://github.com/liangzhengtao/github-stars-analysis/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Last Updated](https://img.shields.io/badge/Updated-August%202026-blue)]()

---

## 这是什么？

对 GitHub 最受星标仓库的全面数据驱动分析。我们追踪星标趋势、识别增长模式、揭示开源项目走红的原因。所有数据来自 GitHub API，每月更新。

---

## 核心数据（2026年8月）

| 指标 | 数值 |
|------|------|
| 分析仓库数 | 500+ |
| 追踪总星标 | 1180万+ |
| 类别数 | 12 |
| 数据范围 | 2020-2026 |
| 最后更新 | 2026年8月18日 |

---

## 主要发现

### 1. AI 工具是最大的颠覆
AI/ML 仓库从2022年前20名零存在增长到2026年的 **5 个**。Ollama 仅用3年就达到145K星标。

### 2. 教育内容为王
教育仓库占据历史前10名中的 **6 席**。FreeCodeCamp 以415K星标领先。

### 3. TypeScript 赢得语言战争
TypeScript 于2023年超越 JavaScript，现拥有125个仓库共 **285万总星标**。

### 4. "用 Rust 重写"是真实的
Rust 增长 **55%** —— 是成熟语言中最高的。ruff 和 uv 等工具验证了这一趋势。

---

## 分析文档

| 文档 | 描述 | 行数 |
|------|------|------|
| [2026年前50名仓库](analysis/top-repos-2026.md) | 50个最受星标仓库的详细分析 | 200+ |
| [AI工具趋势](analysis/ai-tools-trends.md) | AI工具如何爆发及未来趋势 | 250+ |
| [语言趋势](analysis/language-trends.md) | 编程语言按星标数的流行度 | 230+ |
| [类别分析](analysis/category-breakdown.md) | 按仓库类别组织的星标分析 | 250+ |
| [增长模式](analysis/growth-patterns.md) | 让仓库走红的7种模式 | 260+ |
| [关键发现](insights/key-findings.md) | 10个发现 + 10个2027年预测 | 250+ |

---

## 数据文件

| 文件 | 描述 |
|------|------|
| [star-history.json](data/star-history.json) | 前20个仓库的星标历史（2020-2026） |
| [category-stats.json](data/category-stats.json) | 12个仓库类别的统计数据 |

---

## 2027年预测

| 预测 | 置信度 |
|------|--------|
| AI工具将超越教育成为第一大类别 | 85% |
| Ollama 将达到20万星标 | 75% |
| AI编码工具将进入前30 | 80% |
| Rust 将超越 Go 的总星标 | 70% |
| TypeScript 将达350万+总星标 | 90% |

---

## 项目结构

```
github-stars-analysis/
├── README.md
├── README.zh.md
├── LICENSE                   # MIT 许可证
├── CONTRIBUTING.md           # 贡献指南
├── CODE_OF_CONDUCT.md        # 社区准则
├── SECURITY.md               # 安全政策
├── CHANGELOG.md              # 版本历史
├── analysis/
│   ├── top-repos-2026.md     # 前50名仓库分析
│   ├── ai-tools-trends.md   # AI工具增长分析
│   ├── language-trends.md   # 语言流行趋势
│   ├── category-breakdown.md # 类别分析
│   └── growth-patterns.md   # 仓库走红模式
├── data/
│   ├── star-history.json    # 星标历史数据
│   └── category-stats.json  # 类别统计数据
├── insights/
│   └── key-findings.md      # 关键发现和预测
└── .github/
    ├── workflows/ci.yml     # CI 流水线
    ├── ISSUE_TEMPLATE/       # Issue 模板
    └── pull_request_template.md
```

---

## 快速开始

### 阅读分析

1. 从 [关键发现](insights/key-findings.md) 开始了解全局。
2. 通过上方的分析文档深入特定领域。
3. 在 `data/` 目录中探索原始数据。

### 使用数据

JSON 数据文件可用于你自己的分析：

```python
import json

# 加载星标历史
with open('data/star-history.json') as f:
    data = json.load(f)

# 获取顶级仓库
for repo in data['repos'][:5]:
    print(f"{repo['name']}: {repo['stars_2026']:,} stars")
```

### 贡献

欢迎贡献！请参阅 [CONTRIBUTING.md](CONTRIBUTING.md) 了解指南。

- **数据纠正**：使用 "data-correction" 模板提交 issue。
- **新分析**：提交 PR 分享你的发现。
- **Bug 报告**：使用 bug report issue 模板。

---

## 数据来源

- **GitHub API**（REST v3 + GraphQL v4）：仓库元数据和星标数。
- **Star History**：历史星标数据验证。
- **GitHub Trending**：每日/每周热门仓库。
- **人工验证**：多源交叉验证。

---

## 许可证

本项目采用 MIT 许可证 —— 详见 [LICENSE](LICENSE)。

**作者**：[liangzhengtao](https://github.com/liangzhengtao)
