# Optional GitHub Contribution Snake Workflow Proposal (V2.6)

> **Status:** Proposal Only — **Not Implemented**. No workflow file exists in `.github/workflows/`, no `output` branch has been created, and `README.md` contains zero references to snake assets. Separate explicit owner approval is required before adding or enabling any GitHub Actions workflow.

---

## 1. Security & Architecture Principles

If approved by the repository owner after V2 publication:

1. **Immutable Commit-SHA Pinning:** Pin every third-party action to a full 40-character commit SHA rather than mutable major tags (`@v3`, `@v4`) to eliminate upstream supply-chain tag hijacking:
   - `Platane/snk/svg-only@d8f6715049803e982ee5ff501b6b9b7d5deeb09b` (`v3.5.0` release verified via GitHub Releases API)
   - `crazy-max/ghaction-github-pages@80cf0dddcbee30a0e5f9da6af0402c3aef8d1856` (`v5.1.0` release verified via GitHub Releases API)
2. **Least-Privilege Permissions & Standard Token:** Restrict workflow permissions explicitly to `contents: write` using only the built-in ephemeral `${{ secrets.GITHUB_TOKEN }}`. No Personal Access Tokens (PATs) are needed because the workflow reads only public contribution data for `KrishMistry18`.
3. **Concurrency Guard:** Configure a workflow-level `concurrency` group with `cancel-in-progress: false` so back-to-back manual dispatches queue safely instead of leaving partial commits on the `output` branch.
4. **Branch Isolation (`output` orphan branch):** Generated SVGs (`dist/github-contribution-grid-snake.svg` and `dist/github-contribution-grid-snake-dark.svg`) are committed exclusively to an isolated `output` branch so `main` stays free of automated bot commits and `.streak` remains untouched.
5. **Visual Palette Alignment:** Configure custom `palette` colors matching the V2 design system (`#0D1117`/`#161B22` dark surface & `#00D4FF` cyan scale; `#FFFFFF`/`#F6F8FA` light surface & `#007A99` teal scale).

---

## 2. Proposed Workflow Definition (Requires Owner Approval)

Target path if later approved: `.github/workflows/snake.yml`

```yaml
name: Generate Contribution Snake

on:
  schedule:
    # Daily run at 18:00 UTC (23:30 IST) to limit runner usage while keeping visuals current
    - cron: "0 18 * * *"
  workflow_dispatch:

permissions:
  contents: write

concurrency:
  group: contribution-snake-output
  cancel-in-progress: false

jobs:
  generate:
    runs-on: ubuntu-latest
    timeout-minutes: 10
    steps:
      - name: Generate Contribution Grid Snake (Light & Dark)
        uses: Platane/snk/svg-only@d8f6715049803e982ee5ff501b6b9b7d5deeb09b # v3.5.0
        with:
          github_user_name: ${{ github.repository_owner }}
          outputs: |
            dist/github-contribution-grid-snake.svg?palette=github-light&color_snake=#007A99&color_dots=#EBEDF0,#B3E5F2,#4DC3D9,#007A99,#005770
            dist/github-contribution-grid-snake-dark.svg?palette=github-dark&color_snake=#00D4FF&color_dots=#161B22,#0A4D5C,#008299,#00B8D4,#00D4FF
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}

      - name: Publish SVGs to isolated output branch
        uses: crazy-max/ghaction-github-pages@80cf0dddcbee30a0e5f9da6af0402c3aef8d1856 # v5.1.0
        with:
          target_branch: output
          build_dir: dist
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
```

---

## 3. Schedule, Privacy & Maintenance Implications

- **Public Contributions Only:** With default `${{ secrets.GITHUB_TOKEN }}`, generated snake animations reflect public contributions matching public GitHub profile settings (private contribution counts stay excluded unless user privacy settings explicitly share them).
- **Schedule Frequency:** Once daily (`0 18 * * *`) consumes negligible free-tier GitHub Actions minutes (~30–45 seconds/day) while ensuring automated commits remain out of `main`.
- **Deferral & Placement Strategy:** To avoid crowding the default-visible telemetry dashboard and to prevent motion clutter, any later addition to `README.md` should live inside the collapsed **Additional Insights & Extended Telemetry** `<details>` section alongside explicit static alt text and dual-theme `<picture>` sources referencing `raw.githubusercontent.com/KrishMistry18/KrishMistry18/output/...`.
