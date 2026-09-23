Release history for Reference Checker. Full release notes and downloadable installers are on the [Releases](https://github.com/kutzun/reference_checker/releases) page.

---

## v1.1.0

**Released:** 21 September 2026

### Added

- **Internal Check** tab: verifies that every in-text citation has a matching reference, and every reference is cited in text.
- Three citation styles supported: parenthetical, narrative, and numeric.
- English, Turkish, and Generic language profiles.
- Statistical expressions such as `(M = 2.985; SD = 1.0345)` are automatically ignored.
- Custom right-click menu (Copy, Cut, Paste, Select All), since the native context menu was unavailable in the packaged app.
- Text selection in the packaged app.

### Fixed

- Author parsing now handles surnames containing the substring "and" (`Chandler`, `Anderson`).
- Author parsing now handles lowercase surname particles (`van der Klis`, `von Neumann`, `de la Cruz`).
- Author parsing now handles suffixes such as `Jr`, `Sr`, `II`, `III`, `IV`.
- Citation extraction now strips prefixes such as `e.g.`, `i.e.`, `see`, `also`, `but see`, `cf.` before matching.
- The Editor tab no longer triggers a `resize_grid` NameError.
- Background verification no longer triggers "current slot cannot be determined".

### Changed

- Version label updated from v1.0 to v1.1.0 in the app, the report, and the package metadata.

---

## v1.0.1

**Released:** 21 September 2026

### Fixed

- `extract_title` returned an empty string instead of `None` when no title was found.
- `export_csv` silently dropped the report when given a flat summary dictionary.
- References of the form `Smith, J. (2020). Example article.` were dropped during extraction.
- `Chandler` and similar surnames were split incorrectly on the "and" inside them.

> These were pre-existing bugs from v1.0, surfaced by the test suite.

---

## v1.0

**Released:** September 2026

Initial public release.

- Microsoft Word (`.docx`) support.
- Automatic bibliography detection and reference extraction.
- Crossref and OpenLibrary verification.
- Local SQLite cache.
- Batch processing of multiple files.
- JSON, CSV, and HTML reports.
- NiceGUI interface with Upload, Editor, Progress, Results, and About tabs.

---

## Version numbering

The project follows [semantic versioning](https://semver.org/):

- **Major** (`X.0.0`) — changes that break compatibility.
- **Minor** (`1.X.0`) — new features that do not break compatibility.
- **Patch** (`1.0.X`) — bug fixes only.

The on-screen version (About tab) and the release tag on GitHub always match.

---

## Related pages

- [[Home]] — overview
- [[Installation]] — download and install
- [[Contributing]] — how to report bugs or suggest changes