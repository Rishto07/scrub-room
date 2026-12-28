# Roadmap — ScrubRoom

> The [live ScrubRoom app](https://rishto07.github.io/scrub-room/) is deployed and [AOSSIE draft PR #1](https://github.com/AOSSIE-Org/Incubator-ProgressiveWebApps/pull/1) is open. See [current submission status](REMAINING_BLOCKERS.md). The original Roadmap notes below describe the project at the time they were written.

## Phase 04 — Genesis (Complete)
- Deterministic local detection engine + Web Worker
- Multi-format import (`.txt`, `.md`, documented JSON, paste, drag-and-drop)
- Interactive 3-pane desktop & responsive mobile review editor
- Consistent in-memory pseudonymisation
- AOSSIE `prompts/` ZIP & sanitised Markdown export with verification
- Strict CSP, XSS-safe rendering, opt-in IndexedDB, offline app-shell PWA
- Automated unit, integration, synthetic benchmark, Playwright E2E, axe-core, and offline tests

## Phase 05 — Contextual AI & Idea I1 Completion
- Optional **in-browser local NER** (`Transformers.js` / `ONNX Runtime Web`, zero backend)
- Optional **local Ollama** provider adapter for contextual risk review (names, org secrets, business context)
- Optional **BYO cloud API key** adapter with mandatory explicit consent & payload preview before every call
- Expanded adversarial & multilingual evaluation benchmark (100+ synthetic cases)
- Full **AOSSIE Incubator submission packet**: signed `CAA.md` (human), exported & scrubbed `prompts/` transcript sequence, GitHub Pages live deployment, and recorded install/offline demo video.

## Phase 06 — Screenshot Redaction & Adoption
- Local Canvas screenshot box/auto-blur redaction
- Shareable YAML custom redaction rule packs
- Batch folder processing via File System Access API
