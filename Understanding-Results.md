# Understanding Results

Reference Checker produces output in three places:

- Summary cards and tables, shown in the **Results** and **Internal Check** tabs.
- An **HTML report**, opened in your browser when you click **Download Report**.
- Two files, **`report.json`** and **`report.csv`**, written to your home folder.

This page explains what each field means and how to interpret the results.

---

## Where the files are written

Every time you run verification, two files are written to:

```
C:\Users\<you>\ReferenceChecker_Reports\report.json
C:\Users\<you>\ReferenceChecker_Reports\report.csv
```

The previous files are overwritten. If you want to keep a report, copy it elsewhere or download the HTML version.

---

## The summary cards

Both the external verification and the internal check show summary cards.

### External verification cards

| Card | Meaning |
|---|---|
| Total | Number of references checked |
| Verified | Confidently matched in Crossref or OpenLibrary |
| Manual Review | A possible match was found, but confidence is low |
| Failed | No match found in any provider |
| Avg Confidence | Average confidence score across all references (0.000–1.000) |

### Internal Check cards

| Card | Meaning |
|---|---|
| Citations | Number of in-text citations found in the body |
| References | Number of reference entries checked |
| Missing | Citations that have no matching reference |
| Uncited | References that are never cited |

---

## Status values

Each reference in the report has one of three statuses.

| Status | Meaning | What to do |
|---|---|---|
| `verified` | A high-confidence match was found | Nothing — this reference is fine |
| `manual_review` | A possible match was found, but the confidence is not high enough to mark it verified | Click the Google Search link and check manually |
| `failed` | No match was found in Crossref or OpenLibrary | Check whether the reference is real; it may be a book not indexed by either provider, or the metadata may be incorrect |

---

## Confidence scores

Confidence is a number between `0.000` and `1.000`.

- **0.900 or above** — very likely the correct match.
- **0.700 to 0.899** — probable match; worth a quick manual check.
- **Below 0.700** — unreliable; treat as manual review.

The confidence score is computed from a combination of author match, title similarity, and year match. It is deterministic: the same reference always produces the same score.

---

## The HTML report

Click **Download Report (HTML)** in the Results tab. The report opens in your default browser. It contains:

- A header with the generation date.
- The summary cards.
- A table of every reference with its status and confidence.
- A **Manual Search** link for each reference, opening a Google search for the raw text.

From the browser you can print the report, save it as PDF, or share the HTML file.

---

## The `report.json` file

A machine-readable version of everything. Useful for scripting or feeding into other tools.

**Structure:**

```json
{
  "summary": {
    "total": 47,
    "verified": 41,
    "manual_review": 4,
    "failed": 2,
    "average_confidence": 0.874
  },
  "references": [
    {
      "title": "...",
      "status": "verified",
      "confidence": 0.982,
      "search_url": "https://www.google.com/search?q=...",
      "raw_text": "Smith, J. (2020). Example article. Journal, 12(3), 45-67.",
      "source": "manuscript.docx"
    }
  ]
}
```

**Fields:**

| Field | Meaning |
|---|---|
| `summary` | Aggregate statistics |
| `references` | One entry per reference checked |
| `references[].title` | Best title found by the verifier, or `"Unknown"` |
| `references[].status` | `verified`, `manual_review`, or `failed` |
| `references[].confidence` | 0.0 to 1.0 |
| `references[].search_url` | Google search URL for manual review (may be `null`) |
| `references[].raw_text` | The reference string as it appeared in the document |
| `references[].source` | Filename the reference came from (batch mode) |

---

## The `report.csv` file

A flat summary. Open it in Excel, LibreOffice Calc, or Google Sheets.

**Columns:**

```
metric,value
total,47
verified,41
manual_review,4
failed,2
average_confidence,0.874
```

After the summary, a blank line, then a per-reference table with columns: `reference`, `source` (if applicable), `status`, `confidence`, `search_url`.

---

## The Internal Check does not write files

The Internal Check runs in the GUI only and its results are not written to disk. If you want to keep them, take a screenshot, or copy the tables from the app window.

A future version may add JSON export for the internal check. This is not yet implemented.

---

## Interpreting the results

A few scenarios and what they mean:

### All references verified, Internal Check finds nothing

The manuscript is clean. No action needed.

### Many references failed

Possible causes:

- The manuscript uses a citation style that splits references across paragraphs. Check the Editor tab.
- The references are to books or older articles that Crossref and OpenLibrary do not index well. Manual review is needed.
- There is a network problem. Try again later.

### Internal Check reports many missing references

Possible causes:

- Wrong language profile. See [[Language Profiles]].
- The manuscript contains citation formats the extractor does not recognize (superscripts, footnotes).
- The manuscript really is missing references.

### Internal Check reports many uncited references

This is often correct — many manuscripts list references that the author forgot to cite after editing. Check them one by one.

---

## Related pages

- [[User Guide GUI]] — where these results are displayed
- [[Internal Check Explained]] — what the internal check does
- [[Language Profiles]] — choosing the right profile
- [[Troubleshooting]] — if the results look wrong