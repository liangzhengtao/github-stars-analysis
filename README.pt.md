[English](README.md) | [中文](README.zh.md) | [日本語](README.ja.md) | [Français](README.fr.md) | [Español](README.es.md) | [العربية](README.ar.md) | [한국어](README.ko.md) | [Português](README.pt.md) | [Русский](README.ru.md) | [Deutsch](README.de.md)

<div align="center">

<img src=".banner.svg" width="100%" alt="banner">

</div>


# GitHub Stars Analysis

> **Análise baseada em dados dos repositórios mais populares do GitHub. Tendências de estrelas, padrões de crescimento e o que faz projetos se tornarem virais.**

[![CI](https://github.com/liangzhengtao/github-stars-analysis/actions/workflows/ci.yml/badge.svg)](https://github.com/liangzhengtao/github-stars-analysis/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Last Updated](https://img.shields.io/badge/Updated-August%202026-blue)]()

---

## O que é isso?

Uma análise completa e baseada em dados dos repositórios com mais estrelas do GitHub. Rastreamos tendências de estrelas, identificamos padrões de crescimento e revelamos o que faz projetos de código aberto se tornarem virais. Todos os dados vêm da API do GitHub e são atualizados mensalmente.

---

## Estatísticas Rápidas (Agosto de 2026)

| Métrica | Valor |
|---------|-------|
| Repositórios Analisados | 500+ |
| Total de Estrelas Rastreadas | 11.8M+ |
| Categorias | 12 |
| Período dos Dados | 2020–2026 |
| Última Atualização | 18 de agosto de 2026 |

---

## Descobertas em Destaque

### 1. Ferramentas de IA São a Maior Disrupção
Repositórios de IA/ML passaram de 0 no top 20 (2022) para **5 no top 20** (2026). O Ollama atingiu 145K estrelas em apenas 3 anos.

### 2. Conteúdo Educativo é Rei
Repositórios educacionais ocupam **6 das 10 primeiras** posições de todos os tempos. O FreeCodeCamp lidera com 415K estrelas.

### 3. TypeScript Venceu a Guerra das Linguagens
O TypeScript ultrapassou o JavaScript em 2023 e agora possui **2.85M de estrelas totais** em 125 repositórios.

### 4. "Reescrever em Rust" é Real
Rust apresenta **crescimento de +55%** — o mais alto entre linguagens estabelecidas. Ferramentas como ruff e uv comprovam o padrão.

---

## Arquivos de Análise

| Documento | Descrição | Linhas |
|-----------|-----------|--------|
| [Top 50 Repositórios 2026](analysis/top-repos-2026.md) | Os 50 repositórios com mais estrelas com análises detalhadas | 200+ |
| [Tendências de Ferramentas de IA](analysis/ai-tools-trends.md) | Como ferramentas de IA explodiram e o que vem a seguir | 250+ |
| [Tendências de Linguagens](analysis/language-trends.md) | Popularidade de linguagens de programação por contagem de estrelas | 230+ |
| [Análise por Categoria](analysis/category-breakdown.md) | Estrelas organizadas por categoria de repositório | 250+ |
| [Padrões de Crescimento](analysis/growth-patterns.md) | Os 7 padrões que fazem repositórios se tornarem virais | 260+ |
| [Descobertas Principais](insights/key-findings.md) | 10 descobertas + 10 previsões para 2027 | 250+ |

---

## Arquivos de Dados

| Arquivo | Descrição |
|---------|-----------|
| [star-history.json](data/star-history.json) | Histórico de estrelas dos top 20 repositórios (2020–2026) |
| [category-stats.json](data/category-stats.json) | Estatísticas de 12 categorias de repositórios |

---

## Previsões Principais para 2027

| Previsão | Confiança |
|----------|-----------|
| Ferramentas de IA superarão Educação como #1 em categoria | 85% |
| Ollama atingirá 200K estrelas | 75% |
| Uma ferramenta de IA para código entrará no top 30 | 80% |
| Rust superará Go em estrelas totais | 70% |
| TypeScript atingirá 3.5M+ de estrelas totais | 90% |

---

## Estrutura do Repositório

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

## Começando

### Lendo a Análise

1. Comece com as [Descobertas Principais](insights/key-findings.md) para ter uma visão geral.
2. Aprofunde-se em áreas específicas através dos arquivos de análise acima.
3. Explore os dados brutos no diretório `data/`.

### Usando os Dados

Os arquivos JSON podem ser usados para sua própria análise:

```python
import json

# Load star history
with open('data/star-history.json') as f:
    data = json.load(f)

# Get top repos
for repo in data['repos'][:5]:
    print(f"{repo['name']}: {repo['stars_2026']:,} stars")
```

### Contribuindo

Aceitamos contribuições! Consulte [CONTRIBUTING.md](CONTRIBUTING.md) para diretrizes.

- **Correções de dados**: Abra uma issue com o template "data-correction".
- **Nova análise**: Envie um PR com suas descobertas.
- **Relatórios de bugs**: Use o template de relatório de bugs.

---

## Fontes de Dados

- **GitHub API** (REST v3 + GraphQL v4): Metadados de repositórios e contagem de estrelas.
- **Star History**: Verificação de dados históricos de estrelas.
- **GitHub Trending**: Repositórios em tendência diária/semanal.
- **Verificação Manual**: Referência cruzada com múltiplas fontes.

---

## Licença

Este projeto está licenciado sob a licença MIT — veja [LICENSE](LICENSE) para detalhes.

**Autor**: [liangzhengtao](https://github.com/liangzhengtao)
