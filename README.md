# 🔥 Vaillant Genia Air Pack for Home Assistant

> **Pre-baked sensors, alerts and eBUS configuration to monitor a Vaillant Genia Air heat pump from Home Assistant — with instantaneous COP, ΔT, compressor state and fault detection out of the box.**

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![CSV License: LGPL-3.0+](https://img.shields.io/badge/CSV%20License-LGPL--3.0+-blue.svg)](share/vaillant/LICENSE)
[![Status: experimental](https://img.shields.io/badge/status-experimental-orange.svg)](#%EF%B8%8F-experimental--use-with-caution)

---

## ⚠️ Experimental — use with caution

This pack has been **tested on a single installation** (Genia Air HMU00 SW=0901 HW=5103 with CTLS2 SW=0509 HW=1304). Other firmware revisions, different controllers, or other heat-pump models may need adjustments — particularly to the eBUS CSV definitions. **Do not deploy on a production system without inspecting the files first**, and please open an issue if something doesn't parse on your unit.

---

## What this pack gives you

Drop two files into Home Assistant and you get:

- **`sensor.heat_pump_cop_instantaneous`** — the real-time Coefficient of Performance of your Genia Air, computed as `(thermal_output + electrical_input) / electrical_input`. Goes `unavailable` when the compressor is off, so it doesn't pollute history with garbage.
- **`sensor.heat_pump_heating_delta_t`** — flow minus return temperature, the single best indicator of hydraulic health.
- **`sensor.heat_pump_compressor_state`** — the cryptic `state` enum turned into readable text: *Standby (ready)*, *Heating (45%)*, *Cooling (60%)*, *Heating DHW*, *⚠️ ERROR*.
- **`sensor.heat_pump_power_input` / `sensor.heat_pump_power_output`** — unit-correct kW aliases for the eBUS power registers, ready to feed HA Energy dashboards or ML feature pipelines.
- **Four `binary_sensor` alerts** (`device_class: problem`): low water flow, ΔT anomaly, scheduled maintenance due, active error.

Optionally, in [`extras/`](extras/):

- **Spanish 2.0TD ToU tariff template** with national-holiday calendar and a manual override switch for regional holidays — produces a current-period sensor and buy/sell €/kWh that you can wire into automations or the AI Energy Optimizer.

---

## 🤝 Built on the shoulders of giants

This pack is essentially a thin wrapper around the work of two people. **None of this would exist without them**, and you should support their projects directly:

### john30 — author of `ebusd`

The entire eBUS-on-Linux ecosystem is the multi-year, mostly-solo work of [**John Baier (@john30)**](https://github.com/john30). The eBUS daemon (`ebusd`), the message-format infrastructure, and the [community-curated CSV definitions](https://github.com/john30/ebusd-configuration) we ship in [`share/vaillant/`](share/vaillant/) are all his. If you find this pack useful, **the upstream project is the right place to send a thank-you, a bug fix or a sponsorship**:

- 🌐 [`github.com/john30/ebusd`](https://github.com/john30/ebusd)
- 📚 [`github.com/john30/ebusd-configuration`](https://github.com/john30/ebusd-configuration)

The CSV files we ship are LGPL-3.0+ derivative work of the upstream project. We track the relevant commits and note the source PRs (see [`share/vaillant/NOTICE.md`](share/vaillant/NOTICE.md)).

### LukasGrebe — Home Assistant add-on, hardware and community support

[**Lukas Grebe (@LukasGrebe)**](https://github.com/LukasGrebe) packages `ebusd` as a clean, easy-to-install Home Assistant add-on, maintains a Vaillant-focused fork of the configuration, and runs an active community around the eBUS hardware. **He is the person who made eBUS+HA accessible to non-developers**, and we strongly encourage you to:

- 🛒 **Get your eBUS hardware adapter from Lukas** — visit [`lukas.grebe.me`](http://lukas.grebe.me/ref=github) for the eBUS interface he sells and supports. Building your own is possible but cheap-and-cheerful USB adapters are notorious for mid-write corruption that produces exactly the parsing errors this pack tries to avoid.
- ☕ **Tip him directly via [PayPal](https://www.paypal.com/paypalme/lukasgrebe)** — he doesn't charge for the add-on itself, but the time he spends supporting beginners is real.
- ⭐ **Star [his Home Assistant add-on repo](https://github.com/LukasGrebe/ha-addons)** — it's the only sane way to get `ebusd` running on Home Assistant OS today.

This pack assumes you have his add-on installed and configured before you start.

---

## 🤖 Designed to pair with AI Energy Optimizer

This pack is independently useful — the sensors and alerts work on their own. **But its real intent** is to feed the [AI Energy Optimizer](https://github.com/hirofairlane/ha-energy-optimizer) add-on with high-quality, low-latency heat-pump telemetry. The Optimizer can then use the instantaneous COP and outdoor temperature to make smarter decisions about *when* to heat — particularly during winter, when blindly heating at the cheapest valley-tariff hours can actually cost more per useful kWh than heating at midday with a higher COP. **The two repositories are siblings; install whichever you need, both will play nicely together.**

---

## 📦 What's in this repo

```
genia-air-pack/
├── packages/
│   └── heat_pump_genia_air.yaml        # Sensors + binary_sensors (Home Assistant package)
├── share/
│   └── vaillant/                       # ebusd CSV definitions (LGPL-3.0+, see NOTICE.md)
│       ├── 08.hmu.csv                  # Heat Management Unit (the heat pump's own ECU)
│       ├── 15.ctls2.csv                # Sigma 2 controller (parameters + schedules)
│       ├── 76.vwz.csv                  # VWZ (compressor module diagnostics)
│       ├── broadcast.csv               # Broadcast messages on the bus (time, errors, DHW state)
│       └── NOTICE.md                   # Upstream provenance and licensing
├── extras/
│   └── tariff-spain-2-0-td.yaml        # Optional: Spanish 2.0TD ToU tariff (any retailer)
├── docs/
│   ├── INSTALL.md                      # Step-by-step installation guide
│   ├── CONFIGURATION.md                # How to rename, translate, override
│   ├── TROUBLESHOOTING.md              # Common parsing errors and what they mean
│   └── README.es.md                    # (placeholder) Spanish translation
├── LICENSE                             # MIT for code, separate LICENSE inside share/ for CSVs
├── NOTICE.md                           # Full attribution and provenance
└── CHANGELOG.md
```

---

## 🚀 Quick start

If you already have the Vaillant + LukasGrebe ebusd stack running and the topics under `ebusd/hmu/...` and `ebusd/ctls2/...` are flowing:

1. Copy [`packages/heat_pump_genia_air.yaml`](packages/heat_pump_genia_air.yaml) to `<config>/packages/` (create the dir if needed).
2. Make sure `configuration.yaml` enables the packages dir:
   ```yaml
   homeassistant:
     packages: !include_dir_named packages
   ```
3. **Restart Home Assistant** (or *Check configuration* → *Reload YAML configuration* if all your packages reload cleanly).
4. Confirm: `sensor.heat_pump_cop_instantaneous` should be visible. It will be `unavailable` until the compressor next runs — that's expected.

**Don't have the stack yet?** See [`docs/INSTALL.md`](docs/INSTALL.md) for the full guide starting from buying the hardware.

---

## 🌍 Translations / multi-language

All entity `unique_id`s are deliberately in English so history stays portable across languages. The visible **friendly names** can be overridden per-language via Home Assistant's `customize.yaml` mechanism — see [`docs/CONFIGURATION.md`](docs/CONFIGURATION.md) for an example.

Contributions of translated README files are welcome — drop them in `docs/README.<lang>.md` and open a PR. We currently have placeholders for:

- 🇪🇸 [Spanish](docs/README.es.md)
- 🇩🇪 (TBD — would be a natural fit given Vaillant's home market)

---

## ❓ FAQ

**Why a separate repo and not a fork of LukasGrebe's add-on?**
Because the add-on is excellent and we don't need to change anything about it. This pack adds *application-level* sensors that consume what the add-on already publishes. Forking would duplicate Lukas's maintenance burden for no good reason.

**Why are the CSV files LGPL-3.0+ when the rest is MIT?**
Because the CSVs are derivative work of [`john30/ebusd-configuration`](https://github.com/john30/ebusd-configuration), which is LGPL-3.0+. Keeping them in a separate directory with their own license is the cleanest way to honour both upstreams. See [`share/vaillant/NOTICE.md`](share/vaillant/NOTICE.md).

**Will this work with my Vaillant `<model X>`?**
Possibly. The pack is tested only on a Genia Air with the firmware listed above. Heat pumps in the *aroTHERM* / *aroTHERM split* family use very similar eBUS schemas and there's a reasonable chance things will Just Work. Domestic Vaillant gas boilers (e.g. ecoTEC) use *different* registers — this pack won't help you there, but the upstream `ebusd-configuration` does.

**The CSVs throw parsing errors on my unit, what do I do?**
Open an issue with the exact line from `ebusd` logs. We can usually fix the field definition or point you at a more compatible upstream CSV. Don't worry — `ebusd` is robust to per-register parsing errors and won't fall over.

**Does this control the heat pump, or just observe?**
Just observes (sensors + alerts). Active control of setpoint / mode lives one layer up — in the [AI Energy Optimizer](https://github.com/hirofairlane/ha-energy-optimizer) or in your own automations. This pack is the *eyes*, not the *hands*.

---

## License

- **Code (YAML packages, docs, extras)**: [MIT](LICENSE).
- **eBUS CSV files in `share/vaillant/`**: [LGPL-3.0-or-later](share/vaillant/LICENSE) (derivative of [`john30/ebusd-configuration`](https://github.com/john30/ebusd-configuration)).

See [`NOTICE.md`](NOTICE.md) for full attribution.
