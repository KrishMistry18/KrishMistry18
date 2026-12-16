# V2.2 Visual Asset Manifest & Verification Log

> Updated on local branch `feat/github-profile-v2` (V2.3 Interactive Visual Foundation + Owner-Supplied Visual Assets).  
> Strict authenticity policy: every project screenshot was captured from a live authorized deployment, executed local application with synthetic fixtures, or provided directly by the project owner. No AI-generated screenshots, fabricated logos, or bypassed authentication screens exist in this repository.

---

## 1. Featured Project Assets (`assets/projects/`)

> **Selected Cover Style:** **Variant A (Clean Screenshot-First Cover)** — `1280×720` (`16:9`) WebP with `#0D1117` hairline framing (`#30363D` `1px` border), preserving full aspect ratio (`1440×900` → centered `1114×696` or edge-fitted without cropping UI controls) so application interfaces remain readable down to `320px` mobile screens without duplicating card titles inside the graphic.

| Filename | Project | Asset Type | Original Source | Capture Method | Original Dim | Optimized Dim | Size | Licensing / Usage Notes | Privacy Review | Verification Status |
|---|---|---|---|---|---|---|---|---|---|---|
| `assets/projects/impactglobe/cover.webp` | ImpactGlobe | Genuine UI Screenshot | `https://impact-globe.vercel.app` (3D Globe + Gemini News Feed) | Headless Chrome Playwright (`1440×900`, WebGL enabled) | `1440×900` (`461.8 KB`) | `1280×720` | `41.2 KB` | Owner project UI | Public simulated news/market feed; zero keys or browser chrome | **Verified Live** |
| `assets/projects/impactglobe/screenshot-01.webp` | ImpactGlobe | Genuine UI Screenshot | `https://impact-globe.vercel.app` (`MARKETS` Forex Sparklines) | Headless Chrome Playwright (`1440×900`, WebGL enabled) | `1440×900` (`542.5 KB`) | `1280×720` | `41.4 KB` | Owner project UI | Public market pairs only | **Verified Live** |
| `assets/projects/impactglobe/screenshot-02.webp` | ImpactGlobe | Genuine UI Screenshot | `https://impact-globe.vercel.app` (USGS Earthquakes 3D Overlay) | Headless Chrome Playwright (`1440×900`, WebGL enabled) | `1440×900` (`389.4 KB`) | `1280×720` | `31.6 KB` | Owner project UI (2D Map mode omitted due to CartoDB `API KEY REQUIRED` tiles) | Public USGS earthquake feed | **Verified Live** |
| `assets/projects/hemisphere/cover.webp` | HemiSphere | Owner-Supplied Flutter Web Map Cover | Owner upload (`hemisphere.webp` / `1024×512`) | Browser URL bar cropped (`y=27`, unscaled `1024×485` pixels centered on `16:9` `#0D1117` canvas) | `1024×512` (`101.3 KB`) | `1088×612` | `84.7 KB` | Owner project UI — labeled accurately as Flutter web application preview (`Map` & incident pins); does not claim native Android TFLite or SOS verification | Neighborhood map & marker view; zero personal emails or raw coordinates | **Verified Owner Asset (Flutter Web Preview)** |
| `assets/projects/hemisphere/screenshot-01.webp` | HemiSphere | Genuine Mobile-Viewport Auth Preview | `https://hemisphere-dev.vercel.app` | Headless Chrome (`412×915` @ 2x DPR) | `824×1830` (`393.2 KB`) | `824×1830` | `68.8 KB` | Optional secondary Flutter Web Sign-In screen | Zero user PII | **Verified Live (Secondary Auth Screen)** |
| `assets/projects/crowdpulse/cover.webp` | CrowdPulse | Owner-Supplied Live Analysis Cover | Owner upload (`CrowdPulse.webp` / `1024×513`) | Browser URL bar cropped (`y=30`, unscaled `1024×483` pixels centered on `16:9` `#0D1117` canvas) | `1024×513` (`82.3 KB`) | `1088×612` | `60.7 KB` | Owner-supplied live analysis stream UI (`Group` boxes, `#160..#185` IDs, Density `35`, Avg Flow `3.44 m/s`, Chaos `1.50`, `NORMAL`) treated strictly as a demo snapshot, not a benchmark | Non-identifiable monochrome overhead stream snapshot | **Verified Owner Asset (Snapshot Available)** |
| `assets/projects/medishelfai/cover.webp` | MediShelfAI | Genuine Local App Screenshot | Local FastAPI (`127.0.0.1:8000`) + Vite (`localhost:5173/scan`) | Playwright upload of synthetic repo fixture (`ml/datasets/test/atorvastatin_20mg_tablet/pkg_021.jpg`) + MobileNetV3 + EasyOCR inference (`POST /api/scan 200 OK`) | `1440×900` (`188.7 KB`) | `1280×720` | `63.2 KB` | Educational, non-clinical research prototype UI | Synthetic test packaging photo only; zero real patient data | **Verified Local** |
| `assets/projects/medishelfai/screenshot-01.webp` | MediShelfAI | Genuine Local App Screenshot | Local Vite (`localhost:5173/scan`, scrolled Evidence panel) | Playwright scroll showing MobileNetV3 confidence & EasyOCR label text | `1440×900` (`141.9 KB`) | `1280×720` | `64.0 KB` | Educational, non-clinical research prototype UI | Synthetic test fixture OCR | **Verified Local** |
| `assets/projects/medishelfai/screenshot-02.webp` | MediShelfAI | Genuine Local App Screenshot | Local Vite (`localhost:5173/assessment`) | Playwright preset scenario (`Humulin Insulin: Transit Excursion 12°C, 3h`, `POST /api/v1/storage-risk/predict 200 OK`) | `1440×900` (`149.9 KB`) | `1280×720` | `68.6 KB` | Non-clinical deterministic USP rules + GBDT kinetic prototype | Preset educational simulation only | **Verified Local** |
| `assets/projects/transitops/cover.webp` | TransitOps | Genuine Live UI Screenshot | `https://transit-ops-mu-liard.vercel.app/` (`Overview` Command Centre) | Playwright using public on-page `ADMIN DEMO` sign-in (`admin@transitops.com`) | `1440×900` (`86.7 KB`) | `1280×720` | `35.7 KB` | Owner project UI (toast dismissed; live RTDB currently has `0` seeded records) | Public demo account (`TransitOps Admin`); zero private driver PII | **Verified Live (Empty RTDB)** |
| `assets/projects/transitops/screenshot-01.webp` | TransitOps | Genuine Live UI Screenshot | `https://transit-ops-mu-liard.vercel.app/` (Dark Console Auth Portal) | Playwright (`1440×900`) | `1440×900` (`582.9 KB`) | `1280×720` | `34.2 KB` | Owner project UI | Public demo credentials displayed intentionally by site | **Verified Live** |
| `assets/projects/transitops/screenshot-02.webp` | TransitOps | Genuine Live UI Screenshot | `https://transit-ops-mu-liard.vercel.app/analytics` | Playwright Admin Demo navigation | `1440×900` (`60.0 KB`) | `1280×720` | `26.2 KB` | Owner project UI (`0` seeded fleet records in live RTDB) | Zero private driver/financial records | **Verified Live (Empty RTDB)** |
| `assets/projects/heritageguide/cover.webp` | HeritageGuide | Genuine Live UI Screenshot | `https://heritage-guide.vercel.app/` (Leaflet/OSM Discovery Map) | Playwright (`1440×900`, tiles loaded) | `1440×900` (`627.2 KB`) | `1280×720` | `100.3 KB` | Owner project UI (`© OpenStreetMap contributors` attribution preserved) | Zero real bookings or user PII | **Verified Live** |
| `assets/projects/heritageguide/screenshot-01.webp` | HeritageGuide | Genuine Live UI Screenshot | `https://heritage-guide.vercel.app/` (`Pathfindr` Multi-City Itinerary) | Playwright (`1440×900`) | `1440×900` (`490.3 KB`) | `1280×720` | `40.2 KB` | Owner project UI | Generic form inputs only | **Verified Live** |
| `assets/projects/heritageguide/screenshot-02.webp` | HeritageGuide | Genuine Live UI Screenshot | `https://heritage-guide.vercel.app/` (`Roamly` Keyword Travel Assistant) | Playwright (`1440×900`) | `1440×900` (`380.1 KB`) | `1280×720` | `27.3 KB` | Owner project UI (keyword-driven assistant) | Static greeting state only | **Verified Live** |

*(Raw full-resolution PNG captures `1440×900` / `824×1830` are preserved outside Git in `<artifactDir>/scratch/raw_captures/` for future portfolio website use.)*

---

## 2. Organization & Credential Visual Assets (`assets/organizations/`)

> Official organization marks are used **only** where authentic vector marks are available under open icon distributions (`Simple Icons` CC0 paths, informational attribution only without implying employment or endorsement). All other entities use clearly differentiated **neutral engineering/service vector icons** (`48×48` SVG on `#161B22` surface) — never imitating or redrawing proprietary company trademarks. Zero original certificate images containing QR codes, signatures, or credential IDs are stored.

| Filename | Organization / Achievement | Asset Type | Original Source | Dimensions | Size | Usage / Attribution Notes | Verification Status |
|---|---|---|---|---|---|---|---|
| `assets/organizations/experience/orelse.webp` | OVA × ORELSE (ORELSE mark) | Official Owner-Supplied Logo | Owner upload (`image(20261215-112906).webp`) | `345×345` WebP (`1:1` padded) | `6.6 KB` | Official ORELSE logo (`321×310` unscaled) preserved intact; pair with selectable `"OVA × ORELSE"` text (do not invent an OVA mark) | **Verified Owner Logo** |
| `assets/organizations/experience/flyrank.webp` | FlyRank AI | Official Owner-Supplied Logo | Owner upload (`image(20261215-112643).webp`) | `481×319` WebP (`3:2` padded) | `6.8 KB` | Official FlyRank AI logo (`469×307` unscaled) preserved intact without stretching or recoloring | **Verified Owner Logo** |
| `assets/organizations/experience/inamigos.webp` | InAmigos Foundation | Official Owner-Supplied Logo | Owner upload (`image(20261215-112744).webp`) | `298×298` WebP (`1:1` padded) | `9.0 KB` | Official InAmigos Foundation logo (`277×278` unscaled) preserved intact | **Verified Owner Logo** |
| `assets/organizations/leadership/google-gemini.svg` | Google Gemini Student Ambassador Program | Official Brand Icon (Badge) | Simple Icons (`googlegemini`, `#8E75B2`) | `48×48` SVG | `0.67 KB` | CC0 SVG geometry; attribution only (does not imply Google employment/endorsement) | **Official Mark** |
| `assets/organizations/leadership/nss.webp` | National Service Scheme (SFIT) | Official Owner-Supplied Crest | Owner upload (`image(20261215-112828).webp`) | `225×225` WebP (`1:1` padded) | `14.0 KB` | Official NSS emblem (`213×210` unscaled) preserved intact in theme-safe rounded border | **Verified Owner Logo** |
| `assets/organizations/leadership/samadhan-2026.svg` | Samadhan 2026 Ideathon | Neutral Vector Icon | In-house SVG | `48×48` SVG | `0.73 KB` | Neutral ideation bulb icon | **Neutral Placeholder (Event Graphic Missing)** |
| `assets/organizations/leadership/cipher-monks.svg` | Cipher Monks | Neutral Vector Icon | In-house SVG | `48×48` SVG | `0.54 KB` | Neutral code brackets icon | **Neutral Placeholder (Team Logo Missing)** |
| `assets/organizations/credentials/anthropic.svg` | Anthropic Academy (6 Courses) | Official Brand Icon (Badge) | Simple Icons (`anthropic`, `#D97757`) | `48×48` SVG | `0.51 KB` | CC0 SVG geometry; attribution for 6 verified courses only | **Official Mark** |
| `assets/organizations/credentials/google-cloud.svg` | Google Cloud GenAI Academy APAC | Official Brand Icon (Badge) | Simple Icons (`googlecloud`, `#4285F4`) | `48×48` SVG | `0.89 KB` | CC0 SVG geometry; learning credential attribution only | **Official Mark** |
| `assets/organizations/credentials/chesscom.svg` | Chess.com India (Autumn 2026) | Official Brand Icon (Badge) | Simple Icons (`chessdotcom`, `#81B64C`) | `48×48` SVG | `0.87 KB` | CC0 SVG geometry; Division 20 participation recognition | **Official Mark** |
| `assets/organizations/credentials/colloquium-25.svg` | Colloquium '25 (2nd Prize) | Neutral Award Icon | In-house SVG | `48×48` SVG | `0.63 KB` | Neutral trophy icon (no private certificate scan) | **Neutral Recognition Icon** |
| `assets/organizations/credentials/flyrank-recommendation.svg` | FlyRank CEO Recommendation | Neutral Commendation Icon | In-house SVG | `48×48` SVG | `0.56 KB` | Neutral commendation document icon | **Neutral Recognition Icon** |
| `assets/organizations/credentials/nss-service.svg` | NSS Leadership & Service | Neutral Service Icon | In-house SVG | `48×48` SVG | `0.56 KB` | Neutral service ribbon icon | **Neutral Recognition Icon** |
| `assets/organizations/credentials/devtown.svg` | DevTown (ML Mastery, Web Auth, NoSQL) | Neutral Education Icon | In-house SVG | `48×48` SVG | `0.59 KB` | Neutral academic cap icon | **Neutral Placeholder (Issuer Logo Missing)** |
| `assets/organizations/credentials/botcampus-ai.svg` | BotCampus AI Workshop | Neutral Workshop Icon | In-house SVG | `48×48` SVG | `0.67 KB` | Neutral agent icon | **Neutral Placeholder (Issuer Logo Missing)** |
| `assets/organizations/credentials/forage.svg` | Forage Data Labeling Simulation | Neutral Simulation Icon | In-house SVG | `48×48` SVG | `0.61 KB` | Neutral checklist icon | **Neutral Placeholder (Issuer Logo Missing)** |
| `assets/organizations/credentials/novitech.svg` | NoviTech R&D Data Analytics | Neutral Analytics Icon | In-house SVG | `48×48` SVG | `0.61 KB` | Neutral trend-chart icon | **Neutral Placeholder (Issuer Logo Missing)** |
| `assets/components/experience/flyrank-metrics-{dark,light}.svg` | FlyRank AI Highlights | Dual-Theme Metric SVG | In-house SVG | `540×68` SVG | `1.89 KB` each | Verified internship counts (`36` assignments, `183+` hrs, `6` Anthropic courses) | **Verified V2.5 Component** |

---

## 3. Technology Icon Library (`assets/icons/technologies/` — 62 Icons)

- **Scope Check:** Matches all 8 verified V1 technology categories (`README.md` Section 06). **Excluded** unverified/unsupported claims: `Angular`, `AngularJS`, `AWS`, and `Jenkins`. Preserved legacy `assets/angularjs.svg` and `assets/instagram.svg` untouched on disk.
- **Format & Theme Safety:** Uniform `48×48` SVG tiles (`#161B22` surface, `#30363D` border, accessible contrast colors) guaranteeing crisp legibility on both GitHub Dark (`#0D1117`) and GitHub Light (`#FFFFFF`).
- **Simple Icons (52 files, CC0-1.0 geometry via `cdn.simpleicons.org` / `simple-icons` npm):** `python.svg`, `java.svg` (`openjdk`), `javascript.svg`, `typescript.svg`, `c.svg`, `cplusplus.svg`, `dart.svg`, `tensorflow.svg`, `pytorch.svg`, `yolov8.svg` (`yolo`), `opencv.svg`, `scikitlearn.svg`, `pandas.svg`, `numpy.svg`, `gemini.svg` (`googlegemini`), `claude.svg` (`anthropic`), `mcp.svg` (`modelcontextprotocol`), `react.svg`, `nextjs.svg` (`nextdotjs`), `flutter.svg`, `expo.svg`, `html5.svg`, `css3.svg` (`css`), `tailwindcss.svg`, `vite.svg`, `tanstack.svg` (`reactquery`), `fastapi.svg`, `django.svg`, `flask.svg`, `nodejs.svg` (`nodedotjs`), `express.svg`, `socketio.svg` (`socketdotio`), `webrtc.svg`, `postgresql.svg`, `mysql.svg`, `mongodb.svg`, `sqlite.svg`, `firebase.svg`, `supabase.svg`, `threejs.svg` (`threedotjs`), `leaflet.svg`, `mapbox.svg`, `openstreetmap.svg`, `git.svg`, `github.svg`, `docker.svg`, `vercel.svg`, `huggingface.svg`, `jupyter.svg`, `npm.svg`, `googlecloud.svg`, `canva.svg`.
- **Neutral Vector Technology Icons (10 files, in-house geometric glyphs):** `sql.svg`, `tflite.svg`, `mobilenetv3.svg`, `supervision.svg`, `groq.svg`, `reactnative.svg`, `restapis.svg`, `osrm.svg`, `recharts.svg`, `matplotlib.svg`.

---

## 4. Updated Project Readiness & Remaining Optional Items

All **six flagship projects** (`ImpactGlobe`, `HemiSphere`, `CrowdPulse`, `MediShelfAI`, `TransitOps`, `HeritageGuide`) now have genuine application cover imagery ready for V2 integration:

1. **CrowdPulse (`assets/projects/crowdpulse/cover.webp`):** **Resolved** — Owner-supplied live analysis dashboard cover integrated. Authorized local execution is no longer required for cover acquisition; additional secondary hotspot/ROI screenshots remain optional.
2. **HemiSphere (`assets/projects/hemisphere/cover.webp`):** **Resolved for Flutter Web Preview** — Owner-supplied community map cover integrated alongside the secondary auth capture. Native Android screenshots (`tflite_flutter`, native SOS) remain optional future additions.
3. **TransitOps Populated Demo Fleet Data:** Live Vercel deployment works cleanly (`cover.webp`, `screenshot-01.webp`, `screenshot-02.webp`), though its public Firebase RTDB currently holds `0` seeded vehicles/trips. A separate isolated local instance with clearly labeled synthetic data may be explored later without modifying the live Firebase database.
4. **Remaining Unsupplied Organization Logos (Neutral Icons Retained):** Official permitted marks remain missing locally for **OVA**, **Samadhan 2026**, **Cipher Monks**, **DevTown**, **BotCampus AI**, **Forage**, **NoviTech**, and **Colloquium '25**. Neutral icons stay in place; for **OVA × ORELSE**, `orelse.webp` represents ORELSE alongside selectable `"OVA × ORELSE"` text (no invented OVA logo).

---

## 5. Section 18 — GitHub Responsive Rendering Verification

Measured in headless Chromium using GitHub Primer's actual `.markdown-body table` stylesheet (`display: block; width: max-content; max-width: 100%; overflow: auto`) across four viewports:

| Viewport | `table` (`width="50%"` 2-Col) Cell Width | Embedded Image Rendered Width | Mobile-Safe Stacked Card Width | Assessment |
|---|---|---|---|---|
| `1440px` Desktop | `506px` | `479px` | `1012px` | Crisp 2-column Bento grid; zero overflow |
| `768px` Tablet | `368px` | `341px` | `736px` | Legible 2-column cards |
| `390px` Mobile | `179px` | **`152px`** | **`358px`** | 2-column HTML tables **do not stack** on GitHub Mobile; screenshots shrink to `152px` thumbnails (`42%` of stacked width) with narrow 2–3 word-per-line captions |
| `320px` Small Mobile | `144px` | **`117px`** | **`288px`** | 2-column tables become tiny `117px` thumbnails; `fixed width="480"` causes table cell distortion or horizontal scroll if unbreakable elements appear |

**Recommended GitHub-Compatible Fallback Strategy for V2.3:**  
1. For mobile-first readability across all 6 Featured Projects, prefer **full-width stacked project showcase blocks** (`width="100%"` click-to-demo `<picture>`/`<a><img></a>` + compact inline metadata + `<details>` expandable specs), OR restrict 2-column HTML `<table>` usage strictly to minimal compact image-only pairs (zero long text/badge columns inside table cells) while keeping `<img width="100%" />` inside `<td width="50%">`.

---

## 6. V2.8–V2.10 Final Asset Inventory & Telemetry Provenance Summary

- **Total Local Assets on Disk (`assets/`):** `309` files (`1,247,503 B` / `1.19 MB`) — `290` SVGs (all valid XML, zero scripts/`<foreignObject>`, `<title>` accessibility tags verified on all V2 SVGs & badges) and `19` WebPs (all `< 350 KB`, zero EXIF/XMP metadata).
- **V2.10 Minimal Icons & Original-Style Badges:**
  - `assets/components/icons/` (`30` files, `14,000 B`): `16` section icons (`sec-icon-{about,projects,experience,skills,leadership,achievements,activity,connect}-{dark,light}.svg`) and `14` compact category/disclosure icons (`cat-icon-{flagship,ai,code,device,book,data,db}-{dark,light}.svg`).
  - `assets/badges/for-the-badge/` (`32` files, `47,269 B`): `height="28"` local SVG badges matching the verified V1 skill set across `Languages`, `Frontend & Mobile`, `Backend`, `Databases`, `Cloud & DevOps`, and `AI & Data Science` (`>= 4.5:1` WCAG AA contrast verified; unverified `Angular`, `AngularJS`, `AWS`, `Jenkins` excluded).
- **Preserved V2.8 Components & Badges:**
  - `assets/badges/tech/*.svg` (`65` flat-square badges retained on disk alongside `sec-01..08`, `dir-01..04`, `cred-01..03`, `exp-*`, and `flagship-more` V2.8 graphics).
  - Active `highlights` (`width="198"`, 4-in-1 desktop row), `focus` (`width="404"`, `2×2` desktop grid), `leadership` (`lead-01..04`), `achievements` (`ach-01..04`), and `flyrank-metrics-{dark,light}.svg`.
- **README Local Reference Coverage:** `156` referenced local asset paths, `0` missing files.
- **Preserved Legacy & Control Files:** `.streak`, `assets/angularjs.svg`, and `assets/instagram.svg` remain untouched on disk; `.github/workflows/` does not exist.
- **External Telemetry Providers (Verified HTTP 200 SVG):** `streak-stats.demolab.com` (`cache_bust=1`, `disable_animations=true`), `github-readme-stats-rongronggg9.vercel.app` (`/api` and `/api/top-langs/` with `disable_animations=true` to prevent stagger/loading-ring capture delays), `github-readme-activity-graph-ivory-chi.vercel.app/graph`, `ghchart.rshah.org` & `github-trophies.vercel.app` (both collapsed inside **Additional Insights & Extended Telemetry** with limitation notes), and `komarev.com/ghpvc`.
