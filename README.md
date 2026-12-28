# ScrubRoom

A privacy-first, local-first Progressive Web App that helps developers prepare AI coding conversations for safe public sharing and open-source contributions.

```text
IMPORT → DETECT → REVIEW → REDACT → VALIDATE → EXPORT
```

Open the [live ScrubRoom app](https://rishto07.github.io/scrub-room/) or follow the upstream contribution in [AOSSIE draft PR #1](https://github.com/AOSSIE-Org/Incubator-ProgressiveWebApps/pull/1).

## Features

- **Multi-format import:** Paste plain text, load a synthetic demo, drag-and-drop or upload `.txt`, `.md`, or documented JSON (`[{ role, content }]` or `{ messages: [...] }`).
- **Deterministic local detection (Web Worker):** Detects private key blocks, cloud/DB connection URIs, API keys/tokens (GitHub, OpenAI/Anthropic, AWS, Google, Slack, Stripe, JWT), auth headers, env secret assignments, email addresses, international & Indian phone numbers, PAN/SSN/Aadhaar patterns, IPv4/IPv6 addresses, and user-specific Windows/Unix paths.
- **Human review workspace:** 3-pane desktop layout + responsive mobile drawer, inline clickable highlights, accept/reject individual findings, accept by category, manual redaction from text selection, undo/redo, search/filter, keyboard shortcuts (`[`, `]`, `a`, `r`, `Ctrl+Z`, `Ctrl+Y`), light/dark themes.
- **Session-consistent pseudonymisation:** Repeated identical values map to stable placeholders (`[EMAIL_001]`, `[SECRET_001]`, `[CREDENTIAL_001]`). Reverse maps remain strictly in RAM and are never exported.
- **AOSSIE `prompts/` ZIP export:** Generates `prompts/0001-prompt.md`, `prompts/0002-response.md`, etc. with ordering validation, missing-response warnings, ZIP integrity re-verification, and sanitised Markdown export.
- **Optional AI review:** Browser models and local Ollama can suggest additional findings for human review. Cloud BYOK requires explicit consent and shows the pre-redacted payload before sending it.
- **Screenshot redaction:** Run OCR, review detected regions, and export a copy with opaque pixel masks.
- **Offline PWA:** The service worker precaches the app shell and deterministic review tools. Optional models and OCR resources may require a first-use download. Imported documents are excluded from the service worker cache.

## Stack Choice (Incubator Deviation Note)

AOSSIE's incubator README prefers SvelteKit static adapter as a non-binding preference. **ScrubRoom** uses **React 19 + strict TypeScript + Vite + Tailwind CSS v4** to leverage accessible React testing tooling (`vitest`, `jsdom`, `@axe-core/playwright`), rapid contributor familiarity, and zero-backend static builds (`base: './'` for GitHub Pages subdirectories).

## Screenshots (Local Playwright Capture)

- Desktop Import: `screenshots/desktop-import.png`
- Desktop Review: `screenshots/desktop-review.png`
- Desktop Export: `screenshots/desktop-export.png`
- Mobile Import: `screenshots/mobile-import.png`
- Mobile Review: `screenshots/mobile-review.png`

## Demonstration

The [live ScrubRoom app](https://rishto07.github.io/scrub-room/) is deployed from this mirror. See the [GitHub Pages deployment run](https://github.com/Rishto07/scrub-room/actions/runs/51387447141). The explainer link will be added after publication approval.

## Run Locally

```bash
npm install
npm run dev          # local dev server
npm run typecheck    # strict tsc --noEmit
npm run lint         # eslint .
npm test             # vitest unit, integration & synthetic benchmark
npm run build        # production static build in dist/
npm run test:e2e     # Playwright desktop + mobile + axe + offline tests
```

## License & Submission Status

- Licensed under **GPL-3.0-only** to match `AOSSIE-Org/Incubator-ProgressiveWebApps`.
- [AOSSIE draft PR #1](https://github.com/AOSSIE-Org/Incubator-ProgressiveWebApps/pull/1) includes the signed contributor agreement and reviewed `prompts/` sequence under `projects/Rishto07/scrub-room/`.
