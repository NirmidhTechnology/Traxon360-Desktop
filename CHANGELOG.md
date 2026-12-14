# Changelog

All notable releases of **Traxon360 for Windows** are documented in this file.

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
