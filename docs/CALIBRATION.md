# Live Timing Calibration Guide

Because Navien boilers use an internal RC oscillator (rather than a crystal) and different OpenTherm shields use different optocouplers, your exact center point may sit a few microseconds away from the defaults (`560 / +25 / 218 / 400`).

Every timing parameter is exposed as a live number box in both **Home Assistant** and the ESP32's built-in **Web UI (`http://<esp32-ip>`)**. Changing any timing value automatically resets the diagnostic counters (`OpenTherm Timeouts`, `OpenTherm Protocol Errors`, and `OpenTherm Success Rate`) and saves the new value to ESP32 NVS — **no reflashing required**.

---

## Before You Start

1. Make sure your boiler's **front panel is ON** and **Boiler Flow Temp is below 60 °C** (see [NAVIEN_QUIRKS.md](NAVIEN_QUIRKS.md) — above 60 °C the Navien PCB itself drops ~20–30% of frames regardless of timing).
2. Open the ESP32 Web UI at `http://<esp32-ip>` so you can watch `OpenTherm Success Rate`, `OpenTherm Timeouts`, and `OpenTherm Protocol Errors` update every 5 seconds.
3. Start from the defaults:
   - `OpenTherm TX Half-Bit` = `560 µs`
   - `OpenTherm TX Pulse Bias` = `25 µs`
   - `OpenTherm RX Sample Tick` = `218 µs`
   - `OpenTherm Inter-Message Delay` = `400 ms`

---

## Step 1: Map Your TX Half-Bit Window

`TX Half-Bit` controls the master's transmitted bit period (`2 × TX Half-Bit`).

1. Step `OpenTherm TX Half-Bit` **down** in `10–20 µs` increments (`540`, `520`, `500`, `480`...) waiting ~15 seconds at each step until `OpenTherm Success Rate` drops sharply (e.g. falls below 95% or hits 0%). Note the **lower cliff**.
2. Step `OpenTherm TX Half-Bit` **up** from `560 µs` in `10–20 µs` increments (`580`, `600`, `620`, `640`...) until `OpenTherm Success Rate` drops sharply again. Note the **upper cliff**.
3. Set `OpenTherm TX Half-Bit` to the **exact midpoint**:
   ```text
   center = (lower_cliff + upper_cliff) / 2
   ```
   *(On our Navien LCB700: cliffs at `480 µs` and `640 µs` → center **`560 µs`**, giving ±80 µs of headroom.)*

---

## Step 2: Center TX Pulse Bias (Optocoupler Asymmetry)

`TX Pulse Bias` adds `+bias µs` to the active (GPIO LOW / bus HIGH) half-bit and subtracts `-bias µs` from the idle (GPIO HIGH / bus LOW) half-bit, keeping the total bit period constant while compensating for optocoupler turn-on/turn-off skew.

1. With `TX Half-Bit` centered, step `OpenTherm TX Pulse Bias` down (`+15`, `+10`, `+5`, `0`, `-5`...) until timeouts appear. Note the **lower edge**.
2. Step `OpenTherm TX Pulse Bias` up (`+30`, `+35`, `+40`, `+45`...) until timeouts appear. Note the **upper edge**.
3. Set `OpenTherm TX Pulse Bias` to the midpoint of the **0-timeout window**.
   *(On our DIYLESS shield + Navien LCB700: 0-timeout window `+10 µs` to `+40 µs` → center **`+25 µs`**.)*

---

## Step 3: Center RX Sample Tick (Boiler Reply Timing)

`RX Sample Tick` sets the GPTimer sampling period for decoding the boiler's reply frames (`5 ticks = 1 bit period`, so `218 µs × 5 = 1090 µs`).

- If `OpenTherm Protocol Errors` are incrementing (not timeouts), RX timing is off.
1. Step `OpenTherm RX Sample Tick` down (`210`, `200`, `195`, `190`...) until `OpenTherm Protocol Errors` appear. Note the **lower edge**.
2. Step `OpenTherm RX Sample Tick` up (`225`, `230`, `235`, `240`...) until protocol errors appear. Note the **upper edge**.
3. Set `OpenTherm RX Sample Tick` to the midpoint.
   *(On our Navien LCB700: edges at `195 µs` and `240 µs` → center **`218 µs`**.)*

---

## Step 4: Verify Inter-Message Delay

The OpenTherm spec allows `100 ms` to `1000 ms` between master requests.

- **`400 ms`** sits safely in the middle of the spec, keeps telemetry responsive, and avoids flooding slower boiler MCUs.
- If you see occasional back-to-back timeouts even with centered TX/RX timings, try `500 ms`.

---

## Step 5: Bake Your Final Values Into YAML (Optional)

Your tuned values are already saved to ESP32 NVS (`restore_value: true`) and restored automatically on every boot. Once you're happy with your numbers, update the four `initial_value:` lines in `esp-home-navien-opentherm-controller.yaml` so a future fresh flash starts dead-center automatically.
