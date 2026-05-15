# Changelog

All notable changes to this project are documented here. Format loosely
follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the
project uses [SemVer](https://semver.org/).

## [0.1.0] — 2026-05-15

### Added — first public release

- **`packages/heat_pump_genia_air.yaml`** — Home Assistant package
  defining nine entities derived from the raw eBUS registers published
  by `ebusd`:
  - 5 `sensor.*`: heating ΔT, instantaneous COP, compressor state (human
    readable), electrical input (kW), thermal output (kW).
  - 4 `binary_sensor.*` with `device_class: problem`: low water flow,
    ΔT anomaly, scheduled maintenance due, active error.
  All entity `unique_id`s in English to keep history portable across
  language overrides.
- **`share/vaillant/*.csv`** — frozen snapshot of working `ebusd`
  definitions for Vaillant Genia Air (HMU00 SW=0901 HW=5103), Sigma 2
  controller (CTLS2 SW=0509 HW=1304), VWZ module and broadcast bus.
  Derivative of `john30/ebusd-configuration` (LGPL-3.0-or-later); see
  `share/vaillant/NOTICE.md` for provenance and PR references.
- **`extras/tariff-spain-2-0-td.yaml`** — optional template for the
  Spanish 2.0TD ToU electricity tariff, with national-holiday calendar
  and a manual `input_boolean.force_holiday_today` override for
  autonomous-community holidays. Prices are placeholders that the user
  must replace with their retailer's actual values.
- **`docs/INSTALL.md`** — clean-install guide starting from hardware
  selection through to package activation.
- **`docs/CONFIGURATION.md`** — friendly-name translation via
  `customize.yaml`, threshold tuning, non-default topic / circuit names.
- **`docs/TROUBLESHOOTING.md`** — concrete responses to the parsing
  errors most likely to show up in `ebusd` logs.
- **`docs/README.es.md`** — Spanish README (community translation).
- `README.md`, `NOTICE.md`, `LICENSE` (MIT for code, LGPL-3.0+ for CSVs
  in `share/vaillant/`).

### Known limitations

- Tested on a **single installation**. Other firmware revisions /
  controller models may need CSV adjustments. The package is conservative
  about marking entities `unavailable` when input data is missing, so
  failures should be visible rather than silently wrong, but please file
  issues so we can broaden compatibility.
- DHW (domestic hot water) is **not** monitored — many Genia Air
  installations use a separate appliance for DHW, controlled by smart
  plugs. The package focuses on heating/cooling only.
- The `compressor_state` enum translation covers the codes seen on the
  test unit (`0`, `1`, `9`, `11`, `17`, `129`). Unknown codes fall back
  to `State <n>` so the entity stays functional.
