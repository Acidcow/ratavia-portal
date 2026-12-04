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
