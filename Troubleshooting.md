# Troubleshooting

This page lists common problems and how to resolve them. Find the symptom that matches what you are seeing.

---

## Installation and startup

### Windows shows "Windows protected your PC"

This is a standard SmartScreen warning for software that is not digitally signed. The app is open source; the code is in this repository.

1. Click **More info**.
2. Click **Run anyway**.

### The installer finishes but the app does not start

1. Open the install folder (default: `C:\Program Files (x86)\ReferenceChecker`).
2. Confirm you see a `.exe` file and a folder named `_internal`.
3. If `_internal` is missing, the installation was incomplete. Re-run the installer.

### "Unable to execute file" during installation

This usually means the installer is looking for a file that is not there. This happens if you have both an old and a new version installed. Uninstall the old version first, then run the new installer.

### The app window opens but is blank

Close the app, wait a few seconds, and start it again. The first launch after installation can take a little longer because the app is unpacking.

---

## Upload and reference extraction

### "No references found" after uploading

The reference section was not recognized. The app looks for a heading such as:

- English: `References`, `Bibliography`, `Works Cited`, `Literature Cited`, `Sources`
- Turkish: `Kaynakça`, `Kaynaklar`, `Referanslar`, `Bibliyografya`
- German: `Literaturverzeichnis`, `Quellenverzeichnis`

**Fix:** add a heading with one of those exact words on its own line, above the reference list. Then upload again.

### Only some references were found

Some reference entries may be split across multiple paragraphs, or separated by unusual punctuation. **Fix:**

1. Open the **Editor** tab.
2. Click **Add Row** and type the missing reference manually.
3. Fill in at least the authors and year.

### A non-reference paragraph appears in the list

Sometimes a heading or page number is captured as a reference. **Fix:**

1. Open the **Editor** tab.
2. Select the row.
3. Click **Delete Selected**.

---

## External verification

### Verification is very slow

Each reference requires one or two HTTP requests. On a slow connection, 100 references can take several minutes.

**Tips:**

- Re-running verification on the same references is much faster because results are cached locally.
- You can navigate to other tabs while verification runs.

### All references fail verification

Possible causes:

- **No internet connection.** Check your connection and try again.
- **A firewall or proxy is blocking Crossref or OpenLibrary.** Try from a different network.
- **The references are very old or very obscure.** Crossref and OpenLibrary do not index everything.

**Fix:** connect to the internet, or open the manual search links for each failed reference.

### "Manual Review" for most references

The confidence score is below the verified threshold. This often happens when the reference list is formatted unusually, or when the title field is missing.

**Fix:**

1. Open the **Editor** tab.
2. Check that the **Title** and **Year** columns are filled.
3. Run verification again.

### The report opens but has no reference table

The report was generated before any references were checked. Run verification first, then click **Download Report** again.

---

## Internal Check

### Many missing references reported

Possible causes:

- **Wrong language profile.** The profile affects how narrative citations are recognized. Try **English**, **Turkish**, or **Generic** and compare.
- **Unusual citation format.** See the **What it does not do** section in [[Internal Check Explained]] for known limitations.
- **The references really are missing.** In that case, the Internal Check is correct.

### All references reported as uncited

Possible causes:

- **The body text contains no recognizable citations.** Confirm the manuscript body has citations such as `(Smith, 2020)`.
- **Numeric citations in a format the extractor does not recognize.** Only `[1]`, `[1-3]`, `[1,3-5]` are recognized. Parentheses like `(1)` are treated as author-year citations.

### Statistical values are reported as citations

This should not happen in v1.1.0 or later — statistical expressions like `(M = 2.985; SD = 1.0345)` are filtered out. If you see this on v1.1.0, please report it via [[Contributing]].

### Superscript citations are not detected

This is a known limitation. Superscript years such as `Smith²⁰²⁰` are not detected, because the DOCX parser reads plain text only. **Workaround:** use parenthetical citations, or accept that those citations will not be checked.

### A reference with the same author and year as another is flagged as ambiguous

Two entries with the same first author and same year are treated as ambiguous rather than matched one-to-one. **Fix:** add a year suffix (`2020a`, `2020b`) in the reference list to distinguish them.

---

## GUI behaviour

### Right-click does not show a menu

The app provides its own right-click menu with Copy, Cut, Paste, and Select All. If right-click does nothing:

1. Make sure you are running v1.1.0 or later.
2. Try selecting text first — Copy and Cut only appear when text is selected.
3. Paste only works when the cursor is inside an editable field.

### Text cannot be selected

Text selection is enabled in v1.1.0. If selection does not work, confirm you are running the latest version.

### The Editor tab shows no data after uploading a new file

The Editor tab always shows the most recent upload. If you uploaded a new file and the table looks empty, wait a moment — the table rebuilds when the tab is opened.

---

## Getting more help

If your problem is not covered here:

1. Check the [[FAQ]].
2. Search the [Issues](https://github.com/kutzun/reference_checker/issues) page in case someone has reported the same problem.
3. Open a new issue with the details described in [[Contributing]].

---

## Related pages

- [[Installation]] — install problems
- [[Internal Check Explained]] — internal check limitations
- [[Language Profiles]] — profile-related issues
- [[FAQ]] — quick answers