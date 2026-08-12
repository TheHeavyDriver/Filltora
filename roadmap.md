# Filltora — Learning Roadmap

This roadmap turns the PRD (`prd.md`) into a step-by-step build plan. The [architecture document](architecture.md) is the structural source of truth — this roadmap says *what* to build and *how to verify it*; the architecture says *why it fits together*. It respects the rules in `rules.md`:

- **You write the code.** Each phase gives you concepts, then concrete tasks, then a check.
- **Don't jump ahead.** Finish a phase, verify the check, then move on.
- **Deterministic first.** No AI until Phase 12, and only as an optional opt-in layer.
- **One codebase for Chrome + Chromium + Firefox.**

Each phase follows this structure:

```
WHAT — the concept you need to understand
WHY — why it matters for Filltora
TASKS — numbered, concrete, do-them-yourself steps
CHECK — how to verify you completed the step correctly
```

---

## 📁 Project Folder Structure (with explanations)

Build this structure progressively — don't create everything at once in Phase 1. Each phase will tell you what to add.

```
Filltora/
│
├── src/                          # All extension source code (TypeScript)
│   │
│   ├── content/                  # CONTENT SCRIPT WORLD — runs inside web pages
│   │   ├── index.ts             # Entry point that boots the content script
│   │   ├── detector.ts          # Scans the DOM → FieldDescriptor[]
│   │   ├── mapper.ts            # FieldDescriptor[] → mapped fill "plan"
│   │   ├── filler.ts            # Executes the fill plan (values + events)
│   │   └── autofill-panel.ts     # Floating "Autofill" popup (Shadow DOM)
│   │
│   ├── background/              # BACKGROUND SERVICE WORKER WORLD
│   │   └── service-worker.ts     # MV3 event/state hub, message routing
│   │
│   ├── ui/                      # UI WORLD (extension pages)
│   │   ├── popup/               # Toolbar popup (quick profile status)
│   │   │   ├── popup.html
│   │   │   ├── popup.ts
│   │   │   └── popup.css
│   │   └── options/             # Options page (full profile editor)
│   │       ├── options.html
│   │       ├── options.ts
│   │       └── options.css
│   │
│   ├── shared/                  # Code shared across ALL worlds
│   │   ├── types.ts             # Profile, FieldDescriptor, FieldKind, messages
│   │   ├── storage.ts           # Read/write profile via browser.storage
│   │   └── messages.ts          # Message payload types + keys
│   │
│   └── assets/                  # Icons (16/32/48/128 px)
│
├── tests/
│   ├── fixtures/                # Fake job-application HTML pages
│   │   ├── simple-form.html
│   │   ├── react-style-form.html
│   │   ├── ats-long-form.html
│   │   ├── multi-step-form.html
│   │   └── controls-heavy-form.html
│   └── unit/                    # Unit tests (detector, mapper)
│       ├── detector.test.ts
│       └── mapper.test.ts
│
├── public/                      # Static files copied as-is (manifest icons, etc.)
├── manifest.json               # MV3 manifest — you own it, no plugin generates it
├── scripts/
│   └── build.mjs                # esbuild one-file-per-world bundling + copy → dist/
├── package.json                 # dev deps: esbuild + typescript; scripts: build / typecheck
├── tsconfig.json                # type-checking only (tsc --noEmit) — esbuild does the actual build
└── README.md                    # How to load, build, test
```

### Why this structure?

| Folder | Role in the extension universe |
|---|---|
| `src/content/` | **Content scripts run in the page's world** — they can read/change DOM, which is what "detect" and "fill" means. They can't see your profile directly unless you use messaging. |
| `src/background/` | The **service worker** wakes on events (installation, messages, tabs) and is the natural message broker. It never touches the DOM. It *can* read storage anytime. |
| `src/ui/` | **Popup + options pages** run in the extension's own land. The popup is a small toolbar window; the options page is where profile editing happens. |
| `src/shared/` | The same TypeScript types, storage helpers, and message contracts are used by all three worlds. This is how all pieces "agree" on what a Field is and how the profile looks. Without this, each world drifts apart. |
| `tests/fixtures/` | Golden static pages that simulate real job portals. You load them locally (or via a local server) and verify detection/fill behavior. This is your test bed before touching real websites. |

**The "three worlds" mental model** is the single most important thing to internalize in this project: content scripts, background worker, and extension UI are separate JS contexts that only communicate through the messaging API. Almost every bug you'll hit traces back to forgetting a world boundary.

---

## PHASE 1 — Browser Extension Fundamentals

**WHAT:** How browser extensions actually work, Manifest V3 vs V2, and the roles of `manifest.json`, content scripts, service workers, popups, options pages, and storage.

**WHY:** You can't architect Filltora without knowing what each piece is *for* — the whole mapping/detection/fill design depends on which world owns which job.

**TASKS:**
1. Read about MV3: what changed from V2 (service workers vs backgrounds pages, host permissions, `web_accessible_resources`).
2. Read the Chrome Developer Docs' "Architecture" / Mozilla "Anatomy of an extension" pages.
3. Write a half-page note in your own words on: what each component does, how the three worlds communicate, and the lifecycle of a service worker (idle/unload, events wake it).
4. Decide the manifest structure (list of `content_scripts`, `background.service_worker`, `action`, `storage` permission, `host_permissions`).

**CHECK:** You can answer, without looking at docs: "What happens between a user installing the extension and a content script appearing on a page?" and "Why can't the background service worker access the DOM?"

---

## PHASE 2 — The Minimal Extension

**WHAT:** Project scaffolding, MV3 `manifest.json`, loading an unpacked extension, minimal popup.

**WHY:** You need a working skeleton with a real build before anything else. Every later phase just adds modules to this.

**TASKS:**
1. Create the project structure: `src/`, `manifest.json`, `package.json`, `tsconfig.json`, `scripts/build.mjs`.
2. Toolchain (decided): **TypeScript + esbuild** — no Vite. `tsc` is used for *type-checking only* (`--noEmit`); esbuild compiles + bundles the three worlds into one file each, and `scripts/build.mjs` copies `manifest.json`/static files into `dist/`. You write and read the entire build yourself.
3. Write a minimal `manifest.json`: `manifest_version: 3`, `name`, `version`, `action`, default popup, icons.
4. Make `popup.html` + `popup.ts` show "Filltora is running" + button.
5. Load it in Chrome via chrome://extensions (Developer mode → Load unpacked). Test reload after each change.

**CHECK:** The extension appears in the toolbar; the popup opens and shows your text. Changing a file rebuilds and a reload reflects it.

---

## PHASE 3 — Content Scripts

**WHAT:** What content scripts are, where they run, what they can touch, security isolation (world isolation), injecting into pages.

**WHY:** Detection and filling live here. You must understand execution scope before writing detection.

**TASKS:**
1. Register a content script in the manifest scoped to test fixture pages or `http://*/*` temporarily (lock down later — least privilege).
2. In `src/content/index.ts`, query all `input`, `textarea`, and `select` elements — try selectors like `input[type="text"]`, `textarea`, `select` — and `console.log` the results when a fixture page loads.
3. Experiment: change `.value` of a text input and log what happens without a real event (spoiler: React ignores it, but plain JS gets). Save a note about what you observed — this will return in Phase 7.
4. Verify whether a content script *can* call `browser.storage` (hint: with the `storage` permission it can — so the limitation is an *architecture choice*, not a hard wall). Note that profile access will flow through messaging (Phase 9) to keep the worlds decoupled.

**CHECK:** Fixture page loads → your content script logs all form elements with their `name`, `id`, `type`, nearby label text.

---

## PHASE 4 — Field Detection (`src/content/detector.ts`)

**WHAT:** Walking the DOM, extracting field metadata: label, placeholder, `name`, `id`, `aria-label`, surrounding text, input type, role.

**WHY:** This is the feed for everything else. The detector's output `FieldDescriptor[]` is the contract everyone else depends on.

**TASKS:**
1. Define the `FieldDescriptor` type in `src/shared/types.ts`:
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
2. Implement `.detectFields(root: HTMLElement): FieldDescriptor[]`:
   - Find elements via selector.
   - Resolve labels via standard association: `<label for>` → `element.labels`, wrapping labels, `aria-labelledby`.
   - Collect placeholder, name, id, aria-label.
   - Collect *context* from parent heading/section text (cheap, pure).
3. Return only elements that look like form fields — skip hidden inputs, `type="hidden"`, buttons, `type="submit"`.
4. Log the result for each fixture page.

**CHECK:** For every fixture page, the console shows a correct `FieldDescriptor[]` — especially multi-line textareas and selects.

---

## PHASE 5 — User Profile (`src/shared/types.ts`, `src/shared/storage.ts`, `src/ui/options/`)

**WHAT:** `browser.storage` API, extension storage area (local/session), profile data model, editing UI.

**WHY:** The profile is what gets filled. The storage layer is the shared contract.

**TASKS:**
1. Define the `UserProfile` type in `src/shared/types.ts`:
   ```ts
   interface UserProfile {
     personal: { firstName, lastName, email, phone, countryCode, ... };
     education: { institution, degree, fieldOfStudy, startYear, endYear }[];
     experience: { role, company, startDate, endDate, description }[];
     skills: string[];
     links: { linkedin, github, portfolio }[];
     address: { street, city, state, zip, country };
     commonAnswers: Record<string, string>;
     updatedAt: number;
   }
   ```
2. Implement `src/shared/storage.ts`: `getProfile()` / `saveProfile()` using `browser.storage.local`, with a `DEFAULT_PROFILE`.
3. Build the options page (`src/ui/options/options.html` + `.ts`): form fields for every profile section, load-on-open, save-on-button. (Plain DOM, no framework.)
4. Add the built-in popup that either shows a summary or links the options page.

**CHECK:** Enter profile data, reload the options page, it persists. View options in devtools → Application → Extensions → storage to *see* the JSON. Storage survives extension reload.

---

## PHASE 6 — Field Mapping (`src/content/mapper.ts`)

**WHAT:** Mapping `FieldDescriptor` → profile key. Normalization first, then rules, then synonym dictionary.

**WHY:** "University / College" and "University" and "Institution you attended" must all map to `education.institution`.

**TASKS:**
1. Write the **normalizer**: lower-case, trim, strip punctuation, collapse whitespace, unicode-fold (`é`→`e`), strip common suffixes (`url`, `* (optional)`).
2. Write `getCandidateTokens(descriptor)` = union of normalized label, placeholder, name, ariaLabel, key context words.
3. Implement a **word-match scorer**: tokens contain or are contained in known phrases for each profile key; score counts of labels/tokentype (label > placeholder > name > aria-label).
4. Build the **synonym dictionary** (start, expand later):
   ```ts
   const SYNONYMS: Record<string, string[]> = {
     phone: ['mobile', 'phone', 'telephone', 'contact number'],
     email: ['email', 'e-mail', 'electronic mail'],
     github: ['github', 'git hub', 'repo', 'repository'],
     'education.institution': ['university', 'college', 'school', 'institution', 'academic'],
     // ...Phase 12 grows this
   };
   ```
5. `mapFields(descriptors): FillPlan[]` where each has `descriptor.key`, `profileKey`, `score`, `confidence`. Unknown fields get `confidence: 0` and no fill.
6. Threshold: only fill fields above a confidence threshold.

**CHECK:** Unit test fixture: complex labels ("University / College*", "Mobile Number", "Portfolio URL") map to the right profile keys. Confidence values are sensible.

**This is your most important module — it's the "intelligence" core. Keep it as a pure function with no DOM reads: tests become trivial and a future AI upgrade (Phase 12) swaps only its internals.**

---

## PHASE 7 — Autofill Engine (`src/content/filler.ts`)

**WHAT:** Actually setting values correctly + dispatch events for React/Vue/Angular, selects, radios, checkboxes, textareas, date handling.

**WHY:** `element.value = x` often does nothing on modern sites. This is the phase most people get wrong.

**TASKS:**
1. `fillTextField(el, value)`: set value via native setter, dispatch `input` + `change` (and probably `focus`/`blur` when React). Note: React tracks values via its own descriptor — use `Object.getOwnPropertyDescriptor` dance to set correctly for React env.
2. `fillSelect(el, value)`: match option by value → then by text content → naturally; set `selectedIndex`; dispatch `change`. Test on `controls.html`.
3. `fillRadio/Checkbox(el, value)`: for a group, pick the option whose text/value matches profile value (e.g., "Full-time"); use native setter on `checked`, dispatch `input`/`change`.
4. `fillDate(el, value)`: format to `YYYY-MM-DD` (input date) or readable string.
5. `fill(fillPlan)`: iterate, collect per-field success, return a summary report.
6. Edge cases: textarea vs input, disabled/read-only (skip), dynamic elements re-created (element lookup may miss — handle in Phase 11).

**CHECK:** React-style fixture + a real site (e.g., a careers portal) show React state actually updates (you see the value render on the page, and a preview/form in the site reacts).

---

## PHASE 8 — Floating Autofill UI (`src/content/autofill-panel.ts`)

**WHAT:** Non-intrusive in-page floating button; Shadow DOM; CSS isolation; positioning.

**WHY:** The product promise is "small popup ONLY when applicable fields detected."

**TASKS:**
1. Inject a container `div` into `document.body` with a Shadow DOM root; append your styles inside the shadow root (no page CSS can reach it), render the "Autofill" button.
2. Position: fixed, bottom-right; above everything (highest z-index); respects `safe-area`.
3. Show the count: "18 fields can be filled" — driven by `detector` + `mapper` results.
4. On click → `filler.fill(...)` → update state to "Filled ✓" → hide after N seconds.
5. Only show when detected fillable count > 0; dismiss/refresh on mutations (Phase 11 wires up).
6. Style locally, use `:host` and a CSS custom set.

**CHECK:** On a fixture page, the button appears only when fields exist, doesn't inherit page CSS (open devtools → inspect → note shadow root), and clicking it fills and flips state.

---

## PHASE 9 — Messaging (`src/background/service-worker.ts`)

**WHAT:** Communicate across the three worlds: `runtime.sendMessage`, `tabs.sendMessage`, `onClick`/lifecycle events.

**WHY:** Each world runs in a separate context — the content script and page, the background worker, and the extension UI pages can't touch each other's variables or call each other directly. The extension popup needs to know status, and the content script needs the profile to fill — the runtime messaging API is the only sanctioned bridge, so it's how all data moves between worlds.

**TASKS:**
1. Define message types in `src/shared/messages.ts`: e.g., `PROFILE_GET`, `FILL_REQUEST`, `PANEL_STATUS`, `PROFILE_SAVED`.
2. Content script → background → options: implement `GET_PROFILE` request flow returning profile.
3. Background handles `runtime.onMessage` and returns the profile.
4. Options/Popup dispatch `PROFILE_UPDATED`, background broadcasts, content script refreshes the panel.
5. Service worker wake/sleep: log when it loads (`console.count` on `activate`).

**GUARDRAIL:** keep a single contract in `src/shared/messages.ts`; annotate every message with its payload type; never ship raw profile JSON straight out of storage — carve the exact slice each request needs.

****

---

## PHASE 10 — Cross-Browser Support

**WHAT:** Chrome vs Firefox differences — `browser.*` vs `chrome.*`, manifest differences (Firefox uses `browser_specific_settings`), permissions model the MDN docs call "browser-compat".

**WHY:** The PRD requires a single codebase for Chrome, Chromium (Helium etc.), Firefox.

**TASKS:**
1. Install the `webextension-polyfill` (Mozilla's) — the famous `browser.*` promise API over `chrome.*` callbacks. Route ALL browser API calls through it.
2. Add Firefox-only manifest fields without breaking Chrome (manifest key `browser_specific_settings` is ignored by Chrome), and vice versa (`minimum_chrome_version`).
3. Verify each browser API you used (`storage`, `runtime`, `tabs`, `action`) is available in both + the polyfill mapping.
4. Load the unpacked extension in Firefox (about:debugging) and run the fixture suite.
5. Note MV3 differences: Firefox service_worker support (background `scripts` for Firefox vs `service_worker` — handle via build plugin).

**CHECK:** Same codebase + one tiny build step produces working extension for both Chrome and Firefox. All features pass in Firefox.

---

## PHASE 11 — Robustness (`src/content/observer.ts`)

**WHAT:** `MutationObserver`, SPA re-renders, dynamically loaded forms, multi-step wizards, iframes (optional), shadow-DOM forms, duplicate detection, disappearing fields.

**WHY:** Real job portals are SPAs; fields appear after async load. The popup must appear and disappear correctly.

**TASKS:**
1. Watch `document.body` (subtree changes) with `MutationObserver`; debounce the re-scan (e.g., 300–500ms after the last change).
2. Re-run `detector → mapper → panel-update` automatically. Drop the panel if fields vanish.
3. Handle *multi-step*: some active step's visible fields are the only ones filled (visibility check: `offsetParent` / rendered).
4. Avoid stale references: in `filler`, re-query by `key`/selector per fill rather than caching elements (avoids stale instances after re-render).
5. Deduplicate the panel: single instance.
6. Optional (later): support iframes by optionally injecting into same-origin frames; timebox this.

**CHECK:** On a fixture with an async-rendered form, the panel appears after the form is animated-in and disappears when cleared. Rapid mutations don't spam re-detection.

---

## PHASE 12 — Advanced Field Understanding (optional future)

**WHAT:** Scoring heuristics, fuzziness (Levenshtein), embeddings/LLM classification - and the tradeoffs.

**WHY:** Deterministic matching covers well-known patterns; smarter matching covers long-tail field names. This is a natural upgrade *into* the deep module, not a separate tool.

**TASKS (optional — only after 10 phases are solid):**
1. Score: current word-match → weighted feature-scored ranking.
2. Fuzzy matching: near-miss typo match (e.g., "telephon").
3. **AI decision point:** sit down and write a short decision doc covering privacy vs cost vs latency:
   - Privacy: profile goes to a third party? Never for detection; if you use it, it must be obvious + offline/self-hosted option.
   - Cost: per-page API calls are not free — is that okay?
   - Latency: scanning delay degrades UX — do it locally OR batch.
   - Security: the site (and extension) see what you send.
   Make a choice. My recommendation: deterministic + heuristic first; embeddings/LLM last resort, and the user picks.

**USE-GUARD:** Do NOT wire an LLM into autofill without an explicit opt-in screen; NEVER send the whole profile. If AI is added, it must be an internal upgrade of `mapper.ts` behind the same interface.

---

## PHASE 13 — Security & Privacy Audit

**WHAT:** Least-privilege permissions, CSP, web store disclosure, profile data exposure.

**WHY:** The user's profile is sensitive; the extension becomes junk if it asks to read everything.

**TASKS:**
1. Audit `manifest.json` host permissions: `*://*/*` is NOT needed for filling. Prefer `content_scripts.matches` scoped to careers/job application domains, or use `optional_permissions` so the *user* grants site access per-site.
2. Trim messaging payloads so each message carries the smallest slice of profile data needed.
3. Add `content_security_policy` — extension_pages 'self' etc; no remote scripts.
4. Redo a storage audit: is the profile in `storage.local`? Encrypt at rest? (Browser-level at-rest; document that; keep it simple.)
5. Write the privacy note for the store listing: what data is collected, where it lives (never leaves), what permissions are used, why.

**CHECK:** Security review pass with a skeptical friend. Store the "data stays on device, only form data set locally" doc.

---

## PHASE 14 — Testing & Fixtures

**WHAT:** Local fixture suite, unit tests, cross-browser smoke tests over realish portals.

**WHY:** The PRD requires detection/fill correctness on many structures; you can't test on real ATS portals by hand.

**TASKS:**
1. Finish `tests/fixtures/`:
   - `simple-form.html` (labels+named inputs, textarea)
   - `react-style-form.html` (controlled inputs — you see why `element.value` alone fails)
   - `ats-long-form.html` (Education → University, 30+ fields, optional/required)
   - `multi-step-form.html` (wizard: step 2 only visible)
   - `controls.html` — selects, radios, checkboxes, dates
2. Add unit tests for `detector` (fixture DOM → descriptor) and `mapper` (descriptor → "plan") with Vitest.
3. Run and record results against every fixture in BOTH Chrome and Firefox.
4. Add a "smoke" checklist for real portal testing (careers pages on the internet) — manual.

**CHECK:** `npx vitest` passes. The tab fixture pages in both Chromium and Firefox behave identically.

---

## PHASE 15 — Packaging & Distribution

**WHAT:** Production build, versioning, Web Store / Add-ons requirements, privacy disclosures.

**TASKS:**
1. Clean production build (remove dev helpers, sourcemaps off).
2. Add icon set (16/32/48/128), correct store name, version.
3. Zip for Chrome Web Store submission (has the required permissions disclosure).
4. Prepare Firefox AMO submission (includes `browser_specific_settings.guid`).
5. Store listing: screenshots, feature list, privacy disclosure from Phase 13.
6. Optional: automated build with `npm run build` for each target.

**CHECK:** Zip loads; both stores' review prereqs (privacy policy URL, permission explanations) collected.

---

## EPILOGUE — You're Live / Iterate

- Fix the first user-reported edge cases.
- Grow synonym dictionaries (your own extension receives the biggest real-world corpus).

---

## Cross-phase reference: where the PRD's pieces live

| PRD component | Modules |
|---|---|
| Profile storage | `src/shared/types.ts`, `src/shared/storage.ts`, options page |
| Field detection | `src/content/detector.ts`, shared tests |
| Field mapping | `src/content/mapper.ts`, synonym dict, unit tests |
| Autofill engine | `src/content/filler.ts`, controls fixture |
| Floating UI | `src/content/autofill-panel.ts` (Shadow DOM) |
| Background / messaging | `src/background/service-worker.ts`, `src/shared/messages.ts` |
| Cross-browser | polyfill + manifest variants |
| Robustness | `src/content/observer.ts` |

---

*Remember the learning contract: do the tasks yourself, verify the checks, then ask for the next phase. This roadmap exists so you always know WHAT step, WHERE that lives, and HOW to verify it works.*