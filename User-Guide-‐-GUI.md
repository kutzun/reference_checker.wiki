# User Guide – GUI

This page describes every tab in the Reference Checker window.

The window has six tabs:

Upload | Editor | Progress | Results | Internal Check | About


---

## Upload

The starting point. Use this tab to load a `.docx` manuscript.

**What you can do:**

- Drag and drop one or more `.docx` files into the drop zone.
- Or click the drop zone to browse for files.
- Multiple files can be uploaded at once (batch mode).

**What happens:**

- The app scans each file for a reference section.
- It extracts each reference entry.
- References from all uploaded files are combined into a single list.
- You are moved to the **Editor** tab automatically.

**Reference section detection**

The app recognizes common headings, including:

- English: `References`, `Bibliography`, `Works Cited`, `Literature Cited`, `Sources`
- Turkish: `Kaynakça`, `Kaynaklar`, `Referanslar`, `Bibliyografya`
- German: `Literaturverzeichnis`, `Quellenverzeichnis`

If none of these is present, no references are extracted. Add a heading and re-upload.

---

## Editor

Review and correct the extracted references before verification.

**The table**

Each row has five columns:

| Column | Meaning |
|---|---|
| Source | The file the reference was extracted from (batch mode) |
| Authors | Semicolon-separated list of authors |
| Title | The reference title |
| Year | Publication year |
| Raw Text | The original string as it appeared in the document |

**What you can do:**

- Click any cell to edit its value. Changes save automatically.
- Click a column header to sort by that column.
- Drag column borders to resize.
- Select one or more rows, then click **Delete Selected** to remove them.
- Click **Add Row** to add a missing reference manually.
- Click **Start Verification** when the list looks correct.

**Tips**

- The **Authors** column uses semicolons as separators. Example: `Smith, J.; Brown, A.`
- The **Year** column must contain digits only. Leave it empty if unknown.
- The **Raw Text** column is what the app originally extracted. It is preserved for the report, even after you edit other fields.

---

## Progress

Displays the status of an external verification run.

- A spinner indicates the verification is running.
- A progress bar fills as each reference is checked.
- A label shows `Processing N of M (P%)`.

You can navigate to other tabs while verification runs. When it finishes, the app switches to the **Results** tab automatically.

**Approximate speed**

Each reference requires one or two HTTP requests to Crossref or OpenLibrary. On a typical connection:

- 20 references: about 30 seconds
- 100 references: about 2–3 minutes

A repeated verification of the same references is much faster because results are cached locally.

---

## Results

Summary of the external verification.

**Summary cards**

| Card | Meaning |
|---|---|
| Total | Number of references checked |
| Verified | Confidently matched in Crossref or OpenLibrary |
| Manual Review | A possible match was found, but confidence is low |
| Failed | No match found |
| Avg Confidence | Average confidence score across all references |

**Reference table**

Below the cards is a table listing every reference with its status and confidence. Statuses are colour-coded:

- **Verified** (green) — high-confidence match
- **Manual Review** (orange) — needs your judgement
- **Failed** (red) — no match found

**Manual review section**

References flagged for manual review are listed below the table, each with a **Search in Google** link that opens a pre-filled search in your browser.

**Download report**

Click **Download Report (HTML)** to open a formatted report in your browser. You can print it, save it as PDF, or share it.

The app also writes two files to your home folder:

ReferenceChecker_Reports\report.json
ReferenceChecker_Reports\report.csv


---

## Internal Check

Runs a fully offline consistency check between in-text citations and the reference list.

**What it checks**

1. Every in-text citation should have a matching reference.
2. Every reference should be cited at least once in text.

**Language Profile**

Before running, choose one of:

- **English**
- **Turkish**
- **Generic** (language-independent, less accurate for narrative citations)

See **[[Language Profiles]]** for guidance.

**Run the check**

Click **Run Internal Check**. The app does not contact any external service.

**Results**

Four summary cards appear:

| Card | Meaning |
|---|---|
| Citations | Number of in-text citations found |
| References | Number of reference entries checked |
| Missing | Citations with no matching reference |
| Uncited | References that are never cited |

Below the cards are two tables, if applicable:

- **Missing References** — each row shows the citation, its location (paragraph number), and a short message.
- **Uncited References** — each row shows the reference text and a short message.

If both tables are empty, the manuscript is internally consistent.

**Reference source**

If you have edited references in the **Editor** tab, the Internal Check uses those edited references. If the editor is empty, the Internal Check extracts fresh from the DOCX.

See **[[Internal Check Explained]]** for more details.

---

## About

Information about the app.

- Version number
- Developer contact
- License
- Acknowledgments (Crossref and OpenLibrary)

---

## Tips and shortcuts

- **Right-click menu** — the app provides a custom right-click menu with Copy, Cut, Paste, and Select All. The native browser context menu is replaced.
- **Text selection** — text in the app can be selected and copied with the mouse or keyboard.
- **Multiple runs** — you can run verification, edit references, and run verification again. The app will re-use cached results where possible.
- **Internal Check is offline** — if your internet connection drops, external verification will fail but the Internal Check will still work.

---

## Related pages

- **[[Quick Start]]** — 5-minute walkthrough
- **[[Internal Check Explained]]** — how the internal check works
- **[[Language Profiles]]** — choosing the right profile
- **[[Understanding Results]]** — reading the outputs
- **[[Troubleshooting]]** — when something goes wrong