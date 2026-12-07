# ESP32 OpenTherm Controller for Navien Boilers (Hardware RMT TX)

[![Release](https://img.shields.io/github/v/release/roycruse/ESP32-OpenTherm-Controller-with-custom-timings-for-Navien-Boilers?style=flat-square)](https://github.com/roycruse/ESP32-OpenTherm-Controller-with-custom-timings-for-Navien-Boilers/releases)
[![ESPHome](https://img.shields.io/badge/ESPHome-ESP--IDF%20%7C%20ESP32-blue?style=flat-square&logo=esphome&logoColor=white)](https://esphome.io/)
[![Home Assistant](https://img.shields.io/badge/Home%20Assistant-100%25%20Local-18BCF2?style=flat-square&logo=home-assistant&logoColor=white)](https://www.home-assistant.io/)
[![License: GPL v3](https://img.shields.io/badge/License-GPLv3-green.svg?style=flat-square)](LICENSE)

A drop-in, self-contained **ESPHome external component (`components/opentherm/`) and configuration** built specifically to eliminate OpenTherm timeouts and protocol errors on **Navien boilers** (verified on **Navien LCB700-21LC**, PCB `OBC800C-EU`).

By moving OpenTherm Manchester encoding from CPU/timer bit-banging to the **ESP32's 80 MHz crystal-clocked Hardware RMT TX peripheral** and exposing **1 µs runtime timing controls**, this firmware turns a flaky ~58% stock OpenTherm link into a rock-solid **100.0% ACK / 0 timeout / 0 protocol error** local boiler controller for Home Assistant.

---

## Why Stock OpenTherm Fails on Navien Boilers

The OpenTherm specification defines a nominal bit period of **1000 µs** (`500 µs` half-bit). On Navien boilers, the boiler controller's internal RC oscillator runs roughly **12% slow (~1120 µs per bit)**:

1. **Standard `500 µs` TX sits right on Navien's lower rejection cliff (`480 µs`):** Even tiny CPU or Wi-Fi interrupt jitter pushes frames outside the boiler's acceptance window, causing **~40–45% silent TX timeouts**.
2. **Shield optocoupler asymmetry:** OpenTherm master shields use optocouplers with unequal turn-on vs. turn-off propagation delays, skewing duty cycle and shrinking timing margin further.
3. **RX clock mismatch:** Standard `200 µs` RX sampling sits near the lower edge of Navien's ~1120 µs reply bits.

### How This Firmware Fixes It

```mermaid
flowchart LR
    HA["🏠 Home Assistant / Local Web UI<br/>Live 1 µs Sliders (NVS)<br/>Success Rate • Timeouts • Errors"]
    ESP["⚡ ESP32 (ESP-IDF + IRAM-Safe ISRs)<br/>wifi: power_save_mode: none"]
    RMT["🎯 Hardware RMT TX (80 MHz Crystal)<br/>1 µs Resolution • <0.1 µs Jitter<br/>TX Half-Bit + Pulse Bias"]
    GPT["⏱️ GPTimer RX Sampler<br/>Tunable RX Sample Tick"]
    Shield["🔌 OpenTherm Master Shield<br/>(Opto-Isolated 2-Wire Bus)"]
    Navien["🔥 Navien Boiler<br/>(~1120 µs/bit RC Clock)"]

    HA <-->|"Native API / HTTP :80"| ESP
    ESP --> RMT -->|"GPIO22 (OUT)"| Shield
    Shield -->|"GPIO21 (IN)"| GPT --> ESP
    Shield <-->|"2-Wire OpenTherm (Non-Polarized)"| Navien
```

- **Hardware RMT TX (`esp_driver_rmt`):** Generates all 34 Manchester bits (start + 32 data + stop) in silicon with `< 0.1 µs` jitter — completely immune to Wi-Fi, web server, or API CPU activity.
- **IRAM-Safe Interrupts:** `CONFIG_GPTIMER_ISR_IRAM_SAFE`, `CONFIG_GPTIMER_CTRL_FUNC_IN_IRAM`, and `CONFIG_RMT_ISR_IRAM_SAFE` keep RX sampling deterministic even during flash cache operations.
- **Zero-Reflash Live Calibration:** Tune `TX Half-Bit`, `TX Pulse Bias`, `RX Sample Tick`, and `Inter-Message Delay` live from Home Assistant or the built-in local Web UI (`http://<esp32-ip>`). Values persist automatically in ESP32 NVS.

---

## Verified Navien LCB700 Calibration (Dead-Center Defaults)

Measured directly on a **Navien LCB700-21LC (`OBC800C-EU`)** with a DIYLESS Master OpenTherm Shield:

| Parameter | Measured Acceptance Window | Dead-Center Default | Margin | Purpose |
| --- | --- | --- | --- | --- |
| **TX Half-Bit** | `480 µs` (0% cliff) – `640 µs` (0% cliff) | **`560 µs`** | ±80 µs | Matches Navien's ~1120 µs/bit slow internal clock |
| **TX Pulse Bias** | `+10 µs` – `+40 µs` (0-timeout window) | **`+25 µs`** | ±15 µs | Cancels shield optocoupler ON/OFF asymmetry |
| **RX Sample Tick** | `195 µs` – `240 µs` | **`218 µs`** | ±22 µs | Centers RX sampling on Navien's ~1120 µs replies |
| **Inter-Message Delay** | `100 ms` – `700 ms` | **`400 ms`** | Mid-spec | Comfortable gap between poll frames |

**Result:** **100.0% ACK success rate, 0 timeouts, 0 protocol errors** (below 60 °C flow temp; see [docs/NAVIEN_QUIRKS.md](docs/NAVIEN_QUIRKS.md) for Navien's built-in `>= 60 °C` controller behavior).

> **CRITICAL:** **NEVER set `sync_mode: true`** under `opentherm:`. Blocking synchronous mode degrades timing on Navien boilers — always keep async mode (`sync_mode: false`).

---

## Hardware & Wiring

- **Microcontroller:** ESP32 (tested on `wemos_d1_mini32` — any ESP32 with RMT TX works under `esp-idf`).
- **OpenTherm Interface:** Master OpenTherm Shield (e.g. DIYLESS ESP32/Wemos OpenTherm Shield or equivalent opto-isolated shield).
- **Default Pins** (edit under `opentherm:` if your shield uses different GPIOs):

| Signal | ESP32 GPIO | Direction | Notes |
| --- | --- | --- | --- |
| `in_pin` | `GPIO21` | Boiler → ESP32 (RX) | OpenTherm reply signal from shield |
| `out_pin` | `GPIO22` | ESP32 → Boiler (TX) | Driven by Hardware RMT TX peripheral |
| OpenTherm Bus (`OT1` / `OT2`) | — | 2-Wire Boiler Bus | Polarity-insensitive; connect to Navien OpenTherm terminals |

---

## Quick Start

### Option A: Use Directly via ESPHome `external_components` (Easiest)

You don't need to copy the C++ component manually — ESPHome can pull `components/opentherm/` straight from this GitHub repository:

1. Copy [`esp-home-navien-opentherm-controller.yaml`](esp-home-navien-opentherm-controller.yaml) into your ESPHome config folder.
2. Replace the `external_components:` block with:
   ```yaml
   external_components:
     - source:
         type: git
         url: https://github.com/roycruse/ESP32-OpenTherm-Controller-with-custom-timings-for-Navien-Boilers
         ref: main
       path: components
       components: [opentherm]
   ```
3. Copy [`secrets.example.yaml`](secrets.example.yaml) to `secrets.yaml` and fill in your Wi-Fi credentials, a fresh 32-byte Noise API key, OTA password, and fallback AP password.
4. Adjust `board:` and `in_pin` / `out_pin` if your hardware differs from `wemos_d1_mini32` + `GPIO21`/`GPIO22`.
5. Compile and flash via ESPHome CLI or ESPHome Device Builder.

### Option B: Local Self-Contained Checkout (Offline / Backup-Friendly)

```bash
git clone https://github.com/roycruse/ESP32-OpenTherm-Controller-with-custom-timings-for-Navien-Boilers.git
cd ESP32-OpenTherm-Controller-with-custom-timings-for-Navien-Boilers
cp secrets.example.yaml secrets.yaml
# Edit secrets.yaml with your Wi-Fi and keys, then compile & upload:
esphome run esp-home-navien-opentherm-controller.yaml
```

Keeping `components/opentherm/` locally alongside your YAML means your Home Assistant backups stay 100% self-contained with zero external GitHub dependency.

---

## Built-In Safety & Diagnostics

- **Fail-Off Central Heating:** `Central Heating Enabled` uses `restore_mode: ALWAYS_OFF` so a power cut or reboot never leaves the boiler stuck firing without Home Assistant control.
- **Standalone Local Web UI (`http://<esp32-ip>`):** Served directly from ESP32 flash (`web_server: local: true`, `api: reboot_timeout: 0s`), allowing manual heating/DHW control and live timing adjustments even if Home Assistant or your internet is offline.
- **Wi-Fi Self-Healing:** `wifi: power_save_mode: none` eliminates modem-sleep timing jitter, while `reboot_timeout: 5min` automatically recovers dropped Wi-Fi sessions.
- **Live Link Telemetry:** Exposes `OpenTherm Success Rate (%)`, `OpenTherm Timeouts`, and `OpenTherm Protocol Errors` every 5 seconds.

---

## Fine-Tuning for Your Specific Boiler & Shield

Every Navien boiler's RC oscillator and every shield's optocoupler tolerances vary slightly. If your `OpenTherm Success Rate` isn't already sitting at **100%** with the default values (`560 / +25 / 218 / 400`), follow the 5-minute cliff-mapping walkthrough in **[docs/CALIBRATION.md](docs/CALIBRATION.md)** — no reflashing required!

---

## Important Navien Boiler Quirks

Before building Home Assistant dashboards or alerts around your Navien boiler, read **[docs/NAVIEN_QUIRKS.md](docs/NAVIEN_QUIRKS.md)**. Highlights:
- **`t_ret` (ID 28):** Always returns `-40.00 °C` on Navien LCB700 (no return thermistor fitted) — intentionally omitted from this YAML.
- **`rel_mod_level` (ID 17):** Reports `0.00 %` even while firing on Navien LCB700 (unsupported).
- **`dhw_flow_rate` (ID 19):** Supported and reports accurately when hot taps run.
- **Front-Panel Soft-Standby:** Turning off the boiler's front display inhibits all CH/DHW firing, **but OpenTherm stays alive at 100% ACK with 0 faults**.
- **`>= 60 °C` Flow Temp ACK Drop:** Above `60.0 °C` flow temp (front panel ON), the Navien controller itself reduces OpenTherm ACK rate to ~70–80% (~52–68% at 80 °C) — harmless at 400 ms polling and not an ESP32/Wi-Fi fault.
- **`multizone_thermostat` Users:** Explicitly bind `opentherm_fault_sensor` to `binary_sensor.*_boiler_fault` so auto-discovery doesn't mistakenly match `sensor.*_opentherm_protocol_errors`.

---

## Credits & License

- Built on ESPHome's [`opentherm`](https://esphome.io/components/opentherm/) component (originally authored by `@olegtarasov`) and [`jpraus/arduino-opentherm`](https://github.com/jpraus/arduino-opentherm), modified with ESP32 Hardware RMT TX Manchester transmission, runtime timing setters, and link health diagnostics.
- Licensed under the **GNU General Public License v3.0** — see [LICENSE](LICENSE).
