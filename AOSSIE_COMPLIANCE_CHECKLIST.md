# AOSSIE Incubator Compliance Checklist — `scrub-room`

Submission status follows [AOSSIE draft PR #1](https://github.com/AOSSIE-Org/Incubator-ProgressiveWebApps/pull/1).

Checked against [`AOSSIE-Org/Incubator-ProgressiveWebApps/README.md`](https://github.com/AOSSIE-Org/Incubator-ProgressiveWebApps) on `2026-12-23`.

| Requirement | Type | Status | Notes |
|---|---|---|---|
| Lowercase kebab-case folder (`projects/Rishto07/scrub-room/`) | Required | **DONE** | Renamed from `ScrubRoom` in Phase 05 |
| Nothing modified outside `projects/Rishto07/scrub-room/` | Required | **DONE** | Upstream PR changes are scoped to the project directory |
| Project-specific `AGENTS.md` | Required | **DONE** | Present & current |
| `README.md` with stack justification, features, run commands | Required | **DONE** | React justification documented |
| Desktop & mobile screenshots in project folder | Required | **DONE** | `screenshots/desktop-*.png`, `screenshots/mobile-*.png` |
| GPL-3.0 licensing & `CREDITS.md` | Required | **DONE** | `package.json` + `CREDITS.md` |
| No secrets, no `node_modules`, no `dist/`, no large binaries | Required | **DONE** | Protected by `.gitignore`; models/OCR are lazy-fetched |
| Local-first, offline-capable PWA, GitHub Pages static build | Required | **DONE** | `base: './'`, `manifest.webmanifest`, precached `sw.js` |
| Browser + Local + Cloud BYOK AI options | Required (Idea I1) | **DONE** | All 3 implemented; xOllama `phi4-mini` live-verified |
| **Signed `CAA.md`** | **Required** | **DONE** | Signed by `Rishto07` in the draft PR |
| **Exported & scrubbed `prompts/0001-prompt.md`...** | **Required** | **DONE** | Draft PR documents the reviewed 39-file export |
| **Demo video (install + offline + AI + screenshots)** | **Required** | **AWAITING PUBLICATION APPROVAL** | See [DEMO_RECORDING_GUIDE.md](DEMO_RECORDING_GUIDE.md) |
| **Live GitHub Pages deployment URL** | **Recommended** | **DONE** | [live ScrubRoom app](https://rishto07.github.io/scrub-room/) |
| Public Discord announcement after opening PR | Required | **PENDING (Human)** | Announce on AOSSIE Discord (`#announcements` / relevant channel) |
