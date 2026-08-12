# PRD — Filltora: AI-Powered Job Application Autofill Extension

## Problem Statement

Job seekers submit the same personal, educational, and professional information across dozens of different job application forms, ATS platforms, and company career portals. Every site structures its forms differently — field names, labels, order, and input types vary wildly — so the same data must be mentally re-entered and manually typed over and over.

This is:

- **Time-consuming** — hours lost to repetitive data entry per job search.
- **Error-prone** — typos and inconsistencies (e.g., a phone number with/without country code, inconsistent GitHub URL formats) creep in across applications.
- **Frustrating** — users can't copy-paste easily because each form asks for slightly different granularities of the same information (e.g., "First Name", "Mobile Number", "University / College", "Portfolio URL").

The user wants a privacy-respecting tool that captures their information once, recognizes what any given application form is asking for, and fills it accurately with one click — without breaking the forms on modern, complex websites.

## Solution

A cross-browser browser extension (Manifest V3, TypeScript) that:

1. **Stores a user profile** once — personal details, contact info, education, work experience, skills, projects, links, address, and common application answers.
2. **Detects job application forms** on arbitrary web pages by scanning inputs, textareas, selects, radios, checkboxes, labels, placeholders, accessibility attributes, and surrounding context.
3. **Maps detected fields to profile fields** — first with deterministic rules and normalization, later upgraded with scoring, synonym dictionaries, and eventually optional AI-assisted classification (privacy/cost/latency tradeoffs consciously made).
4. **Shows a small, non-intrusive floating popup** in the corner of the page whenever fillable application fields are detected, showing the count of detected fields.
5. **Fills everything with one click**, correctly setting values and dispatching the right events so React/Vue/Angular-controlled inputs, selects, radios, checkboxes, textareas, and dynamic forms all respond.
6. **Works across Chrome, Chromium-based browsers, and Firefox**, from one codebase.

The user's information stays in their control: the profile lives in browser storage, uses least-privilege permissions, avoids unnecessary external API calls, and (in its default deterministic mode) works entirely offline and locally. No AI/LLM calls are made unless the user later opts in.

> **Important context:** This is a **learning project**. The user writes all the code; this PRD documents what the finished product should do so development can progress phase-by-phase with clear verification targets. Implementation proceeds in small teaching/verification steps, not big-bang deliveries.

## User Stories

### Profile Management

1. As a user, I want to enter my personal details (name, date of birth, contact info) once, so that they can be reused across all applications.
2. As a user, I want to enter my education history (institutions, degrees, courses, grades), so that university/degree fields are autofilled.
3. As a user, I want to enter my work experience (roles, companies, dates, descriptions), so that employment history fields are autofilled.
4. As a user, I want to add skills, projects, and links (LinkedIn, GitHub, portfolio), so that every portal variant of these fields can be filled.
5. As a user, I want to save common application answers (e.g., "Why do you want to work here?"), so that repetitive questions are quickly answered.
6. As a user, I want to edit or delete profile entries so that my profile stays accurate.
7. As a user, I want to store my profile data in browser storage so that it survives restarts and doesn't leave my machine.
8. As a user, I want a simple options page to manage my profile so that I don't need developer tools.
9. As a user, I want my data to remain private and offline-by-default, so that my personal information is never uploaded anywhere without my explicit consent.

### Detection & Mapping

10. As a user, I want the extension to detect text inputs, textareas, selects, radios, and checkboxes on a page so that all common form controls are covered.
11. As a user, I want the extension to extract field metadata (labels, placeholders, `name`, `id`, `aria-label`, surrounding text) so that mapping is built on real context.
12. As a user, I want the extension to recognize only application-like fields so that I don't see a popup on unrelated pages.
13. As a user, I want field mapping like "Mobile Number" → phone, "University / College" → university, "GitHub Profile" → github, so that my data lands in the right boxes.
14. As a user, I want deterministic name normalization (trimming, lowercasing, whitespace/stemming) so that near-matches still map.
15. As a user, I want the extension to support dropdowns, radio buttons, and checkboxes (e.g., current employment status, gender, skills lists), so that autofill isn't limited to text.
16. As a user, I want forms that load dynamically (SPAs, multi-step wizards) to eventually be detected when fields appear, so that the popup remains useful on modern sites.

### Autofill Engine

17. As a user, I want one click on a floating "Autofill" button to fill all detected fields.
18. As a user, I want the popup to show how many fields were detected (e.g., "18 fields can be filled") so I know it is about to do something.
19. As a user, I want values set correctly on React-controlled inputs — including proper input/change event dispatch — so that the site's state is updated (works with Vue/Angular too).
20. As a user, I want selects matched by value/text/option index so that a "choose one" dropdown selects the right option.
21. As a user, I want radio groups and checkboxes checked/matched semantics (e.g., "yes/no", "male/female") so binary questions auto-answer correctly.
22. As a user, I want the popup to be small, non-intrusive, styled via Shadow DOM, and unconflicting with the host page so it doesn't clash with websites' CSS.
23. As a user, I want a clear visible "filled" feedback state so I can verify that autofill succeeded.

### Robustness & Trust

24. As a user, I want autofill to work on chrome, chromium-based browsers, and Firefox from one codebase.
25. As a user, I want the popup to remain usable on fields appearing/disappearing and page re-renders, so dynamic pages stay usable.
26. As a user, I want protection for a least-privilege permission model so the extension doesn't need blanket/access to everything.
27. As a user, I want to know what data the extension can see so I can trust it on my banking/sensitive pages.

## Implementation Decisions

The following decisions were taken based on the docs (`description.md`), the learning roadmap, the [architecture document](architecture.md), and common extension best practices:

- **Architecture:** Manifest V3 extension with the standard component split — a **content script** (page DOM detection + filling + floating popup), a **background service worker** (lifecycle, events, messaging hub), **extension popup/options page** (profile management), and **storage** (user profile persistence). All communication via `browser.runtime.sendMessage` / `browser.tabs` messaging.
- **Language & build:** TypeScript throughout; vanilla HTML/CSS for UI; **no React** (learning goal: understand extension fundamentals first); Vite or another lightweight build tool with manifest MV3 support.
- **Cross-browser:** Single codebase using the Promise-based `browser.*` API surface with a small compatibility layer or polyfill for Chromium (`chrome.*`). Manifest differences between Chrome and Firefox handled at build time.
- **Field mapping: deterministic first.** Module approach: (1) **normalizer** (trim/stem/unicode-fold) → (2) **feature extraction** (label text, placeholder, name/id attrs, surrounding text, role, input type) → (3) **matching rules** mapping canonical profile fields ↔ many synonyms/patterns ("Mobile Number" → phone, "University / College" → education.university). Engineered as a **deep module**: a stable matching interface (`detectFields()` / `mapField()`) that hides complexity and can later gain heuristic scoring, synonym dictionaries, and optional AI classification without changing its public API.
- **Autofill engine is event-safe:** setting `element.value` alone is not enough; dispatch real `input`/`change` events (and `focus` if needed) to let React/Vue/Angular state actually update. Selects matched by option value/text; radios/checkboxes matched semantically ("yes"/"no", "male"/"female", "full-time").
- **Popup UI:** small floating element injected into the page corner, rendered inside a Shadow DOM root to avoid page CSS collisions; appears only when a fillable form fields detected.
- **Form detection lifecycle:** detection runs on initial page state and re-runs on mutations/dynamic changes (MutationObserver) — a later phase, after basic deterministic detection works.
- **Privacy & least-privilege:** permission required are minimal (e.g., `activeTab`-style scoped access, optional host permissions to role site access); the profile lives in `browser.storage.local` — the extension sends no profile data off-device by default. AI-assisted classification, if any, is an exclusive, explicit user opt-in with the privacy/latency/cost tradeoffs explained.
- **Robustness phases:** SPA re-renders, iframes, shadow-DOM forms, multi-step forms, duplicate detection, and fields appearing/disappearing are handled through the observer-based design — as a progression, not piled into v1.

## Testing Decisions

- **Testing approach:** tests must verify **external behavior only** — "given this form HTML, `detectFields()` returns these field descriptors" and "given this profile and mapping, autofill sets the correct DOM values and fires the expected events" — never internal function shapes or helper plumbing.
- **Test modules:** the two deep modules worth isolating and testing: **field detection/extraction** (pure DOM → metadata) and **field mapping/normalization** (text → canonical profile key). Both are deterministic, pure-ish functions and ideal to test in isolation.
- **Prior art:** no existing tests in the repo (fresh project). We'll build the first of each kind ourselves — a **local test suite of fake job application pages** (simple HTML form, React-style form, ATS-like long form, dynamic/multi-step form, dropdown/radio/checkbox-heavy form) served locally, plus unit tests mirroring those shapes.
- **Cross-browser verification:** manual and (where possible) automated runs of the same fixture pages in a Chromium browser and Firefox, loading the unpacked extension per platform.
- **When to run:** unit tests author alongside field mapping and autofill phases; the fixture page suite grows as later ATS-facing behavior lands (SPA, events, multi-step).

## Out of Scope

- **AI/LLM-based field matching in the first versions** — deterministic matching first; AI only arrives as an optional, explicitly opted-in later layer (with privacy/cost tradeoffs document).
- **Password and credential autofill** — the extension is about application/profile data, not secrets.
- **Resume/CV upload or document parsing** — no PDF/docx parsing in scope.
- **Cloud sync or backend** of any kind — profile stays local to the browser.
- **Mobile browsers / WebExtensions support** on iOS/Android.
- Automatic form *submission* — the user clicks submit themselves.
- Data scraping of job-listed content beyond what's needed to find form fields.

## Further Notes

- **This project is a learning vehicle.** The PRD defines the destination; development happens in small user-driven, code -first steps. Nothing should be implemented "all at once" by an assistant — it moves through the phases in the learning contract, one concept and one checkable task at a time.
- The product name: **"Filltora"** — the folder name is `Filltora`.
- The vision is an **intelligent, adaptive autofill layer for job applications** that stays robust across changing sites and ATS platforms. The mating engine interface must be designed so the deterministic engine can be upgraded — synonym dictionaries, scoring, fuzzy matching, embeddings, or LLM classification — later without breaking the autofill/product code.
- Privacy expectations: "sensitive application data stored securely" — stored in browser storage, never transmitted by default, disclosed to the user.

---

*Database schemas / API endpoint contracts: N/A (no backend). The storage shape of the user profile object and the field-descriptor structure are defined during the Phase 5/6 work.*