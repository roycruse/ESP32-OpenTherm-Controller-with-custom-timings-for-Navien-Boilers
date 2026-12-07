# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0/).

## [1.0.0] - 2026-12-07

### Added
- **Self-Contained Hardware RMT TX Driver (`components/opentherm/`):**
  - Uses ESP32's 80 MHz crystal-clocked **RMT TX peripheral** (`1 µs` resolution, `< 0.1 µs` jitter) to generate Manchester-encoded OpenTherm frames completely in hardware — eliminating CPU and Wi-Fi ISR bit-banging jitter.
  - Runtime-tunable **TX Half-Bit** (`450–650 µs`), **TX Pulse Bias** (`-50` to `+50 µs`), **RX Sample Tick** (`180–240 µs`), and **Inter-Message Delay** (`100–700 ms`) exposed as NVS-backed Home Assistant / Web UI number entities (no reflashing required during calibration).
  - Real-time link health telemetry: **OpenTherm Success Rate (%)** (rolling 20-frame window), **OpenTherm Timeouts**, and **OpenTherm Protocol Errors**.
  - IRAM-safe GPTimer and RMT interrupts (`CONFIG_GPTIMER_ISR_IRAM_SAFE`, `CONFIG_RMT_ISR_IRAM_SAFE`) under ESP-IDF with `wifi: power_save_mode: none`.
- **Navien LCB700 Dead-Center Calibration Defaults:**
  - `TX Half-Bit = 560 µs`, `TX Pulse Bias = +25 µs`, `RX Sample Tick = 218 µs`, `Inter-Message Delay = 400 ms` — achieving **100.0% ACK success / 0 timeouts / 0 protocol errors** below 60 °C flow temperature.
- **Complete Documentation & Templates:**
  - Comprehensive `README.md` with architecture diagram, measured Navien timing windows, hardware wiring, Git `external_components` and local install guides, and live tuning workflow.
  - `docs/CALIBRATION.md`: Step-by-step cliff-mapping calibration methodology for any Navien boiler and OpenTherm shield.
  - `docs/NAVIEN_QUIRKS.md`: Field-verified Navien LCB700 OpenTherm quirks (`t_ret = -40 °C`, `rel_mod_level = 0%`, `>= 60 °C` boiler ACK drop, front-panel soft-standby behavior, and `Main F/W V9.0`).
  - `secrets.example.yaml`, `CONTRIBUTING.md`, GPL-3.0 `LICENSE`, and GitHub issue templates.

### Security
- Replaced hardcoded ESPHome API encryption key and fallback hotspot password in `esp-home-navien-opentherm-controller.yaml` with `!secret` references.
