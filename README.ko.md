[English](README.md) | [中文](README.zh.md) | [日本語](README.ja.md) | [Français](README.fr.md) | [Español](README.es.md) | [العربية](README.ar.md) | [한국어](README.ko.md) | [Português](README.pt.md) | [Русский](README.ru.md) | [Deutsch](README.de.md)

<div align="center">

<img src=".banner.svg" width="100%" alt="banner">

</div>


# GitHub Stars Analysis

> **GitHub 최상위 저장소에 대한 데이터 기반 분석. 스타 트렌드, 성장 패턴, 그리고 저장소가 바이럴하게 되는 이유를 파악합니다.**

[![CI](https://github.com/liangzhengtao/github-stars-analysis/actions/workflows/ci.yml/badge.svg)](https://github.com/liangzhengtao/github-stars-analysis/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Last Updated](https://img.shields.io/badge/Updated-August%202026-blue)]()

---

## 이 프로젝트는 무엇인가요?

GitHub에서 가장 많은 스타를 받은 저장소에 대한 포괄적이고 데이터 기반의 분석입니다. 스타 트렌드를 추적하고, 성장 패턴을 식별하며, 오픈소스 프로젝트가 바이럴하게 되는 원인을 밝혀냅니다. 모든 데이터는 GitHub API에서 가져오며 매월 갱신됩니다.

---

## 빠른 통계 (2026년 8월)

| 지표 | 값 |
|------|-----|
| 분석된 저장소 | 500+ |
| 추적된 총 스타 | 11.8M+ |
| 카테고리 | 12 |
| 데이터 범위 | 2020–2026 |
| 마지막 업데이트 | 2026년 8월 18일 |

---

## 주요 발견

### 1. AI 도구가 가장 큰 변화를 가져왔습니다
AI/ML 저장소는 2022년 상위 20개 중 0개에서 2026년 **상위 20개 중 5개**로 증가했습니다. Ollama는 단 3년 만에 145K 스타를 달성했습니다.

### 2. 교육 콘텐츠가 최강자입니다
교육 저장소는 역대 **상위 10개 중 6개**를 차지합니다. FreeCodeCamp가 415K 스타로 선두를 달리고 있습니다.

### 3. TypeScript가 언어 전쟁에서 승리했습니다
TypeScript는 2023년 JavaScript를 넘어섰으며, 현재 125개 저장소에서 **총 285만 스타**를 보유하고 있습니다.

### 4. "Rust로 다시 작성하기"는 현실입니다
Rust는 **+55% 성장률**을 보여줍니다 — 확립된 언어 중 가장 높은 수치입니다. ruff와 uv 같은 도구가 이 패턴을 입증합니다.

---

## 분석 파일

| 문서 | 설명 | 줄 수 |
|------|------|-------|
| [2026년 상위 50개 저장소](analysis/top-repos-2026.md) | 상세 분석이 포함된 가장 많은 스타를 받은 50개 저장소 | 200+ |
| [AI 도구 트렌드](analysis/ai-tools-trends.md) | AI 도구의 폭발적 성장과 앞으로의 전망 | 250+ |
| [언어 트렌드](analysis/language-trends.md) | 스타 수 기준 프로그래밍 언어 인기도 | 230+ |
| [카테고리 분석](analysis/category-breakdown.md) | 저장소 카테고리별 스타 분류 | 250+ |
| [성장 패턴](analysis/growth-patterns.md) | 저장소를 바이럴하게 만드는 7가지 패턴 | 260+ |
| [핵심 발견](insights/key-findings.md) | 10가지 발견 + 2027년 10가지 예측 | 250+ |

---

## 데이터 파일

| 파일 | 설명 |
|------|------|
| [star-history.json](data/star-history.json) | 상위 20개 저장소의 스타 이력 (2020–2026) |
| [category-stats.json](data/category-stats.json) | 12개 저장소 카테고리 통계 |

---

## 2027년 주요 예측

| 예측 | 신뢰도 |
|------|--------|
| AI 도구가 교육을 제치고 1위 카테고리가 됨 | 85% |
| Ollama가 200K 스타에 도달 | 75% |
| AI 코딩 도구가 상위 30위에 진입 | 80% |
| Rust가 Go를 제치고 총 스타 수 추월 | 70% |
| TypeScript가 총 350만+ 스타에 도달 | 90% |

---

## 저장소 구조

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

## 시작하기

### 분석 읽기

1. [핵심 발견](insights/key-findings.md)으로 전체 그림을 파악하세요.
2. 위의 분석 파일을 통해 특정 영역을 깊이 탐구하세요.
3. `data/` 디렉토리에서 원시 데이터를 탐색하세요.

### 데이터 활용

JSON 데이터 파일을 직접 분석에 활용할 수 있습니다:

```python
import json

# Load star history
with open('data/star-history.json') as f:
    data = json.load(f)

# Get top repos
for repo in data['repos'][:5]:
    print(f"{repo['name']}: {repo['stars_2026']:,} stars")
```

### 기여하기

기여를 환영합니다! 가이드라인은 [CONTRIBUTING.md](CONTRIBUTING.md)를 참조하세요.

- **데이터 수정**: "data-correction" 템플릿으로 이슈를 등록하세요.
- **새로운 분석**: 분석 결과와 함께 PR을 제출하세요.
- **버그 리포트**: 버그 리포트 이슈 템플릿을 사용하세요.

---

## 데이터 소스

- **GitHub API** (REST v3 + GraphQL v4): 저장소 메타데이터 및 스타 수.
- **Star History**: 과거 스타 데이터 검증.
- **GitHub Trending**: 일간/주간 트렌딩 저장소.
- **수동 검증**: 여러 소스를 교차 확인.

---

## 라이선스

이 프로젝트는 MIT 라이선스에 따라 라이선스가 부여됩니다 — 자세한 내용은 [LICENSE](LICENSE)를 참조하세요.

**저자**: [liangzhengtao](https://github.com/liangzhengtao)
