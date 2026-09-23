A **language profile** tells the Internal Check which narrative citation markers to expect in the manuscript. It affects only how **narrative** citations are recognized. Parenthetical and numeric citations work the same way in every language.

---

## The three profiles

### English

Use for manuscripts written in English.

Handles narrative markers such as:

- `According to Smith (2020), ...`
- `Smith (2020) argues that ...`
- `As shown by Smith and Jones (2020), ...`
- `Smith (2020, p. 45) reports ...`
- `As cited in Smith (2020), ...`
- `As noted by Smith (2020), ...`

Also strips common prefix markers:

- `e.g.`, `i.e.`, `see`, `see also`, `cf.`, `also`, `but see`, `but cf.`

---

### Turkish

Use for manuscripts written in Turkish.

Handles narrative markers such as:

- `Yılmaz (2020) belirtmiştir.`
- `Yılmaz (2020)'e göre, ...`
- `Yılmaz (2020) tarafından yapılan çalışmada ...`
- `Bkz. Yılmaz (2020).`
- `Bakınız (Yılmaz ve Kaya, 2020).`

Also recognizes Turkish conjunction and abbreviation forms:

- Conjunctions: `ve`, `ile`, `&`
- Et-al equivalents: `vd.`, `ve ark.`, `ve diğerleri`

---

### Generic

Use when you are not sure, or for languages other than English and Turkish.

The Generic profile applies no language-specific rules. It still recognizes:

- Parenthetical author-year citations: `(Smith, 2020)`, `(Smith & Jones, 2020)`, `(Smith et al., 2020)`
- Numeric citations: `[1]`, `[1-3]`, `[1,3-5]`

It does **not** strip language-specific narrative markers. Narrative citations in a language without a dedicated profile will often be missed, or the leading words will end up in the author name.

---

## Which one should I choose?

| Manuscript language | Recommended profile |
|---|---|
| English | English |
| Turkish | Turkish |
| Any other language | Generic |
| Mixed (e.g. a Turkish manuscript with English citations) | Try Turkish first; if you see many missed narrative citations, try Generic |

When in doubt, run the check twice — once with each profile — and compare the results.

---

## What the profile does not change

- **Parenthetical citations.** `(Smith, 2020)` is recognized in every profile.
- **Numeric citations.** `[1]`, `[1-3]` are recognized in every profile.
- **External verification.** Crossref and OpenLibrary matching are unaffected by the language profile.
- **Normalization.** Author names, years, and suffixes are normalized the same way regardless of profile. Turkish-specific rules (like folding `ı` to `i`) are always active.

---

## Adding a new language

If you want to add a profile for another language (for example, German), you would add one entry to `src/internal_check/profiles/__init__.py`. The extractor does not need to change.

A profile is a small data structure:

- **conjunctions** — words like `and`, `&`, `und`, `et`
- **et_al_markers** — abbreviations like `et al.`, `vd.`, `u. a.`
- **narrative_leading** — phrases that come before the author, like `according to`, `nach`
- **narrative_trailing** — phrases that come after the year-parenthesis, like `göre`, `zufolge`

If you would like to contribute a profile, see [[Contributing]].

---

## Related pages

- [[Internal Check Explained]] — how the check works
- [[User Guide GUI]] — where to select the profile
- [[Troubleshooting]] — if the wrong profile is producing strange results