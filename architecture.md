# Filltora — Architecture

> Cross-browser (Chrome / Chromium / Firefox) Manifest V3 browser extension that detects job application forms on any website and fills them with one click from a locally stored user profile.

This document is the architectural source of truth for the project. It describes the component structure, how the pieces communicate, the data model, key design decisions, and how the architecture evolves as the project moves through the phases in `roadmap.md`.

Related documents:

- `description.md` — product overview and vision
- `prd.md` — requirements and implementation decisions
- `design.md` — behavior and visual design (surfaces, flows, tokens, microcopy)
- `roadmap.md` — phased build plan (what step, where it lives, how to verify)
- `rules.md` — the learning contract (the user writes all code)

---

## 1. Guiding Principles

Every architectural decision in this project follows these rules:

1. **Deterministic first, AI later.** The field-mapping engine starts as pure, deterministic rules (normalization + synonym matching). Any future AI-assisted classification must slot in *behind the same public interface* — it is an internal upgrade, never a new component.
2. **The mapping engine is a deep module.** `detectFields()` / `mapFields()` present a stable, simple interface and hide all complexity (normalization, scoring, dictionaries, future heuristics/embeddings/LLM) inside. Everything else in the product depends on that contract, not on its internals.
3. **Test external behavior only.** Tests assert "given this form HTML → these field descriptors" and "given this descriptor set + profile → this fill plan", never internal function shapes.
4. **Least privilege.** The extension asks for the minimum permissions; the profile lives in `browser.storage.local` and never leaves the device by default.
5. **One codebase, two browser families.** All `browser.*` API calls go through Mozilla's `webextension-polyfill`; manifest differences are handled at build time.
6. **No framework in the UI.** Vanilla TypeScript + HTML/CSS. The user is learning extension fundamentals, not React.

---

## 2. The "Three Worlds" Mental Model

A Manifest V3 extension is not one program — it is **three separate JavaScript contexts** that cannot touch each other's variables and can only communicate through the messaging API. This is the single most important concept in the project; almost every bug traces back to forgetting a world boundary.

```
┌─────────────────────────────────────────────────────────────────────┐
│                          BROWSER                                     │
│                                                                      │
│  ┌──────────────────────┐    ┌────────────────────────────────────┐  │
│  │   WORLD 1            │    │   WORLD 2                         │  │
│  │   WEB PAGE            │    │   CONTENT SCRIPT (isolated)      │  │
│  │                       │    │   ┌──────────────────────────┐   │  │
│  │   DOM + page JS       │◄──►│   │ detector → mapper →      │   │  │
│  │   (React/Vue/Angular) │    │   │ filler + autofill panel  │   │  │
│  └──────────────────────┘    │   │   + observer              │   │  │
│                              │   └──────────────────────────┘   │  │
│  ┌──────────────────────┐    └──────────────┬───────────────────┘  │
│  │   WORLD 3            │                   │                     │
│  │   EXTENSION PAGES    │                   │  runtime.sendMessage │
│  │   popup + options    │                   ▼                     │
│  │   (have DOM, no      │    ┌──────────────────────────────┐     │
│  │    page access)      │◄──►│  BACKGROUND SERVICE WORKER   │     │
│  └──────────────────────┘    │  (no DOM, can read storage,  │     │
│                              │   message broker)            │     │
│                              └──────────────┬───────────────┘     │
│                                             │                     │
│                              ┌──────────────▼───────────────┐     │
│                              │  browser.storage.local        │     │
│                              │  (user profile, JSON)         │     │
│                              └──────────────────────────────┘     │
└─────────────────────────────────────────────────────────────────────┘
```

| World | What it can do | What it cannot do | Role in Filltora |
|---|---|---|---|
| **Content script** | Read/modify the page DOM | See the profile unless given it via messaging | Detection, mapping, filling, floating UI |
| **Background service worker** | React to events, read storage, orchestrate messaging | Access the DOM of any page | Message broker, lifecycle events |
| **Extension UI (popup / options)** | Full extension pages with DOM | Access web page content | Profile management, status |
| **Shared modules** | Type definitions, storage helpers, message contracts | — | Keeps all three worlds in agreement |

**Why the service worker cannot touch the DOM:** it runs in its own privileged context with no document attached — it exists to handle events and stay out of the way (MV3 service workers are event-driven and can be unloaded at any time).

---

## 3. Component Overview

```
Filltora/
│
├── src/
│   ├── content/                  # CONTENT SCRIPT WORLD — runs inside web pages
│   │   ├── index.ts             # Entry point that boots the content script
│   │   ├── detector.ts          # Scans the DOM → FieldDescriptor[]
│   │   ├── mapper.ts            # FieldDescriptor[] → mapped fill "plan"
│   │   ├── filler.ts            # Executes the fill plan (values + events)
│   │   ├── observer.ts          # MutationObserver: re-detect on dynamic changes
│   │   └── autofill-panel.ts    # Floating "Autofill" popup (Shadow DOM)
│   │
│   ├── background/
│   │   └── service-worker.ts    # MV3 event/state hub, message routing
│   │
│   ├── ui/
│   │   ├── popup/               # Toolbar popup (quick profile status)
│   │   └── options/             # Options page (full profile editor)
│   │
│   ├── shared/
│   │   ├── types.ts             # Profile, FieldDescriptor, FieldKind, messages
│   │   ├── storage.ts           # Read/write profile via browser.storage
│   │   └── messages.ts          # Message payload types + keys
│   │
│   └── assets/                  # Icons (16/32/48/128 px)
│
├── tests/
│   ├── fixtures/                # Fake job-application HTML pages
│   └── unit/                    # Unit tests (detector, mapper)
│
├── public/                      # Static files copied as-is (manifest icons, etc.)
├── manifest.json               # MV3 manifest — hand-written, not generated
├── scripts/
│   └── build.mjs                # esbuild one-file-per-world bundling + copy → dist/
├── package.json                 # dev deps: esbuild + typescript; scripts: build / typecheck
├── tsconfig.json                # type-checking only (tsc --noEmit)
└── README.md                    # How to load, build, test
```

### 3.1 Content script modules (`src/content/`) — the data pipeline

The content script owns a **one-way pipeline** that runs on the page:

```
 DOM ──► detector ──► FieldDescriptor[] ──► mapper ──► FillPlan[] ──► panel (show count)
                                                              │
                                                              ▼  user clicks Autofill
                                                         filler ──► DOM (values + events)
                                                              │
                                                              ▼
                                                     fill report → panel ("Filled ✓")
```

| Module | Responsibility | Input → Output |
|---|---|---|
| `detector.ts` | Walk the DOM, extract every form control and its metadata (label, placeholder, `name`, `id`, `aria-label`, surrounding context), filter out non-application elements | DOM → `FieldDescriptor[]` |
| `mapper.ts` | **The intelligence core.** Normalize text, extract tokens, match against a synonym dictionary, score matches, produce a fill plan with confidence | `FieldDescriptor[]` + profile → `FillPlan[]` |
| `filler.ts` | Set values the way modern frameworks expect: native setters + real `input`/`change` events; handles selects, radios, checkboxes, textareas, dates | `FillPlan[]` → DOM mutations + fill report |
| `observer.ts` | Watch for DOM mutations, debounce, re-run the pipeline so SPAs and multi-step wizards stay in sync | DOM mutations → pipeline re-run |
| `autofill-panel.ts` | Floating non-intrusive popup inside a Shadow DOM root; shows detected count, triggers fill, shows "Filled ✓" state | `FillPlan[]` → UI |

### 3.2 Background service worker (`src/background/`)

- Wakes on events: `onInstalled`, `runtime.onMessage`, action clicks.
- Acts as the **message broker** between worlds (content ↔ UI ↔ storage).
- Owns profile reads (content scripts never reach into storage directly — keeps worlds decoupled and lets us carve the exact data slice each request needs).
- Never touches the DOM.

### 3.3 UI (`src/ui/`)

| Page | Purpose |
|---|---|
| `popup/` | Small toolbar window: quick profile status, link to options. |
| `options/` | Full profile editor — every section (personal, education, experience, skills, links, address, common answers). Plain DOM, no framework. |

### 3.4 Shared modules (`src/shared/`)

The contract layer that all three worlds import:

| Module | Responsibility |
|---|---|
| `types.ts` | `UserProfile`, `FieldDescriptor`, `FieldKind`, `FillPlan`, message payloads |
| `storage.ts` | `getProfile()` / `saveProfile()` over `browser.storage.local`, `DEFAULT_PROFILE` |
| `messages.ts` | Message keys + typed payloads (single source of truth for the messaging contract) |

---

## 4. The Field Pipeline (detection → mapping → filling)

This is the heart of the product. It is deliberately split into three stages so each stage is independently testable and upgradeable.

### 4.1 Detection — `FieldDescriptor`

The detector's job is to describe, not to decide. It converts DOM elements into a normalized descriptor:

```ts
interface FieldDescriptor {
  key: string;            // stable id for this field instance
  elementId: string;      // to locate the element at fill time
  type: 'text' | 'textarea' | 'select' | 'radio' | 'checkbox' | 'date' | ...;
  label: string | null;   // from associated <label>
  placeholder: string | null;
  name: string | null;    // native name=""
  id: string | null;
  ariaLabel: string | null;
  context: string[];      // nearby text (parent card/section)
}
```

Key behaviors:

- Discovers controls via selector over a root: `input`, `textarea`, `select`, radios, checkboxes.
- Resolves labels through standard associations: `<label for>`, `element.labels`, wrapping labels, `aria-labelledby`.
- Collects cheap, pure context from parent heading/section text — this is what lets `mapper` understand "University / College*".
- Filters out non-fields: `type="hidden"`, submit buttons, etc.
- Deterministic and DOM-only: this module is tested by feeding it fixture HTML and asserting the descriptors.

### 4.2 Mapping — the deep module

`mapFields(descriptors, profile)` returns a fill plan. Internally it runs a **pipeline of increasing sophistication**, each stage added in a later phase:

```
normalizer ──► token extraction ──► synonym/word-match scorer ──► (future) heuristics
                                                                ──► (future) fuzzy match
                                                                ──► (future) AI classification
```

1. **Normalizer** — lower-case, trim, strip punctuation, collapse whitespace, unicode-fold (`é`→`e`), strip common suffixes (`url`, `(optional)`).
2. **Token extraction** — union of normalized label, placeholder, `name`, `aria-label`, key context words.
3. **Scoring** — weighted word-match against a synonym dictionary, weighted by token source (label > placeholder > name > aria-label).
4. **Decision** — above a confidence threshold → include in fill plan with the mapped `profileKey`; otherwise `confidence: 0`, not filled.

```ts
const SYNONYMS: Record<string, string[]> = {
  phone: ['mobile', 'phone', 'telephone', 'contact number'],
  email: ['email', 'e-mail', 'electronic mail'],
  github: ['github', 'git hub', 'repo', 'repository'],
  'education.institution': ['university', 'college', 'school', 'institution', 'academic'],
  // ...grows over time
};
```

```ts
interface FillPlan {
  descriptorKey: string;   // which field
  profileKey: string;      // which profile value
  score: number;
  confidence: number;      // < threshold → skip
}
```

**Why it's a deep module:** the rest of the product only knows `detectFields()` and `mapFields()`. Phase 12 can replace the internals with embeddings or an LLM classifier without touching the autofill engine, the panel, or the tests' external expectations.

### 4.3 Filling — `filler.ts`

The naive `element.value = x` fails on modern sites because React/Vue/Angular track input state through their own property descriptors and event listeners. The filler must:

- Set values via the **native prototype setter** (the `Object.getOwnPropertyDescriptor` dance) so framework state sees the change.
- Dispatch real **`input` + `change` events** (plus `focus`/`blur` where React needs it).
- **Selects:** match by option value → then text content → then index; dispatch `change`.
- **Radios/checkboxes:** match group options semantically ("full-time", "yes/no", "male/female"); set `checked` via native setter, dispatch events.
- **Dates:** format to `YYYY-MM-DD` for `input[type=date]` or a readable string.
- **Edge cases:** skip disabled/read-only; never auto-submit (the user clicks submit).
- Re-query elements by `key` at fill time instead of caching them (SPA re-renders invalidate references — Phase 11 concern).
- Return a **fill report** (per-field success) so the panel can show accurate feedback.

---

## 5. Data Model

The single `UserProfile` object stored in `browser.storage.local`:

```ts
interface UserProfile {
  personal: { firstName, lastName, email, phone, countryCode, dateOfBirth, ... };
  education: { institution, degree, fieldOfStudy, startYear, endYear }[];
  experience: { role, company, startDate, endDate, description }[];
  skills: string[];
  links: { linkedin, github, portfolio }[];
  address: { street, city, state, zip, country };
  commonAnswers: Record<string, string>;   // e.g. "Why do you want to work here?"
  updatedAt: number;
}
```

Design notes:

- `education` and `experience` are **arrays** (history, not single entries) — the mapper will target the most relevant entry (e.g., latest role) and this can be refined in later phases.
- `commonAnswers` is a free-form map — ATS "essay" questions vary too wildly to enumerate; users map questions to answers.
- No backend, no cloud sync: the profile never leaves the browser by default.
- Storage shape is versioned implicitly by `updatedAt`; a migration path can be added if the shape evolves.

---

## 6. Communication & Messaging

All inter-world communication goes through `browser.runtime` messaging. `src/shared/messages.ts` is the **single contract** — every message key and payload type is defined there and nowhere else.

```
options page ──saveProfile()──► storage.local
options page ──PROFILE_UPDATED broadcast──► background ──► all content scripts (refresh panel)

content script ──GET_PROFILE──► background ──read storage──► profile slice ──► content script
content script ──FILL_REQUEST─► background (optional, if coordination needed later)
content script ──PANEL_STATUS─► background ──► popup (status dots, "18 fields on this page")
```

| Message | Direction | Payload |
|---|---|---|
| `GET_PROFILE` | content → background | → profile slice (carved, not raw dump) |
| `PROFILE_UPDATED` | background → all content | profile version / refreshed slice |
| `PANEL_STATUS` | content → background | detected field count, fill state |
| `FILL_REQUEST` | panel → background (reserved) | fill plan id |

Guardrails:

- Never ship raw profile JSON out of storage — carve the exact slice each request needs.
- Content scripts do not read storage directly, even though they *can* with the `storage` permission; routing through the service worker keeps worlds decoupled and audit points centralized.

---

## 7. Runtime Lifecycle

```
Install ──► onInstalled ──► seed DEFAULT_PROFILE in storage.local
                               │
Page load (matching host) ──► content script injected ──► index.ts boots
                               │
                               ├── detector scans DOM (initial state)
                               ├── mapper produces plan
                               ├── observer starts watching mutations
                               └── panel shown iff fillable fields > 0
                               │
User types / page mutates ──► observer (debounced 300–500ms) ──► pipeline re-run
                               │
User clicks Autofill ──► filler fills ──► panel shows "Filled ✓" ──► hides
                               │
Service worker ──► wakes on events, unloads when idle (MV3)
```

---

## 8. Build & Cross-Browser Strategy

### 8.1 Toolchain

- **TypeScript** — types everywhere; `tsc --noEmit` for type-checking only.
- **esbuild** — bundles each world into a single file (`dist/content.js`, `dist/background.js`, `dist/popup.js`, `dist/options.js`). No Vite: the user owns and reads the entire build (`scripts/build.mjs`).
- `scripts/build.mjs` — bundles the worlds, copies `manifest.json` and static assets → `dist/`.
- The **manifest is hand-written** and lives at the repo root — the build never generates it.

### 8.2 Cross-browser

- All `browser.*` API calls route through Mozilla's **`webextension-polyfill`** (promise-based `browser.*` over Chrome's callback `chrome.*`).
- Manifest differences are resolved at build time:
  - Firefox: `browser_specific_settings` (ignored by Chrome), background as `scripts` where needed vs Chrome's `service_worker`.
  - Chrome/Chromium: `minimum_chrome_version`, `service_worker`.
- One codebase + a tiny build step → working extension for both browser families.

### 8.3 Permissions (least privilege)

- `storage` — profile persistence.
- Content script `matches` — scoped to job application / careers domains rather than `*://*/*`; or `optional_permissions` so the **user** grants per-site access.
- `activeTab`-style scoped access where filling is triggered, not blanket host access.
- No external network calls by default → no `host_permissions` needed for a remote API.

---

## 9. Security & Privacy Architecture

| Concern | Design |
|---|---|
| Data at rest | Profile in `browser.storage.local` (browser-level at-rest encryption; documented, kept simple) |
| Data in transit | None by default — no external API calls in deterministic mode |
| Permission surface | Least privilege (see 8.3); no blanket `*://*/*` |
| Payload hygiene | Messaging carries carved slices, never full profile dumps |
| Page isolation | Panel rendered in Shadow DOM; extension code isolated from page JS |
| CSP | `content_security_policy` for extension pages — `'self'` only, no remote scripts |
| AI (future) | Explicit opt-in screen; never the whole profile; offline/self-hosted option documented; privacy/cost/latency tradeoff decision doc required before implementation (Phase 12) |

Trust model: **the site can see what the extension types into its forms** (that's the point of autofill), but it can never read the rest of the profile. The extension sends nothing off-device.

---

## 10. Testing Architecture

Testing is behavior-based, matching the deep-module design:

| Test surface | What it verifies | Tools |
|---|---|---|
| `tests/fixtures/` | Realistic static pages: `simple-form.html`, `react-style-form.html` (controlled inputs), `ats-long-form.html` (30+ fields), `multi-step-form.html` (wizard), `controls-heavy-form.html` (selects/radios/checkboxes/dates) | Local server + manual/browser load |
| `tests/unit/` | Detector: fixture DOM → correct `FieldDescriptor[]`. Mapper: descriptors → correct `FillPlan` with sensible confidence | Vitest |
| Cross-browser | Same fixtures behave identically in Chromium and Firefox (unpacked extension per platform) | Manual smoke + recorded results |

Unit-testing the two deep modules is cheap precisely because they are pure-ish functions with no hidden DOM or storage dependencies. The fixtures grow as ATS-facing behavior lands (SPA, events, multi-step).

---

## 11. Evolution Path (Phases → Architecture)

| Phase | What lands in the architecture |
|---|---|
| 1–3 | Skeleton: manifest, build, content script boots |
| 4 | `detector.ts` + `FieldDescriptor` contract |
| 5 | `UserProfile`, `storage.ts`, options page |
| 6 | `mapper.ts` deep module (normalizer + dictionary + scoring) |
| 7 | `filler.ts` (event-safe filling) |
| 8 | `autofill-panel.ts` (Shadow DOM UI) |
| 9 | `service-worker.ts` + `messages.ts` contract |
| 10 | Polyfill + manifest variants |
| 11 | `observer.ts` (SPA robustness) |
| 12 | Mapper internals upgraded only (fuzzy → embeddings → optional opt-in AI) |
| 13 | Security audit: permissions, CSP, privacy disclosure |
| 14 | Fixtures + unit test suite completion |
| 15 | Packaging: production build, store submissions |

**Invariant across all phases:** the public contracts (`FieldDescriptor`, `FillPlan`, `detectFields()`, `mapFields()`, message keys, profile shape) are the seams the architecture protects. Internals evolve; contracts don't break.

---

## 12. Key Architectural Decisions (summary)

1. Manifest V3, TypeScript, esbuild, vanilla DOM UI — no framework.
2. Three worlds separated by messaging; profile access always flows through the service worker.
3. Detection and mapping are pure, deep, deterministic modules — the "intelligence" lives behind a stable interface that an AI layer can later replace.
4. Event-safe filling (native setters + real events) because modern sites won't respond to naive value assignment.
5. One codebase for Chrome/Chromium/Firefox via `webextension-polyfill` + build-time manifest variants.
6. Privacy by default: local storage only, least-privilege permissions, zero external calls, Shadow DOM isolation.
7. Behavior-focused tests over static fixtures + unit tests for the two deep modules.
