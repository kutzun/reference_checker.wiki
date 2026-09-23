# User Guide – CLI

Reference Checker includes a command-line interface for scripted or batch use. The CLI currently performs **external verification only** (Crossref and OpenLibrary). The Internal Check is available only in the GUI.

---

## Requirements

- Python 3.12 or later installed
- The project installed or available on your `PYTHONPATH`
- An internet connection

For most users, the GUI is the recommended way to use the app. The CLI exists for automation.

---

## Installation for CLI use

If you installed via the Windows installer, the CLI is **not** bundled. The installer only provides the graphical application.

To use the CLI, clone the repository and install it in editable mode:

```bash
git clone https://github.com/kutzun/reference_checker.git
cd reference_checker
pip install -e .
```

After this, the `reference-checker` command is available in your terminal.

---

## Basic usage

```bash
reference-checker path\to\manuscript.docx
```

This will:

1. Extract references from the DOCX.
2. Verify each reference against Crossref and OpenLibrary.
3. Write `report.json` and `report.csv` to the `output` folder in the current directory.
4. Print a short summary to the terminal.

**Example output:**

```
Reference verification complete.
References checked: 47
```

---

## Specifying an output directory

```bash
reference-checker path\to\manuscript.docx --output C:\Reports\my-check
```

The directory is created if it does not exist. Two files are written:

- `report.json` — full report, machine-readable
- `report.csv` — flat summary, spreadsheet-friendly

> **Note:** the CLI does **not** produce the HTML report. Use the GUI for that.

---

## Running from source without installing

If you prefer not to install the package, run the CLI module directly from the project root:

```bash
python -m cli.main path\to\manuscript.docx
```

Make sure `src` is on your `PYTHONPATH`. On Windows:

```bash
set PYTHONPATH=src
python -m cli.main path\to\manuscript.docx
```

On macOS or Linux:

```bash
PYTHONPATH=src python -m cli.main path\to\manuscript.docx
```

---

## Exit codes

| Code | Meaning |
|---|---|
| 0 | Verification completed successfully |
| Non-zero | An error occurred (invalid file, missing dependency, network failure) |

The CLI does not currently distinguish between "all references verified" and "some references failed" in its exit code. Both produce exit code 0 if the run itself succeeded.

---

## What the CLI does not do

- **No Internal Check.** The CLI does not run the internal consistency check. Use the GUI for that.
- **No HTML report.** Only JSON and CSV.
- **No batch mode.** One manuscript per invocation. For multiple files, call the CLI in a loop.
- **No progress bar.** The CLI prints a short summary at the end only.

---

## Example: batch processing

To verify every DOCX in a folder, use a shell loop.

**Windows (PowerShell):**

```powershell
Get-ChildItem *.docx | ForEach-Object {
    reference-checker $_.FullName --output "output\$($_.BaseName)"
}
```

**macOS / Linux:**

```bash
for f in *.docx; do
    reference-checker "$f" --output "output/${f%.docx}"
done
```

Each manuscript produces its own `report.json` and `report.csv` inside its output folder.

---

## Related pages

- [[User Guide – GUI]] — the full-featured interface
- [[Understanding Results]] — how to read `report.json` and `report.csv`
- [[Troubleshooting]] — if the CLI fails