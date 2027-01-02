# RatavIA Studio, Android Companion & Sign Language Overlay — User Manual (v1.3.7 / Android v1.3.8)

Welcome to **RatavIA (v1.3.7 Release / Android v1.3.8 on `main`)** *(pronounced **Rah-Tah-Veeya**)* — an open, **bi-directional 3D Sign Language Interpreter, Assistive Accessibility Suite, Computer Vision Sign-to-Speech Analyzer, Offline ML Kit OCR Reader, VoIP/Call Caption Bridge, and Multimodal AI Companion** engineered for **Deaf, Hard-of-Hearing, Blind/Low-Vision, and Motility-impaired users** across **Desktop, Chrome Browser, and Offline Android / Mobile environments**.

*(Interactive browser version: open [manual.html](file:///c:/AgenticDev/RatavIA/web/manual.html) from Studio `📘 Manual`, Extension Popup `📘 User Guide ↗`, Overlay Settings, or Desktop shortcuts.)*

---

## Table of Contents
1. [Quick Start — Installer & Launching Local Services](#1-quick-start--installer--launching-local-services)
2. [Workspace Overview, Cross-Device Use & Commercial Themes](#2-workspace-overview-cross-device-use--commercial-themes)
3. [Unified Composer Bar, Dialects & Latency Optimizations](#3-unified-composer-bar-dialects--latency-optimizations)
4. [Chrome Extension — Overlay, CV Sign-to-Speech, Dictation & Recording](#4-chrome-extension--overlay-cv-sign-to-speech-dictation--recording)
5. [Unconstrained Desktop Overlay & Torso-Up Mode](#5-unconstrained-desktop-overlay--torso-up-mode)
6. [Menu Panels Reference](#6-menu-panels-reference)
   - [👤 Avatar & Look](#-avatar--look)
   - [🎥 Stage & Clarity](#-stage--clarity)
   - [🤟 Dictionary, STE Grammar & Custom Sign Learning](#-dictionary-ste-grammar--custom-sign-learning)
   - [👁️ Computer Vision (Bi-Directional Sign-to-Text-to-Speech)](#-computer-vision-bi-directional-sign-to-text-to-speech)
   - [🎙️ Multi-Source Audio, App Capture & Diction Profiles](#-multi-source-audio-app-capture--diction-profiles)
   - [🧠 AI Cluster & Voice Profile](#-ai-cluster--voice-profile)
7. [Camera, Mouse & Natural Gesture Controls](#7-camera-mouse--natural-gesture-controls)
8. [Accessibility Roadmap (Vision-Impaired & Motility Support)](#8-accessibility-roadmap-vision-impaired--motility-support)
9. [Troubleshooting & Privacy](#9-troubleshooting--privacy)

---

## 1. Quick Start — Installer, Android APK & Local Services

### Option A: Windows Installer / Portable Bundle (`v1.3.7`)
1. Download or extract **`dist/RatavIA-Portable-v1.3.7.zip`** (or run `installer/build_installer.ps1`).
2. Run **`Setup-RatavIA.bat`** (or `powershell -ExecutionPolicy Bypass -File installer/install_ratavia.ps1`) to verify/install `uv`, `ffmpeg`, cache Whisper `tiny.en`, and create Desktop/Start Menu shortcuts for Studio, Desktop Pet (`ratavia-desktop.exe`), Services, Chrome Extension, and User Guide.

### Option B: Android Offline 3D Companion (`RatavIA-Android-v1.3.7.apk` / Play `.aab` `v1.3.8`)
1. Download **`RatavIA-Android-v1.3.7.apk`** from GitHub Releases — or request access to the **Google Play Closed / Internal Testing** track (`com.acidcow.ratavia`, `v1.3.8` / `versionCode = 19` on `main`) by emailing **`rataviaaccessibility@gmail.com`** with your Play Store Google email address.
2. Or install via ADB / source: `adb install -r RatavIA-Android-v1.3.7.apk` (or `cd android && .\gradlew.bat installDebug`).
3. **Daily-Driver Bottom Dock & Accessibility Profiles (`v1.3.7`–`v1.3.8`)**:
   - **Focused Modes**: Use **`🤟 Interpret`**, **`📷 Sign CV`** (simultaneous Avatar + MediaPipe Camera Feed with `🔄 Cam` lens switcher + Shared Speaker Chat Dialog + Word-Delay Highlighting), or **`🔍`** (**Interactive Offline Google ML Kit OCR Viewfinder** with live lens preview, `📸 Read Text Now`, and `🔁 Auto-Scan`). Tap **`⏹ End`** at the bottom-left edge anytime to stop.
   - **DRM Accessibility Overlay, Subtitle Reader, Quick Settings Tile & Home Widget**: Enable the opt-in Accessibility layer (`TYPE_ACCESSIBILITY_OVERLAY`) and `📜 Read Subtitles` to float Chloe over video players and sign on-screen Live Caption / player subtitles, toggle the overlay from Android's **`RatavIA Sign`** Quick Settings Tile or dormant `4x2` Home-Screen Widget (`Sign`, `Overlay`, `Dict`, `OCR`), use Cinema / Stealth Sliver minimal overlay mode, and rely on `v1.3.8` outside-tap menu dismissal & automatic app-switch audio recovery.
   - **Ambient Sound Sentinel, Name-Call Wake & Learner Sign Dictionary**: Opt in to zero-cloud FFT acoustic alerts for smoke alarms, timer beeps, and door knocks/chimes plus personalized name-call wake banners/haptics; browse the searchable **`📖 Sign Dictionary`** with ASL/BSL/SASL comparison, modular `sign-pack-v1` Language Packs, and granular `0–3` volumetric 3D hand skeleton sliders.
   - **Accessibility Setup & Hardware Thumbnails (`⚙️`)**: Tailor your profile (**Deaf**, **Blind**, **Motility**, **Sign Learner**), startup layout (**Avatar + Interpret**, **Voice First**, **Quick Tiles**), and tap **`📸 Preview Lenses`** to see a real snapshot from every front/rear lens before assigning defaults for **Sign CV**, **OCR**, and **Wayfinder**, plus Microphone and Audio Route defaults. Blind profiles automatically sleep the 3D GPU engine at startup (`headless`) and wake via **`🎙️` Voice Commands** (e.g., `"interpret voice-to-ASL"`, `"interpret All BSL"`, `"start call bridge"`).
   - **Calls, Notifications & Virtual Mic (`🧰 More Tools -> 📞 Call Replies & I/O`)**: Toggle **🎧 Call Capture Bridge** during WhatsApp / VoIP / phone calls (`MediaProjection` `AudioPlaybackCapture` with Speakerphone acoustic fallback), read OS messages/notifications via **🔔 OS Notif Reader**, tap **Quick Call Replies**, or when tethered to Windows Studio (`scripts/ratavia_asr_server.py`), stream TTS directly to a Virtual Mic cable (`VB-Cable`) for calls.
   - **USB / Studio Connection (`⚙️ -> 🔌 USB / Studio / Portal`)**: Switch between **Offline**, **USB (`127.0.0.1:8090` via `adb reverse`)**, **Studio**, **Emulator**, and the **Portal** anytime without cluttering the main canvas.

| Offline Home | Expanded Tools | Chloe Bust + Skeleton | Offline CV & Wayfinder | Live Synced Captions |
| :---: | :---: | :---: | :---: | :---: |
| ![Home](images/mobile_screenshot_1_home.png) | ![Tools](images/mobile_screenshot_2_tools.png) | ![Skeleton](images/mobile_screenshot_3_chloe_bust_skeleton.png) | ![Vision CV](images/mobile_screenshot_4_vision_cv_spatial.png) | ![Captions](images/mobile_screenshot_5_captions_quick_signs.png) |

### Option C: Linux Distributions (`.deb` / `.tar.gz`)
1. Download **`ratavia_<ver>_amd64.deb`** (Debian/Ubuntu/Mint) and install via `sudo apt install ./ratavia_*.deb`, then launch `ratavia` from your application menu or terminal. Or extract **`RatavIA-Linux-v<ver>-x64.tar.gz`** and run `./ratavia-launch.sh` (or build directly via `bash installer/build_linux_packages.sh`).

### Option D: Windows Microsoft Store (`.msix`)
1. Build or package Store-ready `.msix` archives via `powershell -ExecutionPolicy Bypass -File installer\build_msix.ps1` (see [COMMERCIAL_EXPANSION_AND_GO_LIVE.md](COMMERCIAL_EXPANSION_AND_GO_LIVE.md)).

### Option E: Direct Developer Launch
1. Start BOTH **RatavIA Web Studio (`127.0.0.1:8090`)** and **Local Whisper ASR (`127.0.0.1:8000`)** together:
   ```powershell
   uv run --with faster-whisper --with numpy python scripts/ratavia_service_manager.py start --open
   ```
2. Or check/stop background services anytime:
   ```powershell
   python scripts/ratavia_service_manager.py status
   python scripts/ratavia_service_manager.py stop
   ```
3. To rebuild all web/extension/Android bundles after editing files in `web/src/`:
   ```powershell
   npm run build:engine
   Copy-Item -Force web\public\ratavia_3d_engine.min.js chrome-extension\ratavia_3d_engine.min.js
   Copy-Item -Force web\public\ratavia_3d_engine.min.js android\app\src\main\assets\public\ratavia_3d_engine.min.js
   ```

---

## 2. Workspace Overview, Cross-Device Use & Commercial Themes

RatavIA supports seamless day-to-day accessibility across **work, study, and personal life on the go**:
- **Desktop Virtual-Pet Companion (`ratavia-desktop.exe`)**: Transparent, borderless, always-on-top floating 3D avatar anchored above the Windows taskbar (`?mode=pet`), installed into `%LOCALAPPDATA%\RatavIA\App\bin\ratavia-desktop.exe` with Desktop & Start Menu shortcuts (**RatavIA Desktop Pet**). Includes System Tray menu, `Ctrl+Alt+R` Show/Hide, `Ctrl+Alt+G` Click-Through Ghost Mode, hover `⠿ Drag / 👻 Ghost / Studio ↗` HUD, and OS/CLI notification hooks (`POST http://127.0.0.1:8090/api/sync/post`).
- **Desktop Studio**: Uncluttered 3D Interpreter Stage at `http://127.0.0.1:8090` with pop-up panels (`👤 Avatar`, `🎥 Stage`, `🤟 Dict & Evolve`, `👁️ Vision`, `🎙️ Speakers`, `🧠 AI & Voice`, `📘 Manual`).
- **Chrome Extension Overlay**: Floats seamlessly over YouTube, Netflix, Google Meet, Microsoft Teams, lectures, and any webpage form.
- **Mobile & Cellphone Integration**: Open Studio over HTTPS/local LAN on mobile or tablet browsers to use your cellphone camera for on-the-go bi-directional Sign ↔ Text/Speech conversations.
- **Theme Switcher** (top-right dropdown):
  - **☀ Kara Light (Default)**: Bright editorial light interface with `#dce3ec` stage grey backdrop engineered to make skin tones, palm orientation, and finger outlines pop clearly.
  - **🌙 Studio Dark**: Low-glare slate workspace for dim rooms.
  - **◐ High Contrast**: Maximum accessibility contrast (`#000000` background with `#facc15` / `#38bdf8` highlights).
- **🖥️ Overlay Button** (top-right): Promotes the 3D avatar to an edge-docked, transparent foreground interpreter overlay.

---

## 3. Unified Composer Bar, Dialects & Latency Optimizations

Directly beneath the 3D stage sits a single **Unified Composer**:

1. **Mode Selector**:
   - **🤟 Sign Phrase**: Translates your text directly into 3D Sign Language with configurable simplification/optimization levels, Topic-Comment reordering, Facial Non-Manual Markers (NMM eyebrows/head nods), and dual-intensity captions.
   - **🗣️ Speak + Sign**: Signs the text while simultaneously speaking it aloud via Web Speech TTS with synchronized lip-sync.
   - **⚡ Ask AI (Ollama)**: Streams your prompt to your selected local or LAN Ollama node, displaying tokens in **🧠 AI & Voice** while speaking and signing the reply.
2. **Sign Standards & Dialects Selector**:
   - **Intl / ASL (1-Hand)**: American Sign Language / International Sign & one-handed fingerspelling alphabet.
   - **BSL / Commonwealth (2-Hand)**: British / Commonwealth two-handed manual alphabet and lexical variants.
   - **SASL (South African)**: South African Sign Language regional phrases (e.g., `HOWZIT`, `DANKIE`, `EISH`, `MZANSI`, `LOADSHEDDING`).
3. **Learning Speed, Optimization Levels & Pose Scrubber**:
   - Choose **`0.65x Learn`**, **`1.0x Normal`**, or **`1.4x Fast`** (or `0.65x–2.4x` inside the Chrome Extension).
   - Enable optional **Text Shortening / Compression Levels (`0–3`)** (`0` Verbatim, `1` Light filler removal, `2` Balanced STE + Topic-Comment SOV, `3` Turbo Brief `<=9` signs) so the interpreter simplifies and clarifies statements without lagging behind live audio.
   - Use **`⏮`**, **`⏸ / ▶`**, **`⏭`**, or drag the **Timeline Slider** to freeze, inspect, or step pose-by-pose through any sign sequence or fingerspelled word.
4. **🎛️ Multi-Source `🎙️ Interpret` Button & Experimental Per-Source Models**: Pick one or more input sources right next to **🎙️ Interpret** (**Mic / Selected Device**, **Sound Out App/System Audio**, **Camera Sign CV**, **Video Stream CC**). When multiple sources are checked, all transcripts merge onto the main avatar by default — or enable **`🧪 Independent 3D Model per Interpret Source (Experimental)`** inside **🎥 Stage** (disabled by default) to render an independent 3D avatar panel and subtitle track for every active channel simultaneously.
5. **🔗 Linked Full Transcript & Signed Script Panels (`#sLinkedWorkspace`)**: Directly below the Composer Bar, the left panel retains the **full speaker-separated transcript** (timestamp, channel, sentiment, speaker metadata, contextual fix badges, and meaningless fluff/filler words rendered subdued grey/strikethrough), while the right panel displays the **actual signed glosses**, dialect, NMM grammar markers (`❓ Raised Brows`, `🔎 WH Furrow`, `🚫 Neg Head-Shake`), and a `▶ Replay` trigger. Hovering or clicking any card highlights and scrolls its linked counterpart; speaker filter pills and **⬇ .TXT** / **⬇ .JSON** exports sit in the panel bar.

---

## 4. Chrome Extension — Overlay, CV Sign-to-Speech, Dictation & Recording

Embed RatavIA's 3D Sign Interpreter, CV Camera, Form Dictation, and Recorder directly over any webpage — including **Google Meet, Microsoft Teams Web, YouTube, Netflix, online forms, courses, or corporate portals**.

### Step-by-Step Chrome Installation
1. Open Chrome and go to **`chrome://extensions`**.
2. Turn **ON** **Developer mode** in the top-right corner.
3. Click **Load unpacked** and select the **`chrome-extension/`** folder (after running the installer: `%LOCALAPPDATA%\RatavIA\App\chrome-extension`).
4. Pin the **RatavIA Surfer "Kiff" Shaka 🤙** toolbar icon.

### Input Channels, Output Modes & Recorder Controls
1. **Input Channels (`#inputSource`)**:
   - **📺 Auto CC**: Enables YouTube in-player captions and reads live subtitles on YouTube, Netflix, Prime Video, Disney+, Teams/Meet, and HTML5 video tracks.
   - **🔊 Sound Out**: Shares tab/system audio to Local Whisper ASR (`127.0.0.1:8000`) with a live audio meter and hybrid subtitle fallback.
   - **🎙️ Mic / Device**: Streams your selected hardware microphone or virtual loopback device (`Stereo Mix`, USB headset) picked in **⚙️ Settings → Audio Input Device** to Whisper ASR or Web Speech.
   - **👁️ Sign Cam (CV)**: Opens a floating webcam/mobile camera analyzer (offline MediaPipe 21-point skeletons) for **bi-directional Sign-to-Text-to-Speech** (speaks via TTS and optionally fills form inputs). Includes **`🧪 Test`** offline verification.
   - **✍️ Text / Menu**: Right-click selected text → **`🤟 Sign "..." with RatavIA`**.
2. **Output Modes (`#outputMode`) — Sign Avatar & Online Form Dictation**:
   - **🤟 Sign**: Signs translated captions/speech on the 3D avatar with dual-track subtitles.
   - **⌨️ Fill Input**: Routes transcribed speech, Sound Out audio, or CV camera signs straight into the active webpage `<input>`, `<textarea>`, or `contenteditable` box (ideal for filling online forms hands-free). You can also right-click any input box → **`🎙️ Dictate / Fill Input Field with RatavIA`**.
   - **🤟+⌨️ Both**: Signs visually while simultaneously filling the target input field.
3. **Transcribe & Record Panel (`⏺️`)**:
   - Opens a timestamped transcript log (`[mm:ss SOURCE]`), live **`⏺️ Record Audio`** (WebM download), **📋 Copy**, **⬇ .TXT**, **⬇ .SRT**, and **⌨️ Fill Field** actions.
4. **Full Studio, Manual & Overlay Controls**:
   - Click **🖥️ Full Studio ↗** in the Popup or Overlay Settings (auto-probes `:8090` / `:3000` / `:8080`) or **📘 User Guide ↗** anytime.
   - **Mouse-Out HUD Auto-Hide**: Toolbar and corner resize grip (`↘`) fade smoothly when cursor leaves; hovering over the character or top-right corner restores them.
   - **Right-Click Avatar (`⚙️`)** for Speed (`0.65x–2.4x`), Compression/Optimization (`0–3`), Hand Scale, Exaggeration, 3D Skeleton, Digit Outlines, Study Level, Domain Packs, and Dual-Track Subtitle settings; **`Ctrl+Click` Character (or `⏩`)** to skip queued backlog and jump live.

---

## 5. Unconstrained Desktop Overlay & Torso-Up Mode

Inside **RatavIA Studio**, click **🖥️ Overlay** (top-right) to float the 3D stage on top of the interface:
- **Dock Area Dropdown**: Anchor to any corner (`340×370`) or select **Full Overlay** for click-through full-screen foreground presence (clicks pass through transparent areas outside the avatar mesh).
- **Torso-Up (`chkTorsoOnly` / `🪪`)**: Automatically enables horizontal waist clipping above the belly line, frames the bust and signing space cleanly, and keeps elbows bent so hands stay above the belly ready to sign.

---

## 6. Menu Panels Reference

### 👤 Avatar & Look
- **Realistic Open-Source Humans (MIT Rocketbox)**: Switch directly from the stage dropdown or **👤 Avatar** panel between 6 lifelike, photorealistic interpreters (**👩 Elena (Office)**, **👩 Nadia (Executive)**, **👨 David (Suit)**, **👨 Marcus (Office)**, **🩺 Dr. Maya (Medical)**, and **👩 Chloe (Casual)**), each featuring 82-bone full-finger rigging and 52 ARKit + Oculus lip-sync morph targets.
- **Custom CC0 Human Creator (`vrm-avatar-maker`)**: Click **🎨 CC0 Human Builder ↗** inside **👤 Avatar** to customize body proportions, ethnicity, skin, hairstyle, beard, and clothing using CC0 MakeHuman assets, then drop the exported `.vrm` or `.glb` directly onto the stage.
- **Stylized Studio & VRM Models**: Includes **👩 Studio Female**, **👨 Studio Male**, **🤖 Ratavia Cyberpunk**, plus **34 bundled `.vrm` models** and drag-and-drop support for any `.vrm` or `.glb` humanoid file (Microsoft Rocketbox, Mixamo, Ready Player Me, Avaturn, MakeHuman).
- **Ethnicity & Contrast Customizer**: Use 5 curated skin-tone swatches or custom color pickers for Skin Tone, Hair Color, and Outfit Contrast, plus **↺ Reset PBR** to restore original photorealistic textures anytime.

### 🎥 Stage & Clarity
- **Hand Size Boost (`slHandScale`) & Motion Exaggeration (`slSignExag`)**: Enlarge hands (`0.9x–1.7x`) and amplify sign trajectories (`0.9x–1.8x`) for maximum legibility at small dock sizes.
- **🦴 3D Hand Wireframe & ✏️ Digit Outlines**: Toggle color-coded 21-point 3D finger overlays (matching CV tracking colors) and dark silhouette outlines around every digit.
- **Stage Backdrop**: Switch between **Kara Studio Grey (`#dce3ec`)**, **Neutral Slate (`#475569`)**, **Deep Dark (`#0f172a`)**, **Chroma Green (`#16a34a`)** (ideal for OBS/video keying), or a custom hex color.
- **Facial Blendshapes**: Override Blink, Joy, Angry, and Sorrow intensities manually.
- **⚡ Graphics Quality Presets & Zero-GPU Headless Mode**: Switch live between **High** (`60 FPS`, Shadows), **Balanced** (`30 FPS`, no shadows — halves WebGL draw calls), **Eco** (`15 FPS`, `0.75x` resolution), or **Off (0 GPU)**, adjust FPS cap & resolution sliders, or toggle **⚡ Pause 3D** during Braille/Screen-Reader or dictation-only use.

### 🤟 Dictionary, STE Grammar & Custom Sign Learning
- **Searchable Sign Dictionary**: Search across **6,187+ lexical entries**, idioms, and regional signs (`HELLO`, `HOWZIT`, `DOCTOR`, `EMERGENCY`, etc.) and click any chip to sign immediately.
- **Study Level Selector**: Tailor complexity and vocabulary weight across **Foundations / School**, **High School STEM**, or **University & Pro**.
- **Adaptive Industry & Topic Domain Packs**: Toggle specialized domain packs (`Cryptography & PKI`, `Finance, Markets & FinTech`, `IT, Software & AI Systems`, `Regulations, HR & Cyber Defense`, `Physics & Chemistry`, `Biology & Life Sciences`) directly into the active lexicon.
- **Fingerspelling Evolution Register**: Whenever a word is unmapped and fingerspelled, RatavIA logs it locally. At **2+ occurrences**, it proposes compound concepts (for example `CRYPTO + LOCK` or `DATA + CHECK`) and lets you **🧠 Auto-Evolve All** or click individual tags to convert repeated fingerspelling into permanent fast compound signs.
- **STE, Fluff Stripping & Contextual Repair Options**: Toggle **Simplified Technical English (STE)** gloss optimization, **Topic-Comment** Sign syntax reordering, **Facial Grammar (NMM)**, **Strip Spoken Fluff** (removes hesitations like `um`/`uh`, stutters, filler hedges, and caption noise like `[music]`), **Contextual Consistency Check** (auto-repairs mis-heard speech/ASR homophones such as `"write click"` → `"right click"` or `"colonel"` → `"kernel"` using adjacent context cues and active topic memory), **⏺️ Record Mic Audio**, and download session transcripts (`.txt`) or audio (`.webm`).

### 👁️ Computer Vision (Bi-Directional Sign-to-Text-to-Speech)
- **Inputs**: Run live **📷 Computer Camera**, **📱 Phone Cam** (streamed wirelessly over LAN from `mobile.html`), upload a **📁 Video / Image** (drag-and-drop supported), or launch the **🧪 Wireframe Demo** to visualize 21-point color-coded skeletons, finger curl bars, bounding boxes, and detected scene objects.
- **Custom & Non-Standard Sign Learning + Pose Comparison**:
  1. Load a sign-language video or webcam demonstration (including custom personal or regional signs).
  2. Enter a gloss name (e.g., `CUSTOM_SIGN`) and click **⏺️ Learn Motion** to capture finger curls and hand motion trajectories. Click **⏹️ Save Motion** to store it as a playable chip in the app and exportable JSON (**⬇ Export JSON**).
  3. Toggle **⚖️ Compare** to compute live cosine pose similarity (`Match: %`) between incoming CV hand frames and RatavIA's 3D avatar output.
- **Two-Way Bridge**: Enable **Mirror Avatar** to have the 3D model mimic detected CV gestures (`THUMBS_UP`, `THUMBS_DOWN`, `POINT`, `PEACE`, `FIST_GRASP`, `OPEN_HAND`), **Transcribe** to build a live Vision Gloss log, and **Auto-Speak** to read recognized CV glosses aloud via TTS.

### 🎙️ Multi-Source Audio, App Capture & Diction Profiles
- **Multi-Mic & Output Enumeration**: Inspect connected audio input microphones (`Ctrl`-select multiple sources) and detected audio output devices.
- **App / Screen Audio+Video Capture (`🖥️ App / Screen Stream`)**: Capture browser tabs, Microsoft Teams, Zoom, or media players (VLC) via `getDisplayMedia` with optional **Screen ROI Crop** presets (Top-Right Tile, Bottom-Right Interpreter Corner, Center Speaker Frame) to analyze both incoming speech audio and on-screen video frames.
- **🎧 Native Windows Audio Loopback (`WASAPI`)**: Select any Windows playback endpoint (`Headphones [Loopback]`, `Speakers [Loopback]`) inside **🎙️ Speakers** and click **▶ Loopback ASR** to transcribe system audio directly through local `faster-whisper` via `pyaudiowpatch` without browser tab prompts.
- **📱 Mobile Companion Bridge (LAN & QR Pairing)**: Scan the offline SVG QR code (or open `http://<LAN-IP>:8090/mobile.html`) on any phone on the same Wi-Fi network to send text/voice captions, trigger quick accessibility phrases/commands, and mirror live Studio subtitles.
- **Stabilized Speaker Voice-Print Diarization**: Extracts acoustic pitch, spectral centroid, estimated vocal register, sentiment cues, and correlated video frame portraits with sustained-frame hysteresis so normal inflection from one speaker stays cleanly grouped under one profile while genuine speaker turns are separated into distinct profiles. **Auto-Avatar** persona switching is **disabled by default** (preserving chosen human GLB appearances and textured outfits/hands cleanly); opt in anytime inside **🎙️ Speakers**. Click **👥 Sim Speakers** to preview multi-speaker switching without hardware setup.

### 🧠 AI Cluster & Voice Profile
- **Ollama Endpoint**: Configure local (`http://127.0.0.1:11434`) or LAN GPU Ollama endpoints, click **Test** to discover installed models (`llama3.2`, `deepseek-r1`, `mistral`, `phi3`, etc.), and monitor token streaming. *(Includes graceful offline simulation if no Ollama node is reachable.)*
- **Voice & Speech Synthesis**: Choose built-in presets (`Deep Bass Operative`, `Crisp Studio AI`, `Bright Youthful`, `Calm Measured Narrator`) or any system SpeechSynthesis voice, and fine-tune **Timbre/Pitch** and **Speaking Rate**.

---

## 7. Camera, Mouse & Natural Gesture Controls

### Stage Mouse & Touch Navigation
- **Orbit Camera**: Left-click + Drag inside the 3D stage.
- **Pan Camera**: Right-click + Drag.
- **Zoom**: Scroll Wheel.
- **Move Avatar Position**: Hold `Shift` + Drag on the avatar.
- **Interact / Pet**: Click the avatar directly to earn Pet Points and trigger expression feedback.
- **Quick Framing Pills** (top-right of stage): Jump to **Full**, **Bust**, **Face**, **✋ Hands**, toggle **Torso-Up**, or click **↺ Reset**.

### Keyboard Commands & Locomotion Shortcuts
Works automatically whenever focus is outside text inputs/dropdowns:

| Key | Action |
| :--- | :--- |
| **`←` / `A`** | Turn avatar smoothly left (`userFacingYaw` increases) |
| **`→` / `D`** | Turn avatar smoothly right (`userFacingYaw` decreases) |
| **`↑` / `W`** | Walk forward along avatar's facing direction |
| **`↓` / `S`** | Walk backward smoothly |
| **`R`** | Reset avatar position, facing angle (`0°`), and camera view |
| **`Space`** | Pause/Resume active sign sequence, or toggle Walk / Stand |
| **`1` – `5`** | Quick Poses: `1` Stand, `2` Wave, `3` Thumbs Up, `4` Thumbs Down, `5` Peace |
| **`T`** | Toggle Torso-Up above-belly mode |
| **`M`** | Toggle 3D colored finger wireframe |

### Natural Gestures & Action Poses
Use the quick-pose strip beneath the composer bar:
- **👍 Thumbs Up** / **👎 Thumbs Down**: Anatomically articulated arm/shoulder posture (inward-facing fingers curled into a clear vertical cylinder with thumb straight up or pronated ~120° downward with raised elbow).
- **👋 Wave**, **☝️ Point**, **✌️ Peace**, **✊ Grasp**, **💪 Flex**
- **🚶 Walk**, **🪑 Sit**, **🧍 Stand**, **🛡️ Shield**, **💻 Tablet**, **📝 Write**, **🔍 Search**, **🎉 Jig**

---

## 8. Accessibility Suite (Vision-Impaired & Motility Support)

All accessibility modules can be enabled dynamically inside **🧩 Plugins & SDK** (or loaded as standalone chunks on external sites via `<ratavia-avatar plugins="...">`):
- **👁️‍🗨️ Vision-Impaired Narration, Braille & Audio Guide**:
  - Spoken camera scene & object narration (`efficientdet_lite0` + Hands) throttled to avoid overlapping chatter.
  - **🔎 Read Selection / Clipboard**, **🔤 Image / Screenshot OCR**, & **📖 Read Latest Transcript**: Reads highlighted text, clipboard text, or unselectable screenshot/document images (offline native `Windows.Media.Ocr` via `/api/ocr`) aloud via TTS and straight into Braille Clean ARIA.
  - **⠿ Braille Clean ARIA (`HID/NVDA`), 🔇 Screen-Reader Only & Focusable Review Log**: Strips emojis and timestamp noise from `#rtv-vision-aria-live` (and `#ovBrailleAriaLive` inside Chrome Extension overlays), silences duplicate browser speech/focus overwrite when **Braille / Screen-Reader Only** is active, provides a focusable plain-text caption history (`#sBrailleReviewLog`, `tabindex="0"`) with zero timeout, plus a 20/40-cell live Unicode preview (`◀`/`▶` panning) and two-way USB **Web Serial** (`RTVB:` / `PAN:+1|-1`) bridge for DIY ESP32 hardware ([Make Guide](DIY_BRAILLE_DISPLAY_MAKE_GUIDE.md)).
  - Spoken keyboard focus cues (`focusin` readout) and one-click **◐ High Contrast** theme mode.
- **🦾 Motility Hands-Free Voice, Dwell & Head Control**:
  - **Voice Command Router**: Say `"scroll down"`, `"scroll up"`, `"reset camera"`, `"pause"`, `"resume"`, `"torso up"`, `"pop out"`, `"open manual"`, or quick avatar poses.
  - **🎯 Dwell Clicker (`1.1s`)**: Hold the mouse cursor still over any button, link, or checkbox; a circular radial ring fills and triggers the click automatically without pressing a button.
  - **🙂 Optical Head-Nod / Shake / Blink Trigger**: Uses an offline `32×24` webcam luminance-centroid tracker (zero external CDN downloads) to detect **Head Nod** (`Yes, confirmed`), **Head Shake** (`Pause`), and **Deliberate Blink** (activate highlighted switch-scan target).
  - **▶ Single-Switch Scan (`Space`)**, **🕹️ Arcade Gamepad Controller (`startGamepadControl`)** & **1-Tap Phrase Macros**.
- **Calibration, Lip-Reading & Security Tools (`v1.2+`)**:
  - **Age / Demographic & Register Kinematics**: Inside **🤟 Dict**, switch **Age Bracket** (`Adult Standard`, `Child / Youth ROM`, `Elder Compact ROM`) and **Register** (`Casual`, `Formal`, `Medical`, `Educational`) to adapt signing envelope and cadence, or run offline video calibration via `scripts/calibrate_from_video_corpus.mjs`.
  - **👄 15-Viseme Lip-Sync & Lip-Reading VSR (`#sBtnVisionLipDemo`)**: Co-articulates 15 MPEG-4/ARKit visemes (`PP`, `FF`, `TH`, `AA`..`OU`) on Chloe/VRM/2.5D rigs and decodes optical mouth landmark sequences in **👁️ Vision**.
  - **📷 Multi-Camera Selector, Mobile Offline CV & Embedded Camera OCR**: Switch front/rear or USB cameras across Studio, Chrome Overlay, and Mobile; choose `256px + ROI Crop` for optimal speed (~`6.25x` fewer pixels vs 480p); run standalone offline sign recognition directly inside `mobile.html` / Android; and tap **🔍 Read Text (OCR)** to speak printed signs on camera (`TextDetector` -> `/api/ocr` -> offline contrast-band fallback).
  - **🧭 3D Spatial Splat Wayfinding, SLAM & Photogrammetry AI Lab (`spatial-wayfinding`, `v1.3.8`)**: Sweep the camera across a room or aisle to build a sparse 3D Gaussian splat map with visual-inertial odometry, occupancy walkway guidance, baseline change alerts (`new_obstacle`, `moved_object`, `missing_landmark`), moving-hazard TTC warnings, GPS/Wi-Fi room matching, and multi-view 3D Photogrammetry reconstruction (`.OBJ`/`.PLY` export + AI analysis) via Studio **`🗺️ 3D Map & Scan`** (`spatial_studio_ui.js`) and Mobile Wayfinder (`mode-wayfinder`).
  - **🔐 AES-256-GCM Security Vault & Audit Log**: Lock/unlock optional API keys cleanly inside **🧠 AI** with WebCrypto PBKDF2-SHA256 + AES-256-GCM and inspect the tamper-evident hash-chained action log.
  - **🧪 Interpretation Quality Benchmark**: Evaluate lexical coverage, SOV syntax compliance, NMM accuracy, fluff removal, and homophone repair offline or against local Ollama (`node scripts/evaluate_sign_interpretation.mjs`).

---

## 9. Troubleshooting & Privacy

- **Camera / Microphone / App Capture Permissions**: Chrome requires `http://127.0.0.1`, `localhost`, or `https://` for `getUserMedia`, `getDisplayMedia`, and Web Speech recognition. Avoid opening `web/index.html` over `file://`.
- **No Ollama Server Running**: RatavIA automatically checks the configured endpoint and switches cleanly to simulated streaming responses when offline so TTS lip-sync and sign playback remain functional.
- **Custom Local Data**: Learned motions (`ratavia_learned_signs_v1`), evolved domain words, and theme preferences (`ratavia_studio_theme`) are stored locally in browser `localStorage` and can be exported or cleared anytime.
