# Filltora — Design Document

> Behavioral, interaction, and visual design for the Filltora job-application autofill extension.

Where this document sits in the docs set:

- `description.md` — *what* the product is
- `prd.md` — *what* we build and the constraints we honor
- **`design.md` — *how it behaves and looks*** (this document)
- `architecture.md` — *how it's structured* (components, worlds, data flow)
- `roadmap.md` — *in what order we build it* and how to verify each step

The architecture doc defines the modules and contracts; this doc specifies how each surface behaves, the exact user flows, the visual system, the mapping/filling heuristics in behavioral terms, and the edge cases the design must handle. Where a behavior belongs to a specific module, the module name is noted in parentheses.

---

## 1. Design Principles

1. **Non-intrusive by default.** The extension is invisible until it has something useful to offer. No badge flashing on every page; the floating panel appears only when fillable application fields are detected, and disappears when they're gone.
2. **One click, done.** The core promise: detect → single click → filled. Every extra click, confirmation, or setting is a design defect.
3. **Privacy is visible.** The UI states, in plain language, that data stays on the device. Nothing about the design should ever imply data leaving the browser.
4. **Honest about confidence.** The panel reports what it can and can't fill. A form where 14 of 18 fields map says "14 of 18" — never a silent partial fill.
5. **Consistent across sites.** The panel is styled in Shadow DOM so it looks identical on every website, immune to page CSS.
6. **Accessible and respectful.** Keyboard operable, screen-reader friendly, honors `prefers-reduced-motion`, never traps focus.

---

## 2. Surfaces

Filltora has four surfaces, each in a different world (see `architecture.md` §2):

| # | Surface | World | Purpose |
|---|---|---|---|
| 1 | **Floating Autofill Panel** | Content script (in-page) | The one-click fill trigger on job pages |
| 2 | **Toolbar Popup** | Extension UI | Quick profile status + entry point to options |
| 3 | **Options Page** | Extension UI | Full profile editor |
| 4 | **Onboarding screen** | Extension UI | First-run: explain, create profile (Phase 15 territory) |

---

## 3. User Journeys

### Journey A — First run (onboarding)

```
Install → popup shows "Set up your profile to start autofilling"
        → [Get started] → options page opens
        → user fills Personal + Contact (minimum viable)
        → options shows "Profile saved ✓ — stored only on this device"
```

Design decisions:

- The **toolbar popup is the onboarding entry point** — first-run users rarely find an options page on their own.
- Onboarding is a **guided subset of the options page**, not a separate wizard with its own storage — one profile editor, two entry depths.
- Minimum viable profile = **Personal + Contact**. Everything else is optional; the panel still works on whatever exists.

### Journey B — Fill an application

```
User visits careers page
  → content script boots (no UI yet)
  → detector scans → mapper plans
  → fillable count = 0?  → stay hidden. Done.
  → fillable count > 0?  → panel appears bottom-right: "18 fields can be filled" [Autofill]
  → user clicks [Autofill]
  → filler fills → panel state: "Filled 16 of 18 ✓" (2 couldn't be matched)
  → panel auto-hides after ~2.5 s (or stays for partial fills)
```

### Journey C — Dynamic form (SPA / multi-step wizard)

```
Step 1 of wizard renders → panel appears with step-1 count
User advances to step 2 → observer fires → re-detect → panel updates count
User submits → form disappears → panel disappears
```

No interaction with the panel needed — it follows the page.

### Journey D — Edit profile

```
Popup → [Edit profile] → options page loads saved data
User edits → [Save] → saved indicator + updatedAt refreshes
→ background broadcasts PROFILE_UPDATED → open pages re-map with new data
```

---

## 4. Surface Design

### 4.1 Floating Autofill Panel (`src/content/autofill-panel.ts`)

**Anatomy** (bottom-right, fixed):

```
┌───────────────────────────────┐
│  ◈ Filltora                   │   ← brand row (icon glyph + name), draggable? no — fixed
│  18 fields can be filled      │   ← detection status, role="status"
│                               │
│  [  Autofill  ]   ✕           │   ← primary action + dismiss
└───────────────────────────────┘
```

**Behavior spec:**

- **Rendering:** one host `div` appended to `document.body`, containing a Shadow DOM root. All styles live inside the shadow root; the host is styled with inline styles only (so even the host can't be clobbered by page CSS). `position: fixed; bottom: max(16px, env(safe-area-inset-bottom)); right: 16px; z-index: 2147483647`.
- **Appearance rule:** render only when `mapper` reports ≥ 1 fillable field. No fields → no panel → no DOM node.
- **Count text:** singular/plural handled: "1 field can be filled" / "18 fields can be filled".
- **Autofill click:** → `filler.fill(plan)` → panel transitions to result state.
- **Result states:**
  - All mapped fields filled → `Filled ✓` (success color), auto-hide after ~2.5 s.
  - Partial → `Filled 14 of 18 ✓` with a subdued warning tint; stays visible ~5 s so the user can see which fields were skipped.
  - Nothing fillable at click time (form changed under us) → `Nothing to fill` (muted), auto-hide.
- **Dismiss (✕):** hides the panel for this page **until the next re-detection changes the field count** (so a dismiss isn't undone by a stray mutation, but a genuinely new form reappears). Dismissed state is per-page-session only — never persisted.
- **Re-detection:** the `observer` re-runs the pipeline; the panel updates count in place — no flicker (text swaps, size animates only on enter/exit).
- **No auto-submit.** Ever. The user clicks submit on the site.

**Motion:**

- Enter: fade + slide-up 12 px, 150 ms.
- Exit: fade-out 120 ms.
- All motion gated on `prefers-reduced-motion: no-preference`.

### 4.2 Toolbar Popup (`src/ui/popup/`)

```
┌──────────────────────┐
│ ◈ Filltora           │
│ ─────────────────────│
│ Profile: Complete ✓  │   ← or "Needs work — 2 sections empty" [Complete it]
│                      │
│ [ Edit profile ]     │
│ [ How it works ]     │   ← collapsible 3-step explainer (learnability)
└──────────────────────┘
```

- 320 px wide, compact.
- Profile completeness = fraction of non-empty profile sections (7 sections), shown as a progress bar.
- Primary action always **Edit profile** → options page.
- No in-page data here — the popup never queries the active tab's DOM (keeps permissions honest).

### 4.3 Options Page (`src/ui/options/`)

**Layout:** single scrollable page, sections as cards, sticky header with title + Save button + saved indicator.

```
┌──────────────────────────────────────────────┐
│ Filltora — Profile        [ Unsaved changes ]│
│                                              │
│ ┌─ Personal ─────────────────────────────┐   │
│ │ First name [____]  Last name [____]    │   │
│ │ Email [____]  Phone (+[__]) [________] │   │
│ │ Date of birth [____]                   │   │
│ └────────────────────────────────────────┘   │
│ ┌─ Education ────────────────────────────┐   │
│ │ [ Add education ]                      │   │
│ │ ┌ Institution [____] Degree [____] ┐   │   │
│ │ │ Field of study [____]  Start [__] │   │   │
│ │ │ End [__]   [ Remove ]             │   │   │
│ │ └───────────────────────────────────┘   │
│ └────────────────────────────────────────┘   │
│ ┌─ Common answers ──────────────────────┐   │
│ │ Question [________________] Answer    │   │
│ │ [______________________________]      │   │
│ │ [ Add answer ]                        │   │
│ └────────────────────────────────────────┘   │
│                                              │
│ 🔒 Profile is stored only in this browser.   │
│    It is never uploaded or shared.           │
└──────────────────────────────────────────────┘
```

**Behavior spec:**

- **Sections (7):** Personal · Contact (folded into Personal? no — keep as its own card) — final list: **Personal, Contact, Address, Education, Experience, Skills, Links, Common answers** (8 cards; Skills and Links are simple list editors).
- **Repeating sections** (Education, Experience, Common answers, Skills, Links): list editors with Add/Remove; each item validates on blur.
- **Save model:** explicit Save button (no autosave — the user learns the storage boundary), with:
  - `dirty` indicator in header when any field changed,
  - `Saved ✓` toast on success,
  - `Save failed — try again` on error.
- **Validation:** email format, phone digits, required = Personal first/last name + email. Errors inline under fields.
- **Privacy footer** on every page (see §4.4 microcopy).
- Loads via `storage.getProfile()`; saves via `storage.saveProfile()`; broadcasts `PROFILE_UPDATED` on save.

### 4.4 Microcopy (exact strings)

| Context | Copy |
|---|---|
| Panel, detected | `{n} field{s} can be filled` |
| Panel, success | `Filled ✓` |
| Panel, partial | `Filled {a} of {b} fields` |
| Panel, empty at click | `Nothing to fill` |
| Panel button | `Autofill` |
| Panel dismiss (aria-label) | `Dismiss autofill panel` |
| Popup, no profile | `Set up your profile to start autofilling` |
| Popup, incomplete | `Profile needs work — {k} section{s} empty` |
| Popup, complete | `Profile complete ✓` |
| Popup buttons | `Edit profile` · `How it works` |
| Options header | `Filltora — Profile` |
| Options save | `Save` · `Saved ✓` · `Save failed — try again` · `Unsaved changes` |
| Options privacy footer | `🔒 Profile is stored only in this browser. It is never uploaded or shared.` |
| Options, empty list | `No {items} yet — add one below` |

---

## 5. Visual System

A single token set, defined once in the panel's shadow-root styles and mirrored in popup/options. Uses CSS custom properties; **light and dark variants via `prefers-color-scheme`**.

### 5.1 Tokens

| Token | Light | Dark | Use |
|---|---|---|---|
| `--ft-bg` | `#ffffff` | `#1c1f26` | Surfaces |
| `--ft-surface` | `#f6f7f9` | `#262a33` | Cards, inputs |
| `--ft-text` | `#1a1d23` | `#e8eaf0` | Primary text |
| `--ft-text-muted` | `#5b6472` | `#9aa3b2` | Secondary text |
| `--ft-primary` | `#2563eb` | `#3b82f6` | Brand/action (blue) |
| `--ft-primary-contrast` | `#ffffff` | `#0b1220` | Text on primary |
| `--ft-success` | `#15803d` | `#4ade80` | Filled ✓ |
| `--ft-warning` | `#b45309` | `#fbbf24` | Partial fills |
| `--ft-border` | `#e2e5ea` | `#333947` | Borders |
| `--ft-shadow` | `0 4px 16px rgba(15,23,42,.12)` | `0 4px 16px rgba(0,0,0,.45)` | Elevation |
| `--ft-radius` | `10px` | — | Cards |
| `--ft-focus-ring` | `2px solid var(--ft-primary)` | — | Keyboard focus |

Palette rationale: neutral grays + a single blue accent. The panel must sit unobtrusively on chaotic sites; color carries **state** (blue = action, green = success, amber = partial), never decoration.

### 5.2 Typography

- System font stack only (`system-ui, -apple-system, "Segoe UI", Roboto, sans-serif`) — no webfonts, no network requests, consistent on every OS.
- Sizes: panel text 13 px, button 13 px; popup/options 14 px base, 16 px headings.
- Numbers in the panel use `font-variant-numeric: tabular-nums` so the count doesn't jitter on updates.

### 5.3 Iconography

- Inline SVG only (no icon fonts — immune to page CSS and `font-display` issues).
- Icons needed: autofill/fill glyph (panel), gear (options entry), shield (privacy footer), check (success), plus/minus (list editors), close (panel dismiss).

### 5.4 Accessibility baseline

- Panel button: real `<button>` with `aria-label="Autofill job application"`; focus ring from `--ft-focus-ring`.
- Count text: `role="status"` (announced on update); result text `role="status"` too.
- Contrast: all token pairs ≥ WCAG AA (4.5:1 text, 3:1 UI).
- Keyboard: panel is fully operable with Tab + Enter; dismiss with Esc (when panel focused).
- Motion gated on `prefers-reduced-motion`.

---

## 6. Behavioral Specs (per module)

### 6.1 Detector (`detector.ts`)

**Coverage matrix** — which elements become `FieldDescriptor`s:

| Element / type | Detect | Notes |
|---|---|---|
| `input[type=text]`, `email`, `tel`, `url`, `number`, `search` | ✅ | text-ish |
| `input[type=date]`, `month`, `year`(custom), `time` | ✅ | date-ish |
| `input[type=radio]` | ✅ | grouped by `name` at map time |
| `input[type=checkbox]` | ✅ | standalone consent or multi-select lists |
| `textarea` | ✅ | |
| `select` | ✅ | |
| `input[type=password]` | ❌ | out of scope (no credential autofill) |
| `input[type=file]` | ❌ | resume upload — out of scope |
| `input[type=hidden]` / `submit` / `button` | ❌ | not user-fillable |
| `contenteditable` (rich editors) | ⏳ later | Phase 11/12 backlog |

**Label resolution order** (first hit wins): `<label for>` → wrapping `<label>` → `aria-labelledby` → `placeholder` → `name` attribute → `aria-label` → surrounding section/heading text.

**Context gathering:** nearest enclosing `fieldset` legend, `section`, or card heading text (up to ~3 ancestor hops); plus the 2–3 words immediately preceding the control in visible text, if cheap. Context feeds the mapper but never outranks a real label.

**Filtering:** skip elements that are `hidden` (attribute or computed), `disabled`, zero-size, or inside `[aria-hidden="true"]` subtrees. (Disabled check is detection-time only; the filler re-checks at fill time.)

### 6.2 Mapper (`mapper.ts`)

**Normalization pipeline** (each step applied in order):

```
1. trim
2. lowercase
3. strip punctuation  ("University / College*" → "university college")
4. collapse whitespace
5. unicode-fold     ("é" → "e", "ü" → "u")
6. strip noise suffixes ("(optional)", "(required)", "url", "field", trailing colons)
7. tokenize on word boundaries
```

**Token sources and weights** (a descriptor's tokens feed the scorer):

| Source | Weight | Rationale |
|---|---|---|
| `label` | 1.0 | highest intent |
| `placeholder` | 0.8 | next best |
| `name` | 0.6 | often machine-generated (`fname`) |
| `aria-label` | 0.6 | |
| `context` words | 0.3 | weak signal, breaks ties |

**Match scoring:** for each candidate `profileKey` with synonym entries, score = best token-overlap × source weight, where overlap = exact token match (1.0), token containment / phrase ("mobile number" ↔ "mobile") (0.7), or stem-family match after normalization (0.4). Highest score wins per field; ties resolve by source weight then by dictionary order (deterministic — never random).

**Confidence & threshold:**

- `confidence ≥ 0.6` → include in fill plan with `profileKey`.
- `0.3 ≤ confidence < 0.6` → **include but flag** `lowConfidence: true` — still filled (one-click promise), counted separately in the fill report so the user can eyeball.
- `confidence < 0.3` → not mapped, `confidence: 0`, excluded from plan, counted in the "couldn't match" total.
- Thresholds are constants in the module, tuned against the fixture suite — not magic numbers scattered in code.

**Synonym dictionary** — canonical `profileKey` → phrases (starts small, grows via Phase 12):

```
phone: mobile, phone, telephone, contact number, mobile number
email: email, e-mail, electronic mail
github: github, git hub, repo, repository, github profile, github url
linkedin: linkedin, linked in, linkedin profile, linkedin url
portfolio: portfolio, website, personal website, personal site, portfolio url
education.institution: university, college, school, institution, academic institution
education.degree: degree, qualification, education level, highest degree
experience.role: job title, position, role, current role, designation
experience.company: company, employer, organization, current employer, company name
address.city: city, town, location (city)
address.country: country, nation
skills: skills, competencies, technologies, tech stack, programming languages
```

### 6.3 Filler (`filler.ts`)

**Per-control-type fill strategy:**

| Control | Strategy |
|---|---|
| text input / textarea | `focus` → set via **native prototype setter** (`Object.getOwnPropertyDescriptor(HTMLInputElement.prototype,'value').set.call(el, v)` — React's value tracker is bypassed, so its virtual DOM updates) → dispatch `input` (bubbles) → `change` → `blur`. |
| `select` | match option by **value** → then **visible text** → then index; set `selectedIndex`; dispatch `change` + `input`. |
| radio group | group by `name`; pick the option whose value or label matches the profile value semantically ("full-time" ↔ "Full-time"); set `checked` via native setter; dispatch `change`. |
| checkbox (single) | consent-style ("I agree…"): check if profile answer is affirmative; toggle only when mismatched — **never uncheck an already-checked box by default** (don't destroy user intent). |
| checkbox (multi list, e.g., skills) | check all options whose text matches profile values; leave unmatched unchecked. |
| date | `input[type=date]` → `YYYY-MM-DD`; `month` → `YYYY-MM`; custom text field → profile's preferred readable format. |
| disabled / readonly / hidden at fill time | **skip**, report as skipped. |

**Event discipline:**

- Always dispatch `input` then `change` after a value change; React listens for `input`, most native validators listen for `change`. Vue/Angular listen to both. One extra event is harmless; a missing one breaks state.
- `focus` before set (React needs the tracker active), `blur` after (fires site-side validators, lets React commit).
- Use `el.dispatchEvent(new Event('input', { bubbles: true }))` — must bubble for frameworks attached at document level.

**Fill report** — returned to the panel:

```ts
interface FillReport {
  filled: number;        // successfully set
  skipped: number;       // disabled/readonly/hidden at fill time
  unmatched: number;     // never in the plan (confidence < 0.3)
  lowConfidence: number; // filled but flagged
  failures: string[];    // element keys that threw / didn't take
}
```

Panel text derives from `filled`/`total` and `failures`.

### 6.4 Observer (`observer.ts`)

- Watch `document.body` (subtree, `childList` + `attributes` on form-relevant nodes, `characterData` for label text).
- **Filter mutations** to those touching `input/textarea/select/label/form` or adding/removing those — ignore the 99% of page churn (ads, timers).
- **Debounce 400 ms** after the last relevant mutation, then re-run `detector → mapper → panel-update`.
- **Visibility gate:** only fields visible at scan time (rendered, in-viewport-step) are planned — multi-step wizards report only the active step.
- Re-query elements at fill time by `descriptor.key` (never cache element references) — survives React re-renders.
- Panel dedupe: exactly one panel node ever; update in place.

---

## 7. Edge Cases & Designed Behavior

| Scenario | Designed behavior |
|---|---|
| Page has no application fields | No panel, no badge, zero footprint |
| Form renders 2 s after load (SPA) | Observer catches it → panel appears when fields exist |
| Wizard step 2 replaces step 1 | Re-detect → count updates; panel never shows a stale count |
| Field mapped wrong ("City" as "Company") | Fill report shows it in the `lowConfidence`/`unmatched` bucket; user sees exactly what happened, can fix profile, retry |
| User dismissed panel; form still there | Stays hidden until field set changes |
| Input disabled at click time | Skipped, reported — not silently "filled" |
| React-controlled input | Native setter + bubbling `input` → site state actually updates (fixture-verified) |
| Profile empty / first run | Panel still shows count; clicking fills only mapped fields (likely 0) — copy nudges to options via popup |
| Two identical fields ("Home phone", "Mobile phone") | Both map to phone-ish keys; ties break deterministically (label wins over placeholder) |
| Page unloads mid-fill | Fill report may be partial; harmless — mutations stop, panel dies with the page |
| Extremely long form (60+ fields) | Fill loops synchronously per control but yields every N controls (setTimeout 0) to avoid jank — Phase 11 refinement |
| Field changes value after fill (site-side autofill) | We don't fight the site; we only fill what the user asked once |

---

## 8. Design-to-Test Mapping

Each fixture (`tests/fixtures/`) exists to pin a set of designed behaviors:

| Fixture | Pins |
|---|---|
| `simple-form.html` | Label resolution order, text/textarea/select detection, count text |
| `react-style-form.html` | Native-setter + event dispatch → React state visibly updates |
| `ats-long-form.html` | Synonym mapping, context resolution, confidence buckets, partial report copy |
| `multi-step-form.html` | Visibility gate, observer re-detection, panel count updates |
| `controls-heavy-form.html` | Select/radio/checkbox/date strategies, skip rules, report numbers |

Unit tests mirror these: `detector.test.ts` asserts descriptors from fixture DOM; `mapper.test.ts` asserts plan keys + confidence against the synonym dictionary.

---

## 9. Open Design Questions (decide during the build)

1. **Panel dragging** — fixed position only, or user-draggable? (Default: fixed. Simplicity + predictability.)
2. **Per-site disable** — do we need a "never show on this site" toggle in the panel? (Nice-to-have; `optional_permissions` makes it possible.)
3. **Multi-checkbox matching** — should unmatched options in a skill list be *unchecked* when some match, or left alone? (Default: leave alone — don't destroy user intent.)
4. **Date display format** — fixed `YYYY-MM-DD` for date inputs; user preference for free-text date fields? (Default: fixed for machine formats, profile preference for text.)
5. **Partial-fill auto-hide delay** — 5 s default; expose a setting? (Default: no setting in v1.)

---

*Version: design baseline aligned with `prd.md` and `architecture.md`. Behavioral specs are frozen; tokens may shift during implementation without changing behavior.*
