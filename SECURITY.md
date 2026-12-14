# Security Architecture & Policy

Traxon360 for Windows is designed around a **zero-secret client** model: nothing inside the distributed `.exe` can be extracted to impersonate a server, forge backup files, or access another company's data.

## 1. Zero Backend Credentials in the Application
- The Windows binary embeds **only**:
  - The public HTTPS API origin
  - The **public** Ed25519 signature verification key (never the private signing key)
- User authentication uses standard scoped bearer tokens tied to that individual user, company, and local `device-id`, subject to server-side revocation (`sessionsRevokedAt`) and company entitlement checks.

## 2. Encrypted Local Vault & Tamper Detection
- **Master Key Protection:** Each Windows user profile generates a random vault encryption key wrapped via **Windows DPAPI (`Electron safeStorage`)**, ensuring backup files copied to another PC or another Windows user account cannot be decrypted.
- **At-Rest Cipher:** Synced data tables and document blobs are stored using **AES-256-GCM** authenticated encryption.
- **Ed25519 Payload Verification:** Every synced page downloaded from Traxon360 carries an Ed25519 signature computed server-side. Traxon360 for Windows verifies the signature on read; any manual modification of vault files on disk is detected and flagged rather than silently rendered as genuine.
- **Electron Hardening:** Context isolation, process sandboxing, strict ASAR integrity fuses (`@electron/fuses`), disabled Node integration in renderers, and locked navigation / `connect-src 'none'` Content-Security-Policy are enforced in release builds.

## 3. Auto-Update Integrity Verification
- Every published release contains `latest.yml` with the exact **SHA-512** checksum and byte size of `Traxon360-Setup-<version>.exe`.
- `electron-updater` rejects any update payload whose SHA-512 hash or length does not match `latest.yml`.

## 4. Reporting a Security Vulnerability
If you discover a security concern in Traxon360 for Windows, please **do not disclose it in a public GitHub issue**. Contact your Nirmidh Technology support representative directly or reach out through your Traxon360 company portal support desk with reproduction details.
