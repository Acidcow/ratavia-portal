# RatavIA Commercial Expansion & Multi-Store Go-Live Guide

> Aligned with the [RatavIA Ethics & Time-Limited Licensing Charter](ETHICS_AND_LICENSING_CHARTER.md): **Individuals, schools, clinics, and families always use RatavIA free/sponsored.** Commercial organizations fund sustainable maintenance & development through licensed SaaS/SDK embeds, turnkey vertical plugins, and sponsored accessibility grants.

---

## 1. Commercial Plugins & Vertical Product Opportunities

| Module / Plugin Idea | Target Customers | Core Value Proposition | Licensing Model |
| :--- | :--- | :--- | :--- |
| **Retail Aisle & Wayfinder Plugin** | Pharmacies, supermarkets, transit hubs | Combines `spatial-wayfinding` Gaussian Splat aisle maps + Camera OCR shelf reading + voice/sign checkout kiosk avatar | Per-store commercial build license |
| **Telehealth & Intake Dual-Signer** | Clinics, hospitals, NGOs | Patient intake forms signed & read aloud by Chloe/Dr. Maya (`v1.2+` lip-sync + regional sign dialect) + encrypted offline consent forms | Free for community clinics; enterprise SLA for hospital networks |
| **Corporate LMS & Training Signer** | HR departments, safety trainers | Chrome Extension + SDK side-by-side YouTube/LMS caption+sign overlay (`yt_trainer`) + compliance glossary domain packs (`medical`, `emergency`, `civic`) | Seat-based / annual enterprise key (`issue_license_token.mjs`) |
| **Public Kiosk & Banking Onboarding** | Banks, municipalities, airports | `<ratavia-avatar>` white-label core SDK (`1.07 MB`) with zero-GPU `2.5D Lite` fallback, Braille ARIA log & head-nod/switch motility modes | Annual SDK distribution token |
| **Event & Conference Live Totem** | Universities, expos, city halls | Multi-speaker Whisper diarization + live projected 3D interpreter on hall screens + QR-paired mobile captions/signing (`mobile.html`) | Event / annual venue sponsor tier |
| **Curated Avatar & Dialect Studio Packs** | Broadcasters, ed-tech publishers | Regional sign calibration profiles, domain dictionaries (`education`, `tech`, `hospitality`), and studio-rigged VRM/GLB talent | Revenue share with Deaf/HoH sign consultants |
| **Cross-Platform Corporate Sponsor Bridge** | Partner platforms (e.g. corporate AI suites) | Embed RatavIA Core/Plugins via standardized REST/WebComponent contract while co-sponsoring free consumer Mobile & Desktop releases | Sponsor grant + commercial API SLA |
| **GDL & Agent/Edge Sign API (`US-2301`, Long-Term / Much Later)** | AI agent platforms, LLM providers, wearables, smart glasses, embedded IoT/MCU displays | Compact Gesture Description Language (GDL, ~30–80 B/sign) + bi-directional API for edge devices and autonomous models to emit/render sign language locally | Deferred future commercial API / SDK tier |

---

## 2. Store & Distribution Go-Live Automation Checklist

> **Platform Scope:** Focused on **Web/Website, Chrome Extension, Windows (Portable + Microsoft Store MSIX), Linux (`.deb` / `.tar.gz`), and Android (APK + Google Play `.aab`)**. macOS & iOS are intentionally deprioritized.

### A. Website & Downloadable Licensable SDK (`Acidcow/ratavia-portal`)
- **Public Portal Repo Architecture (Keeps Source Private):** `Acidcow/RatavIA` remains Private while [.github/workflows/deploy-pages.yml](../.github/workflows/deploy-pages.yml) (or `powershell -ExecutionPolicy Bypass -File scripts\publish_portal.ps1 -Push`) compiles `web/public/ratavia_core_avatar.min.js`, `web/public/plugins/*.min.js`, Chloe GLB, `version.json`, `site/`, and public `docs/` and pushes ONLY those built artifacts to **`https://github.com/Acidcow/ratavia-portal`** (`main` branch).
- **One-Time GitHub Setup for Auto-Deploy:**
  1. In `Acidcow/ratavia-portal` → **Settings → Pages**: choose **Source: Deploy from a branch** → **Branch: `main` / `/ (root)`** → **Save** (`https://acidcow.github.io/ratavia-portal/`).
  2. Create a Fine-Grained Personal Access Token scoped only to `Acidcow/ratavia-portal` (**Contents: Read and write**) and save it as secret **`PORTAL_DEPLOY_TOKEN`** inside `Acidcow/RatavIA` → **Settings → Secrets and variables → Actions**.
- **Minting Signed Time-Limited Commercial Tokens:**
  ```powershell
  node scripts/issue_license_token.mjs --tier commercial_enterprise --subject "AcmeCorp" --days 365 --features "white_label,spatial-wayfinding,lip-reading" --build "1.2.0" --secret "$env:RATAVIA_LICENSE_SECRET" --out dist/acme-license.json
  ```
- **Verifying a Token:**
  ```powershell
  node scripts/issue_license_token.mjs --verify dist/acme-license.json --build "1.2.0" --secret "$env:RATAVIA_LICENSE_SECRET"
  ```

### B. Google Play Store (Android `.aab`)
- **Offline Assets Automated in Gradle:** `android/app/build.gradle.kts` (`syncOfflineVisionAssets`) bundles `mobile.html`, `ratavia_3d_engine.min.js`, `vision_worker.min.js`, Chloe (`Rocketbox_AdultFemale_01.glb`), MediaPipe WASM (`vision_wasm_internal.*`), and `hand_landmarker.task` directly into the `.apk` / `.aab`.
- **Release Workflow:** [.github/workflows/release-store-packages.yml](../.github/workflows/release-store-packages.yml) produces `RatavIA-Android-v<ver>.aab` via `./gradlew bundleRelease`.
- **One-Time Store Portal Actions Required (Developer Account):**
  1. Create release upload keystore (`keytool -genkey ...`) and set GitHub secrets `ANDROID_KEYSTORE_BASE64`, `ANDROID_KEYSTORE_PASSWORD`, `ANDROID_KEY_ALIAS`, `ANDROID_KEY_PASSWORD` (or create local `android/keystore.properties`).
  2. Complete Google Play Console **Data Safety** (declare *On-device camera/mic processing; zero cloud upload*) and Accessibility Service / `CAMERA` permission declaration.
  3. Upload `.aab` to Internal Testing track first, verify on physical Android device, then promote to Production.

### C. Microsoft Store (`MSIX` for Windows 10/11)
- **Automated Script & Manifest:** [installer/build_msix.ps1](../installer/build_msix.ps1) + [installer/AppxManifest.xml](../installer/AppxManifest.xml).
- **Build Command (with Windows SDK `makeappx.exe`):**
  ```powershell
  powershell -ExecutionPolicy Bypass -File installer\build_msix.ps1 -Version 1.2.0.0 -Publisher "CN=<YOUR_PARTNER_CENTER_PUBLISHER>"
  ```
- **One-Time Store Portal Actions Required:** Register app identity in Microsoft Partner Center, replace `Publisher="CN=Acidcow"` in `AppxManifest.xml` (or pass `-Publisher` / `-IdentityName`), upload `.msix` (Microsoft Store signs with Partner Center certificate automatically on submission).

### D. Linux Distributions (`.deb` + Portable `.tar.gz`)
- **Automated Script:** [installer/build_linux_packages.sh](../installer/build_linux_packages.sh) and CI job `release-linux-packages` inside [.github/workflows/release-store-packages.yml](../.github/workflows/release-store-packages.yml).
- **Produces:**
  - `dist/ratavia_<ver>_amd64.deb` (installs under `/opt/ratavia`, binary symlink `/usr/local/bin/ratavia-desktop`, `.desktop` menu entry `ratavia.desktop`)
  - `dist/RatavIA-Linux-v<ver>-x64.tar.gz` + `.sha256` checksums
  - Works on Ubuntu, Debian, Linux Mint, Pop!_OS, Fedora/Arch (via `.tar.gz` or `AppImage` when `appimagetool` is installed).
