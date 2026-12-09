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
- [ ] **US-1401: Duolingo-Style Progressive Sign Language Academy (`sign_academy.js`)**: Progressive curriculum levels, slow-motion playback with 3D hand/wrist vector trails, synchronized `Front` / `Left` / `Right` angle views, step-by-step gesture breakdowns, optional camera CV comparison & validation, and adaptive speed scaling with instant slow-down/help controls.
- [ ] **US-1402: Auto-Hiding Immersive Mobile Layout, Profile Onboarding & Multi-Touch Gestures**: Hide headers/toolbars by default (reveal via tap, edge/voice gesture, or context icon); accessibility constraint setup hiding unused features per user profile; disable accidental 1-finger avatar spin and wire **2-finger drag = axis rotation**, **3-finger drag = X-Y screen-plane translation**.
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
- [ ] **US-2003: Windows Per-PID WASAPI `PROCESS_LOOPBACK` & Multi-Party Diarized Meeting Notes Pipeline**: Isolate individual desktop app audio streams (`WhatsApp.exe`, `ms-teams.exe`, `zoom.exe`) directly to RatavIA + Virtual Mic (`VB-Cable`) TTS uplink with color-coded speaker separation and action-item diary export.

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
- [ ] **US-2207: Dev Trainer & Studio Theme Contrast Audit (WCAG AA Readability Fix)** *(Priority P2 — UI Polish)*: Audit and fix low-contrast text/background combinations (notably yellow/amber-on-white and yellow-on-light-yellow such as `#fbbf24` / `text-amber-200` / `text-amber-300` on `bg-amber-500/10..15`, plus dark-only `text-slate-100`/`text-slate-300` labels in `web/src/dev_playlist_trainer.js` and Studio Light/High-Contrast themes) so every badge, banner, tab button, and queue row meets readable contrast across Dark, Light, and High-Contrast themes.
- [x] **US-2208: 3D Gaussian Splat SLAM Navigation, GPS/Wi-Fi Indexing, Moving Hazard & Delta Alerts + Photogrammetry AI Lab (`v1.3.8`)**: Upgraded `web/src/spatial_wayfinding.js` with visual-inertial odometry, occupancy grid walkway guidance, baseline capture/diffing (`new_obstacle`, `moved_object`, `missing_landmark`), kinematic moving-hazard TTC alerts, and `SpatialMapLibrary` GPS/Wi-Fi BSSID auto-matching; added multi-view visual-hull 3D reconstruction, phototelemetry, OBJ/PLY export, and Ollama/Gemini/offline AI analysis (`web/src/photogrammetry_models.js`); added `/api/spatial/wifi-scan`, `/api/spatial/maps`, and `/api/spatial/models` endpoints (`scripts/ratavia_service_manager.py`); and shipped dedicated interactive 3D Studio (`🗺️ 3D Map & Scan`, `web/src/spatial_studio_ui.js`) and Mobile SLAM/Hazard/3D-Scan controls (`web/mobile.html`).
- [x] **US-2209: Portable Multi-Machine Provisioner & LAN Distributed Training Cluster (`Setup-RatavIANode.ps1`, `dev_trainer_worker.py`, `v1.3.8`)**: Added idempotent Windows machine bootstrapper (`scripts/Setup-RatavIANode.ps1` + `Setup-RatavIANode.cmd`) installing Git/GitHub CLI/Node/Python 3.11/`uv`/Android SDKs, building `.venv-sign`, and connecting to a Coordinator; upgraded `dev_playlist_trainer.py`, `ratavia_service_manager.py`, and `web/src/dev_playlist_trainer.js` with token-authenticated LAN worker registration, heartbeats, lease recovery, selective node workload distribution, and local CPU/GPU offload toggle (`Process on This Machine`).
- [x] **US-2210: Deep Contextual Sign-Video Analyzer, Dual Speech/Gesture Transcripts & Rule Review Session (`video_context_analyzer.py`, `v1.3.8`)**: Added dual-track subtitle speech vs. multi-region (`left`, `right`, `right-bottom` PiP) gesture transcript extraction with facial NMM cues, placement zones, multi-angle breakdown & repetition counts, semantic speech-vs-gesture divergence detection (`contextual_example`, `instructional_breakdown`), derived rule extraction, interactive rule review UI (`/api/dev-trainer/insights*`), and automatic `learning_insights.json` / `pack.json` enrichment in `assimilate_sign_packs.mjs`.
- [x] **US-2211: Cached Build Dependency Preflight & MSIX Graceful Validation (`build_dependencies.json`, `Check-BuildDependencies.ps1`, `v1.3.8`)**: Added declarative minimum toolchain manifest + SHA-256 fingerprint-cached Windows PowerShell dependency checker (`%LOCALAPPDATA%\RatavIA\build_deps_cache.json`) integrated into `Build-RatavIA.ps1` and `Setup-RatavIANode.ps1`, plus pre-pack `bin\ratavia-desktop.exe` validation in `installer/build_msix.ps1` so multi-target builds skip cleanly when Rust/Android SDKs are absent instead of failing inside `makeappx.exe`.
- [ ] **US-2212: Cross-Platform Icon & Branding Alignment (Desktop App, Tray/Status, Taskbar, MSIX, Installer & Web)** *(Priority P1 — Next Release Tranche)*: Replace legacy `ratavia_kiff.ico` / disparate icon assets so the Windows `ratavia-desktop.exe` Win32/Tauri resource icon, system tray/status icon, Windows taskbar & Alt+Tab icons, shortcut icons (`install_ratavia.ps1`), MSIX Store tiles (`StoreLogo.png`, `Square150x150Logo.png`, `Square44x44Logo.png`), Chrome extension icons (`icon16/32/48/128.png`), and Web Studio/Portal favicons (`web/favicon.png`, `site/`) are uniformly generated from the unified mobile application launcher branding (`docs/images/iris_avatar_icon.png` / Android adaptive launcher artwork).
- [ ] **US-2213: Netflix DRM Video/Audio & Subtitle Capture Deep Review** *(Priority P2 — Deferred Investigation)*: Investigate Netflix Widevine L1 / `ALLOW_CAPTURE_BY_NONE` audio capture silence, hardware `SurfaceView` subtitle exclusion, Live Caption routing edge cases, and overlay interaction ergonomics over Netflix player controls on Android (Galaxy A35 and Pixel/Samsung devices).
- [ ] **US-2214: Spatial Wayfinder, SLAM & Photogrammetry Deep UX & Stability Remediation (Scheduled Mid-December)** *(Priority P1 — Scheduled Mid-December)*: End-to-end UX, sensor-fusion, and offline persistence overhaul of `mode-wayfinder` (`web/mobile.html`, `web/src/spatial_wayfinding.js`, `web/src/photogrammetry_models.js`, `web/src/spatial_studio_ui.js`):
  - **1. Object Detection Wiring:** `runMobileSlamSweepStep()` leaves `let detections = []`, starving `Find` and labeled baseline deltas on Android/mobile until wired to on-device TensorFlow.js / MediaPipe / VisionWorker object detector or native bridge.
  - **2. Stationary Odometry Drift (`stepForwardM: 0.05`):** Live SLAM passes hardcoded `stepForwardM: 0.05` every 800ms even when stationary (~`+2.25m` phantom travel in 30 frames), corrupting trajectories, baselines, and hazard vectors; gate translation on visual-inertial motion / pedometer / optical-flow expansion instead.
  - **3. Interval Lifecycle & Async Guard:** Add `inFlight` lock and automatic teardown of `mSlamInterval` when leaving `mode-wayfinder` so overlapping camera/odometry ticks cannot leak battery or TTS.
  - **4. Offline Mobile Map & Native Sensor Persistence:** Replace `/api/spatial/*` + single-key `localStorage` overwrite with multi-room offline `SpatialMapLibrary` persistence in Android WebView (`IndexedDB`/`localStorage` library) plus optional Android native GPS + Wi-Fi BSSID scan bridge.
  - **5. Blind / Low-Vision Tactile UX & TTS Priority Queue:** Replace dense `11px` buttons inside `<details>` and 800ms raw TTS spam with oversized high-contrast primary controls, priority cooldown/deduplication (`URGENT` > `Delta` > `Walkway`), and stereo/pitch spatial audio earcons.
  - **6. Guided Quick 3D Photogrammetry Capture UX:** Add multi-angle capture progress HUD, reset/cancel control, object mask/framing preview, metric scale calibration, and mobile offline model vault.
  - **7. IMU Calibration, Pitch/Tilt Compensation & Radar Aspect Fix:** Add compass zero/recenter button, downward phone-tilt compensation, and square/aspect-matched radar rendering (`mSpatialRadar` `280x120` currently clips laterally).
  - **Two-Track Verification Plan:** *Track A (Passive Ambient Audit)* via [`scripts/run_wayfinder_passive_audit.mjs`](../scripts/run_wayfinder_passive_audit.mjs) outputting [`docs/WAYFINDER_PASSIVE_AUDIT_REPORT.md`](WAYFINDER_PASSIVE_AUDIT_REPORT.md); *Track B (Scheduled Mid-December)* live tethered walk-test on Galaxy A35 (`RFCX40ZE1TM`) moving through doorways/rooms with dynamic obstacles.
