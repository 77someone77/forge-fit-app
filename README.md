# FORGE FIT

Offline Kurdish (Sorani, RTL) gym tracker. Data (exercises, photos, workouts) lives in IndexedDB on the device.

## Easiest: install without any IPA (no Mac needed)
Host the `www/` folder on any HTTPS site (GitHub Pages is free), open it in **Safari** on the iPhone, Share -> **Add to Home Screen**.
After the first open it works fully offline and keeps its data.

## Real .ipa for ESign (free cloud Mac via GitHub Actions)
1. Create a GitHub repo and upload this whole folder (keep `.github/workflows`).
2. Repo -> **Actions** -> **Build FORGE FIT IPA** -> **Run workflow**.
3. When it finishes, download the **FORGEFIT-ipa** artifact and unzip to get `FORGEFIT.ipa` (unsigned).
4. On the PC/iPhone, import it into **ESign**, sign with your certificate + provisioning profile, install.
Bundle ID: `com.forgefit.app` (ESign can change it).

Note: re-signing with a free Apple ID may expire the app after 7 days; data is kept on reinstall only if the bundle ID stays the same.
