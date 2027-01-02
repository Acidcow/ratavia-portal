# Build a DIY ESP32 Braille Display for RatavIA (Make Guide & HID Integration)

RatavIA supports tactile Braille output in **two complementary ways**:

1. **Zero-Driver Commercial / HID Braille Mode** *(Recommended for daily users)*: RatavIA's **Braille Clean ARIA (`HID/NVDA`)** mode cleans live speech/sign/caption text into a distraction-free `aria-live="polite"` stream tailored for **NVDA**, **JAWS**, **Windows Narrator**, **VoiceOver**, and affordable USB/Bluetooth HID Braille displays (**Orbit Reader 20/40**, **BrailleMe**, **Focus**, **Mantis**).
2. **Direct USB Web Serial DIY Mode** *(Makers & Prototypes)*: Connect an **ESP32 / Arduino** directly over USB inside **🧩 Plugins & SDK → 🔌 DIY Serial** (`115200` baud) to drive miniature 6-dot tactile cells from RatavIA with **zero OS drivers**.

---

## Architecture Overview

```mermaid
flowchart LR
    Audio["Speech / Sound Out / CV Sign Cam"] --> Studio["RatavIA Studio + vision-assist"]
    Studio -->|"Clean Text (No Emojis/Timestamps)"| ARIA["#rtv-vision-aria-live (aria-live='polite')"]
    ARIA -->|"HID Braille Standard"| Commercial["NVDA / JAWS / Narrator -> Orbit Reader / BrailleMe"]
    Studio -->|"Grade-1 6-Dot Bitmasks (RTVB:)"| WebSerial["Chrome Web Serial API (115200 baud)"]
    WebSerial --> ESP32["ESP32 + 74HC595 + MOSFET Array"]
    ESP32 --> Cells["Miniature Tactile Pins / Solenoids"]
```

---

## Option 1 — Using Commercial / HID Braille Displays Today

1. Plug in your **Orbit Reader 20/40**, **BrailleMe**, or any **USB HID Braille** device (or pair over Bluetooth) and launch **NVDA**, **JAWS**, or **Windows Narrator**.
2. Open RatavIA Studio (`http://127.0.0.1:8090/`) and open **🧩 Plugins & SDK**.
3. Enable **Vision-Impaired Narration, Braille & Audio Guide**, ensure **⠿ Braille Clean ARIA** is checked, and enable **🔇 Braille / Screen-Reader Only** so RatavIA silences duplicate browser speech and keeps Tab-focus events from overwriting live captions on your Braille pins.
4. Any spoken phrase, Whisper `Sound Out`, Windows WASAPI loopback audio, CV webcam sign, or Mobile LAN caption updates `#rtv-vision-aria-live` cleanly AND appends to the keyboard-focusable plain-text **Review History** (`#sBrailleReviewLog`, `tabindex="0"`) so you can browse/pan backward without `aria-live` flash timeouts!
*(Chrome Extension users also receive clean emoji-stripped captions via `#ovBrailleAriaLive` inside `chrome-extension/overlay.html`.)*

---

## Option 2 — DIY ESP32 Braille Display Hardware Build (~$15–$40 Prototype)

### Bill of Materials (Scalable 1-to-20 Cell Bench Prototype)

| Component | Qty | Notes |
| :--- | :--- | :--- |
| **ESP32 DevKit v1** (or Arduino Uno/Nano) | 1 | USB-UART bridge handles `115200` baud Web Serial cleanly |
| **74HC595 Shift Registers** | 1 per Braille cell | Maps `Q0..Q5` directly to Braille Dots `1..6` |
| **ULN2803A Darlington Array** (or 6x 2N7000 MOSFETs + flyback diodes) | 1 per cell | Drives actuator current cleanly from 5V external supply |
| **Actuators (6 per cell)**: Micro push solenoids, micro linear servos, or 6x LEDs for bench testing | 6 per cell | Standard commercial Braille dot pitch is `2.5 mm` (`~2.34 mm` horizontal, `2.54 mm` vertical); LED/bench matrices work first for firmware validation |
| **5V / 2A External Power Supply** | 1 | Never power multiple solenoid coils directly from ESP32 `3.3V` |

### Pin Wiring (ESP32 → Daisy-Chained 74HC595)

* `GPIO 23` → `74HC595 Pin 14 (DS / Data)`
* `GPIO 18` → `74HC595 Pin 11 (SH_CP / Clock)` *(tie across all chips)*
* `GPIO 5`  → `74HC595 Pin 12 (ST_CP / Latch)` *(tie across all chips)*
* `GPIO 32` → Optional tactile pushbutton to `GND` *(Hardware Pan Prev `PAN:-1`)*
* `GPIO 33` → Optional tactile pushbutton to `GND` *(Hardware Pan Next `PAN:+1`)*
* `Chip[n] Pin 9 (Q7')` → `Chip[n+1] Pin 14 (DS)` *(daisy-chain left-to-right)*
* `Chip Q0..Q5` → `Dots 1..6` via **ULN2803A / MOSFET coil drivers**

### Dot Bitmask Standard (`U+2800 + mask`)

RatavIA uses the **ISO / Unicode Braille 6-dot bitmask convention**:

| Bit | Hex | Dot Position |
| :--- | :--- | :--- |
| Bit 0 | `0x01` | Dot 1 (Top-Left) |
| Bit 1 | `0x02` | Dot 2 (Middle-Left) |
| Bit 2 | `0x04` | Dot 3 (Bottom-Left) |
| Bit 3 | `0x08` | Dot 4 (Top-Right) |
| Bit 4 | `0x10` | Dot 5 (Middle-Right) |
| Bit 5 | `0x20` | Dot 6 (Bottom-Right) |

### Wire Protocol (`115200 baud, LF terminated`)

Every time text updates or pans (`◀` / `▶`), RatavIA transmits one ASCII line:

```text
RTVB:<cellWidth>:<hexMasks>|<cleanAsciiPreview>\n
```

Example for `"Hi"` (`⠠⠓⠊` padded/sliced):
```text
RTVB:20:20130a|Hi
```

### Flashing & Connecting

1. Open [ratavia_braille_esp32.ino](../hardware/esp32_braille_display/ratavia_braille_esp32.ino) in **Arduino IDE** (`Board: ESP32 Dev Module`), wire pins `23 / 18 / 5` (or test bare ESP32 over Serial first), and click **Upload**.
2. Close Arduino Serial Monitor (so the COM port isn't locked).
3. In **Google Chrome** or **Microsoft Edge**, open **RatavIA Studio** (`http://127.0.0.1:8090/`) → **🧩 Plugins & SDK**.
4. Click **🔌 DIY Serial**, pick your ESP32 USB COM port, and confirm (`RTVB:` packets begin streaming live!).
5. Optional wireless upgrade: Combine the `ESP32` packet parser with [`ESP32-BLE-BrailleHID`](https://github.com/jwlilly/ESP32-BLE-BrailleHID) so Apple VoiceOver and Android TalkBack detect your DIY build natively over Bluetooth without USB cables.
