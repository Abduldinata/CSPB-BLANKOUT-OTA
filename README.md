# CSPB Blankout — Public OTA Distribution Repository

Repo publik ini **KHUSUS distribusi patch OTA** (`.so` binary + resource/data game) untuk Launcher Android CSPB Blankout.
Source code utama tetap terpisah di repo private.

## Alur Rilis Patch Baru
1. Jalankan `node tools/build_ota_release.mjs --version 1.0.x --notes "..." --extra "..." --pack-id "..." --pack-dirs "..."`.
2. Jika ada paket `.zip` di `releases/`, upload ke **GitHub Releases** dengan tag `v1.0.x`.
3. Commit & push `manifest.json` + `files/` ke branch `main`.

- **Manifest URL:** `https://raw.githubusercontent.com/Abduldinata/CSPB-BLANKOUT-OTA/main/manifest.json`
