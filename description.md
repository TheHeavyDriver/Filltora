# AI-Powered Job Application Autofill Extension

A cross-browser browser extension that makes filling out job applications faster and easier by automatically detecting and completing application form fields with your saved information.

Users enter their personal, educational, professional, and other application-related details once inside the extension. When visiting a job portal or careers page, the extension analyzes the current webpage, identifies the available form fields, and intelligently matches them with the user's stored information.

A small, non-intrusive popup appears in the corner of the page whenever fillable fields are detected. With a single click, the extension automatically fills the relevant fields — regardless of how the application form is structured or which job portal is being used.

### Key Features

* **One-click autofill** — Fill an entire job application with a single click.
* **Smart field detection** — Automatically identify fields such as name, email, phone number, education, experience, skills, LinkedIn, GitHub, address, and more.
* **Dynamic field mapping** — Different websites use different field names and structures. The extension maps each field to the appropriate saved information.
* **Works across job portals** — Designed to work on a wide range of career websites, ATS platforms, company hiring portals, and application forms.
* **Cross-browser support** — Built to work across Chromium-based browsers such as Chrome and Helium, as well as Firefox.
* **Non-intrusive UI** — A small floating popup appears only when the extension detects relevant fields.
* **Custom user profile** — Store and manage your information once instead of repeatedly entering it on every application.
* **Handles different form structures** — Supports text fields, dropdowns, radio buttons, checkboxes, date fields, and other common application inputs.
* **Privacy-focused** — User information should remain under the user's control, with sensitive application data stored securely.

### How It Works

**1. Create your profile**

Enter your information once:

* Personal details
* Contact information
* Education
* Work experience
* Skills
* Projects
* Links
* Address
* Common application answers
* Other frequently requested information

**2. Visit a job application**

Open any supported job portal or company career page.

**3. Detect the form**

The extension scans the page and identifies available input fields and their labels, placeholders, accessibility attributes, and surrounding context.

**4. Map fields to your profile**

The extension determines what each field is asking for and matches it with the appropriate information from your profile.

For example:

`"Mobile Number"` → `Phone Number`

`"University / College"` → `Education → University`

`"Portfolio URL"` → `Portfolio`

`"GitHub Profile"` → `GitHub`

**5. Click Autofill**

A small popup appears on the page:

> **Application fields detected**
> 18 fields can be filled
> **[ Autofill ]**

One click fills the detected fields automatically.

### Vision

The goal is to eliminate repetitive data entry from the job application process. Instead of manually entering the same information across dozens of different application forms, users maintain one reusable profile and let the extension handle the repetitive work.

The extension is designed as a **browser-agnostic, intelligent autofill layer for job applications**, capable of adapting to different websites, ATS platforms, and constantly changing form structures.
