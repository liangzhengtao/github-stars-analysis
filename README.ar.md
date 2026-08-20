[English](README.md) | [中文](README.zh.md) | [日本語](README.ja.md) | [Français](README.fr.md) | [Español](README.es.md) | [العربية](README.ar.md) | [한국어](README.ko.md) | [Português](README.pt.md) | [Русский](README.ru.md) | [Deutsch](README.de.md)

<div align="center">

<img src=".banner.svg" width="100%" alt="banner">

</div>


# تحليل نجوم GitHub

> **تحليل قائم على البيانات لأبرز مستودعات GitHub. اتجاهات النجوم، أنماط النمو، وما يجعل المشاريع تنتشر.**

[![CI](https://github.com/liangzhengtao/github-stars-analysis/actions/workflows/ci.yml/badge.svg)](https://github.com/liangzhengtao/github-stars-analysis/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Last Updated](https://img.shields.io/badge/Updated-August%202026-blue)]()

---

## ما هذا المشروع؟

تحليل شامل ومُعتمد على البيانات لأكثر المستودعات حصولًا على نجوم في GitHub. نتتبع اتجاهات النجوم، ونحدّد أنماط النمو، ونكشف ما يجعل مشاريع المصادر المفتوحة تنتشر بسرعة. جميع البيانات مأخوذة من واجهة GitHub API ويتم تحديثها شهريًا.

---

## إحصائيات سريعة (أغسطس 2026)

| المقياس | القيمة |
|---------|--------|
| المستودعات المحللة | +500 |
| إجمالي النجوم المتتبعة | +11.8 مليون |
| الفئات | 12 |
| نطاق البيانات | 2020–2026 |
| آخر تحديث | 18 أغسطس 2026 |

---

## أبرز النتائج

### 1. أدوات الذكاء الاصطناعي هي أكبر اختراق
ارتفعت مستودعات الذكاء الاصطناعي/التعلم الآلي من 0 في أفضل 20 (2022) إلى **5 في أفضل 20** (2026). وصلت Ollama إلى 145 ألف نجمة في 3 سنوات فقط.

### 2. المحتوى التعليمي هو الأكثر هيمنة
تحتل المستودعات التعليمية **6 من أفضل 10** مواقع على الإطلاق. يتصدر FreeCodeCamp بـ 415 ألف نجمة.

### 3. TypeScript فازت في حرب اللغات
تجاوزت TypeScript لغة JavaScript في 2023 ولديها الآن **2.85 مليون نجمة إجمالية** عبر 125 مستودعًا.

### 4. "إعادة الكتابة بلغة Rust" حقيقية
تُظهر Rust **نموًا بنسبة +55%** — الأعلى بين اللغات الراسخة. أدوات مثل ruff وuv تُثبت هذا النمط.

---

## ملفات التحليل

| الوصف | المستند | الأسطر |
|-------|---------|--------|
| [أفضل 50 مستودع 2026](analysis/top-repos-2026.md) | أكثر 50 مستودعًا نجومًا مع تفاصيل معمّقة | +200 |
| [اتجاهات أدوات الذكاء الاصطناعي](analysis/ai-tools-trends.md) | كيف انفجرت أدوات AI وما الذي يلي | +250 |
| [اتجاهات اللغات](analysis/language-trends.md) | شعبية لغات البرمجة حسب عدد النجوم | +230 |
| [تفصيل الفئات](analysis/category-breakdown.md) | النجوم مصنفة حسب فئة المستودع | +250 |
| [أنماط النمو](analysis/growth-patterns.md) | الأنماط السبعة التي تُشعل انتشار المستودعات | +260 |
| [النتائج الرئيسية](insights/key-findings.md) | 10 نتائج + 10 توقعات لعام 2027 | +250 |

---

## ملفات البيانات

| الوصف | الملف |
|-------|------|
| [star-history.json](data/star-history.json) | سجل النجوم لأفضل 20 مستودعًا (2020–2026) |
| [category-stats.json](data/category-stats.json) | إحصائيات 12 فئة من المستودعات |

---

## توقعات رئيسية لعام 2027

| التوقع | مستوى الثقة |
|--------|------------|
| ستتفوق أدوات AI على فئة التعليم كأول فئة | 85% |
| ستصل Ollama إلى 200 ألف نجمة | 75% |
| سيدخل أداة برمجة AI ضمن أفضل 30 | 80% |
| ستتجاوز Rust لغة Go في إجمالي النجوم | 70% |
| ستصل TypeScript إلى +3.5 مليون نجمة إجمالية | 90% |

---

## هيكل المستودع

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

## البدء

### قراءة التحليل

1. ابدأ بـ [النتائج الرئيسية](insights/key-findings.md) للحصول على الصورة الكاملة.
2. تعمّق في مجالات محددة عبر ملفات التحليل أعلاه.
3. استكشف البيانات الخام في مجلد `data/`.

### استخدام البيانات

يمكن استخدام ملفات JSON لتحليلك الخاص:

```python
import json

# Load star history
with open('data/star-history.json') as f:
    data = json.load(f)

# Get top repos
for repo in data['repos'][:5]:
    print(f"{repo['name']}: {repo['stars_2026']:,} stars")
```

### المساهمة

نرحب بالمساهمات! راجع [CONTRIBUTING.md](CONTRIBUTING.md) للإرشادات.

- **تصحيحات البيانات**: افتح مشكلة باستخدام قالب "data-correction".
- **تحليل جديد**: قدّم طلب سحب مع نتائجك.
- **تقارير الأخطاء**: استخدم قالب تقرير الأخطاء.

---

## مصادر البيانات

- **GitHub API** (REST v3 + GraphQL v4): بيانات المستودعات وعداد النجوم.
- **Star History**: التحقق من بيانات النجوم التاريخية.
- **GitHub Trending**: المستودعات الرائجة يوميًا/أسبوعيًا.
- **التحقق اليدوي**: مراجعة مرجعية من مصادر متعددة.

---

## الرخصة

هذا المشروع مرخص بموجب رخصة MIT — راجع [LICENSE](LICENSE) للتفاصيل.

**المؤلف**: [liangzhengtao](https://github.com/liangzhengtao)
