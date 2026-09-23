# Internal Check Explained

The **Internal Check** verifies that a manuscript is internally consistent: every in-text citation should have a corresponding entry in the reference list, and every entry in the reference list should be cited at least once in the text.

Unlike external verification, the Internal Check does not contact any service. It runs fully offline and only compares the manuscript against itself.

---

## What it checks

Two conditions:

1. **Every in-text citation has a reference.**
   If the text says `(Smith, 2020)` but the reference list has no Smith 2020 entry, the citation is flagged as **missing**.

2. **Every reference is cited in text.**
   If the reference list contains `Jones, A. (2019)` but the text never cites Jones 2019, the reference is flagged as **uncited**.

When the manuscript is consistent, both lists are empty.

---

## Citation styles supported

The Internal Check handles three citation styles automatically. You do not need to tell it which style the manuscript uses.

### Parenthetical author-year

Common in APA, Chicago (author-date), and Harvard styles.

```
(Smith, 2020)
(Smith & Jones, 2020)
(Smith et al., 2020)
(Smith, 2020; Jones, 2019)
(Smith, 2020a; Smith, 2020b)
```

### Narrative

When the author name is part of the sentence, and the year appears in parentheses after it.

```
According to Smith (2020), ...
Smith (2020) argues that ...
As shown by Smith and Jones (2020), ...
Smith (2020, p. 45) reports that ...
```

### Numeric

Common in IEEE, Vancouver, and many medical journals. The number refers to the position of the reference in the list: `[1]` is the first reference, `[2]` is the second, and so on.

```
[1]
[1,2]
[1-3]
[1,3-5]
```

---

## What is ignored

The Internal Check deliberately ignores things that look like citations but are not.

### Statistical expressions

Any parenthetical segment containing a statistical operator (`=`, `<`, `>`, `%`, Greek letters, or a decimal number with two or more digits) is skipped.

```
(M = 2.985; SD = 1.0345)
(t(38) = 2.45, p = .02)
(95% CI [1.2, 3.4])
(χ² = 5.67, df = 2)
```

### Prefix markers

Common qualifiers at the start of a citation are removed before matching.

```
(e.g., Smith, 2020)
(i.e., Smith, 2020)
(see Smith, 2020)
(see also Smith, 2020)
(also Smith, 2020)
(but see Smith, 2020)
```

The author is still extracted correctly, and `e.g.`, `i.e.`, `see`, and similar markers are not treated as part of the author name.

### Author-name suffixes

Common suffixes at the end of a surname are stripped, so they do not prevent a match.

```
Nelson Jr, R. (2024)   →  matches  (Nelson, 2024)
Smith III, J. (2020)   →  matches  (Smith, 2020)
```

### Lowercase surname particles

Surnames that begin with lowercase particles are recognized correctly.

```
van der Klis, M. (2022)   →  matches  (van der Klis, 2022)
von Neumann, J. (1945)    →  matches  (von Neumann, 1945)
de la Cruz, J. (2010)     →  matches  (de la Cruz, 2010)
```

---

## Language profiles

Before running the check, choose a profile: **English**, **Turkish**, or **Generic**.

The profile only affects how **narrative** citations are recognized. Parenthetical and numeric citations work the same in every language.

- **English** — for manuscripts written in English.
- **Turkish** — for manuscripts written in Turkish. Handles Turkish narrative markers such as `göre`, `tarafından`, `belirtmiştir`.
- **Generic** — no language-specific rules. Works for parenthetical and numeric citations. Narrative extraction is less accurate.

See [[Language Profiles]] for details.

---

## What it does not do

The Internal Check has limits. Knowing them helps you interpret the results.

- **No superscript citations.** Citations like `Smith²⁰²⁰` (year as a superscript) are not detected, because the DOCX parser reads plain text only.
- **No footnote parsing.** Citations in footnotes or endnotes are not read.
- **No page-locator matching.** `(Smith, 2020, p. 45)` is treated as `(Smith, 2020)`; the page number is ignored.
- **No author disambiguation beyond the first author.** Two references with the same first author and year are flagged as ambiguous rather than resolved.
- **No re-parsing of edited references.** If you edited the reference list in the Editor tab, the Internal Check uses your edited values. If the editor is empty, it extracts fresh from the DOCX.

---

## How to read the results

After running the check, four summary cards appear:

| Card | Meaning |
|---|---|
| Citations | Number of in-text citations found |
| References | Number of reference entries checked |
| Missing | Citations with no matching reference |
| Uncited | References that are never cited |

Below the cards, two tables may appear:

- **Missing References** — one row per unmatched citation, with the raw citation, its location (paragraph number), and a short message.
- **Uncited References** — one row per uncited reference, with the reference text and a short message.

If both tables are empty, the manuscript is internally consistent.

---

## Common causes of false positives

If the Internal Check reports issues that you believe are wrong, check these first.

| Symptom | Likely cause | Fix |
|---|---|---|
| Many missing references in a Turkish manuscript | Generic or English profile selected | Switch to the Turkish profile |
| `(e.g., Author, Year)` treated as a missing citation | You are on an older version | Update to v1.1.0 or later |
| `van der Klis` flagged as missing | You are on an older version | Update to v1.1.0 or later |
| `Nelson Jr` flagged as missing | You are on an older version | Update to v1.1.0 or later |
| Superscript citations not detected | Limitation of the current version | Cite in parenthetical form, or accept the limitation |

---

## Related pages

- [[User Guide GUI]] — the Internal Check tab
- [[Language Profiles]] — choosing the right profile
- [[Understanding Results]] — the report format
- [[Troubleshooting]] — when something goes wrong