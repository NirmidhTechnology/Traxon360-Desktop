# Changelog

All notable releases of **Traxon360 for Windows** are documented in this file.

## [1.0.7] — 2026-12-15

### Fixed & Improved
- **Clean Excel Exports (No Internal Record IDs):** Removed `Record id` from all `.xlsx` and `.csv` exports, placed natural IDs (`Employee ID`, `Vehicle`, `Invoice No.`) first, removed duplicate user ID columns, and fixed trailing dots on integer numbers (`0` instead of `0.`).
- **Alert Badges & Status Colors:** Color-coded Alert `Severity` badges (Critical red, Warning amber) and semantic `Open` / `Resolved` status pills, plus Title-Cased `entityType`.
- **Clickable Attendance Names & Hover Fix:** Clicking any employee name in Attendance Weekly or Daily view opens their profile; darkened hover highlight fixed so rows stay readable.
- **Document Preview & Child Bill Attachments:** Added Web-style printable Document Sheets on Invoices, Payment Receipts, Payment Vouchers, Purchases, and Expenses, plus attachments from child Payment Request Bills and Document Renewals.

## [1.0.6] — 2026-12-14

### Fixed
- **Driver & Trip Label Resolution:** Shows readable driver/employee names (`Name (Code)`), Trip labels (`Vehicle · Route · Date`), and Trip Order titles (`Route · Date`) instead of raw database IDs (`cmx...`) or bare codes (`E111`).
- **Enum Casing & Payroll Table Columns:** Formatted `PAID`, `OPEN`, `ASSIGNED`, `GOOGLE`, etc. into clean Title/sentence case while keeping acronyms uppercase, added `Payment Status` to Weekly & Monthly Payroll tables, and suppressed duplicate `*UserId` rows on detail views.

## [1.0.5] — 2026-12-14

### Improved
- **Clean Production Branding:** Removed internal API hostnames and `PRODUCTION` badges from customer-facing Production title bar, Sign-In screen, Settings, and recovery banners (while keeping `STAGING` / `LOCAL` badges visible for testing).

## [1.0.4] — 2026-12-14

### Improved
- **Redesigned Settings & Local Backup Page:** Balanced 4-tile top summary strip (`Connected Server`, `Synced Records`, `Encrypted Cache`, `Last Synced`), equal-height two-column cards, icon-badged headers, styled folder path bar, sleek toggle switch for **Auto-update Excel on every Sync**, clean key-value vault/update rows, and a symmetrical `4×2` **Backup Folder Structure** grid with zero orphan tiles.

## [1.0.3] — 2026-12-14

### Added
- **Environment Visibility:** Live **Production** / **Staging** / **Local** pill in the custom title bar, Sign-In footer, and **Settings → Local Vault, Sync & Updates** so you always know which server dashboard you are viewing.
- **Manual Check for Updates Feedback:** Dedicated **Check for updates** button in Settings shows live progress and opens the update dialog immediately when a new build is available.

### Fixed
- **Expired Session & Cross-Server Vault Recovery:** Replaced the stuck red tamper / silent `Restore` loop with a clear recovery banner (`Sign in to Production/Staging` + `Clear local copy`) whenever cached data came from another server or expired session.
- **Clean Release Notes Rendering:** Decodes HTML entities (`&amp;`, etc.) and renders concise bullet points instead of truncated raw text.

### Improved
- **Redesigned Update Popup:** Crisp left-aligned dialog with version transition badge (`vCurrent → vNext`), bulleted **What's new** card, smooth download progress, and clean dark/light theme support.

## [1.0.2] — 2026-12-14

### Fixed
- **Automatic Vault Restore on Signature/Key Change:** Re-downloads any local table whose signature verification failed instead of hiding sidebar modules or staying stuck on `0 synced records`.
- **Progress Strip Icon Sizing:** Fixed oversized checkmark SVG rendering inside the top sync status strip (`16×16`).

### Improved
- **Clean Sidebar & Unified Settings:** Consolidated **Local Save Directory**, **Sync & Download All Now**, **Local Vault Stats**, **Check for updates**, and **Clear local copy** cleanly inside the bottom-left **Settings (`⚙`)** screen so the main sidebar stays focused exclusively on Dashboard and company modules.
- **Faster Live Polling:** Desktop config & update checks refresh every 5 minutes and on window focus (1-minute throttle).

## [1.0.1] — 2026-12-14

### Added
- **Enhanced In-App Update Popup:** Displays an interactive modal dialog as soon as an update is available/downloading (with live percentage progress bar and release notes summary) and prompts with **Update ready — Restart & update** once downloaded.
- **Window Focus Update Check:** Focusing the Traxon360 window automatically checks for newly published releases (throttled safely) alongside startup and 20-minute background checks.
- **Settings & Backup Dir:** Dedicated screen to choose a custom local save directory and enable automatic Web-styled `.xlsx` workbook updates after every sync.
- **Organized Local Backup Hierarchy:** Exports structured folders (`01_Fleet`, `02_Operations`, `03_Finance`, `04_HR`, `05_Store_and_Workshop`, `06_Full_Database`) + top **Sync & Download All** progress status bar.
- **Staging & Production Switching Support:** Runtime API switching seamlessly supports authorized Traxon360 staging & production endpoints without rebuilding client binaries.

### Improved
- Responsive full-width desktop shell across window sizes with theme toggle, custom maximize/minimize/close controls, and clean Web UI card parity.
- Sidebar automatically matches only the modules, client packs, and ledgers enabled for your company.

## [1.0.0] — 2026-12-14

### Initial Release
- Standalone Windows `x64` NSIS Setup Wizard (`Traxon360-Setup-1.0.0.exe`).
- Branded splash window and read-only encrypted local vault (DPAPI + AES-256-GCM + Ed25519 signature verification).
- Offline & post-subscription browsing and Excel/CSV export for Fleet, Trips, Operations, Payroll, Attendance, Challans, Bank Reconciliation, and Finance tables.
