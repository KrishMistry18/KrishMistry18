# V2.6 GitHub Profile Publication Checklist

> **Current Safety State:** Local-only on branch `feat/github-profile-v2`. `main` (`f16b84855e1cf3fe951ac044e1d0d21ec78c47fc`) and `feat/github-profile-redesign` (`71a248086b1e6fb837e8ba592824c6c13cb70047`) are untouched. Do **not** merge to `main`, push, or change pins until explicitly approved by the owner.

---

## 1. Pre-Publish Verification Checklist

- [x] **Branch Isolation:** All V2 assets, docs, and redesigned `README.md` reside exclusively on local branch `feat/github-profile-v2`.
- [x] **Preserved Artifacts:** `.streak`, `assets/angularjs.svg`, `assets/instagram.svg`, and V1 hero/design docs preserved without deletion.
- [x] **Content & Ownership:** Zero `Mediator` or `Symphonix` disclosures; `MediShelfAI` cleanly positioned as a non-clinical educational prototype; HemiSphere labeled as Flutter Web Preview; CrowdPulse passkey notice intact; TransitOps seeded zero-state preserved.
- [x] **Telemetry Reliability:** `streak-stats.demolab.com` (`cache_bust=1`), `github-readme-stats-rongronggg9.vercel.app` (`disable_animations=true`), `github-readme-activity-graph-ivory-chi.vercel.app`, and `komarev.com` verified HTTP 200; `ghchart.rshah.org` and `github-trophies.vercel.app` collapsed in **Additional Insights**.
- [x] **No Active Workflows:** `.github/workflows/` absent; optional snake automation documented only in `docs/v2-snake-workflow-proposal.md`.
- [x] **Privacy & Secrets:** Zero tokens, keys, private local file paths, EXIF metadata, or confidential internship artifacts in working tree.

---

## 2. Manual Owner Decisions & Post-Push GitHub Checks

1. **Commit & PR Publication (Owner Approval Required):**
   - Stage and commit changes on `feat/github-profile-v2` (exclude temporary/untracked test scratch artifacts if any exist outside the repo; none exist inside repo).
   - Push `feat/github-profile-v2` to `origin` and open a Draft PR targeting `main` (or review directly on GitHub branch view before merging).
2. **Live GitHub Rendering Spot-Checks (After Push / Preview):**
   - Confirm `<picture>` switches cleanly between dark and light GitHub themes on desktop and mobile GitHub apps.
   - Verify whether GitHub's GFM HTML sanitizer retains compound `media="(prefers-reduced-motion: reduce) and (prefers-color-scheme: dark|light)"` `<source>` attributes on live `github.com`. If GitHub strips the compound `media` attribute, keep separate simple `(prefers-color-scheme: dark|light)` `<source>` tags referencing either the subtle animated SVGs or static variants per owner preference.
   - Verify GitHub Camo caching cleanly serves all external analytics cards (`streak-stats.demolab.com`, `rongronggg9.vercel.app`, `activity-graph`, `ghchart`, `trophies`, `komarev`).
3. **Recommended Pinned Repository Order (Manual Owner Action Only):**
   Once ready, consider pinning these six public repositories in exact portfolio order (do **not** pin private or external repositories):
   1. [`KrishMistry18/ImpactGlobe`](https://github.com/KrishMistry18/ImpactGlobe)
   2. [`KrishMistry18/Hemisphere`](https://github.com/KrishMistry18/Hemisphere)
   3. [`KrishMistry18/CrowdPulse`](https://github.com/KrishMistry18/CrowdPulse)
   4. [`KrishMistry18/MediShelfAI`](https://github.com/KrishMistry18/MediShelfAI)
   5. [`KrishMistry18/TransitOps`](https://github.com/KrishMistry18/TransitOps)
   6. [`KrishMistry18/HeritageGuide`](https://github.com/KrishMistry18/HeritageGuide)
4. **Optional Future Enhancements (Post-V2):**
   - Approve & add `.github/workflows/snake.yml` (SHA-pinned `Platane/snk@v3.5.0`) + `output` branch if animated snake visualization is desired inside **Additional Insights**.
   - Provide native Android `HemiSphere` TFLite screenshots or local populated synthetic `TransitOps` captures when available.
   - Supply permitted logos for `OVA`, `Samadhan 2026`, `Cipher Monks`, `DevTown`, `BotCampus AI`, `Forage`, `NoviTech`, and `Colloquium '25` if brand marks are preferred over neutral icons.
