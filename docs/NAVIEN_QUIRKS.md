# Navien Boiler OpenTherm Quirks (Field-Verified)

These behaviors were measured directly on a **Navien LCB700-21LC** (21 kW oil condensing combi, PCB `OBC800C-EU`, `Main F/W V9.0`, `Panel F/W V2.0`) and are important to know when configuring Home Assistant dashboards, automations, and alerts.

---

## 1. Return Water Temperature (`t_ret`, ID 28) Always Reports `-40.00 °C`

- The Navien LCB700 does not fit a return-pipe thermistor on the OpenTherm interface and returns `-40.00 °C` continuously.
- `t_ret` is intentionally omitted from `esp-home-navien-opentherm-controller.yaml`. If you need return temperature or Delta-T monitoring, clip an external DS18B20 / clamp-on pipe thermometer onto the return pipe.

---

## 2. Relative Modulation Level (`rel_mod_level`, ID 17) Always Reports `0.00 %`

- Although ID 17 is acknowledged, the LCB700 reports `0.00 %` even while actively firing (the blue-flame oil burner is 2-stage rather than continuously modulating).
- For Home Assistant dashboards, chart `Central Heating Flow Setpoint` (`number.*_central_heating_flow_setpoint`) alongside `Boiler Flow Temp` and `Boiler Flame On` instead.

---

## 3. DHW Flow Rate (`dhw_flow_rate`, ID 19) IS Supported

- Unlike `t_ret` and `rel_mod_level`, `dhw_flow_rate` works and reports live flow rate (L/min) whenever a hot tap is opened. Keep it enabled.

---

## 4. Front-Panel Soft-Standby Looks "Healthy" on OpenTherm

- Pressing the physical power button on the Navien front panel blanks the display and **completely inhibits all CH and DHW firing**.
- However, the main PCB stays powered (~4 W standby draw) and **OpenTherm continues responding normally** (`100%` ACK, live temperatures, water pressure, `0` faults).
- **Troubleshooting tip:** If neither CH nor DHW fires despite healthy OpenTherm telemetry and `ch_enable: ON`, check whether someone accidentally tapped the boiler's front-panel power button!

---

## 5. `>= 60.0 °C` Flow Temp ACK Rate Drop (Normal Boiler Behavior)

- When the boiler front panel is ON and `Boiler Flow Temp` rises above **`60.0 °C`**, the Navien LCB700 controller itself drops OpenTherm ACK rate from **`96–100%`** down to **`70–80%`** (and **`52–68%`** around `80 °C`), even while the burner is idle.
- Controlled testing confirmed this is purely internal Navien firmware load/timing behavior — **not** Wi-Fi interference, ESP32 jitter, PSU noise, or burner EMI.
- At `400 ms` polling (~2.5 frames/sec), a 70% ACK rate still delivers ~1.75 valid updates per second with zero impact on heating or hot water performance.

---

## 6. Overnight DHW Preheat Bug (Firmware Note)

- Older Navien LCB700 mainboard firmware could periodically fire overnight preheat cycles even when OpenTherm `dhw_enable` was `OFF`.
- Updating to Navien's **`Main F/W V9.0`** (with `Panel F/W V2.0`) fixes overnight preheat when `dhw_enable` is turned off via OpenTherm.

---

## 7. Home Assistant `multizone_thermostat` Integration Note

- If you use the `multizone_thermostat` custom integration, **explicitly map `opentherm_fault_sensor`** to `binary_sensor.esp32_opentherm_thermostat_boiler_fault`.
- If left blank, auto-discovery matches any ESP32 entity containing `"error"` — causing `sensor.esp32_opentherm_thermostat_opentherm_protocol_errors` to trigger false-positive *Critical Plant Anomaly* alerts.

---

## 8. Never Enable `sync_mode: true`

- Stock ESPHome OpenTherm documentation mentions `sync_mode: true` as a workaround for Dallas sensors. On Navien boilers, blocking synchronous mode ruins frame timing and causes severe packet loss. Always keep `sync_mode: false` (async mode with Hardware RMT TX).
