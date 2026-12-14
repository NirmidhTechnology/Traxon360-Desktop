# Installing Traxon360 for Windows

## Prerequisites
1. Your organization's **Traxon360 Windows Backup** access must be switched **ON** by Nirmidh Technology Super Admin.
2. You need a Web login (`Owner`, `Admin`, `Manager`, `Accountant`, `Dispatcher`, or `Viewer`).  
   *(Driver and Supervisor accounts are restricted to Web/Mobile portals and cannot sign in to the desktop backup app.)*

---

## Step-by-Step Setup

1. **Download the Installer:** Get the latest `Traxon360-Setup-<version>.exe` from the [Latest Release](https://github.com/NirmidhTechnology/Traxon360-Desktop/releases/latest).
2. **Windows SmartScreen Prompt (Early / Unsigned Builds):**
   - If Windows Defender SmartScreen displays *"Windows protected your PC"*, click **More info** and then **Run anyway**.
   - *(Once Nirmidh Technology's Authenticode Cloud HSM certificate is attached to release signing, Windows displays Nirmidh Technology as the verified publisher directly.)*
3. **Follow the Installation Wizard:**
   - Review the **Terms of Use / License**.
   - Keep or customize the installation folder (installs cleanly in user space — **no Administrator privileges required**).
   - Desktop and Start Menu shortcuts are created automatically.
4. **Sign In & Initial Sync:**
   - Launch **Traxon360** and sign in with your Traxon360 Web email and password.
   - Open **Settings & Backup Dir** in the sidebar to set your preferred local backup folder (default: `Documents\Traxon360 Backup\<Company Name>`).
   - Click **Sync & Download All** in the top bar to populate your encrypted vault and local Excel workbooks.

---

## Frequently Asked Questions

- **Can I view my data without internet?**  
  Yes. Once synced, you can unlock the app offline anytime with the same Traxon360 password used on this PC.
- **What happens if our Traxon360 subscription expires?**  
  New background syncing stops cleanly with an informational banner, while **100% of records synced up to your last active date remain readable and exportable**.
- **Can someone create or edit records from the Windows app?**  
  No — by design, the desktop app is strictly read-only. Use [app.traxon360.com](https://app.traxon360.com) for day-to-day edits.
- **Does uninstalling delete my Excel exports?**  
  No. Standard upgrades and uninstallers preserve your user vault and local backup directory unless you explicitly click **Remove backup from this PC**.
