# RatavIA Android & Google Play Release Guide (`US-802`)

## 1. Testing Wirelessly Without Using the USB-C Port

When your single USB-C port is needed for other peripherals, connect your Android phone over Wi-Fi instead:

1. **Android 11+ Built-in Wireless Debugging (No USB needed):**
   - Enable **Settings -> Developer options -> Wireless debugging** on the phone.
   - Click **Pair device with pairing code** to get `<IP>:<PAIR_PORT>` and `<CODE>`, then run:
     ```powershell
     adb pair <PHONE_IP>:<PAIR_PORT> <CODE>
     adb connect <PHONE_IP>:<DEBUG_PORT>
     ```
2. **Or via one-time 5-second USB switch:**
   ```powershell
   adb tcpip 5555
   # Unplug USB cable, then connect over Wi-Fi:
   adb connect <PHONE_IP>:5555
   ```
3. **Install & Bridge Studio:**
   ```powershell
   adb reverse tcp:8090 tcp:8090
   cd android
   .\gradlew.bat installDebug
   ```
   Alternatively, open **LAN Studio** inside the app pointing to `http://<PC_LAN_IP>:8090/mobile.html` (enable local LAN cleartext only on trusted home networks or serve via HTTPS reverse proxy).

---

## 2. Signing `.aab` for Google Play Store

1. Generate an upload keystore once (store safely outside Git!):
   ```powershell
   keytool -genkey -v -keystore android/ratavia-upload-keystore.jks -keyalg RSA -keysize 2048 -validity 10000 -alias ratavia-upload
   ```
2. Copy [`android/keystore.properties.example`](../android/keystore.properties.example) to `android/keystore.properties` (gitignored) and fill in your passwords.
3. Build the signed Android App Bundle:
   ```powershell
   cd android
   .\gradlew.bat testDebugUnitTest bundleRelease
   ```
   Output: `android/app/build/outputs/bundle/release/app-release.aab`

---

## 3. Google Play Console Checklist (`com.acidcow.ratavia`)

- **Target API Level:** `targetSdk = 36` (`compileSdk = 36`, `minSdk = 26`).
- **Privacy Policy URL:** `https://acidcow.github.io/ratavia-portal/privacy.html` (source: [`site/privacy.html`](../site/privacy.html)).
- **Hardware Feature Declarations (`required="false"`):** `CAMERA` and `RECORD_AUDIO` are optional so tablets/Chromebooks without cameras remain eligible on Play Store.
- **Permissions / Data Safety Summary:**
  - Zero third-party ads or analytics tracking SDKs.
  - Camera frames and microphone audio are processed locally or over user-configured local USB/LAN Studio links; external Gemini API calls occur only if the user explicitly supplies their own API key.
- **Store Listing Graphics Needed in Play Console:**
  - **App Icon:** `512 × 512` PNG (32-bit, up to 1 MB)
  - **Feature Graphic:** `1024 × 500` PNG/JPEG
  - **Phone Screenshots:** Minimum `2` screenshots (capture directly from Android device or Studio Mobile preview; 16:9 or 9:16, min 320px side)
- **Recommended First Track:** Bump `versionCode` in [`android/app/build.gradle.kts`](../android/app/build.gradle.kts) for every new upload, then upload `app-release.aab` to **Internal testing** first, test offline Chloe + Camera Sign CV + OCR + TTS on testers' phones, then promote to **Closed/Open Beta** or **Production**.

---

## 4. Google Play Console Policy Declarations (Copy-Paste Ready)

Play Console **App content** requires declarations for every `FOREGROUND_SERVICE_*` and high-scrutiny permission present in [`AndroidManifest.xml`](../android/app/src/main/AndroidManifest.xml). All source declarations are tracked in [`android/play_store_declarations.json`](../android/play_store_declarations.json).

### A. Foreground Service Permissions (`Policy -> App content -> Foreground service permissions`)

Published reviewer demo video (unauthenticated direct HTTPS `.mp4`, 31s):
`https://acidcow.github.io/ratavia-portal/demos/ratavia-fgs-demo.mp4`

Paste that single video URL into all 3 sections below (check only **one** task box per permission, e.g. `Other` for Media projection):

- **`mediaProjection` (`FOREGROUND_SERVICE_MEDIA_PROJECTION` — `RatavIACallCaptureService`)**
  > User-initiated MediaProjection + AudioPlaybackCapture session that captures live spoken dialogue from video calls or media apps (e.g., Zoom, Teams, YouTube) in real time and converts it into 3D Sign Language avatar output and captions for Deaf and hard-of-hearing users. Stopped immediately via persistent notification Stop All or closing the overlay.

- **`microphone` (`FOREGROUND_SERVICE_MICROPHONE` — `RatavIACallCaptureService`, `RatavIAOverlayService`)**
  > User-initiated live microphone speech-to-sign interpretation while RatavIA floats as a system overlay over calls or in-person conversations, plus optional dual-channel local+remote live captioning when Audio Source is set to Mic or Both.

- **`specialUse` (`FOREGROUND_SERVICE_SPECIAL_USE`, `PROPERTY_SPECIAL_USE_FGS_SUBTYPE=accessibility_floating_sign_interpreter_overlay` — `RatavIAOverlayService`)**
  > Maintains a user-started persistent accessibility floating window rendering a 3D/2D Sign Language Interpreter avatar and live caption bar across other apps (calls, videos, productivity). Android provides no standard foregroundServiceType for a cross-app visual Sign Language accessibility overlay; the user starts and stops it manually via Quick Settings Tile, home-screen widget, or persistent notification.

### B. AccessibilityService API Declaration (`RatavIAAccessibilityOverlayService`)

- Used solely as an opt-in accessibility aid to host `TYPE_ACCESSIBILITY_OVERLAY` (staying visible over video players) and optionally mirror on-screen subtitle / Live Caption text into 3D signing (`isPassword` / `isEditable` nodes are explicitly skipped).

### C. Native Debug Symbols Warning ("This App Bundle contains native code...")

- **Status:** Non-blocking **Warning** (does not stop Closed Testing or Production release).
- **Root Cause:** RatavIA itself has **zero custom C/C++/JNI code**. Google Play detects pre-stripped prebuilt `.so` binaries pulled transitively into `base/lib/*/` by Maven dependencies (`libmlkit_google_ocr_pipeline.so` from `com.google.mlkit:text-recognition` and `libandroidx.graphics.path.so` from `androidx.graphics`). Because these libraries do not ship unstripped `.sym`/`.dbg` objects (and no Android NDK is needed when there is no local JNI), Gradle outputs `BUNDLE-METADATA/com.android.tools.build.obfuscation/proguard.map` (R8 mapping) without `native-debug-symbols.zip`.
- [`android/app/build.gradle.kts`](../android/app/build.gradle.kts) already configures `ndk { debugSymbolLevel = "SYMBOL_TABLE" }` so if custom native `.so` code is ever added alongside an NDK install, AGP will pack `native-debug-symbols.zip` automatically.
- **Best Practice:** Always keep `isMinifyEnabled = true` and verify `proguard.map` is embedded in the `.aab` (or upload `dist/play_store_assets/RatavIA-Play-v*-mapping.txt`) so Kotlin/Java crashes & ANRs are fully deobfuscated in Play Console.

---

## 5. Automated Release Preflight Gate

To prevent Play Console submission surprises *after* building or uploading:

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File scripts/Check-PlayStoreReadiness.ps1 -AabPath dist/play_store_assets/RatavIA-Play-v1.3.8-signed.aab
```

- Runs automatically at the end of `.\Build-RatavIA.ps1 -Targets AndroidAab` and at the start of `python scripts/publish_play_store.py` (even with `--dry-run`).
- Fails hard on any undeclared `FOREGROUND_SERVICE_*` or high-scrutiny permission not documented in [`android/play_store_declarations.json`](../android/play_store_declarations.json), missing `specialUse` subtype `<property>`, stale `versionCode`, `targetSdk < 35`, missing release signing, or missing R8 `proguard.map`.
- All 3 FGS declarations (`mediaProjection`, `microphone`, `specialUse`) are marked submitted (`declaredInPlayConsole: true`, `2026-12-08`) in [`android/play_store_declarations.json`](../android/play_store_declarations.json) for `v1.3.8` (`versionCode = 19`); pass `-Strict` in CI to enforce zero unsubmitted Console declarations.

