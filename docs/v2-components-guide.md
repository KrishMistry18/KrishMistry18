# GitHub Profile V2.3 — Interactive Visual Component System & ImpactGlobe Prototype

> Reusable GitHub-native visual foundation on local branch `feat/github-profile-v2`. Every component uses strictly GFM-supported HTML (`<picture>`, `<a>`, `<details>`, `<summary>`, responsive `<img>`), zero custom JavaScript, and dual-theme (`prefers-color-scheme: dark | light`) switching.

---

## 1. Dual-Theme Animated Hero Banner + Static Fallback

- **Dark Animated:** `./assets/banners/hero-v2-dark.svg` (`1200×340`, SMIL orbital rings, neural circuit signal packets, availability beacon, role cycle indicators, `@media (prefers-reduced-motion: reduce)` rule)
- **Light Animated:** `./assets/banners/hero-v2-light.svg`
- **Static Fallbacks:** `./assets/banners/hero-v2-static-dark.svg`, `./assets/banners/hero-v2-static-light.svg`

```html
<div align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/banners/hero-v2-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/banners/hero-v2-light.svg" />
  <img alt="Krish Mistry — AI/ML Developer &amp; Full-Stack Engineer | AI Infrastructure &amp; Intelligent Systems" src="./assets/banners/hero-v2-static-dark.svg" width="100%" />
</picture>
</div>
```

---

## 2. Selectable Anchor Navigation Strip

Uses clean Markdown/HTML anchor links mapped directly to GitHub's native heading slugs (verified without `/` punctuation ambiguity):

```html
<p align="center">
  <a href="#about"><strong>About</strong></a> &nbsp;&middot;&nbsp;
  <a href="#featured-projects"><strong>Projects</strong></a> &nbsp;&middot;&nbsp;
  <a href="#professional-journey"><strong>Experience</strong></a> &nbsp;&middot;&nbsp;
  <a href="#technical-arsenal"><strong>Skills</strong></a> &nbsp;&middot;&nbsp;
  <a href="#leadership--social-impact"><strong>Leadership</strong></a> &nbsp;&middot;&nbsp;
  <a href="#achievements--credentials"><strong>Achievements</strong></a> &nbsp;&middot;&nbsp;
  <a href="#github-activity"><strong>Activity</strong></a> &nbsp;&middot;&nbsp;
  <a href="#connect"><strong>Contact</strong></a>
</p>
```

---

## 3. Profile Highlights (4-Tile Responsive Bento Strip)

Four clickable `280×112` SVG cards wrapping cleanly from 4-across (`1440px`) → `2×2` (`320px–768px`) at `width="230"` (`152` min readability check verified at `320px`):
- `assets/components/highlights/metric-projects-{dark,light}.svg` → **21 Showcased Projects** (`#featured-projects`)
- `assets/components/highlights/metric-internships-{dark,light}.svg` → **3 Completed Internships** (`#professional-journey`)
- `assets/components/highlights/metric-volunteers-{dark,light}.svg` → **50+ Volunteers Led** (`#leadership--social-impact`)
- `assets/components/highlights/metric-award-{dark,light}.svg` → **2nd Prize — Colloquium '25** (`#achievements--credentials`)

---

## 4. Engineering Focus Bento (4-Card Domain Grid)

Four clickable `560×190` dual-theme cards (`width="48%"` desktop / stacking cleanly inside responsive `<div align="center">` containers, paired with selectable summary text for accessibility):
- `focus-ai-ml-{dark,light}.svg` — Artificial Intelligence & Machine Learning
- `focus-ai-infra-{dark,light}.svg` — AI Infrastructure & Intelligent Systems
- `focus-fullstack-{dark,light}.svg` — Full-Stack & Software Engineering
- `focus-social-{dark,light}.svg` — Human-Centered Technology

---

## 5. Reusable Section, Organization & Technology Components

| Component Type | Repository Assets | Usage Pattern |
|---|---|---|
| **Section Heading Icons** | `assets/components/icons/sec-icon-{about,projects,experience,skills,leadership,achievements,activity,connect}-{dark,light}.svg` | Minimal `24×24` dual-theme inline SVG icon paired with non-breaking space (`&nbsp;`) inside real Markdown `##` headings (preserving GitHub anchor slugs); replaces bulky V2.1–V2.9 `sec-01..08` telemetry header bars |
| **Directory & Category Icons** | `assets/components/icons/cat-icon-{flagship,ai,code,device,book,data,db}-{dark,light}.svg` | Minimal `24×24` inline icons (`18×18` rendered) for compact project directory, credential accordion, and flagship expansion `<summary>` headers |
| **Colorful Tech Badges** | `assets/badges/for-the-badge/*.svg` (`32` verified skills) | Original `for-the-badge` height-`28` local SVG badges organized across 6 verified categories (`Languages`, `Frontend & Mobile`, `Backend`, `Databases`, `Cloud & DevOps`, `AI & Data Science`); `>= 4.5:1` contrast verified; excludes unverified `Angular`, `AngularJS`, `AWS`, `Jenkins` |
| **Experience Organization Cards** | `assets/organizations/experience/{orelse,flyrank,inamigos}.webp` | Clean résumé-style blocks pairing official owner-supplied logos (`height="24"`) directly above selectable organization name, verified role, exact dates, Completed status, concise summary, and `<details>` deliverables |
| **Leadership & Recognition Cards** | `assets/organizations/leadership/{google-gemini.svg,nss.webp,samadhan-2026.svg,cipher-monks.svg}` & `credentials/*.svg` | Authentic Gemini mark & NSS crest + neutral icons on `2×2` visual Bento cards (`lead-01..04`, `ach-01..04`) paired with concise `<details>` evidence notes |
| **Contact Footer Banner** | `assets/banners/footer-v2-{dark,light}.svg` | Full-width `760×76` mobile-legible closing engineering plate above selectable contact links |

---

## 6. Side-by-Side Flagship Showcase Layout (V2.10)

Displays **ImpactGlobe** and **HemiSphere** side by side on desktop (`<table width="100%"><tr><td width="50%" valign="top">`, `width="378"` clickable `16:9` covers), with **CrowdPulse**, **MediShelfAI**, **TransitOps**, and **HeritageGuide** grouped inside a single expandable disclosure (`2×2` table rows inside `<details>`) for compact visual scanability and preserved non-clinical disclaimers / provenance labels.
