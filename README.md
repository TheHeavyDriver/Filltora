# Filltora

AI-powered job application autofill browser extension. Detects job application forms on any website, maps their fields to a user's locally stored profile, and fills everything with one click.

Cross-browser (Chrome / Chromium / Firefox), Manifest V3, TypeScript. Deterministic field mapping first; AI-assisted classification is a later, explicitly opted-in layer.

## Documentation hub

| Document | What it is |
|---|---|
| [description.md](description.md) | Product overview and vision |
| [prd.md](prd.md) | Product requirements and implementation decisions |
| [design.md](design.md) | **Design** — surfaces, user flows, visual system, behavior specs, microcopy |
| [architecture.md](architecture.md) | **Architecture** — components, worlds, data flow, data model, security |
| [roadmap.md](roadmap.md) | Phased build plan: concepts, tasks, and verification checks |
| [rules.md](rules.md) | The learning contract — how this project is developed |
| [memory.md](memory.md) | **Project memory** — current status, completed log, decisions, next steps |

## Quick start

> ⚠️ The project is currently in **Phase 1** (fundamentals). The build toolchain, `manifest.json`, and load instructions land in Phase 2 (`roadmap.md`). Instructions below are placeholders until then.

**Build** (once the toolchain exists): `npm run build` — bundles the three worlds into `dist/` via `scripts/build.mjs` (esbuild) and type-checks with `tsc --noEmit`.

**Load unpacked in Chrome/Chromium:** `chrome://extensions` → Developer mode → Load unpacked → select `dist/`.

**Load in Firefox:** `about:debugging` → This Firefox → Load Temporary Add-on → `dist/manifest.json`.

**Test:** `npx vitest` (unit tests) + load `tests/fixtures/*.html` locally and verify detection/fill behavior in both browser families.

## Status

Phase 1 of 15 — see [roadmap.md](roadmap.md) for the current step.
