# RatavIA Developer Integration Guide (SDK & Plugin Architecture)

This guide explains how to embed RatavIA's lightweight **White-Label Core Avatar SDK (`ratavia_core_avatar.min.js`)** into your own web application, customize branding, author custom plugins using `RataviaPluginHost`, integrate the **Chromeless Pop-Out / Extension Cross-Tab Relay**, and connect local Whisper ASR or Ollama LLM endpoints.

---

## 1. Architecture Overview: Core vs. Feature Plugins

RatavIA splits cleanly into two deliverables built from a single kinematics/rendering source ([ratavia_core_engine.js](../web/src/ratavia_core_engine.js)):

| Bundle | File | Contents | Use Case |
| :--- | :--- | :--- | :--- |
| **Core White-Label SDK** | `web/public/ratavia_core_avatar.min.js` (~`1.07 MB`) | Three.js + VRM/GLB Loader + Procedural Rig + FACS Expressions + TTS Lip-Sync + Locomotion + `RataviaPluginHost` + `<ratavia-avatar>` Web Component | Customer portals, support assistants, kiosk UIs, custom AI interfaces |
| **Full Product Showcase** | `web/public/ratavia_3d_engine.min.js` (~`1.37 MB`) | Extends Core with Sign Lexicon (`6,300+` glosses), Fluff/Context NLP, MediaPipe Vision CV, Diarized Audio, Vision-Impaired & Motility Plugins, Ollama LLM | Full RatavIA Studio (`127.0.0.1:8090`) & Chrome Extension (`chrome-extension/`) |

Rebuild both bundles after source changes:
```powershell
npm run build:engine   # Builds both ratavia_core_avatar.min.js and ratavia_3d_engine.min.js
npm run build:core     # Builds lightweight white-label Core SDK only
```

---

## 2. Quick Embed: White-Label `<ratavia-avatar>` Web Component

Drop `<ratavia-avatar>` into any HTML/React/Vue/Svelte page with Shadow-DOM isolation. Add optional `plugins="..."` + `plugin-base="./public/plugins"` to lazy-load capability chunks on demand without shipping them inside `ratavia_core_avatar.min.js`:

```html
<script src="/public/ratavia_core_avatar.min.js"></script>

<div style="width: 420px; height: 480px;">
  <ratavia-avatar
    id="supportAvatar"
    brand="Acme Care Assistant"
    tagline="24/7 Interactive Guide"
    accent="#0ea5e9"
    bg="#1e293b"
    avatar="proc:human_female"
    plugins="sign-language,vision-assist"
    plugin-base="/public/plugins"
    show-popout="true"
    show-controls="true"
  ></ratavia-avatar>
</div>

<script>
  const el = document.getElementById('supportAvatar');
  el.addEventListener('ratavia:ready', async () => {
    el.speak('Welcome! Ask me anything or pop me out into a floating window.');
    // Or dynamically load a plugin chunk on demand at runtime:
    // await el.loadPlugin('motility-assist');
  });
</script>
```

### Independent Plugin Chunks (`web/public/plugins/`)
Built automatically via `npm run build:plugins`:
- `plugins/sign_language.min.js` (`sign-language`) — attaches `window.RataviaSignDB` (`6,300+` glosses, STE compressions, contextual repairs, demographic calibration) + `playSignLanguage()` directly onto any `RataviaCoreEngine`.
- `plugins/vision_assist.min.js` (`vision-assist`) — spoken scene/UI narration & Braille Clean ARIA.
- `plugins/motility_assist.min.js` (`motility-assist`) — voice navigation commands, pointer dwell, webcam head triggers & W3C Gamepad scanning.
- `plugins/lip_reading.min.js` (`lip-reading`) — 15-viseme co-articulation + optical VSR mouth decoding.
- `plugins/spatial_wayfinding.min.js` (`spatial-wayfinding`) — `SceneGaussianMap` sparse 3D Gaussian splatting room mapper & clock-face object wayfinder (`locateTarget`, `summarizeRoom`).

### License Token Issuing CLI & Distribution
- Mint time-limited commercial/sponsored tokens: `node scripts/issue_license_token.mjs --tier commercial_enterprise --subject "Partner" --days 365 --build 1.2.0 --secret "$RATAVIA_LICENSE_SECRET" --out dist/license.json`
- See [COMMERCIAL_EXPANSION_AND_GO_LIVE.md](COMMERCIAL_EXPANSION_AND_GO_LIVE.md) for Play Store `.aab`, Microsoft Store `.msix`, and Linux `.deb` packaging automation.
- `plugins/lip_reading.min.js` (`lip-reading`) — 15-viseme co-articulated mouth sync + optical mouth landmark Visual Speech Recognition (`LipReadingVSR`).

### Supported Attributes & Element Methods
- **`brand`**, **`tagline`**, **`accent`**, **`bg`**: Live-updates header branding, accent color tokens, and 3D stage background.
- **`avatar`**: `"proc:human_female"`, `"proc:human_male"`, `"proc:cyberpunk"`, or a URL to any `.vrm` or rigged `.glb` (such as `/models/humans/Rocketbox_BusinessFemale_01.glb`).
- **`mode`**: `"widget"` (default), `"compact"`, or `"frameless"` (hides header bar).
- **`show-popout`**, **`show-controls`**: `"true"` or `"false"`.
- **Methods**: `.speak(text)`, `.sign(text)` *(falls back to `.speak` when Sign Language plugin isn't loaded)*, `.setWhiteLabel(cfg)`, `.usePlugin(plugin, config)`, `.openPopout()`.

Interactive reference: [web/whitelabel_showcase.html](../web/whitelabel_showcase.html).

---

## 3. Writing & Attaching Custom Plugins (`RataviaPluginHost`)

Every `RataviaCoreEngine` and `Ratavia3DEngine` instance exposes `engine.plugins`:

```javascript
const telemetryPlugin = {
  id: 'my-telemetry-hud',
  name: 'Custom Telemetry Hook',
  version: '1.0.0',
  category: 'custom',
  description: 'Logs expression events and reacts to user interactions.',
  enabledByDefault: true,

  init(ctx) {
    // ctx.engine -> 3D engine instance
    // ctx.host   -> RataviaPluginHost
    // ctx.config -> merged defaultConfig + user overrides
    console.log('Initialized for brand:', ctx.host.getWhiteLabel().brandName);
    return {
      waveGreeting: () => ctx.engine.setState('wave')
    };
  },

  onEvent(eventName, payload, ctx) {
    if (eventName === 'vision:frame' && payload?.hands?.length) {
      // React to live vision hand detections
    }
  },

  dispose(ctx) {
    // Clean up event listeners / timers on disable
  }
};

// Register and activate dynamically:
const api = avatarEl.usePlugin(telemetryPlugin);
api.waveGreeting();

// Toggle plugins at runtime:
avatarEl.plugins.disable('my-telemetry-hud');
avatarEl.plugins.enable('my-telemetry-hud');
```

### Built-In Showcase Plugin IDs ([core_plugins.js](../web/src/plugins/core_plugins.js))
- `white-label-core` *(locked Core)*
- `sign-language`
- `speech-transcript`
- `cv-vision`
- `lip-reading` *(15-viseme G2P timeline + `LipReadingVSR` mouth landmark decoder & speaker calibration)*
- `vision-assist` *(Vision-Impaired TTS narration, `readSelectedOrPageText()`, Braille-clean `aria-live` + `pushBrailleOutput()` / `textToBrailleCells()` 6-dot encoder, `connectSerialBraille()`, High Contrast)*
- `motility-assist` *(Voice commands, `enableDwellClick(opts)` / `disableDwellClick()`, `startHeadGestureMonitor(videoEl, cb)`, `startGamepadControl()`, single-switch `Space` scanning)*
- `llm-voice`

---

## 4. Direct Programmatic JavaScript API (`RataviaCoreEngine` / `Ratavia3DEngine`)

```javascript
const engine = new window.RataviaCoreEngine(document.getElementById('stage'), {
  mode: 'full',
  whiteLabel: { brandName: 'Partner App', accentColor: '#10b981', stageBgColor: '#0f172a' }
});

engine.setTorsoOnlyMode(true, true);
engine.setExpression('happy', 0.65);
engine.speakWithTTS('Your order has been dispatched.');
engine.setState('thumbs_up');

// Tune GPU quality live or disable 3D completely for Zero-GPU Braille/Audio mode:
engine.setGraphicsQuality({ qualityPreset: 'eco' }); // 'high' | 'balanced' | 'eco' | 'headless'
engine.set3DEnabled(false); // Halts requestAnimationFrame (0 FPS / 0 draw calls)
console.log(engine.getPerfStats());
```

With full `Ratavia3DEngine` (`ratavia_3d_engine.min.js`):
```javascript
const analysis = window.RataviaSignDB.analyzeTranscriptSegment(rawSpeech, {
  useSTE: true,
  useTopicComment: true,
  compressionLevel: 2,
  stripFluff: true,
  contextualCheck: true
});

engine.playSignLanguage(rawSpeech, 'intl_asl', {
  rate: 1.15,
  useSTE: true,
  useTopicComment: true,
  useNMM: true,
  stripFluff: true,
  contextualCheck: true
});
```

---

## 5. Chromeless Pop-Out Windows & Chrome Extension Relay Protocol

- **Web Studio Pop-Out**: Open `./index.html?mode=popout` via `window.RataviaSDK.openChromelessPopoutUrl(...)`. Main Studio broadcasts utterances on `BroadcastChannel('ratavia_studio_bus')` (`{ type: 'SIGN_PHRASE', phrase, region }`).
- **Chrome Extension Pop-Out (`overlay.html?win=popup`)**: Launched via the Toolbar Popup (**🪟 Pop-Out Window**), Overlay Dock (`🪟`), or Right-Click Context Menu (**🪟 Open Chromeless Pop-Out Window**).
  - [content_overlay.js](../chrome-extension/content_overlay.js) captures live YouTube/Meet/Teams/Netflix DOM & `<track>` captions plus highlighted text, sending `RATAVIA_RELAY_CAPTION` through [background.js](../chrome-extension/background.js) directly into the detached popup tab (`overlay.js`) even when the user switches browser tabs or keeps in-page overlay hidden (`__rataviaPopoutHeadlessOnly`).

---

## 6. Local Services & Endpoints

| Service | Default URL | Endpoint | Notes |
| :--- | :--- | :--- | :--- |
| **RatavIA Web Studio** | `http://127.0.0.1:8090` | `/index.html`, `/index.html?mode=pet`, `/mobile.html`, `/whitelabel_showcase.html`, `/manual.html` | Serves `.wasm`, `.glb`, `.vrm` on `0.0.0.0:8090`; `?mode=pet` powers transparent desktop overlay |
| **OS / Mobile & LAN Sync** | `http://127.0.0.1:8090` | `GET /api/info`, `POST /api/sync/post`, `GET /api/sync/poll?since=`, `POST /api/file/process`, `POST /api/transcript/append`, `POST /api/cam/frame` | Accepts `source: "mobile" \| "cli" \| "desktop" \| "os"`; `/api/file/process` auto-interprets text, images (OCR), & audio/video; `/api/transcript/append` logs speaker-tagged transcripts to `Documents\RatavIA\transcripts\` |
| **Local Whisper ASR + WASAPI** | `http://127.0.0.1:8000` | `GET /health`, `POST /v1/audio/transcriptions`, `/v1/wasapi/{devices,start,stop,poll}` | OpenAI-compatible offline `faster-whisper` + `pyaudiowpatch` native Windows WASAPI loopback |
| **Ollama LLM (Optional)** | `http://127.0.0.1:11434` | `/api/tags`, `/api/chat` | Streaming LLM responses with 15-viseme lip-sync & signing |

### CORS Allowlist & Future Partner Domains
Local servers (`:8090`, `:8000`) allow loopback (`127.0.0.1`, `localhost`, `::1`), private LAN subnets, `chrome-extension://`, `https://appassets.androidplatform.net`, and `https://acidcow.github.io` by default. To permit additional external domains (for partner integrations or future hosted apps), set:
```powershell
$env:RATAVIA_ALLOWED_ORIGINS = "https://your-partner-app.example.com,https://staging.example.com"
```
Use `*` only in isolated development networks. Use `RataviaSecurityVault` (`web/src/security_vault.js`) for PBKDF2-SHA256 + AES-256-GCM credential storage and `TamperEvidentAuditLog` for security event chaining.
