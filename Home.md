**# Reference Checker**

**Reference Checker** is a desktop application for verifying the accuracy and authenticity of bibliographic references in Microsoft Word (`.docx`) manuscripts.

It is designed for journal editors, editorial assistants, universities, and researchers who need to verify references quickly, consistently, and transparently.

---

## What it does

- **Extracts references** from a DOCX manuscript automatically.
- **Verifies each reference** against authoritative scholarly databases (Crossref and OpenLibrary).
- **Checks internal consistency**: every in-text citation should have a reference, and every reference should be cited in text.
- **Produces a report** (JSON, CSV, or HTML) of what was found and what needs attention.

---

## Key features

- Microsoft Word (`.docx`) support
- Automatic bibliography detection and reference extraction
- DOI validation
- Crossref and OpenLibrary verification
- Internal consistency check (citations ↔ references)
- English, Turkish, and Generic language profiles
- Parenthetical, narrative, and numeric citation styles
- Local SQLite cache (fewer external requests, faster repeat runs)
- Batch processing of multiple manuscripts
- JSON, CSV, and HTML reports
- Fully offline check for internal consistency (no internet needed)

---

## Requirements

- **Operating system:** Windows 10 or later
- **Disk space:** approximately 300 MB after installation
- **Internet connection:** required for external verification (Crossref / OpenLibrary). The Internal Check runs fully offline.

---

## Getting started

1. Go to the [Releases](https://github.com/kutzun/reference_checker/releases) page.
2. Download the latest installer (`ReferenceChecker_Setup_vX.Y.Z.exe`).
3. Run the installer and launch the application.
4. Upload a DOCX manuscript and follow the on-screen steps.

For a step-by-step walkthrough, see **[[Quick Start]]**.

---

## Documentation

- **[[Installation]]** — how to download and install
- **[[Quick Start]]** — a 5-minute walkthrough
- **[[User Guide – GUI]]** — every tab explained
- **[[User Guide – CLI]]** — running from the command line
- **[[Internal Check Explained]]** — what the internal check does
- **[[Language Profiles]]** — English, Turkish, Generic
- **[[Understanding Results]]** — how to read the reports
- **[[Troubleshooting]]** — common issues
- **[[FAQ]]** — frequently asked questions
- **[[Contributing]]** — how to report bugs or suggest features
- **[[Changelog]]** — version history

---

## Screenshot

*Add a screenshot of the main window here once available.*

---

## Project philosophy

> **Verify every reference. Explain every decision.**

The software prioritizes accuracy, determinism, explainability, and maintainability over cleverness or feature count.

---

## License

MIT Licence. Free to use, modify, and distribute.

## Author

Kutay Uzun — kutayuzun@trakya.edu.trWelcome to the reference_checker wiki!
