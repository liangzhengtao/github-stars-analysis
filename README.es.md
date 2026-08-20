[English](README.md) | [中文](README.zh.md) | [日本語](README.ja.md) | [Français](README.fr.md) | [Español](README.es.md) | [العربية](README.ar.md) | [한국어](README.ko.md) | [Português](README.pt.md) | [Русский](README.ru.md) | [Deutsch](README.de.md)

<div align="center">

<img src=".banner.svg" width="100%" alt="banner">

</div>


# Análisis de Estrellas de GitHub

> **Análisis basado en datos de los repositorios más populares de GitHub. Tendencias de estrellas, patrones de crecimiento y qué hace que un repositorio se vuelva viral.**

[![CI](https://github.com/liangzhengtao/github-stars-analysis/actions/workflows/ci.yml/badge.svg)](https://github.com/liangzhengtao/github-stars-analysis/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Last Updated](https://img.shields.io/badge/Updated-August%202026-blue)]()

---

## ¿Qué es esto?

Un análisis completo y basado en datos de los repositorios más estrellados de GitHub. Rastreamos las tendencias de estrellas, identificamos patrones de crecimiento y descubrimos qué hace que los proyectos de código abierto se vuelvan virales. Todos los datos provienen de la API de GitHub y se actualizan mensualmente.

---

## Estadísticas clave (agosto 2026)

| Métrica | Valor |
|--------|-------|
| Repositorios analizados | 500+ |
| Total de estrellas rastreadas | 11,8 M+ |
| Categorías | 12 |
| Rango de datos | 2020–2026 |
| Última actualización | 18 de agosto de 2026 |

---

## Hallazgos destacados

### 1. Las herramientas de IA son la mayor disrupción
Los repositorios de IA/ML pasaron de 0 en el top 20 (2022) a **5 en el top 20** (2026). Ollama alcanzó las 145K estrellas en solo 3 años.

### 2. El contenido educativo domina
Los repositorios educativos ocupan **6 de las 10 primeras posiciones** históricas. FreeCodeCamp lidera con 415K estrellas.

### 3. TypeScript ganó la guerra de los lenguajes
TypeScript superó a JavaScript en 2023 y ahora acumula **2,85 millones de estrellas** en 125 repositorios.

### 4. "Reescribir en Rust" es una realidad
Rust muestra un **crecimiento del +55%** — el más alto entre los lenguajes consolidados. Herramientas como ruff y uv demuestran este patrón.

---

## Documentos de análisis

| Documento | Descripción | Líneas |
|----------|-------------|-------|
| [Top 50 repositorios 2026](analysis/top-repos-2026.md) | Análisis detallado de los 50 repositorios más estrellados | 200+ |
| [Tendencias de herramientas IA](analysis/ai-tools-trends.md) | La explosión de las herramientas IA y qué viene después | 250+ |
| [Tendencias de lenguajes](analysis/language-trends.md) | Popularidad de lenguajes según número de estrellas | 230+ |
| [Análisis por categoría](analysis/category-breakdown.md) | Estrellas organizadas por categoría de repositorio | 250+ |
| [Patrones de crecimiento](analysis/growth-patterns.md) | Los 7 patrones que vuelven viral a un repositorio | 260+ |
| [Hallazgos clave](insights/key-findings.md) | 10 hallazgos + 10 predicciones para 2027 | 250+ |

---

## Archivos de datos

| Archivo | Descripción |
|------|-------------|
| [star-history.json](data/star-history.json) | Historial de estrellas del top 20 (2020–2026) |
| [category-stats.json](data/category-stats.json) | Estadísticas de 12 categorías de repositorios |

---

## Predicciones clave para 2027

| Predicción | Confianza |
|-----------|------------|
| Las herramientas IA superarán a la educación como categoría n.º 1 | 85 % |
| Ollama alcanzará las 200K estrellas | 75 % |
| Una herramienta de codificación IA entrará en el top 30 | 80 % |
| Rust superará a Go en estrellas totales | 70 % |
| TypeScript alcanzará más de 3,5 M de estrellas | 90 % |

---

## Estructura del repositorio

```
github-stars-analysis/
├── README.md
├── README.zh.md
├── LICENSE                   # Licencia MIT
├── CONTRIBUTING.md           # Guía de contribución
├── CODE_OF_CONDUCT.md        # Normas de la comunidad
├── SECURITY.md               # Política de seguridad
├── CHANGELOG.md              # Historial de versiones
├── analysis/
│   ├── top-repos-2026.md     # Top 50 de repositorios
│   ├── ai-tools-trends.md   # Análisis del crecimiento de herramientas IA
│   ├── language-trends.md   # Tendencias de popularidad de lenguajes
│   ├── category-breakdown.md # Análisis por categoría
│   └── growth-patterns.md   # Patrones de viralidad
├── data/
│   ├── star-history.json    # Historial de estrellas
│   └── category-stats.json  # Estadísticas por categoría
├── insights/
│   └── key-findings.md      # Hallazgos clave y predicciones
└── .github/
    ├── workflows/ci.yml     # Pipeline de CI
    ├── ISSUE_TEMPLATE/       # Plantillas de issue
    └── pull_request_template.md
```

---

## Cómo empezar

### Leer el análisis

1. Comienza con los [Hallazgos clave](insights/key-findings.md) para una visión general.
2. Profundiza en áreas específicas a través de los documentos de análisis anteriores.
3. Explora los datos sin procesar en el directorio `data/`.

### Usar los datos

Los archivos JSON pueden utilizarse para tus propios análisis:

```python
import json

# Cargar historial de estrellas
with open('data/star-history.json') as f:
    data = json.load(f)

# Obtener los repositorios principales
for repo in data['repos'][:5]:
    print(f"{repo['name']}: {repo['stars_2026']:,} stars")
```

### Contribuir

¡Las contribuciones son bienvenidas! Consulta [CONTRIBUTING.md](CONTRIBUTING.md) para las directrices.

- **Correcciones de datos**: Abre un issue con la plantilla «data-correction».
- **Nuevos análisis**: Envía un PR con tus hallazgos.
- **Reportes de errores**: Usa la plantilla de issue de reporte de bug.

---

## Fuentes de datos

- **GitHub API** (REST v3 + GraphQL v4): Metadatos de repositorios y conteo de estrellas.
- **Star History**: Verificación de datos históricos.
- **GitHub Trending**: Repositorios en tendencia diaria/semanal.
- **Verificación manual**: Cruce de datos de múltiples fuentes.

---

## Licencia

Este proyecto está licenciado bajo la Licencia MIT — consulta [LICENSE](LICENSE) para más detalles.

**Autor**: [liangzhengtao](https://github.com/liangzhengtao)
