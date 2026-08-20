[English](README.md) | [中文](README.zh.md) | [日本語](README.ja.md) | [Français](README.fr.md) | [Español](README.es.md) | [العربية](README.ar.md) | [한국어](README.ko.md) | [Português](README.pt.md) | [Русский](README.ru.md) | [Deutsch](README.de.md)

<div align="center">

<img src=".banner.svg" width="100%" alt="banner">

</div>


# GitHub スター分析

> **GitHub トップリポジトリのデータドリブン分析。スター推移、成長パターン、バイラル化の要因を解明。**

[![CI](https://github.com/liangzhengtao/github-stars-analysis/actions/workflows/ci.yml/badge.svg)](https://github.com/liangzhengtao/github-stars-analysis/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Last Updated](https://img.shields.io/badge/Updated-August%202026-blue)]()

---

## これは何か？

GitHub で最もスターされたリポジトリの包括的なデータドリブン分析です。スターの推移を追跡し、成長パターンを特定し、オープンソースプロジェクトがバイラル化する要因を解明します。すべてのデータは GitHub API から取得し、毎月更新されます。

---

## 主要指標（2026年8月）

| 指標 | 値 |
|------|------|
| 分析リポジトリ数 | 500+ |
| 追跡スター総数 | 1,180万+ |
| カテゴリ数 | 12 |
| データ範囲 | 2020〜2026 |
| 最終更新日 | 2026年8月18日 |

---

## 主な発見

### 1. AI ツールが最大の変革要因
AI/ML リポジトリは2022年のトップ20にゼロから、2026年には **5 つ**がランクイン。Ollama はわずか3年で145Kスターに到達。

### 2. 教育コンテンツが圧倒的
教育系リポジトリが歴代トップ10のうち **6 席**を占める。FreeCodeCamp が415Kスターでトップ。

### 3. TypeScript が言語戦争に勝利
TypeScript は2023年に JavaScript を抜き、125リポジトリで合計 **285万スター** を獲得。

### 4. "Rust で書き換え"は現実
Rust は成熟した言語の中で最高の **+55% 成長** を記録。ruff や uv がこのトレンドを実証。

---

## 分析ドキュメント

| ドキュメント | 説明 | 行数 |
|----------|-------------|-------|
| [2026年トップ50リポジトリ](analysis/top-repos-2026.md) | 最もスターされた50リポジトリの詳細分析 | 200+ |
| [AI ツールのトレンド](analysis/ai-tools-trends.md) | AI ツールの急成長と今後の展望 | 250+ |
| [言語トレンド](analysis/language-trends.md) | スター数によるプログラミング言語の人気度 | 230+ |
| [カテゴリ分析](analysis/category-breakdown.md) | リポジトリカテゴリ別スター分析 | 250+ |
| [成長パターン](analysis/growth-patterns.md) | リポジトリをバイラル化させる7つのパターン | 260+ |
| [主要発見](insights/key-findings.md) | 10の発見 + 2027年の10の予測 | 250+ |

---

## データファイル

| ファイル | 説明 |
|------|-------------|
| [star-history.json](data/star-history.json) | トップ20リポジトリのスター履歴（2020〜2026） |
| [category-stats.json](data/category-stats.json) | 12カテゴリの統計データ |

---

## 2027年の主要予測

| 予測 | 確信度 |
|-----------|------------|
| AI ツールが教育カテゴリを抜いて1位に | 85% |
| Ollama が20万スターに到達 | 75% |
| AI コーディングツールがトップ30にランクイン | 80% |
| Rust が Go のスター総数を上回る | 70% |
| TypeScript が350万+スターに到達 | 90% |

---

## リポジトリ構成

```
github-stars-analysis/
├── README.md
├── README.zh.md
├── LICENSE                   # MIT ライセンス
├── CONTRIBUTING.md           # コントリビューションガイド
├── CODE_OF_CONDUCT.md        # コミュニティガイドライン
├── SECURITY.md               # セキュリティポリシー
├── CHANGELOG.md              # バージョン履歴
├── analysis/
│   ├── top-repos-2026.md     # トップ50リポジトリ分析
│   ├── ai-tools-trends.md   # AI ツールの成長分析
│   ├── language-trends.md   # 言語の人気トレンド
│   ├── category-breakdown.md # カテゴリ分析
│   └── growth-patterns.md   # バイラル化パターン
├── data/
│   ├── star-history.json    # スター履歴データ
│   └── category-stats.json  # カテゴリ統計
├── insights/
│   └── key-findings.md      # 主要発見と予測
└── .github/
    ├── workflows/ci.yml     # CI パイプライン
    ├── ISSUE_TEMPLATE/       # Issue テンプレート
    └── pull_request_template.md
```

---

## はじめに

### 分析を読む

1. [主要発見](insights/key-findings.md) から全体像を把握。
2. 上記の分析ドキュメントで特定分野を深掘り。
3. `data/` ディレクトリで生データを探索。

### データの利用

JSON データファイルは独自の分析に活用できます：

```python
import json

# スター履歴を読み込む
with open('data/star-history.json') as f:
    data = json.load(f)

# トップリポジトリを取得
for repo in data['repos'][:5]:
    print(f"{repo['name']}: {repo['stars_2026']:,} stars")
```

### コントリビューション

コントリビューションを歓迎します！ガイドラインは [CONTRIBUTING.md](CONTRIBUTING.md) をご覧ください。

- **データの修正**："data-correction" テンプレートで Issue を作成。
- **新規分析**：発見を PR で投稿。
- **バグ報告**：バグ報告 Issue テンプレートを使用。

---

## データソース

- **GitHub API**（REST v3 + GraphQL v4）：リポジトリのメタデータとスター数。
- **Star History**：スター履歴データの検証。
- **GitHub Trending**：日次／週次のトレンドリポジトリ。
- **手動検証**：複数ソースによるクロスチェック。

---

## ライセンス

本プロジェクトは MIT ライセンスの下で公開されています。詳細は [LICENSE](LICENSE) をご覧ください。

**著者**: [liangzhengtao](https://github.com/liangzhengtao)
