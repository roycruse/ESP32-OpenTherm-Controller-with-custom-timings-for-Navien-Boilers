# Contributing

Contributions, timing measurements from other Navien boiler models, and bug reports are very welcome!

## Reporting Timing Measurements for Other Navien Models

If you run this firmware on another Navien model (e.g. NCB, NCB-CE, LCB700 variants, or different PCB revisions), please consider opening an issue or pull request sharing:
- Boiler model & PCB / firmware version
- OpenTherm shield hardware (e.g. DIYLESS Master OpenTherm Shield, OTGW adapter, custom)
- Your measured cliff edges and dead-center values (`TX Half-Bit`, `TX Pulse Bias`, `RX Sample Tick`, `Inter-Message Delay`)

## Pull Requests

1. Fork the repository and create a branch from `main`.
2. Never commit `secrets.yaml`, Wi-Fi credentials, API keys, or personal hostnames/IPs.
3. Test-compile your changes with ESPHome (`esp-idf` framework) before opening a PR.
