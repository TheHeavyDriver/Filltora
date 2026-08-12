# Filltora — Project Memory

The project's working memory. This file is updated **at the end of every working session / every completed step**, per the protocol in §1. If you ever lose context, start here.

---

## 1. Maintenance protocol

Every time a step or phase completes:

1. Append an entry to **§3 — Completed log** (one line per file created/changed is fine).
2. Update **§2 — Quick status** (phase, current task, last file updated, date).
3. Move anything decided into **§4 — Decisions**, anything unresolved into **§5 — Open questions**.
4. Update **§6 — Up next** if the next step changed.

The source of truth for *what to build* is `roadmap.md`; this file records *where we actually are*.

---

## 2. Quick status

| Field | Value |
|---|---|
| **Current phase** | Phase 1 — Browser Extension Fundamentals (of 15) |
| **Current task** | Phase 1 tasks: read MV3 docs, write understanding note, decide manifest structure |
| **Last file updated** | `README.md` (docs wiring) |
| **Last session date** | 2026-08-12 |
| **Docs baseline** | ✅ `description.md`, `prd.md`, `architecture.md`, `design.md`, `roadmap.md`, `rules.md` complete |
| **Code baseline** | No code yet — `package.json` exists but is a stub (no build toolchain) |

---

## 3. Completed log

### 2026-08-12 — Documentation phase (pre-coding)

Project docs established. No extension code exists yet — this is the design baseline everything else builds on.

| Done | File | What |
|---|---|---|
| ✅ | `architecture.md` | Created. Components, three-worlds model, data flow, data model, security, evolution path. Cross-linked to prd/roadmap. |
| ✅ | `design.md` | Created. Surfaces, user journeys, visual tokens, per-module behavior specs, microcopy, design→test mapping. Cross-linked in README + architecture. |
| ✅ | `README.md` | Rewritten as docs hub: links to all six docs, placeholder build/load/test instructions, status line. |
| ✅ | `prd.md` | Edited: Implementation Decisions now cites `architecture.md`. |
| ✅ | `roadmap.md` | Edited: intro links to `architecture.md` and defines doc roles. |
| ✅ | `description.md` | Preexisting, unchanged. |
| ✅ | `rules.md` | Preexisting, unchanged. |

**Phase 0 definition:** get the whole product designed on paper before touching code, so the learning phases build against a stable target.

---

## 4. Decisions

| # | Decision | Where it lives |
|---|---|---|
| D1 | Docs closed loop: description (what) → prd (requirements) → design (behavior) → architecture (structure) → roadmap (build order) → rules (process) | `README.md` |
| D2 | Mapping engine is a deep module; contracts (`FieldDescriptor`, `FillPlan`, `detectFields()`, `mapFields()`) never break, internals may (incl. future AI) | `architecture.md` §4.2 |
| D3 | Deterministic-first: no AI until Phase 12, opt-in only, behind the same interface | `prd.md`, `architecture.md` §1 |
| D4 | Toolchain: TypeScript + esbuild, `tsc --noEmit` for type-checking, hand-written `manifest.json`, no framework in UI | `roadmap.md` Phase 2 |
| D5 | Confidence buckets: ≥0.6 fill · 0.3–0.6 fill-but-flagged · <0.3 not mapped (thresholds are starting points, tuned vs fixtures) | `design.md` §6.2 |
| D6 | Filler never unchecks boxes by default; never auto-submits | `design.md` §6.3 |
| D7 | Panel: fixed bottom-right, Shadow DOM, appears only when ≥1 fillable field, partial fills reported honestly ("14 of 18") | `design.md` §4.1 |

---

## 5. Open questions

Deferred to the build (full list in `design.md` §9):

1. Panel fixed vs draggable? (Default: fixed)
2. Per-site "never show here" toggle? (Nice-to-have via `optional_permissions`)
3. Multi-checkbox: leave unmatched options alone? (Default: yes)
4. Date display format — fixed vs user preference? (Default: machine formats fixed, text fields follow profile)
5. Partial-fill auto-hide delay as a setting? (Default: no setting in v1)

---

## 6. Up next

Per `roadmap.md` Phase 1 (Browser Extension Fundamentals):

1. Read about MV3 vs V2 (service workers, host permissions, `web_accessible_resources`).
2. Read Chrome "Architecture" / Mozilla "Anatomy of an extension".
3. Write a half-page note: what each component does, how the three worlds communicate, service worker lifecycle.
4. Decide the manifest structure (content_scripts, background.service_worker, action, storage, host_permissions).

**Check:** can answer, without docs: "What happens between install and a content script appearing on a page?" and "Why can't the background service worker access the DOM?"

When Phase 1 is done: log here, then start Phase 2 (scaffolding: `src/`, `manifest.json`, `tsconfig.json`, `scripts/build.mjs`, minimal popup).

---

## 7. Project map (where things live)

| Concern | Files |
|---|---|
| Product requirements | `prd.md` |
| Behavior & visual design | `design.md` |
| Structure & contracts | `architecture.md` |
| Build order & verification | `roadmap.md` |
| Process rules | `rules.md` |
| Working state (this file) | `memory.md` |
| Code (to be built) | `src/` (content, background, ui, shared), `tests/`, `manifest.json`, `scripts/build.mjs` |
