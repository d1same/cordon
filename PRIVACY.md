# Cordon Privacy Policy

_Last updated: 2026-11-30_

Cordon is a desktop multi-tenant web browser built for managed service provider (MSP) technicians. Cordon is designed so that **your browsing data, client sessions, credentials, and settings stay on your computer**.

## Data Cordon collects

**None.** Cordon does not include analytics, telemetry, crash-reporting servers, advertising SDKs, or user-tracking accounts. We do not collect, transmit, or sell your browsing history, cookies, passwords, bookmarks, or client lists.

## Data stored locally on your device

All application data is stored locally under your Windows user profile (`%APPDATA%\Cordon` or its Store app-data container):

- **Isolated browser sessions:** Cookies, local storage, and caches are stored per client/tool partition and encrypted at rest using Windows DPAPI.
- **Passwords & app lock:** Optional saved credentials and the app-lock PIN are encrypted locally on your device and never leave your machine.
- **Settings, clients, bookmarks & extensions:** Stored locally in JSON files on your device. If you explicitly choose to import bookmarks or unpacked extensions from another local browser, Cordon reads only the local files you select.
- **Local spellcheck & autocorrect:** Runs locally on your device; typed text is never sent to any Cordon server.

## Network connections made by Cordon

Beyond the websites you choose to visit, Cordon makes only limited HTTPS requests required for browser security and upkeep:

1. **Security advisories and updates:** Direct (non-Store) builds check Cordon's public GitHub releases feed (`github.com/d1same/cordon`) for signed updates and critical security notices (`cordon-policy.json`). Microsoft Store builds receive updates through Microsoft Store and check only the signed `cordon-policy.json` advisory file. No personal or device identifiers are sent.
2. **Optional ad-blocking filter lists:** If you enable the built-in ad blocker, Cordon uses bundled/updated public filter lists to block trackers locally.
3. **Favicons:** When you add a site or shortcut, Cordon fetches the site's favicon directly from that site over HTTPS.

## Deleting your data

Uninstalling Cordon removes its local application data. You can also clear individual client sessions or wipe all local browser data from inside Cordon's Settings at any time.

## Contact

For privacy or security questions, open an issue on [github.com/d1same/cordon](https://github.com/d1same/cordon).
