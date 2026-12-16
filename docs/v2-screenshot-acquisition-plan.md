# V2.1 Genuine Screenshot Acquisition Plan (6 Featured Projects)

> Strict verification runbook for capturing authentic, privacy-safe application screenshots from the six featured repositories in **exact Section 04 order**. Zero fabricated mock screenshots or real personal/medical data may be used.

---

## Global Capture Standards
- **Primary Format:** `.webp` (fallback `.png` if needed), optimized `< 250 KB` per image.
- **Desktop Viewport & Dimensions:** `1280x720` (`16:9` aspect ratio, `2x` HiDPI optional downsampled cleanly to `1280x720`).
- **Mobile Composite (`HemiSphere`):** `1280x720` dark/neutral studio frame compositing 2–3 authentic `1080x2400` Flutter mobile screens side-by-side.
- **Privacy & Auth Rules:** Use synthetic/seeded demo data only; never expose real API keys, Firebase admin credentials, real user emails/phones, or patient/personal data; never bypass `CrowdPulse` passkey login without owner authorization.

---

## 1. ImpactGlobe (`KrishMistry18/ImpactGlobe`)
- **Existing Deployment:** `https://impact-globe.vercel.app` (verified HTTP `200`).
- **Existing Image Assets:** Earth textures (`public/assets/earth-day.jpg`, `earth-night.jpg`, `earth-topology.png`) and template SVGs — **no UI screenshots**.
- **Local Execution Requirements:** Node.js 18+, `npm install && npm run dev` (`http://localhost:3000`); requires `.env.local` with Firebase client/admin config, `GEMINI_API_KEY`, and Twelve Data API key (or capture directly from live deployment if seeded).
- **Required Authentication:** None for viewing main dashboard.
- **Primary Screenshot:** 3D Three.js interactive globe view with active ripple markers, Gemini AI event modal/feed, and live Forex sparklines panel (`1280x720`).
- **Secondary Screenshot:** 2D Leaflet map switch with environmental overlays (e.g., earthquakes/AQI/wildfires) active.
- **Recommended Viewport & Format:** `1280x720` desktop `.webp` (`< 220 KB`).
- **Privacy Considerations:** Verify no `.env` values or browser console key logs appear; hide browser bookmarks bar.

---

## 2. HemiSphere (`KrishMistry18/Hemisphere`)
- **Existing Deployment:** `https://hemisphere-dev.vercel.app` (Flutter web preview, HTTP `200`).
- **Existing Image Assets:** Map marker SVGs (`assets/images/*.svg`), `assets/images/logo.png`, `assets/images/loginpage.png`, app icons — **no app UI screenshots**.
- **Local Execution Requirements:** Flutter SDK `^3.11.1`, `flutter pub get && flutter run` on Android Emulator / physical device (required for native `tflite_flutter` camera/image inference & `geolocator` GPS); requires `.env` (`GROQ_API_KEY`, `MAPBOX_ACCESS_TOKEN`) + `google-services.json`.
- **Required Authentication:** Firebase Auth test/demo account sign-in.
- **Primary Screenshot:** 3-phone horizontal composite (`1280x720`) showing (a) Community Map + Pins (`flutter_map`/Mapbox), (b) AI Incident/Waste Classification screen, and (c) SOS / Community Hub feed.
- **Secondary Screenshot:** CO₂ Emissions Logger / dark-mode theme showcase.
- **Recommended Viewport & Format:** Mobile `390x844` / Android Emulator frames composited onto a `1280x720` canvas (`.webp`).
- **Privacy Considerations:** Use synthetic test coordinates and dummy demo account names/avatars; never capture real GPS home location or personal Firebase UID/email.

---

## 3. CrowdPulse (`KrishMistry18/CrowdPulse`)
- **Existing Deployment:** `https://krishmistry18-crowdpulse.hf.space/` (redirects to `/login`).
- **Existing Image Assets:** `static/cctv_crowd_bg.jpg` only — **no UI screenshots**.
- **Local Execution Requirements:** Python 3.9+, `pip install -r requirements.txt`, PyTorch, downloaded `yolov8m.pt` weights, `python app.py` (`http://127.0.0.1:5000`).
- **Required Authentication:** **Passkey-protected login** (`app.py` session gate). Owner must provide authorized test passkey or capture locally with authorized credentials — **do not bypass login**.
- **Primary Screenshot:** Authenticated analytics dashboard running on a **public-domain/synthetic crowd stock test clip** showing bounding boxes, user-defined hotspot zone overlay, density/speed/chaos telemetry, and `NORMAL`/`WARNING` state badge (`1280x720`).
- **Secondary Screenshot:** Hotspot ROI configuration / calibration panel.
- **Recommended Viewport & Format:** `1280x720` desktop `.webp`.
- **Privacy Considerations:** Use non-identifiable public-domain test footage only (no private CCTV feeds or identifiable bystanders); mask any passkey input.

---

## 4. MediShelfAI (`KrishMistry18/MediShelfAI`)
- **Existing Deployment:** None (`homepage=''`; Docker Compose & `render.yaml` staging config only).
- **Existing Image Assets:** `ml/artifacts/metrics/confusion_matrix.png` and `ml/datasets/raw/*` packaging test images — **no UI screenshots**.
- **Local Execution Requirements:** Python 3.11+ + Node.js 20+; CPU PyTorch `2.6.0`, `pip install -r backend/requirements.txt`, `npm install`, optional EasyOCR weight download, `npm start` (`http://localhost:8080` UI + `http://127.0.0.1:8000` FastAPI).
- **Required Authentication:** None (`http://localhost:8080` open local UI).
- **Primary Screenshot:** Multimodal Packaging Scanner & Evidence Fusion view using one synthetic/public packaging image (`ml/datasets/test/...`) showing `CONFIRMED` concept retrieval from the 27,326-record catalogue (`1280x720`).
- **Secondary Screenshot:** Bifurcated Storage-Risk Assessment view clearly displaying the educational, non-clinical disclaimer banner and synthetic Arrhenius simulation notice.
- **Recommended Viewport & Format:** `1280x720` desktop `.webp`.
- **Privacy & Ethical Considerations:** Must use repository test fixtures only (zero real patient prescriptions or personal medical photos); preserve visible non-clinical disclaimer.

---

## 5. TransitOps (`KrishMistry18/TransitOps`)
- **Existing Deployment:** `https://transit-ops-mu-liard.vercel.app` (HTTP `200`, title `Overview — TransitOps`).
- **Existing Image Assets:** `public/supply-chain-management.png` icon only — **no UI screenshots**.
- **Local Execution Requirements:** Node.js 18+, `npm install && npm run dev` (`http://localhost:5173`) with Firebase RTDB + Auth config and optional `node setup-admin.mjs && node seed-data.mjs`.
- **Required Authentication:** Firebase Auth (or seeded demo overview if public preview permits read-only overview).
- **Primary Screenshot:** Fleet Overview & Recharts Operations Dashboard showing active vehicle registry, trip dispatch statuses, and fuel/maintenance analytics with seeded mock data (`1280x720`).
- **Secondary Screenshot:** Dispatch / Fuel Intelligence table with CSV/PDF export actions.
- **Recommended Viewport & Format:** `1280x720` desktop `.webp`.
- **Privacy Considerations:** Ensure only seeded synthetic driver/vehicle records (`seed-data.mjs`) are visible; hide real admin email addresses or Firebase keys.

---

## 6. HeritageGuide (`KrishMistry18/HeritageGuide`)
- **Existing Deployment:** `https://heritage-guide.vercel.app/` (HTTP `200`, title `HeritageGuide - Discover India's Heritage`).
- **Existing Image Assets:** `static/heritage-images/*.jpg` landmark photos only — **no UI screenshots**.
- **Local Execution Requirements:** Python 3.11+, `pip install -r requirements.txt`, `firebase_credentials.json` + `.env`, `python manage.py runserver` (`http://127.0.0.1:8000`) or capture from live `heritage-guide.vercel.app`.
- **Required Authentication:** None for map/attraction exploration; Firebase Auth required only for user slot booking/saved itineraries.
- **Primary Screenshot:** Interactive Leaflet + OpenStreetMap city map showing curated Heritage POI markers alongside an OSRM route overlay (`1280x720`).
- **Secondary Screenshot:** Multi-day Itinerary Builder & Roamly keyword-driven assistant drawer.
- **Recommended Viewport & Format:** `1280x720` desktop `.webp`.
- **Privacy Considerations:** Use generic demo itinerary entries; never show personal booking emails or service-account details.
