# Quick Start

This page walks you through a complete session: uploading a manuscript, verifying its references, and running the internal consistency check. Expect about 5 minutes for a typical manuscript.

---

## Before you begin

- Make sure you have installed the app. See **[[Installation]]** if you have not.
- Have a `.docx` manuscript ready. It must contain a clearly labelled reference section (for example, "References" or "Kaynakça").
- Make sure you have an internet connection. Verification against Crossref and OpenLibrary requires it.

---

## Step 1 — Open the app

Launch **Reference Checker** from the Start Menu or the desktop icon.

You will see a window with six tabs:

---

## Step 2 — Upload your manuscript

1. Open the **Upload** tab.
2. Drag your `.docx` file into the drop zone, or click the zone to browse for the file.
3. Wait for the message **“Found N references”**.

The app automatically detects the reference section and extracts each entry.

> **Nothing found?** The reference section may not be labelled. Add a heading such as **References** or **Kaynakça** above the list and try again.

---

## Step 3 — Review the extracted references

1. Switch to the **Editor** tab.
2. A table appears with one row per reference, showing authors, title, year, and the raw text.
3. Click any cell to edit it. Changes are saved automatically.
4. If an entry is clearly not a reference (a stray heading, a page number), select its row and click **Delete Selected**.
5. If a reference is missing, click **Add Row** and fill in what you know.

You do not have to fix every detail — but the more accurate the fields, the better the external verification works.

---

## Step 4 — Run external verification

1. Click **Start Verification** in the Editor tab.
2. The **Progress** tab shows a progress bar and a count of references processed.
3. When it finishes, the **Results** tab opens automatically.

The **Results** tab shows:

- **Total** — number of references checked
- **Verified** — matched in Crossref or OpenLibrary
- **Manual Review** — a possible match was found but confidence is low
- **Failed** — no match found
- **Avg Confidence** — average match score across all references

Below the summary there is a table of every reference, with a **Google Search** link for anything that needs manual review.

---

## Step 5 — Run the internal consistency check

The internal check compares the in-text citations in the manuscript body against the reference list. It does not contact any external service.

1. Open the **Internal Check** tab.
2. Choose a **Language Profile**: English, Turkish, or Generic.
3. Click **Run Internal Check**.

The tab shows four summary cards and, if there are issues, two tables:

- **Missing References** — citations in the text that have no matching reference
- **Uncited References** — references that are never cited in the text

If both tables are empty, the manuscript is internally consistent.

For details, see **[[Internal Check Explained]]**.

---

## Step 6 — Save your report

Back in the **Results** tab, click **Download Report (HTML)**. The report opens in your default browser. From there you can print it, save it as PDF, or share it with a collaborator.

The app also writes two files to your home folder:

C:\Users<you>\ReferenceChecker_Reports\report.json
C:\Users<you>\ReferenceChecker_Reports\report.csv


These are regenerated each time you run verification.

---

## Summary of the workflow

Upload DOCX
↓
Review references in Editor
↓
Start Verification (external)
↓
View Results
↓
Run Internal Check (local)
↓
Download Report


---

## Common pitfalls

| Symptom | Likely cause | Fix |
|---|---|---|
| No references found | Reference section is not labelled | Add a heading "References" or "Kaynakça" |
| Verification is slow | Many references, or slow network | Wait; the cache makes repeat runs much faster |
| Many missing references in Internal Check | Wrong language profile selected | Try English, Turkish, or Generic |
| Internal Check finds nothing | Manuscript has no in-text citations | Confirm the body text actually contains citations |

---

## Related pages

- **[[User Guide – GUI]]** — every tab in detail
- **[[Internal Check Explained]]** — how the internal check works
- **[[Language Profiles]]** — when to use each profile
- **[[Understanding Results]]** — how to read the outputs
- **[[Troubleshooting]]** — if something goes wrong