[English](README.md) | [中文](README.zh.md) | [日本語](README.ja.md) | [Français](README.fr.md) | [Español](README.es.md) | [العربية](README.ar.md) | [한국어](README.ko.md) | [Português](README.pt.md) | [Русский](README.ru.md) | [Deutsch](README.de.md)

<div align="center">

<img src=".banner.svg" width="100%" alt="banner">

</div>


# Analyse des Stars GitHub

> **Analyse pilotée par les données des dépôts les plus populaires de GitHub. Tendances des stars, schémas de croissance et facteurs de viralité.**

[![CI](https://github.com/liangzhengtao/github-stars-analysis/actions/workflows/ci.yml/badge.svg)](https://github.com/liangzhengtao/github-stars-analysis/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Last Updated](https://img.shields.io/badge/Updated-August%202026-blue)]()

---

## Qu'est-ce que c'est ?

Une analyse complète et pilotée par les données des dépôts GitHub les plus étoilés. Nous suivons les tendances des stars, identifions les schémas de croissance et dévoilons ce qui rend les projets open source viraux. Toutes les données proviennent de l'API GitHub et sont actualisées mensuellement.

---

## Chiffres clés (Août 2026)

| Indicateur | Valeur |
|--------|-------|
| Dépôts analysés | 500+ |
| Total des stars suivies | 11,8 M+ |
| Catégories | 12 |
| Période couverte | 2020–2026 |
| Dernière mise à jour | 18 août 2026 |

---

## Constats marquants

### 1. Les outils IA, la plus grande disruption
Les dépôts IA/ML sont passés de 0 dans le top 20 (2022) à **5 dans le top 20** (2026). Ollama a atteint 145K stars en seulement 3 ans.

### 2. Le contenu éducatif domine
Les dépôts éducatifs occupent **6 des 10 premières places** au classement historique. FreeCodeCamp mène avec 415K stars.

### 3. TypeScript a remporté la guerre des langages
TypeScript a dépassé JavaScript en 2023 et cumule désormais **2,85 millions de stars** sur 125 dépôts.

### 4. « Réécrire en Rust », c'est réel
Rust affiche une **croissance de +55 %** — la plus élevée parmi les langages établis. Des outils comme ruff et uv confirment cette tendance.

---

## Documents d'analyse

| Document | Description | Lignes |
|----------|-------------|-------|
| [Top 50 des dépôts 2026](analysis/top-repos-2026.md) | Analyse détaillée des 50 dépôts les plus étoilés | 200+ |
| [Tendances des outils IA](analysis/ai-tools-trends.md) | L'explosion des outils IA et ce qui suit | 250+ |
| [Tendances des langages](analysis/language-trends.md) | Popularité des langages par nombre de stars | 230+ |
| [Analyse par catégorie](analysis/category-breakdown.md) | Stars réparties par catégorie de dépôt | 250+ |
| [Schémas de croissance](analysis/growth-patterns.md) | Les 7 schémas qui rendent un dépôt viral | 260+ |
| [Constats clés](insights/key-findings.md) | 10 constats + 10 prédictions pour 2027 | 250+ |

---

## Fichiers de données

| Fichier | Description |
|------|-------------|
| [star-history.json](data/star-history.json) | Historique des stars du top 20 (2020–2026) |
| [category-stats.json](data/category-stats.json) | Statistiques pour 12 catégories de dépôts |

---

## Prédictions clés pour 2027

| Prédiction | Confiance |
|-----------|------------|
| Les outils IA dépasseront l'éducation en tant que catégorie n°1 | 85 % |
| Ollama atteindra 200K stars | 75 % |
| Un outil de codage IA entrera dans le top 30 | 80 % |
| Rust dépassera Go en nombre total de stars | 70 % |
| TypeScript atteindra 3,5 M+ de stars | 90 % |

---

## Structure du dépôt

```
github-stars-analysis/
├── README.md
├── README.zh.md
├── LICENSE                   # Licence MIT
├── CONTRIBUTING.md           # Guide de contribution
├── CODE_OF_CONDUCT.md        # Règles de la communauté
├── SECURITY.md               # Politique de sécurité
├── CHANGELOG.md              # Historique des versions
├── analysis/
│   ├── top-repos-2026.md     # Top 50 des dépôts
│   ├── ai-tools-trends.md   # Croissance des outils IA
│   ├── language-trends.md   # Tendances de popularité des langages
│   ├── category-breakdown.md # Analyse par catégorie
│   └── growth-patterns.md   # Schémas de viralité
├── data/
│   ├── star-history.json    # Historique des stars
│   └── category-stats.json  # Statistiques par catégorie
├── insights/
│   └── key-findings.md      # Constats clés et prédictions
└── .github/
    ├── workflows/ci.yml     # Pipeline CI
    ├── ISSUE_TEMPLATE/       # Modèles d'issue
    └── pull_request_template.md
```

---

## Pour commencer

### Lire l'analyse

1. Commencez par les [Constats clés](insights/key-findings.md) pour une vue d'ensemble.
2. Explorez les domaines spécifiques via les documents d'analyse ci-dessus.
3. Consultez les données brutes dans le répertoire `data/`.

### Utiliser les données

Les fichiers JSON peuvent servir pour vos propres analyses :

```python
import json

# Charger l'historique des stars
with open('data/star-history.json') as f:
    data = json.load(f)

# Afficher les dépôts du top
for repo in data['repos'][:5]:
    print(f"{repo['name']}: {repo['stars_2026']:,} stars")
```

### Contribuer

Les contributions sont les bienvenues ! Consultez [CONTRIBUTING.md](CONTRIBUTING.md) pour les directives.

- **Corrections de données** : Ouvrez une issue avec le modèle « data-correction ».
- **Nouvelles analyses** : Soumettez une PR avec vos découvertes.
- **Signalement de bugs** : Utilisez le modèle d'issue de rapport de bug.

---

## Sources des données

- **GitHub API** (REST v3 + GraphQL v4) : Métadonnées des dépôts et nombre de stars.
- **Star History** : Vérification des données historiques.
- **GitHub Trending** : Dépôts tendance quotidiens/hebdomadaires.
- **Vérification manuelle** : Recoupement multi-sources.

---

## Licence

Ce projet est sous licence MIT — voir [LICENSE](LICENSE) pour les détails.

**Auteur** : [liangzhengtao](https://github.com/liangzhengtao)
