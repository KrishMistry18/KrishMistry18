# GitHub Profile Design System — Krish Mistry (`KrishMistry18`)

> Phase 1 architectural specification for transforming `KrishMistry18/KrishMistry18` into a recruiter-focused engineering portfolio.

---

## 1. Design Identity & Core Principles

**Identity:** Premium futuristic engineering portfolio — clean, high-precision, high-signal, and recruiter-scannable.

**Focus Domains:**
- Artificial Intelligence & Machine Learning
- Full-Stack Development & Software Engineering
- AI Infrastructure & Intelligent Systems
- Technology for Social Impact

**Strict Anti-Patterns (Avoid):**
- Excessive emojis or decorative clutter
- Massive Shields.io badge walls
- Random rainbow gradients or mismatched third-party widget themes
- Distracting animations (e.g., typing SVGs)
- Generic developer README templates
- Fake terminal outputs, fabricated metrics, or unverified skill-proficiency percentages
- Locking primary profile content inside images instead of accessible Markdown text

---

## 2. Color Palette

All custom SVG assets and visual components must adhere strictly to these paired GitHub-native themes.

### Dark Theme

| Token | Hex | Usage |
|---|---|---|
| Primary Accent | `#00D4FF` | Key highlights, primary role text, active focal nodes, primary rule accents |
| Secondary Accent | `#58A6FF` | Links, secondary circuit paths, subtle highlights |
| Background | `#0D1117` | Primary canvas base matching GitHub Dark Default |
| Surface | `#161B22` | Cards, metadata pills, elevated containers |
| Border | `#30363D` | 1px dividers, container outlines, subtle grid lines |
| Primary Text | `#F0F6FC` | Headings, name display, high-emphasis labels |
| Secondary Text | `#8B949E` | Subtitles, metadata captions, supporting descriptions |
| Success Accent | `#3FB950` | Active/academic status indicator dot, verified states |

### Light Theme

| Token | Hex | Usage |
|---|---|---|
| Primary Accent | `#007A99` | Key highlights, primary role text, active focal nodes, primary rule accents |
| Secondary Accent | `#0969DA` | Links, secondary circuit paths, subtle highlights |
| Background | `#FFFFFF` | Primary canvas base matching GitHub Light Default |
| Surface | `#F6F8FA` | Cards, metadata pills, elevated containers |
| Border | `#D0D7DE` | 1px dividers, container outlines, subtle grid lines |
| Primary Text | `#1F2328` | Headings, name display, high-emphasis labels |
| Secondary Text | `#59636E` | Subtitles, metadata captions, supporting descriptions |
| Success Accent | `#1A7F37` | Active/academic status indicator dot, verified states |

---

## 3. Typography Approach

GitHub Markdown strips custom `@font-face` and external stylesheet imports, and SVG renderers (including GitHub's Camo proxy and browser engines) cannot rely on external web fonts at runtime.

- **Markdown Body:** Uses GitHub's native UI font stack with structured hierarchy:
  - Numbered `##` section headings (`01 / Section Title` through `11 / Section Title`, below the unnumbered Hero Banner & Professional Links header)
  - Concise lead sentences, scannable tables, and `<details>` disclosures where appropriate
- **SVG Sans-Serif Stack:**
  ```text
  'Segoe UI', -apple-system, BlinkMacSystemFont, 'Helvetica Neue', Arial, sans-serif
  ```
- **SVG Monospace Stack:**
  ```text
  ui-monospace, 'SFMono-Regular', Consolas, 'Liberation Mono', Menlo, monospace
  ```
- **Typographic Hierarchy in Vector Assets:**
  - Display Name: `44px`, weight `700`, `letter-spacing: 3.5`
  - Primary Role Line: `20px`, weight `600`, `letter-spacing: 0.4`
  - Domain Subtitle: `16px`, weight `400`, `letter-spacing: 0.25`
  - Metadata / Credential Pill: `12.5px`, weight `500`, `letter-spacing: 0.3` (monospace)

---

## 4. Banner Dimensions & Vector Specifications

- **Hero Banner Files:**
  - `assets/banners/hero-dark.svg`
  - `assets/banners/hero-light.svg`
- **Canvas & Aspect Ratio:** `viewBox="0 0 1200 300"`, `width="1200"`, `height="300"` (`4:1` wide responsive ratio).
- **Safe Text Zone:** Left-aligned at `x="92"` (anchored by a `4px` vertical gradient bar at `x="64"`), ending well before `x="720"` to guarantee zero overlap with right-side circuit topology graphics (`x="730"`–`1158`).
- **Visual Elements:**
  - Subtle `40x40` technical blueprint grid faded horizontally via SVG `<mask>`
  - Corner calibration ticks (`12px` legs)
  - Minimal PCB/circuit bus traces and concentric hexagonal AI-core node
  - Verified hero copy only (no fabricated counts or metrics)
- **SVG Hygiene Rules:**
  - Pure XML + presentation attributes only (no `<script>`, no event handlers, no `<foreignObject>`, no external `<image>` or font URLs, no `<style>` dependency required).

---

## 5. Dark / Light Mode Strategy

All themed visual assets embedded in `README.md` must use GitHub's native `<picture>` element with `prefers-color-scheme` media queries and relative repository paths:

```html
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/banners/hero-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/banners/hero-light.svg" />
  <img alt="Krish Mistry — AI/ML Developer | Full-Stack Engineer" src="./assets/banners/hero-dark.svg" width="100%" />
</picture>
```

**Rules:**
- Every themed asset requires matching `-dark` and `-light` variants with identical geometry and typography.
- Any third-party stats widgets retained or replaced in Phase 2+ must either use `<picture>` dual-theme sources or self-hosted/generated dual-theme SVGs so light-mode users never see mismatched dark-only cards.

---

## 6. Asset Organization & Naming Conventions

### Planned Repository Layout

```text
KrishMistry18/
├── assets/
│   ├── banners/            # Wide hero & section header banners (Phase 1+)
│   │   ├── hero-dark.svg
│   │   └── hero-light.svg
│   ├── icons/              # Custom minimal section/tech icons (created when populated)
│   ├── projects/           # Project thumbnails/architecture diagrams (created when populated)
│   ├── experience/         # Role/organization marks if verified (created when populated)
│   ├── certifications/     # Verified certification badges/cards (created when populated)
│   ├── social/             # Custom dual-theme social link pills (created when populated)
│   ├── stats/              # Generated or dual-theme stat cards (created when populated)
│   └── decorative/         # Subtle section dividers or grid accents (created when populated)
├── docs/
│   └── profile-design-system.md
└── README.md
```

> **Note:** Subdirectories under `assets/` are created only as verified assets are added in subsequent phases — no empty placeholder directories or stub files are committed. Existing legacy files (`assets/angularjs.svg`, `assets/instagram.svg`) are preserved untouched during Phase 1 and will be evaluated for replacement or removal during Phase 2+.

### Naming Conventions
- Use lowercase `kebab-case` for all directories and files.
- Append `-dark` or `-light` before the extension for theme-paired assets (e.g., `hero-dark.svg`, `hero-light.svg`).
- Reference all repository assets via relative paths (`./assets/...`) rather than raw external `githubusercontent.com` URLs so branch previews render accurately.

---

## 7. Section Hierarchy & Icon Guidelines

- **Section Numbering:** Unnumbered Hero Banner & Professional Links header followed by consistent zero-padded section headings (`01 / About Me` through `11 / Connect With Me`) to reinforce technical structure and scannability.
- **Icon Guidelines:**
  - Prefer clean monochrome or two-tone custom SVGs (`#00D4FF`/`#8B949E` dark, `#007A99`/`#59636E` light) or crisp typographic markers over dense emoji strings.
  - Keep badge usage limited to high-value navigation/social links and concise project stack tags; avoid 30+ badge walls in the Technical Toolkit section (prefer structured Markdown tables or grouped category rows).

---

## 8. Accessibility & GitHub Rendering Constraints

### Accessibility Requirements
- Every `<img>` in `README.md` must include meaningful `alt` text.
- Every standalone `.svg` asset must include `role="img"`, `aria-labelledby`, `<title>`, and `<desc>`.
- Minimum WCAG AA text contrast against background/surface fills (`>= 4.5:1` for normal text, `>= 3:1` for large headings).
- All biographical, project, experience, skill, and contact information must exist as selectable Markdown text in `README.md` (not solely inside SVG/PNG graphics).

### GitHub Rendering Limitations
GitHub Flavored Markdown (GFM) sanitizes HTML and proxies images through Camo. Therefore, `README.md` must **not** rely on:
- `<script>` tags or JavaScript execution
- External `<link rel="stylesheet">` or `<style>` blocks
- Embedded React components or Tailwind CSS utility classes
- `<iframe>`, `<video>` embeds (except supported asset links), or unsupported HTML tags
- Arbitrary inline `style="..."` CSS (GitHub strips `style` attributes)
- External web fonts loaded at runtime

**Supported HTML in GFM:** `<div>`, `<p>`, `<picture>`, `<source>`, `<img>`, `<a>`, `<table>`, `<thead>`, `<tbody>`, `<tr>`, `<th>`, `<td>`, `<details>`, `<summary>`, `<br/>`, `<hr/>`, `<sub>`, `<sup>`, `<code>`, and `align="center"` / `width` / `height` attributes where supported. Always leave a blank line inside block HTML tags when mixing Markdown syntax.

---

## 9. Planned Final README Structure (Phases 2–6)

The redesigned `README.md` follows an unnumbered **Hero Banner and Professional Links** header plus an 11-section numbered architecture (`01 / ...` – `11 / ...`) once all verified content is populated in subsequent phases:

| # | Section | Purpose & Content Scope |
|---|---|---|
| **Header** | **Hero Banner and Professional Links** | Dual-theme `<picture>` hero banner + selectable role positioning + restrained professional links (Portfolio, LinkedIn, Email) prioritized above secondary social links (Instagram, Discord). |
| **01** | **About Me** | Crisp, recruiter-focused engineering narrative covering AI/ML, Full-Stack systems, AI Infrastructure, social-impact leadership, and 2023–2027 academic standing. |
| **02** | **Current Engineering Focus** | Four structured engineering interest areas (AI/ML, AI Infrastructure & Intelligent Systems, Full-Stack & Software Engineering, Human-Centered Technology). |
| **03** | **Professional Experience** | Reverse-chronological completed internships with verified dates, roles, tracks, highlights, and public work repositories. |
| **04** | **Featured Engineering Projects** | Six flagship repositories with verified descriptions, problem framing, technical contributions, accurate tech stacks (sourced from each repo), and verified/documented demo links. |
| **05** | **Explore More Projects** | Compact, scannable domain-grouped directory of secondary public repositories (`AI/ML`, `Full-Stack`, `Mobile/Desktop/Extensions`, `Academic/Practice`) without duplicating featured entries. |
| **06** | **Technical Toolkit** | Categorized capability matrix (`A`–`H`) pairing restrained `flat-square` core badges with selectable Markdown skill lists across languages, AI/ML, frontend/mobile, backend, data services, geospatial, tooling, and HCI/design. |
| **07** | **Leadership & Social Impact** | Verified student leadership roles (Google Student Ambassador, former NSS Head, Samadhan 2026 Ideathon Director, Cipher Monks Team Leader) with exact scopes and tenures. |
| **08** | **Achievements & Recognition** | Verified competition awards, professional recommendations, NSS service recognition, and formal participation records. |
| **09** | **Selected Certifications & Professional Learning** | Domain-grouped coursework, job simulations, and workshop/bootcamp completions with honest recognition classifications. |
| **10** | **GitHub Activity & Analytics** | Dual-theme (`prefers-color-scheme`) widgets covering contribution streak, GitHub statistics & most used languages, contribution activity graph, contribution heatmap, and GitHub trophies. |
| **11** | **Connect With Me** | Direct collaboration invitation, prioritized professional/social links, restrained profile footer, and `flat-square` profile view counter. |
