# RatavIA — Product Backlog & Phased Roadmap

## 1. Roadmap Overview

```mermaid
flowchart LR
    V1["Phase 1 (v0.1 - v0.3)<br/>2D Multi-Layer Canvas<br/>Ratavia Base Rig<br/>Web Speech & Action Bus"]
    V2["Phase 2 (v0.4 - v0.6)<br/>Desktop Transparent Window<br/>Chrome MV3 Extension<br/>Local Whisper & WASAPI"]
    V3["Phase 3 (v0.7 - v0.9)<br/>Expressive 3D NMM & CV<br/>Motility & Vision Plugins<br/>Mobile LAN Companion"]
    V4["Phase 4 (v1.0 - v1.1)<br/>3D Hybrid Models (glTF/VRM)<br/>White-Label SDK & Lazy Plugins<br/>Modular Installers"]
    V5["Phase 5 (v1.1 - v1.2)<br/>Product Portal & CI/CD<br/>Android Offline Companion<br/>Sign Eval & Chloe Default"]
    V6["Phase 6 - 7 (v1.2+)<br/>Desktop Pet & Roam UI<br/>Demographic Calibration (E9)<br/>Lip-Reading & Security (E10-11)"]

    V1 --> V2 --> V3 --> V4 --> V5 --> V6
```

---

## 2. Phase 1: 2D Multi-Layer Core & Web Canvas (Current Milestone: v0.1.0-alpha)

### Epic 1.1: Core Engine & Data Schemas
- [x] **US-101: Avatar Manifest Schema**: Generic JSON schema defining character metadata, layers, states, visemes, and actions.
- [x] **US-102: Rig Kinematics Engine**: Procedural respiration wave, Poisson stochastic blink scheduler, and spring-damper gaze tracking.
- [x] **US-103: Viseme & Speech Synchronization**: Audio amplitude thresholding and phoneme-to-viseme mapping.
- [x] **US-104: Ratavia Action Bus**: Extensible capability registry with permission guards and visual reaction state coupling.
- [x] **US-105: Core Unit Tests**: 100% test coverage across core mathematical kinematics and dispatching.

### Epic 1.2: Web Presentation & Interactive Playground
- [x] **US-106: Canvas 2D Multi-Layer Compositor**: Render Ratavia's layered plates (wink idle, speaking HUD, thinking tablet, hex shield, comms, victory).
- [x] **US-107: Speech Synthesis & Lip Sync**: Web Speech API integration that speaks responses aloud while synchronizing mouth visemes.
- [x] **US-108: Microphone Voice Input**: Speech-to-text recognition allowing the user to converse verbally with Ratavia.
- [x] **US-109: Staging Frame & Environmental Overlays**: Toggleable Sandstone Alien Monolith viewport and animated alert pulse scanlines.
- [x] **US-110: Interactive Control Dashboard**: Live state switcher, layer inspector, Action Bus trigger runner, and white-label theme customizer.

---

## 3. Phase 2: Desktop Integration & Advanced Extensibility (Milestone: v0.5.0)

### Epic 2.1: Desktop Transparent Overlay Window
- [~] **US-201: Native Desktop Shell (`ratavia-desktop`)**: Native Windows WebView2 + `tao` + `wry` binary (`ratavia-desktop.exe`) auto-starting Studio `:8090` and loading `?mode=pet`. *(Linux Wayland/X11 & macOS native builds remain untested.)*
- [x] **US-202: Frameless Transparent Window**: Borderless, always-on-top transparent alpha WebView2 viewport (`engine.setDesktopOverlayMode(true)` + `scene.background = null`), skipped from Windows taskbar (`with_skip_taskbar(true)`).
- [x] **US-203: Dynamic Click-Through Toggle**: Global hotkey `Ctrl+Alt+G`, tray toggle, and hover HUD pill toggling `set_ignore_cursor_events(...)` (`ClickThroughGhost` pass-through to underlying apps).
- [x] **US-204: Desktop Edge Snapping & Dragging**: Work-area bottom-right anchoring above Windows taskbar, interactive `⠿ Drag` handle (`drag_window()`), plus `MultiMonitorSnapStore` (`crates/ratavia-desktop/src/overlay.rs` & `main.rs`) persisting per-monitor position & DPI placement in `monitor_layout.json`.
- [x] **US-205: System Tray & Quick Actions**: Native Kiff Shaka tray icon + menu: Show/Hide (`Ctrl+Alt+R`), Ghost Mode (`Ctrl+Alt+G`), Open Full Studio (`:8090`), Open Product Portal (`/site/`), and Quit.

### Epic 2.2: Desktop Audio & Speech Pipeline
- [x] **US-206: Multi-Source Audio & Loopback Capture**: Mic, Browser Tab (`Sound Out`), App/Screen stream, plus native Windows WASAPI system loopback (`pyaudiowpatch`). *(Hotword wake-word inside native desktop tray remains open.)*
- [x] **US-207: Native Offline STT/TTS**: Offline `faster-whisper` ASR (`:8000`) + Web Speech TTS with contextual consistency repair and fluff stripping.

### Epic 2.3: Extensible Desktop Actions
- [x] **US-208: Sandboxed Automation Macro Runner**: Added deterministic `SafeMacroEngine` & `SafeMacroRule` capability-guarded evaluator (`crates/ratavia-core/src/automation.rs`) inside `ratavia-core` + wired into `ratavia-desktop`.
- [x] **US-209: Intelligent Form Dictation & Clipboard/Selection Reader**: Webpage form input dictation (`Fill Input` in Chrome Extension) + Vision selection/clipboard TTS readout (`aria-live`). *(System-wide desktop OS auto-filler outside Chrome remains open.)*
- [x] **US-210: Local File Watcher & Notifications**: Implemented cross-platform `FileWatchRegistry` (`crates/ratavia-core/src/automation.rs`) with sensitive credential path rejection + `--watch <path>` live notifications in `ratavia-desktop`.
- [~] **US-211: Native Per-Process WASAPI Loopback & Multi-Output Routing**: System-wide WASAPI loopback per playback endpoint is live in `ratavia_asr_server.py` (`pyaudiowpatch`); true per-PID Windows `PROCESS_LOOPBACK` isolation (`Teams.exe` / `VLC.exe`) inside native Rust/Tauri remains open.

---

## 4. Phase 3: Dynamic Deformations, Vision & Security (Milestone: v0.8.0)

### Epic 3.1: 2.5D Mesh Deformation
- [x] **US-301: Triangular Delaunay Mesh Rigging**: Added Rust `DeformableMesh25D` triangulation + head-turn parallax (`crates/ratavia-core/src/mesh_25d.rs`) and upgraded `render2dLiteFrame` (`ratavia_core_engine.js`) to render a 2.5D triangular-mesh-deformed avatar head with perspective parallax.
- [x] **US-302: Secondary Dynamics (Inertia & Bounce)**: Added `SecondarySpringDynamics` in Rust and damped spring-damper inertia (`_procHairSpring` & `_meshSpring`) for procedural hair wisps, back hair, and collar/pendant in both 3D procedural and 2.5D Lite modes.

### Epic 3.2: Multimodal Computer Vision
- [x] **US-303: Webcam Motion, Head-Gesture & 3D Gaze Tracking**: Offline `32×24` luminance-centroid Head-Nod / Head-Shake / Deliberate Blink triggers in `motility-assist` plus optical 3D eye/gaze tracking (`VisionAnalyzer.analyzeFaceFromPixels` -> `engine.setEyeGaze()`).
- [x] **US-304: Emotion & Facial Mirroring**: Real-time offline webcam facial expression estimator (`analyzeFaceFromPixels` / `analyzeFaceFromVideo`) driving `engine.applyFaceMirroring()` onto VRM/GLB ARKit/FACS morphs (`blink`, `aa`, `happy`, `surprised`, `angry`) and Studio `🪞 Mirror Face & Gaze`.
- [x] **US-305: Hand Gesture Triggers**: Recognizing wave, thumbs-up, thumbs-down, peace, point, fist grasp, and open hand to mirror or trigger avatar actions.
- [x] **US-308: Offline Computer Vision Sign Language Interpreter**: MediaPipe 21-point hand-landmarking + off-thread Web Worker (`vision_worker.js` -> `vision_worker.min.js`) + custom video motion learning + pose similarity comparison (`vision_analyzer.js`). *(Optional native TensorRT/YOLO backend for complex multi-person signing remains future work.)*

### Epic 3.3: Enterprise Security & Vault
- [x] **US-306: AES-256 Encrypted Credential Store**: WebCrypto PBKDF2-SHA256 + AES-256-GCM encrypted local vault (`web/src/security_vault.js` + `#sVaultPassphrase` in Studio AI/Security tab) plus Rust `EncryptedVaultEnvelope` schema (`crates/ratavia-core/src/security.rs`).
- [x] **US-307: Audit Logging**: Tamper-evident hash-chained `AuditLogger` integrated into Rust `ActionBus::dispatch()` (`crates/ratavia-core/src/action_bus.rs`) and browser `TamperEvidentAuditLog` with chain verification & JSON export in Studio.

---

## 5. Phase 4: 3D Models, Plugins & Enterprise White-Labelling (Milestone: v1.0–v1.1)

### Epic 4.1: 3D Model Support
- [x] **US-401: VRM & glTF 3D Loader**: Loads 6 MIT Rocketbox realistic 82-bone human `.glb` models, 34 `.vrm` models, and stylized procedural Studio rigs with FACS/ARKit + Oculus viseme morphs.
- [x] **US-402: Unified Core Architecture**: Extracted clean base `RataviaCoreEngine` (`procedural_rig.js`, `glb_vrm_adapter.js`), shared `sign_playback_driver.js`, and dynamic Studio showcase.

### Epic 4.2: Enterprise White-Label SDK & Modular Plugins
- [x] **US-403: Single-Script Core Embedding & Lazy Plugins**: `<script src=".../ratavia_core_avatar.min.js">` + `<ratavia-avatar plugins="sign-language,motility-assist">` loading on-demand chunks cleanly (`public/plugins/*.min.js`).
- [x] **US-404: Theme, Brand & Pop-Out Customizer**: Dynamic accent/backdrop/brand attribute overrides, chromeless pop-out windows, and cross-tab Chrome Extension relay.

---

## 6. Phase 5: Product Launch, Website, Hosting & Provisioning Pipeline *(PARKED PRIORITY BACKLOG)*

### Epic 5.1: Professional Product Showcase Website *(Kara-Inspired UX)*
- [x] **US-501: Official RatavIA Product Website (`site/index.html`)**: Dedicated portal with live interactive `<ratavia-avatar>` hero demo (lazy-loading `sign_language.min.js`), Light/Dark/WCAG High-Contrast theme toggle, skip-link navigation, and 4 persona tabs.
- [x] **US-502: Public Interactive Roadmap, Downloads Hub, Beta Registration & Feedback (`version.json`, `/api/feedback`)**: Live release/roadmap rendering from `version.json` + GitHub Releases API, Windows/macOS/Extension/SDK installer provisioning cards, anonymized diagnostics exporter, GitHub Issue deep-links, and local Support Tracker queue.

### Epic 5.2: Secure Hosting, Build & Release Provisioning CI/CD
- [x] **US-503: Automated GitHub Actions Build, Pages & Release Pipeline (`.github/workflows/`)**: Runs JS/Python/Rust verification on push/PR, publishes static website + Core SDK CDN to GitHub Pages (`deploy-pages.yml`), and packages tagged releases (`ci-and-release.yml`).
- [ ] **US-504: Code-Signed Windows Installer & Auto-Updater**: Authenticode-signed Inno Setup `.exe` / MSIX installer (eliminating Windows SmartScreen & AV false positives for non-technical testers) plus lightweight auto-update version check.
- [~] **US-505: Chrome Web Store Publishing Pipeline**: Added MV3 validator, file integrity check & clean production ZIP packager (`installer/build_chrome_extension_store.ps1` + off-thread `vision_worker.min.js`). Remaining: Chrome Web Store API client credentials & store listing review.

### Epic 5.3: Additional High-Value Feature Candidates
- [x] **US-506: Lightweight macOS Tester Bundle**: `installer/install_mac.sh` + double-clickable `.command` launchers + macOS `Application Support` state directory (`ratavia_service_manager.py`).
- [x] **US-507: True Local Screen/Image OCR (`Windows.Media.Ocr` via `/api/ocr`)**: Read text aloud inside screenshots, photos, or scanned docs directly into Vision-Assist TTS & Braille Clean ARIA (`🔤 Image / Screenshot OCR`).
- [x] **US-508: Wireless Phone Camera Stream (`mobile.html` → Desktop CV Sign Cam)**: Stream live phone camera JPEG frames over LAN (`/api/cam/frame`, `/api/cam/meta`, `/api/cam/latest.jpg`) straight into Studio Vision & Learn (`📱 Phone Cam`) cleanly with zero cloud STUN/TURN dependencies.
- [~] **US-509: Animated Continuous Motion Clip Lexicon (`PoseKeyframe[]` / BVH)**: Added continuous `MOTION_CLIP_LEXICON` (`PoseKeyframe[]` across ASL/SASL/BSL), `interpolateSignPoses` frame-level smoothstep interpolation, and `parseBvhToSignClip` / `exportSignClipToBvh` in `sign_lexicon_2000.js` & `ratavia_core_engine.js`. *(Native signer verification of regional SASL/BSL clips remains open.)*
- [x] **US-510: Braille Clean ARIA Buffer & DIY ESP32 Maker Bridge (`NVDA/HID` + Web Serial `RTVB:`)**: Strip emojis/timestamps cleanly for refreshable Braille displays (`20/40-cell` preview + pan) and publish Arduino/ESP32 firmware + Make Guide ([DIY_BRAILLE_DISPLAY_MAKE_GUIDE.md](DIY_BRAILLE_DISPLAY_MAKE_GUIDE.md)).

---

## 7. Phase 6: Desktop Avatar UX Polish, Multi-Monitor Fixes, Teleprompter & OS File Pipeline *(Active Sprint)*

### Epic 7.1: Desktop Virtual-Pet Window, Multi-Monitor & Context Menu
- [x] **US-701: Borderless Zero-Shadow Desktop Window & Multi-Monitor Transparency**: Removed Win32 `MARKER_UNDECORATED_SHADOW` / `WS_THICKFRAME` border & drop-shadow on `?mode=pet`, enforced `DwmExtendFrameIntoClientArea(-1)` + WebView2 `set_background_color((0,0,0,0))` across `ScaleFactorChanged` and cross-monitor `Moved` events so secondary monitors remain transparent.
- [x] **US-702: Reliable Ghost Mode Recovery & Left-Click Tray Menu**: Enabled `with_menu_on_left_click(true)` on tray icon, tray double-click instant un-ghost, secondary hotkey `Ctrl+Shift+G` alongside `Ctrl+Alt+G`, plus a dedicated non-click-through floating `"👻 Ghost ON · Restore"` badge window whenever Ghost Mode is active.
- [x] **US-703: Dynamic Window Sizing & Auto-Expand Camera Framing**: Added Desktop window size presets (`S 320×420`, `M 400×520`, `L 540×680`, `XL 680×840`), Tray Menu size options, and `🧲 Auto-Expand Window on Zoom` (`engine.controls` distance listener calling `resize_window` IPC so extremities stay in frame).
- [x] **US-704: Desktop Avatar Right-Click Context Menu & Inline Translator**: Added right-click `#sPetContextMenu` (`☰` / contextmenu) + toggleable inline `#sPetQuickComposer` (`💬 Translate`) inside `?mode=pet` for typing/signing/translating, dialect/avatar/quality switching, clipboard signing, Live Mic toggle, and Image OCR.

### Epic 7.2: Configurable Teleprompter, Transcript Export & OS File Context Integration
- [x] **US-705: Configurable Transcription Panel & Teleprompter Controls**: Added height (`140–520px`), font size (`11–32px`), buffer limit (`25–1000` / Unlimited), high-contrast dark `📺 Prompter` mode, continuous `⏩ Crawl` speed slider pausing on hover, and `🪞 Mirror X` toggle with `localStorage` persistence.
- [x] **US-706: Speaker-Tagged File Logging & Bidirectional Clipboard Pipeline**: Added `.SRT` & `.MD` exports, speaker-identified auto-append (`POST /api/transcript/append` -> `Documents\RatavIA\transcripts\`), `📋 Copy` transcript to clipboard, and `📥 Sign Clip` clipboard interpreter.
- [x] **US-707: Windows OS File Open & Explorer Context Menu Integration**: Added `POST /api/file/process` (text/SRT/MD extraction, offline `Windows.Media.Ocr` for images, and `:8000` Whisper transcription for audio/video -> Speak + 3D Sign + Braille), single-instance `ratavia-desktop.exe --enqueue <path>` forwarding, drag-and-drop / `📂 Open File` in Studio & Desktop Pet, and per-user Explorer context menu (`installer/register_context_menu.ps1`).
- [x] **US-708: Separate Dockable Floating Caption & Teleprompter Bar (`web/caption.html`)**: Extracted transcription/caption display into a standalone borderless transparent window (`caption_win`) synced via `BroadcastChannel` + `/api/sync/poll`, with bottom-center default dock, corner/top dock presets, drag handle, font sizing, and high-contrast teleprompter mode so it never obscures the 3D avatar.
- [x] **US-709: Full-Bleed Canvas Resize Fix (`style.width/height = 100%`)**: Removed static inline pixel dimensions on `<canvas>` in `ratavia_core_engine.js` so `ResizeObserver` keeps the 3D viewport centered and uncropped across desktop window resizes and zoom adjustments.
- [x] **US-710: Clear Standby vs. Live Pulsing State on Interpret Button**: Replaced misleading static orange `#sBtnTranscribe` styling with neutral standby vs. glowing green animated `🟢 Interpreting… (Stop)` state across both Studio and Desktop Pet HUD.
- [x] **US-711: Full-Screen Transparent Roam Overlay, Smart Cursor Click-Through & Safe Window Ledge Climbing**: Edge-to-edge full-screen overlay (`Ctrl+Alt+F` / tray / `🖥️ Roam`) with Win32 cursor hit-testing (`GetCursorPos` over `hit_rects` from `engine.getScreenBoundingBox()`) + safe read-only OS window ledge climbing (`EnumWindows`) and taskbar walking.
- [x] **US-712: Sims-Style Social Interactions, Needs Gauges & Contextual LLM Quips**: Persisted Needs telemetry (`Energy`, `Social`, `Curiosity`, `♥ Affection`), interactive social reactions (`🤗 Pat`, `🖐️ Hi-5`, `🎉 Dance`, `🛡️ Guard`, `💻 Inspect`), floating emote toast, and contextual Ollama/offline quips reacting to the perched OS window title and voicing/signing replies via Caption Dock.
- [x] **US-713: Roam Camera Un-clamping Fix & Pinned Top-Screen Icon Bar (`web/pinbar.html`)**: Stopped `OrbitControls.update()` from clamping `camera.position.z` back down to `6.5` during Full-Screen Roam Mode (keeping avatar centered and visible onscreen), fixed `.max-w-6xl` + `webview.set_bounds()` so `?mode=pet` stretches 100% edge-to-edge on full/ultrawide screens, upgraded walking locomotion to turn `±83°` and face travel direction before stepping, and added a dedicated top-of-screen translucent icon dock (`pin_win`, `📌 Pin`, Tray item).

---

### Epic 8: Public Website & Executables, Android Play Store, Low-End Optimizations & Extended Motility
- [~] **US-801: Public Website Hosting & Automated Executable Release (`v1.2.0`)**: Published `v1.2.0` release tag & `deploy-pages.yml` (`https://acidcow.github.io/RatavIA/`), `ci-and-release.yml` Windows + Android APK artifact builds (`RatavIA-Portable-v1.2.zip`, `RatavIA-Chrome-Extension-v1.2.zip`, `RatavIA-Android-v1.2.apk`, `ratavia-desktop-v1.2-win-x64.exe`, `RatavIA-Core-SDK-v1.2.zip`, `.sha256`). Remaining: custom domain binding + Cloudflare Pages mirror.
- [~] **US-802: Android Wrapper App, Local Device/AVD Testing & Google Play Store (`.aab`) Pipeline**: Built `./android` (`com.acidcow.ratavia`, `minSdk 26`, `targetSdk 36`, `v1.3.8` / `versionCode = 19`, Jetpack Compose + collapsible toolbar + `Offline` / `USB Studio` / `Full Studio` / `Emulator` / `Web` chips + WebView `BackHandler` + native Android offline `TextToSpeech`), **verified live on physical Samsung Galaxy A35 (`SM-A356E`, Android 17)** (`ONLINE` Companion sync, `~1 KB/frame` Battery Saver Camera stream, native offline TTS `"Spoke: ..."`, plus full Web Studio inside Android WebView running auto-Balanced `8 FPS` idle downshift & `2D Lite` Canvas fallback), configured upload keystore signing + ProGuard/R8 mapping + [`site/privacy.html`](../site/privacy.html) + [`docs/ANDROID_PLAY_STORE.md`](ANDROID_PLAY_STORE.md), uploaded Play Console Internal Testing through `versionCode = 17`, published the 31s FGS reviewer demo video (`site/demos/ratavia-fgs-demo.mp4`) and submitted all 3 Play Console FGS declarations (`2026-12-08`), and added the automated [`scripts/Check-PlayStoreReadiness.ps1`](../scripts/Check-PlayStoreReadiness.ps1) preflight gate (`tests/play_store_readiness.test.mjs`). Remaining: upload signed `v1.3.8` (`versionCode = 19`) `app-release.aab` & promote to Closed/Open Beta.
- [x] **US-803: Low-End Hardware, Battery, Low-CPU Camera CV & Zero-Agent / Gemini Direct Pack**: Implemented `idlePowerSave` FPS scaling (`6–8 FPS` when resting + automatic `0 FPS` background-tab pause on `document.hidden`), automatic low-spec `balanced` preset detection, and graceful WebGL-unavailable fallback + **2D Lite** (`lite_2d`) Canvas avatar preset in `ratavia_core_engine.js` & `web/index.html`; added `320px` offscreen canvas downsampling, `minFrameIntervalMs` pacing, `enableObjects: false` fast-path during Sign Interpretation, and tab-sleep pause in `vision_analyzer.js` & `web/mobile.html` (plus `Battery Saver` 1.5 FPS toggle & zero-agent local TTS); upgraded `ollama_bridge.js` & Studio AI tab with multi-provider routing (**Chrome Built-in Gemini Nano**, **Google Gemini API BYO Key**, local **Ollama**, and **Zero-Agent Offline Mode**).
- [x] **US-804: *(Motility Input)* USB / Bluetooth Arcade Joystick & Switch-Box Controller**: Implemented W3C Gamepad API (`navigator.getGamepads()`) polling (`createGamepadProcessor` + `startGamepadControl` in `core_plugins.js` + `🕹️ Arcade Gamepad` toggle in Studio) with 4/8-way directional stepping, `0.38 / 0.20` deadzone hysteresis, hold-repeat debounce, and arcade push-button bindings (*A=Confirm*, *B=Emergency Pause/Resume*, *X=Sign*, *Y=Speak*, *LB/RB=Step Sign*).

---

## 8. Phase 7: Cross-Video Gesture Calibration, Demographic Kinematics & Lip-Reading/Viseme Plugin *(Proposed Backlog)*

### Epic 9: Video-Driven Sign Calibration, Demographic Motion Operators & Reputable Dictionary Curation
- [x] **US-901: Transcript-Aligned Sign Video Pose Extraction & Calibration Loop**: Implemented `extractFeaturesFromPoseLandmarks()` & `calibrateDemographicFromVideoCorpus()` (`web/src/sign_calibration.js`) + CLI runner (`scripts/calibrate_from_video_corpus.mjs`) aligning extracted upper-body keypoints against RatavIA's predicted sign trajectories and reducing joint RMSE (`-73.2%` Child, `-75.5%` Elder verified). *(Automated bulk download connectors for How2Sign/BOBSL/YouTube remain optional future connectors.)*
- [x] **US-902: Parametric Kinematic Base & Demographic Transform Operators (`M_demo`)**: Implemented hierarchical `composeDemographicTransform` & `applyDemographicTransform` (`Pose = P_base(d) + S_ROM(d) * delta + I_inflect`) across **age brackets** (`child` / `adult` / `elder`), **region** (`intl_asl` / `sasl` / `bsl`), and **register** (`casual` / `formal` / `medical` / `educational`), wired live into `RataviaCoreEngine.setDemographicProfile()` and `playSignLanguage()`.
- [x] **US-903: Reputable Dictionary Verification & Automated Scheduled Curation**: Added provenance-tagged patch emission (`verifiedBy`, `sourceCount`, `demographicProfile`, `confidenceScore`) protecting human-verified signs (`skipped_human_verified`).

### Epic 10: Bi-Directional Lip-Reading (VSR) & Phonetic Viseme Animation Plugin
- [x] **US-1001: Lip-Reading / Visual Speech Recognition (VSR) Plugin (`lip-reading`)**: Built `LipReadingVSR`, `extractMouthFeaturesFromLandmarks()`, `decodeMouthFrameToViseme()`, `decodeVisemeSequenceToWords()`, and `calibrateVisemeProfilesFromVideo()` (`web/src/phonetic_visemes.js`), registered as `lip-reading` in `core_plugins.js` + lazy bundle `public/plugins/lip_reading.min.js`. *(Optional live 478-point FaceMesh WASM streaming hook in Studio Vision remains open for UI wiring.)*
- [x] **US-1002: Phonetic Grapheme-to-Phoneme (G2P) Viseme Animator & Unified AV+Sign Sync**: Upgraded `RataviaCoreEngine.setViseme()`, `speakText()`, `speakWithTTS()`, and `playSignLanguage()` NMM mouthing to full **15-viseme co-articulation** (`SIL`, `PP`, `FF`, `TH`, `DD`, `KK`, `CH`, `SS`, `NN`, `RR`, `AA`, `EE`, `IH`, `OH`, `OU`) driving ARKit/Rocketbox morphs (`jawOpen`, `mouthClose`, `mouthFunnel`, `mouthPucker`, `aa`..`ou`).
- [x] **US-805: Chloe Default, Model Auto-Fit Normalization, Offline Android 3D Interpreter & Sign Quality Evaluator**: Set Chloe (`Rocketbox_AdultFemale_01.glb`) default across Studio/Mobile/Extension/Site/SDK with `ratavia_default_avatar_v1` persistence, `1.65m` normalization (`normalizeModelDimensions`), skeleton overlay OFF by default, streamlined Studio header/composer, offline Android `appassets` 3D mode, and `scripts/evaluate_sign_interpretation.mjs` 4-way benchmark.

---

## 9. Phase 8: Automated Security Sweeps & Guarded Child-Safe Triage (`Epic 11`)

### Epic 11: Continuous Vulnerability Scanning, CORS/AI Hardening & Safe Ticket Auto-Triage
- [x] **US-1101: Scheduled Security Sweep & AI/Local Server Hardening**: Added configurable `RATAVIA_ALLOWED_ORIGINS` CORS allowlist (replacing wildcard `*` while staying extensible), loopback + credential-path confinement on `/api/file/process`, header-only `x-goog-api-key` for Gemini (`ollama_bridge.js`), `document.createElement`/`.textContent` DOM XSS fixes, Android `allowFileAccess=false` + origin-scoped permissions, and weekly `.github/workflows/security-sweep.yml`.
- [x] **US-1102: Child-Safe Community Feedback Screening & Guarded Auto-Triage Pipeline**: Implemented `scripts/triage_feedback_tickets.py` + `POST /api/feedback` screening (Zero-PII body scrubbing, encrypted reporter correspondence envelope via `seal_contact_envelope`/`open_contact_envelope`, adversarial XSS/prompt-injection/security-weakening quarantine, severity clustering, and allowlisted low-risk candidate staging documented in [SAFE_FEEDBACK_TRIAGE_ARCHITECTURE.md](SAFE_FEEDBACK_TRIAGE_ARCHITECTURE.md)). *(Automated GitHub Draft PR bot runner with maintainer approval gate remains open.)*
- [x] **US-1103: Articulated 2D Signing Projection, YouTube Side-by-Side Sign Trainer, Scenario Telemetry & Time-Limited Licensing**: Upgraded `render2dLiteFrame` (`ratavia_core_engine.js`) with `projectPoseTo2D()` articulated shoulders/elbows/wrists & 5-finger projection; added `yt_trainer` YouTube/Video ROI crop Sign-to-Text/Speech benchmark & keyframe saver inside `chrome-extension/overlay.*`; added `RataviaTelemetryMonitor` (`telemetry.js`); added compile-time/signed time-limited license verification (`crates/ratavia-core/src/licensing.rs`, `web/src/license_token.js`); and published [ETHICS_AND_LICENSING_CHARTER.md](ETHICS_AND_LICENSING_CHARTER.md).

### Epic 12: Multi-Camera Offline CV, Camera OCR, 3D Spatial Splat Wayfinding & Multi-Store Automation
- [x] **US-1201: Multi-Camera Switcher, Mobile Offline Sign CV, Resolution/ROI Crop Optimizer & Embedded Camera OCR**: Added camera enumeration & front/rear flip controls (`web/mobile.html`, `web/index.html`, `chrome-extension/overlay.*`), on-device Mobile Sign CV (`VisionAnalyzer` + Gradle `syncOfflineVisionAssets` MediaPipe WASM/HandLandmarker + pure-JS optical fallback + Android runtime `CAMERA` permission), `256px + ROI Crop` optimization (`scripts/benchmark_cv_res.mjs`: 6.25x pixel reduction / ~6.7x CPU speedup), and built-in `readCameraText()` OCR (`TextDetector` -> `/api/ocr` -> offline contrast-band detector).
- [x] **US-1202: 3D Photogrammetry / Sparse Gaussian Splatting Wayfinding (`spatial-wayfinding`)**: Implemented `SceneGaussianMap` (`web/src/spatial_wayfinding.js`, `bundle_spatial_wayfinding.js`, `spatial_wayfinding.min.js`) fusing camera sweep parallax with object detections & photometric gradient splats to localize remembered goods/doors (`cup`, `laptop`, `medication`, `door`) by clock-face direction & distance + Studio radar preview.
- [x] **US-1203 (Low Priority): Encrypted On-Device Person/Individual Recognition Vault**: Implemented `PersonRecognitionVault` (`web/src/person_vault.js`, [VISION_PERSON_RECOGNITION_DESIGN.md](VISION_PERSON_RECOGNITION_DESIGN.md)) using explicit consent enforcement, `RataviaSecurityVault` AES-256-GCM local face descriptors (zero cloud upload), generic `'Person nearby.'` fallback when locked/unmatched, `TamperEvidentAuditLog` audit chaining, and Studio Plugin UI controls.
- [x] **US-1205: Daily Calibration Scheduler, Live VSR Hook & Mobile Spatial Wayfinder**: Added `scripts/run_daily_curation.mjs` + `.github/workflows/daily-dictionary-curation.yml`, wired live optical VSR camera decoding (`#chkVisionLipRead`) inside Studio Vision, and added offline `SceneGaussianMap` 3D Spatial Wayfinder controls inside `web/mobile.html`.
- [ ] **Active Operational Follow-Ups**: Play Store internal testing (`.aab`), friend's reported bug triage, and store submissions are tracked daily in [FOLLOW_UP_TASKS.md](FOLLOW_UP_TASKS.md).
- [x] **US-1204: Commercial Expansion Playbook & Multi-Store Go-Live Automation**: Documented commercial plugin opportunities & Play/MSIX/Linux go-live checklist ([COMMERCIAL_EXPANSION_AND_GO_LIVE.md](COMMERCIAL_EXPANSION_AND_GO_LIVE.md)), added CLI token issuer (`scripts/issue_license_token.mjs`), Linux `.deb` + `.tar.gz` packager (`installer/build_linux_packages.sh`), Microsoft Store `AppxManifest.xml` + `build_msix.ps1`, and CI workflow `.github/workflows/release-store-packages.yml` (`.aab` + `.deb` + license manifest; macOS/iOS intentionally omitted).

---

## 10. Phase 9: Android Home-Screen Accessibility Widget, Call Bridge & Caption Spec *(New Backlog)*

### Epic 13: Mobile Docked Companion Widget & Caption Experience Redesign
- [x] **US-1301: Dockable Low-Power Android Home-Screen Accessibility Widget (`RatavIAAppWidgetProvider`, `v1.3.7`)**:
  - **Home-Screen Widget (`AppWidgetProvider`):** Resizable `4x2` dormant-by-default Android launcher widget (`updatePeriodMillis="0"`, zero background wakeups or battery drain) with live Overlay ON/Dormant status badge.
  - **Instant 1-Tap Accessibility Triggers:** Direct buttons for **Sign** (`ACTION_LAUNCH_MODE -> interpret`), **Overlay** (`ACTION_WIDGET_TOGGLE_OVERLAY`), **Dict** (`dictionary`), and **OCR** (`ocr`) routed cleanly via `SharedPayloadBus` into `web/mobile.html`.
  - *(Live Call Bi-Directional Bridge covered via `RatavIACallCaptureService` in `US-1703` / `US-2102`.)*
- [x] **US-1302: Split Camera+Avatar Chat Captions, Word-Delay Indicator & Paired Enriched Colors**:
  - Simultaneous uncropped Camera + 3D Avatar view (`Split` / auto-on during `Offline Sign CV`) with left/right chat-style multi-speaker dialog bubbles (speaker IDs + distinct colors) between them (`web/mobile.html`, `web/src/mobile_chat_diary.js`).
  - Real-time word highlight/underline tracking currently interpreted word (`wordIndex` sync) with enriched/optimized text shown directly below in paired contrast palettes (Sky/Light Blue, Pink/Peach, Turquoise/Teal, HC Outlined) and `[STE]`/`[SOV]`/`(good misc everyday)` debug tags stripped cleanly.

### Epic 14: Sign Language Learning Academy, Daily-Driver Immersive UI & Granular 3D Controls
- [x] **US-1401: Duolingo-Style Progressive Sign Language Academy (`web/src/sign_academy.js`, `sign_academy.min.js`, *Completed 2026-12-30*)**: Built standalone, separately licensable 5-unit (35-sign) curriculum across `ASL`/`BSL`/`SASL` with spaced-repetition quizzes, persistent XP/streak/mastery tracking, adaptive speed slowdown (`0.50×`/`0.75×`/`1.00×`), CV score bonus (`+10 XP`), synchronized `Front`/`Left`/`Right` angle switcher, WCAG AA theme-adaptive UI (`#sSignAcademyDrawer` inside `#modal-dictionary`), and `tests/sign_academy.test.mjs`.
- [x] **US-1402: Auto-Hiding Immersive Mobile Layout, Profile Onboarding & Multi-Touch Gestures *(Completed 2026-12-30)***: Added reusable `web/src/mobile_touch_controller.js` (`createMultiTouchStageController` / `window.RataviaTouch`) disabling accidental 1-finger orbit spin, wiring **2-finger drag = rotate + pinch zoom**, **3-finger drag = X-Y screen-plane pan**, **double-tap reset**, **`🎬` Clean View** immersive header toggle, and `orbitByDelta` / `panScreenDelta` / `zoomByFactor` / `setViewAnglePreset` in `ratavia_core_engine.js`.
- [x] **US-1403: Granular 3D Hand Skeleton Sliders (`0–3`, `ratavia_core_engine.js`, `mobile.html`, `v1.3.7`)**: Replaced single boolean skeleton toggle with independent `0–3` sliders for **Thickness** (`0` = off), **Opacity**, and **Color Saturation** backed by volumetric `CylinderGeometry` finger bone segments (`setHandSkeletonStyle`, `normalizeHandSkeletonStyle`).

### Epic 15: Interaction Recording, Accessibility Diary, AI Summaries & Cloud Export
- [~] **US-1501: On-Device Session Diary, Summary/Action Generator & Multi-Target Export**: Implemented selectable session capture (verbatim + enriched transcript, optional `MediaRecorder` audio), persistent `MobileSessionDiaryManager` journal, deterministic offline Summary & Action-Item extractor (on-demand + auto-summarize), and export via Android Share Sheet, Email, and Storage Access Framework Drive/Document picker (`RatavIAAndroidBridge`). *(Dedicated Drive REST folder tree auto-sync & local Ollama/Gemini cloud LLM summary polish remain future enhancements.)*

### Epic 16: OS-Wide Notifications, Calls, Video Bridge & Motility Hardware Control
- [~] **US-1601: Notification/Email/Message Reader & Cross-App Call/Video Bridge**: Implemented opt-in `RatavIANotificationService` (`NotificationListenerService`) pushing incoming SMS/Email/Messages live into Mobile WebView for TTS readout and on-demand 3D sign playback, plus Call/Discussion clickable Quick Replies. *(Third-party video-call `MediaProjection` + `AudioPlaybackCapture` overlay & Braille HID notification bridge remain next phase.)*
- [~] **US-1602: Motility Communications & Hardware I/O Route Switcher**: Implemented `RatavIAAndroidBridge` real `AudioManager` communication route enumeration & live switching (`Speakerphone`, `Phone Earpiece`, Bluetooth/Wired headsets), Dialer, Camera, and Cast shortcuts. *(Full hands-free voice/switch macro routing across OS dialer & external Bluetooth device switching remains next phase.)*

---

## 11. Phase 10: Live Camera OCR Preview, Per-Function Hardware Defaults, VoIP/Call Audio-Video Bridge & Brand Pronunciation *(Logged 2026-12-02)*

### Epic 17: Interactive Camera OCR, Per-Feature I/O Device Profiles, Cross-App Call Bridge & `"RatavIA"` Phonetics
- [x] **US-1701: Interactive Live Camera Viewfinder for OCR (`mobile.html`, `vision_analyzer.js`, Android ML Kit)**: Replaced single-shot 250ms OCR auto-fail with interactive live OCR viewfinder (`mode-ocr`, `🔄 Cam`, `📸 Read Text Now`, `🔁 Auto-Scan: ON/OFF`, `⏹ End OCR`), backed offline on Android by Google ML Kit Text Recognition (`com.google.mlkit:text-recognition:16.0.1`).
- [x] **US-1702: Per-Function Hardware Device Defaults with Live Camera Thumbnails & In-Flight Switching**: Added `devices` schema to `MobileUserProfileStore` (`cvCameraId`, `ocrCameraId`, `wayfinderCameraId`, `micDeviceId`, `audioRouteId`), sequential `📸 Preview Lenses` camera thumbnail picker in `⚙️ Settings` (assigning `CV` / `OCR` / `Way` directly from live frames), and persistent in-session `🔄 Cam` switching.
- [~] **US-1703: Cross-App Call & Video Call Accessibility Bridge (Phone Dialer, WhatsApp, Teams, Meet)**: Implemented Android `RatavIACallCaptureService` (`MediaProjection` + `AudioPlaybackCapture` for downlink caller audio with automatic Speakerphone Acoustic Bridge fallback) + Windows `WasapiOutputRouter` (`/v1/wasapi/outputs`, `/v1/tts/speak`) supporting Virtual Mic (`VB-Cable`) uplink speech injection on desktop. *(Native carrier PSTN HAL injection / external Bluetooth HFP peripheral pairing remain physical/OS hardware dependent.)*
- [x] **US-1704: Correct `"RatavIA"` Pronunciation (`"Rah-Tah-Veeya"`) Across Speech Output & Recognition**: Added `web/src/speech_lexicon.js`, `RatavIAAndroidBridge.formatTextForSpeech`, `ratavia_core_engine.js` TTS filtering, `ollama_bridge.js` pronunciation hints, and `ratavia_asr_server.py` Whisper prompt + ASR transcript normalization (`"rat a via"` -> `"RatavIA"`).

---

## 12. Phase 11: Adaptive Focused Modes, Blind OS Synergy, Ambient Sound Wake & Deep OS Integration *(Blueprint: [OS_INTEGRATION_AND_ACCESSIBILITY_BLUEPRINT.md](OS_INTEGRATION_AND_ACCESSIBILITY_BLUEPRINT.md))*

### Epic 18: Adaptive Focused Workspaces & OS Accessibility / TalkBack Synergy
- [x] **US-1801: Adaptive Focused Modes & Screen-Reader-Safe Controls (`v1.2.7`)**: Automatically hide Quick-Launch menu tiles, top chrome, unused bottom dock buttons, and sibling drawers during active tasks (`mode-cv`, `mode-interpret`, `mode-ocr`, `mode-wayfinder`, `mode-calls`, `mode-diary`), pinning **`⏹ Stop & Menu`** cleanly at the bottom edge; detect Android `AccessibilityManager.isTouchExplorationEnabled` (TalkBack) & `fontScale` (`getOsAccessibilityStateJson()`) to render single-column `>=64px` high-contrast targets, route status via `#mSrAnnouncer` (`aria-live="polite"`), suppress colliding JS nav TTS, and trigger semantic haptic earcons (`vibrateCue()`).
- [~] **US-1802: Quick Settings Tile (`RatavIAOverlayTileService`) & Hardware Eyes-Free Triggers**: Shipped 1-swipe Android Quick Settings Tile (`ACTION_QS_TILE`, `v1.3.7`) to toggle the Floating Sign Overlay from any screen with live tile/widget state sync; optional long-press Volume-Key voice command trigger inside `AccessibilityService` remains future work.

### Epic 19: Deaf "Ultimate Assistant" — Ambient Sound Sentinel & Name-Call Wake
- [x] **US-1901: Ambient Acoustic Event Sentinel (`ambient_sound_sentinel.js`, `mobile.html`, `v1.3.7`)**: Implemented opt-in zero-cloud FFT acoustic event classifier (`AmbientSoundClassifier`, `AmbientSoundSentinel`) detecting **smoke/fire alarms (`2600–4200 Hz` sustained)**, **appliance/timer beeps (`1800–3200 Hz` periodic)**, and **door knocks / two-tone doorbell chimes (`150–1600 Hz`)** with configurable sensitivity (`low`/`balanced`/`high`), high-contrast visual flash banner (`#mAmbientAlertBanner`), screen-reader announcement, and Android haptic pulses.
- [x] **US-1902: Personalized Name-Call Wake ("Someone Called My Name", `detectNameCallWake`, `mobile.html`, `v1.3.7`)**: Added configurable user name + comma-separated phonetic alias matching (including 1-edit ASR misspelling tolerance on 5+ char names) triggering a high-contrast visual alert banner (`📣`) and haptic pulse when spoken/captioned.

### Epic 20: Deep OS & Cross-App Audio/Video/Call Integration
- [~] **US-2001: System-Wide Floating Sign Overlay + Edge Pop-Out Tab (`RatavIAOverlayService`, `overlay.html`, `v1.2.8–v1.3.8`)**: Implemented transparent/solid resizable floating `Chloe` mascot + 2-line caption window (`SYSTEM_ALERT_WINDOW`, `FOREGROUND_SERVICE_SPECIAL_USE`) over all Android apps, plus draggable **Edge Pop-Out Tab** (`🤟 Avatar`, `📋 Sign Clipboard`, `👻 Glass/Block`, `➖`/`➕` scale, `↔️ Left/Right Edge`, `↗ App`, `✕ Close`), and shipped `v1.3.8` stability fixes (outside-tap edge menu dismissal, automatic audio recovery across app switches, stale `CallCapture` `isCapturing` race fix + `OverlayStabilityTest`). *(Call `VirtualDisplay` video sampling for remote caller lip-reading/sign-CV remains next phase.)*
- [x] **US-2004: Android Share-Sheet & Open-With Interpreter (`SharedPayloadBus`, `routeSharedPayloadForProfile()`, `v1.2.8`)**: Registered `MainActivity` `ACTION_SEND` & `ACTION_VIEW` filters for links, text, images (offline Google ML Kit OCR), audio/video metadata, and text files—automatically interpreting, signing (`Deaf`), reading aloud (`Blind` `"Rah-tah-vee-yah"` TTS), or logging/Braille-buffering by user disability profile.
- [~] **US-2002: Opt-In Android `AccessibilityService` App-Caption Observer & Cellular `InCallService` Companion**: Shipped opt-in `RatavIAAccessibilityOverlayService` (`TYPE_ACCESSIBILITY_OVERLAY` DRM-safe host) + `SubtitleDeltaTracker` caption observer (`isPassword`/`isEditable` excluded) in `v1.3.7`; structured cellular `InCallService` companion remains future work.
- [x] **US-2003: Windows Per-PID WASAPI `PROCESS_LOOPBACK` & Multi-Party Diarized Meeting Notes Pipeline *(Completed 2027-01-02)***: Shipped standalone reusable Rust crate `crates/ratavia-audio-capture` (`AUDIOCLIENT_PROCESS_LOOPBACK` per-PID isolation + exclude-self mode + active render-endpoint loopback, 16 kHz mono DSP/VAD/pitch estimation, `SpeakerDiarizer` clustering, action-item/decision/Markdown summary extractor), wired into `ratavia-desktop` (`audio_hub.rs`, MCP `:18091` `list_audio_targets` + `control_audio_capture`, auto-save to KB & Timesheet), Studio loopback proxy `/api/audio/native/*`, and `#sWasapiModeSelect` UI with graceful fallback to legacy `:8000` `pyaudiowpatch`.

### Epic 21: Native Live Speech Interpreter, Dual-Channel Audio Capture/Replay & Guided Accessibility (`v1.3.0`)
- [x] **US-2101: Native Continuous Android Speech Engine (`RatavIASpeechEngine`)**: Native `SpeechRecognizer` orchestrator shared between `MainScreen` and `RatavIAOverlayService`, auto-starting on mode entry with streaming interim captions and `"Rah-tah-vee-yah"` normalization.
- [x] **US-2102: Quick Audio Source Switcher & Dual-Channel WAV Replay (`DualChannelWavRecorder`, `RatavIACallCaptureService`)**: 1-tap `🎤 Mic` / `🔊 App/Call` / `🎧 Both (L+R)` / `🛜 BT Mic` switcher in both Dialog & Floating Edge Menu, plus independent Local Mic & Remote Call/Media WAV recording & synchronized playback (`local`, `remote`, `both`).
- [x] **US-2103: Guided Accessibility Assistant Wizard, Easy-Read Cognitive Profile & 8-Persona UX Benchmark**: 4-step interactive setup & live device readiness wizard, contextual help bar, Easy-Read 4-card layout, and `tests/accessibility_benchmark.test.mjs` + `scripts/run_android_ux_benchmark.ps1`.

---

## 13. Phase 12: Alpha Sign Quality, Modular Language Packs, In-App Learner Dictionary & Cross-Platform Parity *(Logged 2026-12-06)*

### Epic 22: Sign Lexicon Integrity, Ambient Training Pipeline & Multi-Standard Learner Studio (`v1.3.7+`)
- [x] **US-2201: Sign Lexicon Integrity Refactor, Modular `sign-pack-v1` Language Packs & Ambient Training Pipeline (`v1.3.7`)**: Replaced `we_group` silent fallback collisions (`3,159 -> 0`), curated `310` multi-keyframe clips with quaternion slerp and 2-handed BSL fingerspelling, built `audit_sign_lexicon.mjs` + `evaluate_sign_interpretation.mjs`, shipped runtime `sign-pack-v1` Language Packs (`ratavia-sign-packs`), local ambient video trainer (`Run-AmbientSignLearner.ps1`, `Start-AmbientSignLearner.cmd`), `REFERENCE_RESOURCES.md`, per-standard dictionaries (`docs/dictionaries/{ASL,BSL,SASL}_DICTIONARY.md`), `release:refresh-signs` release task, Chrome Extension overlay integrity protection, and Play `AccessibilityService` privacy disclosure.
- [x] **US-2202: In-App Learner Sign Dictionary & Multi-Standard Phrase Comparator (`web/mobile.html`, `v1.3.7`)**: Added searchable learner dictionary sorted by learnt/refined date with source links, AST-100/STE phrase optimizer, clickable single-word & full-phrase 3D animation playback, and color-coded multi-standard (`ASL`/`BSL`/`SASL`) comparison highlighting only differing gestures.
- [x] **US-2203: Desktop Studio (`web/index.html`) Dictionary & Multi-Standard Comparator Parity (`v1.3.7`)**: Added `Strict Verified Only` toggle, optional modular Language Pack installer UI (`./public/packs/manifest.json`), Sort-by-Learnt/Refined Date + clickable source links, and Multi-Standard (`ASL`/`BSL`/`SASL`) Phrase Comparator with difference highlighting and individual/full-phrase playback in Desktop Web Studio.
- [x] **US-2204: Native BSL & SASL Core Vocabulary Expansion (`web/src/sign_clips_core.js`, `v1.3.7`)**: Added `BUS` and `BATHROOM` core clips (`312` total `CORE_SIGN_CLIPS`, `949` `SIGN_LEXICON` words) and expanded distinct multi-keyframe native `bsl` overrides (`10 -> 50`) and `sasl` overrides (`1 -> 39`) for top everyday conversational signs (`991` checked keyframe poses, `0` ROM violations, honestly tagged `verified: false` until Deaf QA).
- [ ] **US-2205: Human Deaf QA & Ground-Truth Reference Video Assimilation** *(Priority P2 — Ongoing)*: Review and promote curated & ambiently extracted clips (`verified: true`) via `web/review_signs.html` and `C:\AgenticDev\ratavia-sign-packs`.
- [x] **US-2206: Dev-Only YouTube Video & Playlist Sign Trainer (`RATAVIA_DEV_TRAINER=1`, `v1.3.7`)**: Added strictly dev-gated, release-excluded YouTube playlist/video queue trainer (`scripts/dev_playlist_trainer.py`, `web/src/dev_playlist_trainer.js`, `Start-DevStudioTrainer.cmd`) with `Video X / Y` tracking, auto-advance to next video on completion, inline gloss editing, loopback/env HTTP gating (`404` when unset), temp video deletion, citation logging, and `Build-RatavIA.ps1`/`build_installer.ps1` release stripping.
- [x] **US-2207: Dev Trainer & Studio Theme Contrast Audit (WCAG AA Readability Fix) *(Completed 2026-12-30)***: Replaced all dark-only/low-contrast classes (`#fbbf24`, `text-amber-200/300`, `text-slate-100/200/300`, `bg-slate-900/950`, `border-slate-700`) across `web/src/dev_playlist_trainer.js` and `web/src/work_aegis_ui.js` with theme-adaptive semantic classes (`.rtv-inner`, `.rtv-input`, `.rtv-btn`, `.rtv-sec`, `.rtv-muted`, `.rtv-status-ok/warn/err/info`), verified `>= 4.5:1` WCAG AA contrast across Kara Light, Studio Dark, and High Contrast in `tests/dev_trainer_contrast.test.mjs`.
- [x] **US-2208: 3D Gaussian Splat SLAM Navigation, GPS/Wi-Fi Indexing, Moving Hazard & Delta Alerts + Photogrammetry AI Lab (`v1.3.8`)**: Upgraded `web/src/spatial_wayfinding.js` with visual-inertial odometry, occupancy grid walkway guidance, baseline capture/diffing (`new_obstacle`, `moved_object`, `missing_landmark`), kinematic moving-hazard TTC alerts, and `SpatialMapLibrary` GPS/Wi-Fi BSSID auto-matching; added multi-view visual-hull 3D reconstruction, phototelemetry, OBJ/PLY export, and Ollama/Gemini/offline AI analysis (`web/src/photogrammetry_models.js`); added `/api/spatial/wifi-scan`, `/api/spatial/maps`, and `/api/spatial/models` endpoints (`scripts/ratavia_service_manager.py`); and shipped dedicated interactive 3D Studio (`🗺️ 3D Map & Scan`, `web/src/spatial_studio_ui.js`) and Mobile SLAM/Hazard/3D-Scan controls (`web/mobile.html`).
- [x] **US-2209: Portable Multi-Machine Provisioner & LAN Distributed Training Cluster (`Setup-RatavIANode.ps1`, `dev_trainer_worker.py`, `v1.3.8`)**: Added idempotent Windows machine bootstrapper (`scripts/Setup-RatavIANode.ps1` + `Setup-RatavIANode.cmd`) installing Git/GitHub CLI/Node/Python 3.11/`uv`/Android SDKs, building `.venv-sign`, and connecting to a Coordinator; upgraded `dev_playlist_trainer.py`, `ratavia_service_manager.py`, and `web/src/dev_playlist_trainer.js` with token-authenticated LAN worker registration, heartbeats, lease recovery, selective node workload distribution, and local CPU/GPU offload toggle (`Process on This Machine`).
- [x] **US-2210: Deep Contextual Sign-Video Analyzer, Dual Speech/Gesture Transcripts & Rule Review Session (`video_context_analyzer.py`, `v1.3.8`)**: Added dual-track subtitle speech vs. multi-region (`left`, `right`, `right-bottom` PiP) gesture transcript extraction with facial NMM cues, placement zones, multi-angle breakdown & repetition counts, semantic speech-vs-gesture divergence detection (`contextual_example`, `instructional_breakdown`), derived rule extraction, interactive rule review UI (`/api/dev-trainer/insights*`), and automatic `learning_insights.json` / `pack.json` enrichment in `assimilate_sign_packs.mjs`.
- [x] **US-2211: Cached Build Dependency Preflight & MSIX Graceful Validation (`build_dependencies.json`, `Check-BuildDependencies.ps1`, `v1.3.8`)**: Added declarative minimum toolchain manifest + SHA-256 fingerprint-cached Windows PowerShell dependency checker (`%LOCALAPPDATA%\RatavIA\build_deps_cache.json`) integrated into `Build-RatavIA.ps1` and `Setup-RatavIANode.ps1`, plus pre-pack `bin\ratavia-desktop.exe` validation in `installer/build_msix.ps1` so multi-target builds skip cleanly when Rust/Android SDKs are absent instead of failing inside `makeappx.exe`.
- [x] **US-2212: Cross-Platform Icon & Branding Alignment (Desktop App, Tray/Status, Taskbar, MSIX, Installer & Web)** *(Implemented `v1.3.8`, `scripts/sync_iris_branding.py`, `crates/ratavia-desktop/build.rs`)*: Replaced legacy Shaka/hexagon icons with distinct IRIS artwork: full-body IRIS (`ratavia_assistant.ico` / `ratavia_assistant_256.png`) embedded into `ratavia-desktop.exe` and Desk/Start shortcuts (`RatavIA Desktop Assistant`), IRIS + Hexagon Orb (`ratavia_studio.ico` / `ratavia_studio_256.png`) for Studio shortcuts, normal/DND/alert 32×32 tray state icons, unified IRIS portrait icons for Chrome extension (`icon16/32/48/128.png`), MSIX tiles, and web favicons, plus Desktop Pet -> Desktop Assistant/Overlay rebranding.
- [x] **US-2213: Netflix DRM Video/Audio & Subtitle Capture Deep Review** *(Priority P2 — Completed 2027-01-02)*: Expanded `SubtitleDeltaTracker.kt` player-chrome & episode-code noise rejection (`Are you still watching?`, `S1:E4`, `1.25x`, `TV-MA`, etc.), added `stripSdhBracketCues()` for clean sign-language dialogue normalization, and implemented the deterministic Widevine L1 `DrmCaptureStrategy` fallback ladder (`ACCESSIBILITY_SUBTITLES -> OS_LIVE_CAPTION -> SPEAKERPHONE_MIC_BRIDGE`) backed by `OverlayStabilityTest`.
- [~] **US-2214: Spatial Wayfinder, SLAM & Photogrammetry Deep UX & Stability Remediation (Track A Completed 2026-12-30; Track B Physical Walk-Test Pending)** *(Priority P1)*: End-to-end UX, sensor-fusion, and offline persistence overhaul of `mode-wayfinder` (`web/mobile.html`, `web/src/spatial_wayfinding.js`, `web/src/photogrammetry_models.js`, `web/src/spatial_studio_ui.js`):
  - **Track A Completed (`0` findings in `docs/WAYFINDER_PASSIVE_AUDIT_REPORT.md`, `10/10 PASS`):** Wired offline salient-obstacle & doorway detection (`detectSalientObstaclesFromPixels`), fixed stationary drift (`stepForwardM: 0`), added `mSlamInFlight` mutex + automatic teardown inside `setActiveUiMode`, upgraded `#mSpatialRadar` (`320×220`) + `🧭 Zero` compass calibration, added `createWayfinderSpeechGate` TTS deduplication, and persisted multi-room `SpatialMapLibrary` (`ratavia_mobile_spatial_library_v1`).
  - **Remaining (Track B):** Live tethered walk-test on Galaxy A35 (`RFCX40ZE1TM`), optional ML Kit / TF.js semantic object class labels, and full guided multi-angle photogrammetry capture HUD.

---

## 14. Phase 13: Deferred Long-Term Service Offering *(Much Later)*

### Epic 23: Compact Gesture Description Language (GDL) & Agent/Edge Sign API
- [x] **US-2301: Compact Gesture Description Language (GDL v1) & Agent/Model/Edge Sign API** *(Phase 1 + Phase 2 Shipped 2027-01-02)*:
  - Implemented zero-dependency [`web/src/gesture_description_lang.js`](../web/src/gesture_description_lang.js) (`window.RataviaGDL`, `~35–80` bytes/sign: `validateGdl`, `parseGdl`, `encodeToGdl`, `decodeGdlToSignClip`, `encodeGlossToGdl`), REST endpoints `GET /api/sdk/catalog` & `POST /api/sdk/gdl/validate`, per-component commercial licensing (`RATAVIA_COMPONENT_CATALOG` — **13** components, `setLicenseEntitlements`, `checkComponentEntitlement`, `<ratavia-avatar>.playGdl()`), resumable packager [`scripts/package_sdk_components.mjs`](../scripts/package_sdk_components.mjs), rebuilt production bundles (`npm run build:engine`), TypeScript declarations [`web/public/ratavia_sdk.d.ts`](../web/public/ratavia_sdk.d.ts), interactive developer playground [`web/sdk_playground.html`](../web/sdk_playground.html), and guide [`docs/SDK_AND_COMPONENT_LICENSING.md`](SDK_AND_COMPONENT_LICENSING.md).

---

## 15. Phase 14: Agent-to-Human Desktop Attention & Interaction Hub

### Epic 24: Desktop Avatar MCP Server, Cursor-Seeking Alerts & Cross-Machine Human-in-the-Loop
- [x] **US-2401: Desktop Avatar MCP Server, Cursor-Seeking Attention & Interactive Reply Dialog** *(Implemented `v1.3.8`, `crates/ratavia-desktop/src/mcp_server.rs`, `scripts/ratavia_mcp_bridge.py`)*:
  - **Embedded MCP Server & Cross-Machine Bridge:** Zero-dependency HTTP + MCP JSON-RPC 2.0 server inside `ratavia-desktop` (`127.0.0.1:18091`, configurable bind + Bearer token auth saved to `%LOCALAPPDATA%\RatavIA\mcp_token.txt`) with `get_desktop_status`, `set_do_not_disturb`, `request_attention`, `ask_user` (blocking HITL), `deliver_artifact`, and `list_pending_requests`, paired with stdio bridge `scripts/ratavia_mcp_bridge.py`.
  - **Cursor & Caret-Seeking Attention Choreography:** On incoming alerts when DND is off, reads live Win32 `GetCursorPos` + `GetGUIThreadInfo` caret coords across **all connected monitors** (`VirtualDesktopLayout` + `EnumDisplayMonitors`), pins tool windows across **all Windows Virtual Desktops** (`WS_EX_TOOLWINDOW`), repositions/runs the desktop avatar across monitors (Full-Screen Roam spanning the entire virtual desktop with per-monitor taskbar floors & monitor-clamped HUD/cards), anchors `#sMcpPromptCard` beside her, and signs on click (or automatically when `auto_sign` is true).
  - **Do Not Disturb (DND) Mode & Tray Notification Indicator:** Explicit DND toggle across tray menu and avatar HUD (`🔕`/`🔔`), silencing interruptions and swapping the tray icon across Normal / DND / Pending-Alert badges with live pending count.
  - **Interactive Response Back-Channel:** Anchored avatar dialog supports single/multi-select buttons, free-text replies, 1-click sign playback, DND toggle, and artifact opening.

- [x] **US-2402: Remote Agent Document Exchange, Screen Snip, Priority Inbox & Zero-Trust Governance** *(Priority P2 — Completed 2027-01-02)*:
  - Shipped `crates/ratavia-desktop/src/consent_hub.rs` (pure-Rust FIPS SHA-256, pure-Rust PNG encoder, JSONL tamper-evident audit chain, one-time 6-digit PIN zero-trust pairing with scoped bearer tokens, Win32 `comdlg32::GetOpenFileNameW` consented file picker, and Win32 GDI `BitBlt` active-window/screen capture).
  - Added `request_document`, `request_screen_capture`, and `request_action_approval` MCP tools (`18` total), priority-sorted `pending_items()` (`urgent > approval > question > info`), `GET /api/mcp/audit`, and `POST /api/mcp/pair/{create,redeem}`.
  - Upgraded `web/assistant_dialog.html` with urgency filter pills (`Alt+1..4`, `Escape`), `#dlgSrLive` (`aria-live="polite"`) screen-reader announcements, and zero-trust consent cards (verified zero `.focus()` / `set_focus()` focus stealing).

---

## 16. Phase 15: Multilingual Speech-to-Sign Translation & Bilingual Pass-Through Routing

### Epic 25: Configurable Spoken-Language Translation Layer, Dual-Track Captions & Offline Model Packs
- [x] **US-2501: Multilingual Translation Layer, Dual-Track Original + Translated Output & Bilingual Pass-Through Policy *(Completed 2026-12-30 — Core Pipeline Live; Optional Downloadable Neural Packs Future)***:
  - Implemented `web/src/multilingual_router.js` (`window.RataviaMultilingual`) with offline heuristic detection (`en`, `nl`, `fa`, `af`, `zu`, `es`, `fr`, `de`, `ar`, `pt`), hysteresis code-switching tracker (prevents flicker on short interjections), bilingual pass-through routing, offline phrase fallback, optional local Ollama translation hook (`createOllamaTranslateFn`), and `dual`/`translated_only`/`original_only` caption formatting.
  - Wired live routing directly into Studio `runSignPhrase()` (`studioLangTracker`, `displayCaptionOverride`) and Mobile `runOfflineSign()` (`mobileLangTracker`, `#mPrefMlEnabled` in Settings), covered by `tests/multilingual_router.test.mjs` and `tests/mobile_multitouch_and_ml.test.mjs`.

- **US-2403 — Desktop Assistant Wardrobe & Occasional Outfit Swaps (`Priority: P3`)**
  - Allow IRIS to change clothing / outfit variants periodically or via context menu (supporting modular VRM/GLB clothing meshes, shader palette swaps, and seasonal accessory presets without resetting active speech or animation state).

- **US-2404 — Desktop Assistant Docked↔Roam Camera Persistence, Pin-in-Place & 20 Extended Actions *(Implemented in Stint 5)***
  - Fixed P0 Docked-mode vanishing avatar on `Full-Screen Roam -> Dock` transitions (`set_window_rect_physical`, `setCameraPreset` world/aspect sync, `ResizeObserver` refit, `refitDockedAvatar`).
  - Made Full-Screen Roam default on launch, persisted `roam_active` / `pinned` / `pinned_phys_x` / `pinned_phys_y` in `assistant_state.json`, added automatic relocation onto the nearest visible monitor (`relocate_point_to_nearest_monitor_physical`), temporary MCP cursor-seek override + walk-back, and 20 procedural 3D actions (exercises, martial arts, yoga, observing/thinking, playful).

---

## Epic 26: Local Knowledge Base & AEGIS Connector

- [x] **US-2601 — Local Knowledge Base Storage Engine & AEGIS Sync Architecture (`Priority: P1 — Completed 2026-12-30`)**
  - Implemented stdlib-only [`scripts/ratavia_knowledge_base.py`](../scripts/ratavia_knowledge_base.py) matching [`docs/KNOWLEDGE_BASE_AEGIS_ARCHITECTURE.md`](KNOWLEDGE_BASE_AEGIS_ARCHITECTURE.md): normalized `%LOCALAPPDATA%\RatavIA\knowledge\` tree, secret/token/Bearer/PEM scrubbing, window denylist filtering, 24h clipboard deduplication, content-addressed SHA-256 blob storage + TTL expiration sweep (`compact_knowledge_base`), entity graph (`topics`, `people`, `events`, `links`, `REMIND_ON`), SQLite FTS5 search index (`index.sqlite`, WAL mode), daily Markdown digest builder, email outbox drain (`knowledge/aegis_outbox/*.json` → `sync/aegis_outbox.jsonl`), and idempotent AEGIS batch push (`POST /v1/ingest/batch` with SSRF guard, persistent cursor, and `5s → 15m` backoff).
  - Exposed localhost-only `/api/kb/{status,config,search,daily,reminders,capture,compact,sync}` endpoints (bearer token masked on GET) in `scripts/ratavia_service_manager.py`, covered by `tests/test_knowledge_base.py`.

- [x] **US-2602 — Conversational Recall, Cross-Session Search & Proactive Reminders (`Priority: P2 — Completed 2026-12-30`)**
  - Shipped SQLite FTS5 ranked search (`GET /api/kb/search` with topic/person/kind filtering), daily Markdown digests (`GET /api/kb/daily`), and `REMIND_ON` due-reminder recall (`GET /api/kb/reminders`).
  - Added 3 MCP tools (`search_knowledge`, `save_knowledge_note`, `list_due_reminders`) and non-blocking `ask_user` Q&A auto-capture inside `crates/ratavia-desktop/src/mcp_server.rs` (`13` total MCP tools).
  - Added lightweight 180s daemon scheduler (`run_proactive_scheduler_tick`) inside `scripts/ratavia_service_manager.py` delivering due reminders via `deliver_artifact` (atomic `reminders_notified.json` dedup) and running opt-in enabled email triage rules, surfaced in `/api/perf/status`.

---

## Epic 27: Desktop Multi-Source Loopback, Screen CV Region & Virtual Camera for Video Calls

- [x] **US-2701 — Native Windows 11 WASAPI Speaker & Per-App Process Audio Loopback (`Priority: P1 — Completed 2027-01-02`)**
  - Implemented reusable Rust crate [`crates/ratavia-audio-capture`](../crates/ratavia-audio-capture/src/lib.rs) supporting Windows 11 `ActivateAudioInterfaceAsync(VIRTUAL_AUDIO_DEVICE_PROCESS_LOOPBACK, ...)` (`PROCESS_LOOPBACK_MODE_INCLUDE_TARGET_PROCESS_TREE` for any visible app PID and `EXCLUDE_TARGET_PROCESS_TREE` excluding RatavIA's own TTS PID), active render-endpoint loopback (`IMMDeviceEnumerator`), pure-Rust DSP/VAD/pitch diarization, desktop `audio_hub.rs` (`list_audio_targets` / `control_audio_capture` MCP tools), Studio loopback proxy (`/api/audio/native/*`), and `#sWasapiModeSelect` UI (see [`docs/VIRTUAL_CAMERA_AND_AUDIO_LOOPBACK.md`](VIRTUAL_CAMERA_AND_AUDIO_LOOPBACK.md)).

- [x] **US-2702 — CV Screen / App Window / Crop-Region Sign-to-Captions *(Implemented in Stint 7)***
  - Added `cv_screen` input source across both Studio and Desktop Assistant right-click menus plus `#sCvScreenPanel` live ROI crop selector (`ratavia_cv_screen_roi_v1`) that monitors any monitor/app region for sign gestures and writes recognized glosses into Studio captions and `caption.html`.

- [x] **US-2703 — System Virtual Camera Device with Configurable Sign Avatar Overlay (`Completed 2027-01-02 — Compositor + Bridge + Native Win11 MF COM Source`)**
  - Implemented `📹 Virtual Cam` Studio compositor (`#modal-vcam`: selectable webcam/screen feed, background/chroma color picker, avatar size/corner/custom X-Y placement, mirror, caption burn-in, `/api/cam/frame` publisher, and `scripts/ratavia_vcam_bridge.py` for OBS/pyvirtualcam selection in MS Teams).
  - Shipped reusable Rust crate [`crates/ratavia-vcam`](../crates/ratavia-vcam/src/lib.rs) providing BT.601 RGBA/BGRA↔NV12 converters, tear-free double-buffered shared-memory ring (`Local\RatavIAVirtualCamSM`, `RTVF` wire header, read-only `open_existing()` + `stats()`), Windows 11 `mfsensorgroup.dll` `MFCreateVirtualCamera` capability prober & `IMFVirtualCamera` lifecycle session, `:18091 /api/vcam/native/{status,start,stop,frame}` (dedicated COM thread), and Studio loopback proxies `/api/cam/native-status` + `/api/cam/native/{start,stop,frame}`.
  - Shipped complete zero-UAC companion COM DLL crate [`crates/ratavia-vcam-source`](../crates/ratavia-vcam-source/src/lib.rs) (`src/mf_source.rs`: `IClassFactory` → `IMFActivate` → `IMFMediaSource` → `IMFMediaStream` delivering live NV12 frames or dark-slate standby frames; `DllRegisterServer`/`DllUnregisterServer` under `HKCU`), [`scripts/Register-RataviaVirtualCam.ps1`](../scripts/Register-RataviaVirtualCam.ps1), and Studio `#sVcamNativeToggleBtn` (`⚡ Native Cam`).

- [x] **US-2704 — Toggleable Multi-Interpreter Avatars (Per Input Source & Per Speaker) *(Implemented in Stint 11)***
  - Added `#sMultiInterpMode` (`single`, `per_source`, `per_speaker`) synced with `#sVcamMultiMode`, `resolveMultiInterpreterSlotKey()`, and `computeMultiInterpreterGridLayout()` so independent 3D interpreter avatars can be enabled/disabled across Studio and tiled inside the Virtual Camera overlay block.

- [x] **US-2705 — Compact Resizable Avatar Overlay Block in Virtual Camera Feed *(Implemented in Stint 11)***
  - Added tight center-cropping (`computeAvatarOverlayLayout()`), `#sVcamBoxW` / `#sVcamBoxH` / `#sVcamAvatarZoom` controls, and direct canvas pointer drag-to-move and corner drag-to-resize on `#sVcamCanvas`.

- [x] **US-2706 — Default Bust / Torso-Up Avatar Framing in Overlay & Virtual Camera Feeds *(Implemented in Stint 11)***
  - Defaulted `#sVcamFraming` (`DEFAULT_VCAM_PREFS.framing`) and multi-interpreter split slots to `bust` framing (with upward vertical crop bias so hands & face fill compact overlay space cleanly).

- [x] **US-2707 — Auto-Start Transcription, Summaries & Session Capture on Virtual Camera Consumer Detection *(Implemented in Stint 11)***
  - Implemented feed consumer detection in `scripts/ratavia_service_manager.py` (`/api/cam/meta`, `GET /api/cam/latest.jpg`, `detect_active_windows_camera_consumers()`, `X-Ratavia-Consumer` in `ratavia_vcam_bridge.py`) and `evaluateMeetingAutoCaptureTransition()` (default enabled, opt-out via `#sVcamAutoCaptureChk`) to auto-start live transcription on connect and auto-generate `buildOfflineSummaryAndActions()` + MCP `deliver_artifact` summaries when a meeting ends.
  - Automatically enable live transcription, session diary capture, and post-meeting summaries (unless the user explicitly opts out) whenever an external app/device (e.g., MS Teams, Zoom, Meet) connects to or reads the RatavIA Virtual Camera feed.

---

## Epic 28: Symmetric Real-vs-Avatar Kinematics Learning, Cultural Guardrails & 3D Skull Skeleton Overlay

- [x] **US-2801 — 3D Skull + Palm-Normal Overlay, Mouth/Face-Anchored Gesture Refinement & Symmetric Kinematics Evaluator *(Implemented in Stint 8)***
  - Augmented `_ensureHandSkeletonOverlay()` & `update3dHandSkeletonOverlay()` in `web/src/ratavia_core_engine.js` with a 3D Skull wireframe (`_skullOverlayGroup` + live `ou`/`aa` deforming `_skullMouthRing` + cranium/jawline/nose/chin anchors), palmar orientation normal vectors (`_palmNormalLines`), extended-action finger handshape overrides, and a 2-phase mouth-pucker `flirt_wink_blowkiss` + chin-snug `finger_on_chin` / `sit_think_fist` poses.
  - Added `sampleCurrentKinematicsFrame()` and `web/src/gesture_kinematics_evaluator.js` (`extractCanonicalGestureMetrics`, `compareRealVsAvatarGestures`, `computeAveragedCorrectionPatch`, `evaluateCulturalGestureSafety`, `applyVariationAndAccentuation`) running identical quantitative kinematics & regional cultural-safety checks (`reverse_v_insult`, `middle_finger_risk`, `moutza_palm_thrust`, etc.) on both real video landmarks and avatar output.
- [x] **US-2802 — Closed-Loop Corpus Auto-Refinement & Live Variation Sliders in Studio (`Priority: P2 — Completed 2026-12-30`)**
  - Created resumable [`scripts/auto_refine_sign_corpus.mjs`](../scripts/auto_refine_sign_corpus.mjs) (`--input`, `--pack`, `--out`, `--dry-run`/`--apply`, `--checkpoint`/`--resume`) applying `computeAveragedCorrectionPatch()` deltas while protecting `verified === true` clips and rejecting culturally unsafe patches via `evaluateCulturalGestureSafety()`.
  - Added `setGestureVariationControls()` in `web/src/ratavia_core_engine.js` and live **Gesture Variation & Cultural Guard** controls (`#slGestureVariation`, `#slGestureAccent`, `#chkCulturalSafety`) in Studio `#modal-stage` (`ratavia_gesture_variation_v1`), tested in `tests/gesture_refinement.test.mjs`.

---

## Epic 29: Agent MCP Ecosystem, Roam Hit-Testing & Selectable GPU Acceleration

- [x] **US-2901 — Full-Screen Roam Drag Guard & Mixed-DPI Multi-Monitor Hit-Testing *(Implemented in Stint 9 — `b2155fa`)***
  - Prevented `#sPetDragBtn` from dragging the `7480×2160` virtual-desktop window (`⠿ Move` in Roam vs `⠿ Drag` in Docked), added `avatar_drag:1`/`0` click-through locking with `VK_LBUTTON` auto-release, synchronized live `GetWindowRect`/viewport CSS scaling (`physical_cursor_to_webview_css`), and fixed `getScreenBoundingBox()` + `configureRoamCamera()` aspect sync.

- [x] **US-2902 — Claude Code / Multi-Agent MCP Connector & Selectable Integrated GPU Default *(Implemented in Stint 10 — `872150e`)***
  - Added Streamable HTTP (`2025-03-26`) headers/negotiation, `sign_phrase` & `set_avatar_action` tools, `--mcp-stdio` / `scripts/ratavia_mcp_stdio_bridge.py`, `scripts/ratavia_claude_hook.py`, `scripts/connect_mcp_clients.ps1` (`--scope user`, `Notification`/`Stop` hooks, `~/.claude/CLAUDE.md`), and `docs/MCP_AGENT_INTEGRATION.md`.
  - Enumerated DXGI hardware adapters (`--list-gpus`), pinned WebView2 (`--use-angle=d3d11 --use-adapter-luid`) + `UserGpuPreferences` + WebGL `powerPreference: 'low-power'` to the onboard GPU (`Intel(R) Iris(R) Xe Graphics`) by default so discrete GPUs remain free for local LLMs.

---

## Epic 30: Desktop Overlay Architecture Overhaul, Virtual Camera Reliability & Theme Contrast Accessibility

- [x] **US-3001 — Hide / Minimize to Status Bar (0% GPU Standby) & Low-Idle Preset *(Implemented in Stint 13 — `ce5b763`)***
  - Added Hover HUD `— Hide`, right-click context menu hide, MCP card hide button, single left-click tray toggle, voice/composer `"hide"`/`"minimize"` commands, and `set_avatar_visibility` MCP tool (`0%` WebGL standby keeping MCP `:18091` & live transcription active), plus `'assistant'` `2–20 FPS` low-idle preset and Rust `WakePoll` / ledge-polling optimizations.

- [x] **US-3002 — Replace Full-Screen Multi-Monitor Transparent Window with Compact Moving Window (`Phase 1 Implemented in Stint 14`; Native `wgpu` Renderer Planned)**
  - **Root Cause:** Spanning a single transparent Chromium WebView2 overlay across all 3 monitors (`4523×3034` / `7480×2160`) forces DWM to alpha-composite millions of empty transparent pixels per frame (causing UI lag) and makes the huge overlay/bounding hit-rects block or obscure windows behind it.
  - **Phase 1 — Compact Moving Borderless Window *(Implemented in Stint 14)*:** Replaced the virtual-desktop-wide Roam window with a tight `280×360` borderless window (`99.27%` pixel reduction vs `4523×3034`) moving smoothly via Win32 `SetWindowPos` (`roam_win_pos:`, `compute_compact_roam_window_rect()`), expanding to `420×560` (`roam_ui_expand:`) only when menus/composers/MCP cards open, and supporting native OS multi-monitor drag (`drag_window` + `rtv-roam-moved`).
  - **Phase 2 — Native Zero-Chromium `wgpu` + DirectComposition Renderer (`Priority: P1 — Future`):** Render the VRM directly in Rust via `wgpu` + `WS_EX_NOREDIRECTIONBITMAP` (`~30 MB` RAM, `<0.2%` idle CPU, 1 native process instead of 11 Chromium WebView2 processes).
  - **Phase 3 — Ultra-Lite Win32 `UpdateLayeredWindow` 2D Sprite Fallback (`Completed 2027-01-02`):** Shipped standalone zero-dependency pure-Rust software renderer crate [`crates/ratavia-native-renderer`](../crates/ratavia-native-renderer/src/lib.rs) (premultiplied BGRA32 anti-aliased canvas, `ratavia-core` kinematics/viseme/gaze/signing hands, Win32 `UpdateLayeredWindow` presenter, 15th SDK catalog component — `0%` GPU / `<10 MB` RAM).

- [x] **US-3003 — Virtual Camera Driver Verification, Honest Bridge Handshake & Guided Setup *(Bridge/UX Fixed in Stint 14; Native Win11 COM Camera Planned under `US-2703`)***
  - Fixed `start_vcam_bridge()` in `scripts/ratavia_service_manager.py` falsely reporting `LIVE` when `driver_installed` is `false`: now gates strictly on `driver_installed`, waits for explicit `RATAVIA_VCAM_READY:<device>` stdout handshake (`4s` timeout), and returns clean human-readable status (HTTP `400`, `running: false`) instead of raw JSON/stderr dumps.
  - Added guided UAC setup (`POST /api/cam/bridge/install-driver` + `#sVcamInstallDriverBtn`) in `#modal-vcam` (`web/index.html`) to install `OBS Virtual Camera` for MS Teams cleanly.
  - *Next (`Priority: P1`):* Native Windows 11 `MFCreateVirtualCamera` COM `IMFMediaSource` (`RatavIA Sign Camera` under `US-2703`) so MS Teams enumerates the virtual camera natively without requiring OBS Studio.

- [x] **US-3004 — Theme-Aware WCAG Contrast Guardrails *(Implemented in Stint 14)***
  - Added semantic `--status-ok`, `--status-warn`, `--status-err`, `--status-info` CSS variables and `.rtv-status-*` classes tuned across `Kara Light` (`#047857`, `#92400e`, `#be123c`, `#0369a1`), `Studio Dark`, and `High Contrast`.
  - Expanded `.rtv-adapt` light-theme and dark-theme overrides in `web/index.html` and added automated contrast regression assertions in `tests/desktop_audio_cv_vcam.test.mjs`.

## Epic 31: Desktop Assistant Auto-Hide Policy, Multi-Instance Arbiter, Accordion Menu & Global Multi-Monitor Gaze

- [x] **US-3101 — Checkable Auto-Hide Toggle & Configurable Idle Timeout *(Implemented in Stint 15)***
  - Converted HUD `#sPetHideBtn` (`☐ Hide` / `☑ Hide`, `aria-pressed`), context menu `#sPetAutoHideChk` + `#sPetCtxHideNow`, and Tray `CheckMenuItem` (`item_toggle_auto_hide`) into a persistent checkable toggle paired with a configurable idle delay (`#sPetMenuAutoHideDelay`, `0s`–`3m`, default `15s`) persisted in `AssistantSessionState` (`auto_hide_enabled`, `auto_hide_delay_sec`).
  - While checked and hidden after idle timeout, 3D avatar rendering and sign gesturing (`__rtvSkipAvatarGestures`) pause at `0%` GPU while the tray icon, Iris MCP `:18091`, live transcription, recording, learning, and Virtual Camera remain active.

- [x] **US-3102 — Multi-Instance Avatar Priority Arbiter *(Implemented in Stint 15)***
  - Added `web/src/instance_arbiter.js` and Studio coordinator endpoints (`/api/instances/heartbeat`, `/api/instances/state`, `/api/instances/leave`, `/api/instances/policy` in `scripts/ratavia_service_manager.py`) enforcing configurable policy modes (`single_priority`, `max_2`, `unlimited`) across `vcam_overlay` (`100`), `desktop` active (`80`), `studio` (`60–65`), `web` (`40–45`), and `desktop` idle (`20`).
  - Opening Studio automatically yields an idle Desktop Assistant; if Desktop is actively interpreting or prompting, Studio/Web pauses 3D rendering with `#sArbiterPauseBanner` and a one-click **`▶ Resume in Parallel`** (`#sBtnParallelResume`) override; active Video Overlay takes top priority automatically.

- [x] **US-3103 — Condensed Hierarchical Accordion Context Menu *(Implemented in Stint 15)***
  - Refactored `#sPetContextMenu` in `web/index.html` into 5 collapsible `<details class="sPetMenuGroup">` sections (`Quick Interpret & Audio`, `Capture, Files & Virtual Cam`, `Poses, Gaze & Mood` with nested `<details class="sPetMenuSubGroup">` panels for Companion Mood and Exercises/Martial Arts/Yoga, `View, Framing & Window`, and `Settings, GPU & Instances`) enforcing single-open sibling collapse while preserving all DOM IDs.

- [x] **US-3104 — Ambient Animations Toggle & Global 3-Monitor Mouse Gaze *(Implemented in Stint 15)***
  - Added `#sPetCtxAmbientChk` + `RataviaCoreEngine.setAmbientAnimationsEnabled(enabled)` + `set_ambient_anim:` IPC persistence so users can turn off idle walks, exercises, and fidgets independently of sign language playback.
  - Added `#sPetCtxMouseGazeChk` + `compute_normalized_global_gaze()` in Rust `WakePoll` + `rtv-global-gaze` event + brief 10 FPS gaze boost (`gazeBoostActive` in `web/src/ratavia_core_engine.js`) so the avatar smoothly tracks the OS pointer across 3+ high-res monitors.

## Epic 32: Detached Dialog & Context Menu Windows, Non-Focus-Stealing Alerts & Deferral Backlog

- [x] **US-3201 — Separate Detached Dialog & Context Menu Windows *(Implemented in Stint 16)***
  - Extracted MCP agent prompts/Inbox/Backlog into a dedicated resizable `560×640` / `680×760` borderless window (`DIALOG_URL` -> `web/assistant_dialog.html`) with sticky draggable header, sticky defer/reply footer, scrollable message/artifact/options container (`overflow-y: auto`), and full-width multi-line option wrapping so long multi-select prompts never clip.
  - Extracted the right-click / `☰` / `💬 Translate` assistant menu into a dedicated `328×560` borderless window (`MENU_URL` -> `web/assistant_menu.html`) with the Quick Translate bar, 5-group single-open accordion body, and sticky Auto-Hide footer, routed via `open_menu:` and `rtv-menu-action` in `web/index.html` while keeping browser fallback intact.

- [x] **US-3202 — Zero OS Focus Stealing on Notifications & Visibility Updates *(Implemented in Stint 16)***
  - Added Win32 `SW_SHOWNOACTIVATE` + `SWP_NOACTIVATE` helpers (`show_window_no_activate`, `position_and_show_no_activate`) in `crates/ratavia-desktop/src/main.rs` and removed `window.set_focus()` calls across `set_visibility`, `apply_ghost`, `set_pin_top_visible`, `set_caption_visible`, and notification seek/popup paths.
  - Removed automatic `.focus()` calls on notification arrival in `web/assistant_dialog.html` so typing or interacting in another window is never interrupted.

- [x] **US-3203 — Notification Deferral (10m / 30m / 60m), Persistent Backlog, Re-Notify Timer & Agent Deferred Status *(Implemented in Stint 16)***
  - Added sticky **`10m`**, **`30m`**, and **`60m`** defer controls and the **`📋 Backlog`** tab with live ticking countdowns, `▶ Open Now`, and dismiss controls in `web/assistant_dialog.html`.
  - Extended `McpHub` (`crates/ratavia-desktop/src/mcp_server.rs`) with `DeferredPromptItem`, JSON backlog persistence (`%LOCALAPPDATA%\RatavIA\notifications_backlog.json`), `defer_prompt`, `pop_due_deferred` / `check_due_deferred` (`WakePoll` ~1s tick), `reopen_deferred`, `dismiss_deferred`, `POST /api/mcp/defer`, extended `/api/mcp/inbox` + `McpDesktopSnapshot.deferred_count`, and the new `get_request_status` MCP tool; waiting `ask_user` calls immediately receive `status: "deferred"` (`deferred: true`, `defer_minutes`, `remind_at_ms`).

## Epic 33: ASR Accuracy, 30 FPS Virtual Camera Compositor & Feed Parity

- [x] **US-3301 — Whisper ASR Hallucination Filtering, Source-Aware RMS/VAD Gating & Mic Noise Suppression *(Implemented)***
  - Upgraded `scripts/ratavia_asr_server.py` default model to `base` (`beam_size=2`, `best_of=2`, `temperature=0.0`, `condition_on_previous_text=False`), removed the `_last_tail_prompt` feedback loop, fixed the segment rejection check (`or` logic via `is_hallucinated_segment()` across `no_speech_prob`, `avg_logprob`, `compression_ratio > 2.2`, phantom phrases, and repetition loops), and added source-aware `passes_speech_energy_gate()` + Silero VAD thresholds (`source=mic|system|file`).
  - Upgraded `web/src/wav_encoder.js` (`createUtteranceSegmenter`, `hasSpeechEnergy`) to upload complete utterances instead of noisy 2s slices, and enabled `echoCancellation: true, noiseSuppression: true, autoGainControl: true` for physical mics in `web/index.html`.

- [x] **US-3302 — 30 FPS MJPEG Virtual Camera Stream, Pre-Avatar Virtual Background, Spaced Captions & Uniform Scaling *(Implemented)***
  - Added push-notified MJPEG `/api/cam/stream`, HTTP/1.1 keep-alive, 2s Windows Registry consumer cache, `/api/cam/latest.jpg?since=<seq>` 304 support, and `/api/cam/teams-backgrounds` in `scripts/ratavia_service_manager.py`, paired with non-blocking `FrameStreamReceiver` in `scripts/ratavia_vcam_bridge.py`.
  - Added 30 Hz background Web Worker ticker + `engine.stepVirtualCamFrame()`, pre-avatar segmentation (`web/src/vcam_background_fx.js`: MediaPipe `selfie_segmenter_landscape.tflite`, `static_diff` empty-room subtraction, `solid_color`, Blur/Studio/MS Teams backgrounds, `computeContrastingBgColor`), `640×360` / `848×480` capture presets, spaced word-wrapped captions (`extractSpacedCaptionState`), uniform `0.3x–3.0x` transparent avatar rendering (`computeAvatarCanvasDrawMapping` + `renderAvatarTransparentForVcam`), and mutually exclusive pause banners (`#sArbiterPauseBanner` vs `#s3dHeadlessBanner`).

- [x] **US-3303 — Virtual Camera Feed vs Studio Preview / Popout Parity & Single-Producer Ownership *(Implemented)***
  - **Root Cause & Fix:** Multiple open Studio tabs/windows could upload concurrently to `POST /api/cam/frame` without producer locking while stale tabs kept posting. Enforced a 4s single-producer lease (`X-Ratavia-Producer` / `X-Ratavia-Claim: 1`) on `POST /api/cam/frame`, returning HTTP `409` to superseded tabs (which automatically yield `bridgeChk` with a status notice) and exposing `POST /api/cam/producer/release` + live `#<seq>` frame parity readout in Studio (`web/index.html`, `scripts/ratavia_service_manager.py`).
  - Also hardened `spawn_detached()` with `FOR_DISABLE_CONSOLE_CTRL_HANDLER=1` so the Whisper ASR `:8000` worker does not abort on parent shell close events.

## Epic 34: Natural Full-Body Kinematics, Video-Learned Action Mimicry & Desktop Assistant Configuration UX

- [x] **US-3401 — Desktop Assistant Orbit Guard, Grounded Exercise Kinematics, GLB Hand/Skull Calibration, Zero-Default Hand Accentuation & Context Menu Settings *(Implemented)***
  - **Orbit Guard:** Added `_shouldEnableOrbit()` & `resetOrbitState()` plus capture-phase `buttons === 0` / `blur` / `contextmenu` cancellation in `web/src/ratavia_core_engine.js` and `web/index.html` so OS-captured drags or menus never leave `OrbitControls` rotating when no mouse button is pressed.
  - **Grounded Exercise Kinematics:** Fixed `vrmRestPelvisHeight` scaling in `RataviaCoreEngine._applyExtendedActionPose` (`squats`, `push_ups`, `sit_ups`, `yoga_meditation`, `handstand`, `sit_think_fist`) and added anatomical sole/palm floor-contact residual pinning inside `buildHumanoidGlbAdapter` (`web/src/core/glb_vrm_adapter.js`).
  - **GLB Hand/Finger Calibration & 3D Skull Alignment:** Fixed the inverted wrist roll sign in `web/src/core/glb_vrm_adapter.js` (`alignRollAroundX` using knuckle palm-normal projection onto `-Y`), calibrated thumb/finger palmar flexion planes, and added `_calibrateHeadAndSkullBind()` (`_headBindInvQuat`) so the 3D skull overlay and face anchors align cleanly across Bip01 GLB, VRM 0.x, VRM 1.0, and Procedural rigs.
  - **Zero-Default Hand Accentuation & Menu Controls:** Set default `handAccentuation = 0` (`handScale = 1.0`, `signExaggeration = 1.0`, `showHandOutlines = false`) across `RataviaCoreEngine`, `mobile_chat_diary.js`, `index.html`, `mobile.html`, and `overlay.html`, and added a dedicated `👤 Avatar, Hands & Signing` group (plus Mic Device & TTS controls) inside `web/assistant_menu.html` and `#sPetContextMenu`.

- [x] **US-3402 — Video-to-Full-Body 3D Action & Exercise Learning Pipeline (`Priority: P1 — Completed 2027-01-02`)**
  - Upgraded `scripts/extract_video_landmarks.py` with `--full-body` (all 33 pose landmarks + 3D metric `poseWorldLandmarks`, backward compatible).
  - Created standalone licensable [`web/src/fullbody_ik_learner.js`](../web/src/fullbody_ik_learner.js) (`solveTwoBoneIK`, `computeRootPelvisTrajectory`, `detectFloorContacts`, `retargetFrameToRigAngles`, `extractLearnedActionClip`, `interpolateLearnedActionFrame`), resumable CLI [`scripts/learn_fullbody_action.mjs`](../scripts/learn_fullbody_action.mjs), `playLearnedActionClip()`/`stopLearnedActionClip()` with floor-contact pinning in `ratavia_core_engine.js`, registered `fullbody-ik-learner` in `RATAVIA_COMPONENT_CATALOG`, and verified in `tests/fullbody_ik_learner.test.mjs`.

---

## Epic 35: Daily Activity Timesheet, Thunderbird & LibreOffice Integration, Email Monitoring & Configurable Rule Automation

- [x] **US-3501 — Passive Daily Activity Tracker & Configurable Slot Timesheet Engine *(Priority: P1 — Completed 2026-12-30)***
  - Implemented stdlib-only [`scripts/ratavia_timesheet.py`](../scripts/ratavia_timesheet.py) with daily JSONL logging, automatic secret/token/banking redaction, configurable slot bucketing (default `30` min), rule-based **project / task** allocation (`project_rules.json`), contiguous focus-block consolidation, native **LibreOffice Calc (`.ods`)** & `.csv` exporters, and local HTTP endpoints (`/api/timesheet/{tools,summary,event,export}`).
  - Added passive foreground window activity sampler (`GetForegroundWindow` + `QueryFullProcessImageNameW` + bounded single-thread `sync_channel` HTTP poster, 60s cadence gated by cursor activity within 90s and `timesheet_tracking_enabled`) in `crates/ratavia-desktop/src/main.rs` feeding `/api/timesheet/event` without spawning threads or sampling RatavIA windows.
  - Added Studio `#modal-work` (`web/src/work_aegis_ui.js`, `?modal=work`) Timesheet review, manual entry, and 1-click `.ods`/`.ics`/`.csv` export UI plus Assistant Menu quick-launch (`#mOpenWorkHubBtn`).

- [x] **US-3502 — Thunderbird Calendar & Email First-Class Integration + LibreOffice Export Bridge *(Priority: P1 — Completed 2026-12-30)***
  - Added read-only `detect_local_office_tools()` prioritizing **Mozilla Thunderbird** profiles (`profiles.ini`) and **LibreOffice** (`soffice`) before MS Office, plus native **`.ods`** OpenDocument Calc and **`.ics`** iCalendar VEVENT exporters carrying meeting notes, summaries, and time entries.
  - Added strictly read-only Thunderbird `ImapMail`/`Mail` `INBOX` discovery and tail-safe mbox (`512 KB` tail seek with partial-boundary skip) + Maildir reader in [`scripts/ratavia_email_rules.py`](../scripts/ratavia_email_rules.py).

- [x] **US-3503 — Desktop Assistant Email Triage, VIP/Topic Alerts & Configurable Rule Engine (AEGIS + App Connectors) *(Priority: P1 — Completed 2026-12-30)***
  - Implemented stdlib-only resumable [`scripts/ratavia_email_rules.py`](../scripts/ratavia_email_rules.py) (atomic seen-ID checkpoint per `US-3603`) evaluating **sender**, **domains**, **VIP senders**, **recipients**, **direct_only**, **subject**, **body**, **topics**, **attachments**, **attachment extensions**, and **user status** (`available`, `in_meeting`, `out_of_office`, `away`, `dnd`).
  - Supports actions: `notify_assistant` (MCP `:18091` `deliver_artifact`), `add_timesheet_note`, `stage_aegis_event` (`knowledge/aegis_outbox/*.json`), and SSRF-guarded `webhook` (localhost/private-LAN default, external opt-in via `allow_external_webhook`). Exposed localhost-only `GET /api/email/status`, `GET/POST /api/email/rules`, and `POST /api/email/check`.

- [~] **US-3504 — Microsoft Office (Outlook Calendar/Email, MS Teams & Excel) Secondary Integration *(Priority: P2 — Phase 1 Shipped 2026-12-30)***
  - Added stdlib-only native Excel `.xlsx` (OOXML ZIP/XML with bold header style, numeric duration/active/event columns, and `<autoFilter>`) exporter in [`scripts/ratavia_timesheet.py`](../scripts/ratavia_timesheet.py) (`--format xlsx`, `POST /api/timesheet/export`, **`📗 .XLSX`** button in Studio Work Hub) and enriched `detect_local_office_tools()["microsoft_office"]` with `excel_installed` & `teams_installed` while keeping **Thunderbird** and **LibreOffice** strictly primary.
  - *Next:* Outlook COM/Graph calendar & mail connectors and MS Teams meeting context hooks.

---

## Epic 36: System Performance Benchmarking, Rendering De-Duplication, Bulletproof Virtual Camera & Resumable Tasks

- [x] **US-3601 — Cross-Process Performance Benchmark Harness & Bottleneck Elimination *(Priority: P1 — Completed 2026-12-30)***
  - Added resumable benchmark harness (`scripts/benchmark_system_performance.py`, atomic JSON checkpointing) and updated [`docs/PERFORMANCE_BENCHMARK_REPORT.md`](PERFORMANCE_BENCHMARK_REPORT.md) with full Before vs. After measurements.
  - Fixed critical `/api/cam/stream` zombie-thread leak (`9,157` threads / `40,187` handles / `41,443 CPU-s` -> `4–5` threads / `0.2–0.4 CPU-s`; RatavIA totals `9,508 -> 330` threads, `-86.1%` handles, `-369.7 MB` RAM, `8.1×` faster 720p JPEG decode).
  - Eliminated double WebGL rendering in Virtual Camera (`setVcamTransparentMode`, `setExternalFrameDrive`, cached `vcamCtx`, lazy `rataviaVirtualCamStream`), paused hidden main engine during multi-model split (`pauseForReason`), defaulted Studio to `balanced` preset (`30 FPS`, shadows OFF), added `static_diff` buffer reuse + 20 Hz throttle, and added MediaPipe GPU→CPU fallback circuit breaker.

- [x] **US-3602 — Bulletproof Virtual Camera Pipeline & On-the-Fly Optional Interpretation (Avatar Overlay Toggle) *(Priority: P1 — Completed 2026-12-30)***
  - Added live **Sign Avatar Overlay ON/OFF** toggle across Studio (`#sVcamToggleAvatarBtn`, `#sVcamAvatarOverlayChk`), Desktop Assistant (`assistant_menu.html` & `#sPetCtxVcamToggleOverlay`), `BroadcastChannel('ratavia_vcam_ctrl')`, and `GET/POST /api/cam/overlay-state` backed by `resolveVcamRenderPlan()` — hiding the avatar pauses 3D rendering (`0%` 3D GPU via `pauseForReason('vcam_no_avatar')`), centers captions cleanly across full width, and keeps webcam/virtual-BG feed, transcription, recording, and summaries active.
  - Hardened VCam reliability with `AbortSignal.timeout(2500)` anti-wedge fetch backpressure + consecutive-error reporting, `track.onended` bounded webcam auto-reacquire (3 retries), live resolution-change bridge restart, MediaPipe GPU→CPU fallback circuit breaker, enriched `/api/cam/bridge/status` health telemetry (`active_stream_clients`, `last_frame_age_s`, `seq`, `uptime_s`), and clean teardown.

- [x] **US-3603 — Universal Resumable Checkpointing for Long-Running Tasks *(Priority: P1 — Standard & Initial Adoption Completed 2026-12-30)***
  - Documented atomic JSON checkpointing (`--checkpoint`, `--resume`, `--reset-checkpoint`) and graceful `SIGINT`/`SIGTERM` stop handling in [`docs/WAYS_OF_WORKING.md`](WAYS_OF_WORKING.md) Section 7, and implemented it across `scripts/benchmark_system_performance.py` and `scripts/ratavia_timesheet.py`.

- [x] **US-3604 — Lazy Auxiliary WebView2 Initialization (`ratavia-desktop`) *(Priority: P1 — Completed 2026-12-30)***
  - Deferred creation of `ghost_badge_wv`, `caption_wv`, `pin_wv`, `mcp_dialog_wv`, and `menu_wv` (`Option<wry::WebView> = None`) until first show and defaulted `caption_win` hidden at startup.
  - Verified live on `perf_after_lazy.json`: cut RatavIA total processes `16 → 12`, `msedgewebview2.exe` `11 → 7` (only 1 renderer process at boot), threads `330 → 214` (`-35.2%`; `-97.7%` vs original `9,508`), handles `6,463 → 4,662` (`-27.9%`), and `ratavia-desktop.exe` WS `31.5 → 24.2 MB`.

- [x] **US-3605 — Separate Side-by-Side Spacious Assistant Menu & Auto-Hide Guard *(Priority: P1 — Completed 2026-12-30)***
  - Replaced fixed `328×560` cursor-overlapping menu placement with resizable `460×860` (`780×880` 2-col) side-by-side placement (`compute_adjacent_window_rect_physical`, zero overlap with avatar window, clamped to owning monitor work area), removed nested `.act-grid` scroll box, added **`▾ All`**, **`⊞ 2-Col`**, resize corner grip, Tray `"☰ Open Assistant Controls Menu"`, and browser popup `BroadcastChannel('ratavia_assistant_menu')`.
  - Coordinated detached menu/dialog open state (`rtv-detached-ui-open` + `auto_hide_to_tray` guard + `set_window_rect_physical_vis`) so auto-hide never hides the avatar underneath the menu.
