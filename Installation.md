# Installation

Reference Checker is distributed as a Windows installer. This page explains how to install, update, and uninstall the application.

---

## Requirements

- **Operating system:** Windows 10 or later (64-bit)
- **Disk space:** approximately 300 MB after installation
- **Internet connection:** required for external verification against Crossref and OpenLibrary. The Internal Check works fully offline.

No Python installation is required. Everything the app needs is bundled inside the installer.

---

## Download

1. Go to the [Releases](https://github.com/kutzun/reference_checker/releases) page.
2. Find the latest release (for example, **v1.1.0**).
3. Under **Assets**, download: ReferenceChecker_Setup_vX.Y.Z.exe

where `X.Y.Z` is the version number of the release.

---

## Install

1. Double-click the downloaded file.
2. Windows may show a **SmartScreen** warning because the installer is not digitally signed. Click **More info** and then **Run anyway**.
3. Follow the installer prompts:
   - Choose the install location (the default is `C:\Program Files (x86)\ReferenceChecker`).
   - Optionally tick **Create a desktop icon**.
4. When installation finishes, leave **Launch Reference Checker** checked and click **Finish**. The app will open in a new window.

---

## Launching the app later

After installation, you can start the app from any of these places:

- **Start Menu** → Reference Checker
- **Desktop icon** (if you selected this during install)
- **Installation folder** → `ReferenceChecker_vX_Y.exe`

---

## Updating

There is no auto-updater. To update to a newer version:

1. Download the new installer from the [Releases](https://github.com/kutzun/reference_checker/releases) page.
2. Uninstall the current version first (see below), then run the new installer.

This is deliberate: it prevents mixed-version files from accumulating in the install folder.

---

## Uninstalling

1. Open **Settings → Apps → Installed apps**.
2. Search for **Reference Checker**.
3. Click the three-dot menu and choose **Uninstall**.
4. Follow the prompts.

Your verification reports are stored separately in your home folder (`ReferenceChecker_Reports`) and are **not** removed by the uninstaller.

---

## Notes

- The installer does **not** require administrator rights if you install to a user folder. The default location (`Program Files`) does require admin rights.
- The application is not code-signed. This is why SmartScreen shows a warning. The source code is available in this repository for anyone who wants to verify what the installer contains.
- If you see a **“Windows protected your PC”** message, click **More info**, then **Run anyway**. This is a standard warning for unsigned software.

---

## Troubleshooting install issues

If the installer fails, or the app does not start after installation, see **[[Troubleshooting]]**.

---

## Related pages

- **[[Quick Start]]** — what to do after installing
- **[[User Guide – GUI]]** — how to use each tab
- **[[Troubleshooting]]** — common problems
