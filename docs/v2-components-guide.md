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
| **Section Heading Plates** | `assets/components/sections/sec-01-about-{dark,light}.svg` … `sec-08-contact-{dark,light}.svg` | Telemetry visual bar paired with real Markdown `## Heading` for native GitHub anchor generation |
| **Project Identification Labels** | `assets/components/labels/flagship-01-impactglobe-{dark,light}.svg` | Top console bezel strip for engineering-framed project showcase variant |
| **Experience Organization Cards** | `assets/organizations/experience/{orelse,flyrank,inamigos}.webp` | Official owner-supplied logos (`height="44"` aspect-preserved) beside selectable organization title (`OVA × ORELSE`, `FlyRank`, `InAmigos Foundation`), dates, status, and `<details>` highlights |
| **Leadership & Recognition Cards** | `assets/organizations/leadership/{google-gemini.svg,nss.webp,samadhan-2026.svg,cipher-monks.svg}` & `credentials/*.svg` | Authentic Gemini mark & NSS crest + neutral icons until remaining marks are supplied |
| **Technology Category Headers** | `assets/components/tech/cat-{languages,ai-ml}-{dark,light}.svg` | Consistent grouped technology headers above `assets/icons/technologies/*.svg` icon rows |
| **Expandable Disclosure Labels** | Standardized `<details><summary>` convention | `▸ Technical Architecture &amp; Secondary Captures` / `▸ Contribution Highlights &amp; Verified Deliverables` |
| **Contact Footer Banner** | `assets/banners/footer-v2-{dark,light}.svg` | Full-width `760×76` mobile-legible closing engineering plate above selectable contact links |

---

## 6. ImpactGlobe Cinematic Showcase Prototype (Recommended Treatment A vs B)

### Treatment A: Clean Cinematic Screenshot-First Layout *(Recommended)*

Full-width clickable `16:9` cover (`assets/projects/impactglobe/cover.webp`), concise selectable description (`~45` words), compact tech stack strip, source/demo links, and expandable secondary captures + architecture details inside `<details>`:

```markdown
### 01. ImpactGlobe — Interactive Geopolitical & Forex Intelligence Dashboard

<a href="https://impact-globe.vercel.app">
  <img src="./assets/projects/impactglobe/cover.webp" alt="ImpactGlobe 3D Earth globe with Gemini news intelligence panel and live ticker" width="100%" />
</a>

Interactive 3D Earth & 2D intelligence workspace tracking global geopolitical events, USGS seismic overlays, and forex market sentiment in real time.

- **Links:** [Live Demo](https://impact-globe.vercel.app) · [Source Code](https://github.com/KrishMistry18/ImpactGlobe)
- **Stack:** Next.js · TypeScript · Three.js · Leaflet · Firebase Firestore · Google Gemini · Tailwind CSS

<details>
<summary>Technical Architecture & Secondary Captures (Markets & Seismic Overlay)</summary>

- **3D & Geospatial Engine:** Interactive Three.js spherical globe synchronized with Leaflet geospatial views and category/severity filtering.
- **AI & Financial Context:** Google Gemini-assisted event briefs paired with forex sparklines (`EUR/USD`, `USD/CAD`, `GBP/USD`, `USD/JPY`, `AUD/USD`) and live Firestore event updates.

| Forex Markets Panel | USGS Earthquakes Overlay |
|---|---|
| <img src="./assets/projects/impactglobe/screenshot-01.webp" alt="ImpactGlobe Markets Forex Sparklines" width="100%" /> | <img src="./assets/projects/impactglobe/screenshot-02.webp" alt="ImpactGlobe Earthquakes 3D Overlay" width="100%" /> |

</details>
```

### Treatment B: Futuristic Engineering-Framed Layout

Pairs `assets/components/labels/flagship-01-impactglobe-{dark,light}.svg` directly above `./assets/projects/impactglobe/cover.webp` inside a unified telemetry header frame before the selectable card body. **Recommendation:** Adopt **Treatment A** for the final profile because selectable Markdown `###` headings and crisp unframed 16:9 UI screenshots maximize mobile readability (`320px–390px`) without repeating stack labels inside an image bezel.
