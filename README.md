<p align="center">
  <img src="./assets/wordmark-light.png" alt="Traxon360 for Windows" width="320" />
</p>

<h1 align="center">Traxon360 for Windows</h1>

<p align="center">
  <strong>Encrypted local fleet backup, offline viewer &amp; automatic Excel mirror for Traxon360 customers.</strong><br />
  <sub>Built by Nirmidh Technology · Zero backend secrets stored on client PCs · Read-only tamper-verified vault</sub>
</p>

<p align="center">
  <a href="https://github.com/NirmidhTechnology/Traxon360-Desktop/releases/latest">
    <img src="https://img.shields.io/github/v/release/NirmidhTechnology/Traxon360-Desktop?display_name=tag&style=for-the-badge&color=2f6bff&label=Latest%20Release" alt="Latest Release" />
  </a>
  <a href="https://github.com/NirmidhTechnology/Traxon360-Desktop/releases/latest">
    <img src="https://img.shields.io/github/downloads/NirmidhTechnology/Traxon360-Desktop/total?style=for-the-badge&color=16a34a&label=Downloads" alt="Downloads" />
  </a>
  <img src="https://img.shields.io/badge/Platform-Windows%2010%20%2F%2011%20(x64)-0b1640?style=for-the-badge&logo=windows" alt="Windows x64" />
  <a href="./LICENSE">
    <img src="https://img.shields.io/badge/License-Proprietary%20EULA-475569?style=for-the-badge" alt="Proprietary EULA" />
  </a>
</p>

<p align="center">
  <a href="https://github.com/NirmidhTechnology/Traxon360-Desktop/releases/latest/download/Traxon360-Setup-1.0.1.exe">
    <img src="https://img.shields.io/badge/%E2%AC%87%20%20Download%20Traxon360%20for%20Windows%20(v1.0.1%20%C2%B7%20.exe)-2f6bff?style=for-the-badge&logo=windows&logoColor=white" alt="Download Traxon360 for Windows (.exe)" height="44" />
  </a>
  &nbsp;
  <a href="https://github.com/NirmidhTechnology/Traxon360-Desktop/releases/latest">
    <img src="https://img.shields.io/badge/All%20Releases%20%26%20Checksums-1e293b?style=for-the-badge" alt="All Releases" height="44" />
  </a>
</p>

<p align="center">
  <a href="./docs/INSTALLATION.md">Installation Guide</a>
  &nbsp;·&nbsp;
  <a href="./docs/UPDATING.md">Auto-Update Guide</a>
  &nbsp;·&nbsp;
  <a href="./CHANGELOG.md">Changelog</a>
  &nbsp;·&nbsp;
  <a href="./SECURITY.md">Security</a>
</p>

### Direct Downloads (`v1.0.1`)

| File | Description | Download |
| :--- | :--- | :--- |
| **`Traxon360-Setup-1.0.1.exe`** | Windows 10/11 (`x64`) Setup Wizard (122.7 MB) | [Download Installer (.exe)](https://github.com/NirmidhTechnology/Traxon360-Desktop/releases/latest/download/Traxon360-Setup-1.0.1.exe) |
| **`latest.yml`** | Auto-updater manifest &amp; SHA-512 verification | [View latest.yml](https://github.com/NirmidhTechnology/Traxon360-Desktop/releases/latest/download/latest.yml) |
| **`Traxon360-Setup-1.0.1.exe.blockmap`** | Delta update blockmap for fast incremental upgrades | [Download Blockmap](https://github.com/NirmidhTechnology/Traxon360-Desktop/releases/latest/download/Traxon360-Setup-1.0.1.exe.blockmap) |

---

## Overview

**Traxon360 for Windows** keeps an always-in-sync, read-only encrypted backup of your company's Traxon360 operational, fleet, HR, and financial data directly on your Windows PC.

- **Always Accessible Offline & Post-Subscription:** Every record synced up to your last active date remains viewable and exportable anytime on your PC — even without internet or after a subscription ends.
- **Strictly Read-Only Guardrails:** Day-to-day creating and editing stays on [app.traxon360.com](https://app.traxon360.com). The desktop app never writes back or alters live operational records.
- **Zero Server Secrets in the App:** Client machines authenticate strictly with normal user logins (`Owner`, `Admin`, `Manager`, `Accountant`, `Dispatcher`, or `Viewer`) and verify server responses using only an embedded public Ed25519 signature key.
- **Automatic In-App Updates:** Launching the app, focusing the window, or leaving it open checks GitHub Releases automatically and shows an instant **Update available / Update ready** popup with one-click **Restart & update**.

> **Note:** This public repository publishes official Windows release installers (`Traxon360-Setup-*.exe`), delta blockmaps, update manifests (`latest.yml`), and documentation. Application source code is proprietary and maintained privately by Nirmidh Technology.

---

## Preview

<table>
  <tr>
    <td width="50%" align="center">
      <img src="./assets/dashboard-preview.jpg" alt="Traxon360 Desktop Fleet Command Center (Demo Company)" />
      <br />
      <sub><strong>Fleet Command Center</strong> — Web-matched glass UI with KPIs, charts &amp; read-only local vault</sub>
    </td>
    <td width="50%" align="center">
      <img src="./assets/sync-update-preview.jpg" alt="Settings, Local Excel Mirror & Instant Update Modal" />
      <br />
      <sub><strong>Local Backup Folder &amp; In-App Auto-Updater</strong> — Organized Excel mirrors &amp; instant restart popup</sub>
    </td>
  </tr>
</table>

---

## Key Capabilities

| Capability | Details |
| :--- | :--- |
| **Encrypted Local Vault** | Data pages are encrypted at rest with **AES-256-GCM** using a master key sealed to your Windows user profile via **Windows DPAPI (`safeStorage`)** + **Ed25519** signature verification. |
| **Hierarchical Excel Mirror** | Choose any folder in **Settings &amp; Backup Dir** and keep organized Web-styled `.xlsx` workbooks synced automatically across `01_Fleet`, `02_Operations`, `03_Finance`, `04_HR`, `05_Store_and_Workshop`, and `06_Full_Database`. |
| **Responsive Layout &amp; Theme** | Adapts cleanly across laptops, desktops, and ultrawide monitors with both Dark &amp; Light themes and custom window controls. |
| **Cross-Version Vault Preservation** | Upgrading (`1.0.0` → `1.0.1` → future versions) installs silently over your existing app directory while preserving your encrypted vault, settings, and local Excel backups. |
| **Real-Time Revocation &amp; Company Scoping** | Mirrors only the modules, client packs, and ledgers enabled for your company, and respects Web session/user revocation automatically. |

---

## System Requirements

- **OS:** Windows 10 (64-bit, 1903+) or Windows 11 (64-bit)
- **Architecture:** `x64`
- **Disk Space:** ~350 MB for application + space for your company's synced documents and Excel workbooks
- **Company Account:** Active **Traxon360 Windows Backup** toggle enabled in Super Admin for initial sync (already-synced local data opens offline anytime)

---

## Quick Start

1. Download the latest installer from the [Releases page](https://github.com/NirmidhTechnology/Traxon360-Desktop/releases/latest) (`Traxon360-Setup-1.0.1.exe`).
2. Run the setup wizard and install for your Windows user profile (no Administrator rights required).
3. Sign in with your Traxon360 company Web credentials (`Owner`, `Admin`, `Manager`, `Accountant`, `Dispatcher`, or `Viewer`).
4. Go to **Settings & Backup Dir** to pick a local backup folder and click **Sync & Download All**.

For SmartScreen guidance and company activation steps, see [docs/INSTALLATION.md](./docs/INSTALLATION.md).

---

## Support & Links

- **Web Portal:** [app.traxon360.com](https://app.traxon360.com)
- **Report a Desktop Issue:** [Open an Issue](https://github.com/NirmidhTechnology/Traxon360-Desktop/issues/new/choose)
- **Documentation:** [Installation Guide](./docs/INSTALLATION.md) · [Auto-Updates](./docs/UPDATING.md) · [Security Model](./SECURITY.md)

<p align="center">
  <br />
  <img src="./assets/nirmidh-logo-light.png" alt="Nirmidh Technology" height="34" />
  <br />
  <sub>© 2026 Nirmidh Technology. All Rights Reserved. See <a href="./LICENSE">LICENSE</a>.</sub>
</p>
