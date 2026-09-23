Frequently asked questions about Reference Checker. Answers are short; each section links to a longer page where relevant.

---

## General

### What does Reference Checker do?

It verifies bibliographic references in a Word (`.docx`) manuscript. It does two things:

1. **External verification** — checks each reference against Crossref and OpenLibrary.
2. **Internal Check** — verifies that every in-text citation has a reference, and every reference is cited in text.

### Who is it for?

Journal editors, editorial assistants, universities, and researchers who need to verify references quickly and consistently.

### Is it free?

Yes. Reference Checker is released under the MIT Licence. It is free to use, modify, and distribute.

### Does it work offline?

Partly.

- **External verification** requires an internet connection (Crossref and OpenLibrary).
- **The Internal Check** runs fully offline. If your connection drops, the Internal Check still works.

### Is my manuscript uploaded to a server?

No. The app runs entirely on your computer. The only outbound requests are to Crossref and OpenLibrary when you run external verification. Your manuscript files are never uploaded anywhere.

### Which operating systems are supported?

Windows 10 or later (64-bit). The source code can be run on macOS or Linux, but installers are provided for Windows only.

---

## Installation

### Do I need to install Python?

No. The Windows installer bundles everything the app needs.

If you want to use the command-line interface, you do need Python. See [[User Guide CLI]].

### Why does Windows show "Windows protected your PC"?

The installer is not digitally signed. This is a standard warning for unsigned software. Click **More info**, then **Run anyway**. The source code is public, so you can verify what the installer contains.

### Where is the app installed?

By default:

```
C:\Program Files (x86)\ReferenceChecker
```

You can change this during installation.

### Where are the reports saved?

In your home folder:

```
C:\Users\<you>\ReferenceChecker_Reports\
```

Two files are written: `report.json` and `report.csv`. The HTML report is opened in your browser when you click **Download Report**.

---

## Usage

### What file formats can I upload?

Microsoft Word documents only: `.docx`. Older `.doc` files are not supported. Convert them first.

### Can I upload multiple files at once?

Yes. The Upload tab accepts multiple files. References from all files are combined into a single Editor list. Each reference is tagged with the source filename so you can see where it came from.

### Do I have to edit the references before verification?

No, but it helps. The more accurate the author, title, and year fields, the more likely external verification will succeed.

### How long does verification take?

Roughly:

- 20 references: about 30 seconds
- 100 references: about 2–3 minutes

Repeat runs are faster because results are cached locally.

### Can I stop a verification mid-run?

Not from the GUI. Close the app to stop it.

### Can I use the app without the internet?

For the Internal Check, yes. For external verification, no.

---

## Internal Check

### What is the difference between the Internal Check and external verification?

- **External verification** compares your references against Crossref and OpenLibrary. It answers: *"Do these references exist?"*
- **The Internal Check** compares your manuscript against itself. It answers: *"Do the citations and the reference list agree with each other?"*

The two checks are independent. You can run either one without the other.

### Does the Internal Check need internet?

No. It runs fully offline.

### Which citation styles are supported?

Three, automatically:

- Parenthetical: `(Smith, 2020)`
- Narrative: `According to Smith (2020)`
- Numeric: `[1]`, `[1-3]`

### Why are there three language profiles?

The profile only affects how **narrative** citations are recognized. Turkish and English use different phrases (`göre` vs `according to`). Parenthetical and numeric citations work the same in every language.

See [[Language Profiles]] for guidance.

### Why does the Internal Check report a citation as missing when I can see it in the reference list?

A few common causes:

- The reference has a different first author or year than the citation.
- The language profile does not match the manuscript.
- The citation format is not one of the three supported styles.

See [[Troubleshooting]] for more.

### Are statistical expressions like `(M = 2.985)` counted as citations?

No. Statistical expressions containing `=`, `<`, `>`, `%`, Greek letters, or decimal numbers are automatically ignored.

### Why does it not detect superscript citations?

The DOCX parser reads plain text only. Superscript formatting is not visible to it. This is a known limitation. See [[Internal Check Explained]] for details.

### Can I export the Internal Check results?

Not yet. The Internal Check results are shown in the app only. A future version may add JSON export.

---

## Reports

### What report formats are available?

- **HTML** — opened in your browser, printable to PDF
- **JSON** — machine-readable, written to your home folder
- **CSV** — spreadsheet-friendly, written to your home folder

Excel and PDF are not currently produced by the app. To get a PDF, open the HTML report and print to PDF.

### Where can I find the HTML report?

It is not saved by default. When you click **Download Report (HTML)**, the report opens in your browser. Save it from there if you want to keep it.

---

## Technical

### What technology is it built with?

- Python 3.12+
- NiceGUI for the interface
- Crossref API and OpenLibrary API for verification
- Local SQLite cache for repeat requests

### Can I run it from source?

Yes. See the [repository](https://github.com/kutzun/reference_checker) for details. The `pyproject.toml` file lists the dependencies.

### Is there a command-line version?

Yes, for external verification only. See [[User Guide CLI]].

---

## Contributing

### How do I report a bug?

Open an issue on the [Issues](https://github.com/kutzun/reference_checker/issues) page. Include:

- What you did
- What you expected
- What actually happened
- The app version (shown in the About tab)

See [[Contributing]] for details.

### Can I contribute a new language profile?

Yes. See the end of [[Language Profiles]] for how profiles are structured, and [[Contributing]] for how to submit changes.

### Will there be more features?

The tool is considered feature-complete for its scope. New features are added only when a real user reports a real limitation. If you have a concrete case where the tool fails, please open an issue.

---

## Related pages

- [[Installation]] — install and update
- [[Quick Start]] — first run
- [[Internal Check Explained]] — how the internal check works
- [[Language Profiles]] — profile guidance
- [[Troubleshooting]] — when something goes wrong
- [[Contributing]] — reporting bugs and suggesting features