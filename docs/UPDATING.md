# Auto-Updates & Cross-Version Compatibility

Traxon360 for Windows checks this repository's GitHub Releases automatically so every customer workstation stays current without manual re-downloads.

## When Update Checks Run
1. **On Application Launch:** Checks immediately after reading runtime update configuration.
2. **Every 20 Minutes:** Polls in the background while the app stays open.
3. **On Window Focus:** Re-checks automatically (at most once per 5 minutes) when you bring Traxon360 back into focus.
4. **Manual Check:** Anytime from **Account → Check for updates**.

## Update Popup Flow
1. As soon as a newer `latest.yml` version is published to **GitHub Releases**, Traxon360 displays the **Update available** modal showing live download progress (with an option to continue downloading in the background).
2. Once the installer passes **SHA-512 checksum verification**, Traxon360 displays the **Update ready** popup and a Windows system notification.
3. Clicking **Restart & update** (or simply quitting Traxon360) applies the update cleanly and relaunches the new version.

## Cross-Version Compatibility Guarantee
- **Local Encrypted Vault Preserved:** Upgrades overwrite only the application binary in `%LocalAppData%\Programs\Traxon360`. Your DPAPI-encrypted `%AppData%\Traxon360\vault`, settings (`settings.json`), `device-id`, and custom local Excel backup folders remain completely intact across versions (`1.0.0` → `1.0.1` → `1.1.x` → `2.x`).
- **Schema Evolution Safe:** The desktop app renders table columns dynamically from each synced table's server manifest, so newly added backend columns or modules appear seamlessly after a sync without breaking older or newer desktop builds.
