# GitHub Profile V2.1 — Futuristic Interactive Bento Design System

> Architectural specification for `KrishMistry18/KrishMistry18` (`feat/github-profile-v2`), combining **Concept A (Futuristic Engineering Dashboard)** and **Concept B (Modern Bento Portfolio)** within strict GitHub Flavored Markdown (GFM) and Camo SVG constraints.

---

## 1. Hybrid Design System Palette

### Dark Mode (GitHub Dark Default)
| Token | Hex | Role |
|---|---|---|
| Background | `#0D1117` | Primary canvas & recessed inner containers |
| Surface | `#161B22` | Bento cards, header plates, stat panels |
| Border | `#30363D` | 1px card strokes, grid lines, dividers |
| Primary Accent | `#00D4FF` | Hero anchor, primary metrics, AI/ML highlights |
| Secondary Accent | `#58A6FF` | Links, anchor navigation, secondary traces |
| Violet Accent | `#A78BFA` | AI Infrastructure & Research prototype (`MediShelfAI`) cards |
| Teal Accent | `#2DD4BF` | Mobile / Human-Centered Technology (`HemiSphere`, `NSS`) |
| Success | `#3FB950` | Availability dot, completed internship/leadership states |
| Primary Text | `#F0F6FC` | Headings, key metric numerals, card titles |
| Secondary Text | `#8B949E` | Concise descriptions, monospaced captions |

### Light Mode (Accessible Paired Equivalent)
| Token | Hex | Role |
|---|---|---|
| Background | `#FFFFFF` | Primary canvas & recessed inner containers |
| Surface | `#F6F8FA` | Bento cards, header plates, stat panels |
| Border | `#D0D7DE` | 1px card strokes, grid lines, dividers |
| Primary Accent | `#007A99` | Hero anchor, primary metrics, AI/ML highlights (`>= 4.9:1` contrast) |
| Secondary Accent | `#0969DA` | Links, anchor navigation, secondary traces |
| Violet Accent | `#7C3AED` | AI Infrastructure & `MediShelfAI` accents |
| Teal Accent | `#0F766E` | Mobile / Human-Centered Technology accents |
| Success | `#1A7F37` | Availability dot, completed states |
| Primary Text | `#1F2328` | Headings, key metric numerals, card titles |
| Secondary Text | `#59636E` | Concise descriptions, monospaced captions |

---

## 2. Typography & Content Reduction Strategy

- **Branding & Display (Inside Custom SVGs):** System geometric sans-serif (`'Segoe UI', -apple-system, BlinkMacSystemFont, Helvetica, Arial, sans-serif`) for names and titles; never relies on external `@font-face` downloads at runtime.
- **Engineering Labels & Telemetry:** System monospace (`ui-monospace, SFMono-Regular, Consolas, 'Liberation Mono', Menlo, monospace`).
- **40–50% Visible Text Reduction:**
  - Eliminate identity duplication beneath the hero (keep one concise `alt` + screen-reader-accessible summary, without repeating full bio lines).
  - Target **30–60 visible words** per featured project card; place architectural deep dives inside `<details><summary>` disclosures.
  - Collapse all **15 secondary repositories** inside 4 domain-grouped `<details>` accordions.
  - Collapse **8 grouped learning credentials** inside 3 domain `<details>` accordions.

---

## 3. Verified GitHub Anchor Navigation Map

GitHub generates heading slugs by lowercasing, removing punctuation (`/` becomes empty, turning ` / ` into `--`), and replacing spaces with hyphens. Recommended clean V2.1 headings avoid `/` ambiguity so slugs are 100% predictable:

| Nav Label | Recommended Heading (`##`) | Verified GitHub Anchor |
|---|---|---|
| About | `## About` | `#about` |
| Projects | `## Featured Projects` | `#featured-projects` |
| Experience | `## Professional Journey` | `#professional-journey` |
| Skills | `## Technical Arsenal` | `#technical-arsenal` |
| Leadership | `## Leadership & Social Impact` | `#leadership--social-impact` |
| Achievements | `## Achievements & Credentials` | `#achievements--credentials` |
| Activity | `## GitHub Activity` | `#github-activity` |
| Contact | `## Connect` | `#connect` |

---

## 4. GitHub-Native Interactivity vs. Conceptual-Only Features

| Component | Implementation Mechanism | GitHub Compatibility |
|---|---|---|
| **Animated Hero SVG** | Pure SVG SMIL `<animate>` / `<animateTransform>` + `@media (prefers-reduced-motion: reduce)` inside self-contained `hero-v2-{dark,light}.svg` | **True GitHub-Native** (renders in `<img>` / `<picture>` via Camo without JS) |
| **Dark / Light Theme Switching** | `<picture><source media="(prefers-color-scheme: dark|light)">` | **True GitHub-Native** |
| **Clickable Navigation Strip** | Markdown/HTML `<a href="#slug">` links | **True GitHub-Native** |
| **Clickable Project Screenshot Cards** | `<a href="..."><img src="./assets/projects/..." /></a>` inside 2-column GFM/HTML table | **True GitHub-Native** |
| **Expandable Project, Internship, Directory & Credential Panels** | `<details><summary>...</summary>...</details>` | **True GitHub-Native** |
| **Clickable Tech Stack Icons** | `<a href="https://docs..."><img src="..." alt="..." /></a>` (Skill Icons / Simple Icons / local SVGs) | **True GitHub-Native** |
| **Dynamic Analytics Cards** | `streak-stats.demolab.com` (`cache_bust=1`, `disable_animations=true`), `github-readme-stats`, `activity-graph`, `ghchart`, `trophies`, `komarev` | **True GitHub-Native** |
| **Bento Rounded Card Borders & Hover Elevations** | In **HTML mockups**, CSS `border-radius` & `grid` render directly. In **real GitHub README**, GFM strips `<style>` and `style="..."`, so Bento cards are realized via **self-contained SVG cards** (`rx="12"`) or clean 2-column HTML `<table>` cells with SVG headers/screenshots. | **Requires SVG Cards or Table Cells in GFM** (CSS Grid/hover effects are mockup-only) |

---

## 5. Proposed V2.1 Asset Directory Structure

```text
KrishMistry18/
├── assets/
│   ├── banners/
│   │   ├── hero-dark.svg                 # Preserved V1
│   │   ├── hero-light.svg                # Preserved V1
│   │   ├── hero-v2-dark.svg              # New V2.1 animated-node dark banner
│   │   └── hero-v2-light.svg             # New V2.1 animated-node light banner
│   ├── components/
│   │   ├── highlights-{dark,light}.svg   # 4 profile metric bento tiles (optional SVG strip)
│   │   └── focus-{a,b,c,d}-{dark,light}.svg
│   ├── projects/
│   │   ├── impactglobe-preview.webp      # Captured 1280x720 genuine screenshot
│   │   ├── hemisphere-preview.webp       # Captured mobile screens composite
│   │   ├── crowdpulse-preview.webp       # Captured authorized analysis UI
│   │   ├── medishelf-preview.webp        # Captured non-clinical synthetic demo UI
│   │   ├── transitops-preview.webp       # Captured dashboard UI
│   │   └── heritageguide-preview.webp    # Captured map & itinerary UI
│   ├── icons/
│   │   └── ...                           # Custom monochrome/brand SVG tech icons
│   ├── experience/                       # Authorized org marks (when available)
│   ├── stats/                            # Optional snake SVGs (if workflow approved)
│   ├── angularjs.svg                     # Preserved V1 legacy asset
│   └── instagram.svg                     # Preserved V1 legacy asset
├── docs/
│   ├── profile-design-system.md          # V1 design system (preserved)
│   ├── v2-design-system.md               # V2.1 hybrid design system
│   ├── v2-screenshot-acquisition-plan.md # Genuine screenshot capture runbook
│   └── v2-snake-workflow-proposal.md     # Optional contribution snake proposal
├── .streak                               # Preserved untouched
└── README.md
```
