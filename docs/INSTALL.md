# Installation Guide

This document walks you through a clean install from scratch. If you already have `ebusd` flowing data into Home Assistant, jump to [step 3](#3-install-this-pack).

---

## 1. Hardware

You need an **eBUS-to-network or eBUS-to-USB adapter** wired to the eBUS connector on your Vaillant indoor / outdoor unit. **We strongly recommend getting the adapter from Lukas Grebe** ([`lukas.grebe.me`](http://lukas.grebe.me/ref=github)) — his hardware is purpose-built, supported, and avoids the silent corruption issues common to generic USB-eBUS interfaces.

- Cheap eBay/AliExpress USB adapters technically work but **frequently produce truncated frames** that show up later as `ERR: invalid position` parsing errors. We've validated this pack against Lukas's adapter; we cannot help if your hardware is unreliable.
- The eBUS connector on the Genia Air is usually a 2-pin clamp near the controller terminal block. Polarity does not matter on eBUS. Cable length matters less than termination quality.

After wiring, the adapter must be reachable from the Home Assistant host — either as `/dev/ttyUSB0`-style serial or as a TCP host:port. **Write the IP / device path down**, you'll need it in step 2.

---

## 2. Install the `ebusd` Home Assistant add-on

We use **[LukasGrebe's `ebusd` add-on](https://github.com/LukasGrebe/ha-addons)**. It packages the `ebusd` daemon and the MQTT publisher in a single Supervisor-managed container.

1. Open Home Assistant → *Settings* → *Add-ons* → *Add-on Store*.
2. Top-right menu → *Repositories* → add `https://github.com/LukasGrebe/ha-addons`.
3. Refresh, install **ebusd**, then *do not start it yet*.
4. Open the add-on *Configuration* tab. Two settings matter:
   - **`network_device`** — set to whatever you wrote down in step 1 (e.g. `ens:192.168.1.61:9999` for a network adapter, or `/dev/ttyUSB0` for serial).
   - **`commandline_options`** — recommended starting set:
     ```yaml
     - "--configpath=/share/vaillant"
     - "--scanconfig=0"
     - "--accesslevel=*"
     - "--pollinterval=10"
     - "--mqtttopic=ebusd"
     - "--mqttjson"
     ```
     The important one is `--configpath=/share/vaillant` — this tells `ebusd` to look in `/share/vaillant/` for the CSV definitions (which you'll place there in step 4).

---

## 3. Place the CSV definitions

Copy the `share/vaillant/` directory from this repo into Home Assistant's `share` folder (accessible via the *Samba* or *File editor* add-ons under `/share/vaillant/`):

```
/share/vaillant/
├── 08.hmu.csv
├── 15.ctls2.csv
├── 76.vwz.csv
└── broadcast.csv
```

**Important caveats** (see also [`share/vaillant/NOTICE.md`](../share/vaillant/NOTICE.md)):

- These CSVs were extracted from a working installation on **Genia Air HMU00 SW=0901 HW=5103 + CTLS2 SW=0509 HW=1304**. Different firmware **may** produce parsing errors for some registers — `ebusd` will report them in logs and continue serving the rest. Open an issue if your unit chokes on something specific.
- If you prefer the canonical upstream definitions, the original source is [`john30/ebusd-configuration`](https://github.com/john30/ebusd-configuration). The files here are LGPL-3.0+ derivatives.

Now **start the ebusd add-on** and check the logs. You should see lines like:

```
[update notice] received read hmu Status01 QQ=71: 13.5;17.5;-;-;-;off
[update notice] received read hmu State QQ=71: 0;588;192;0
```

A few parsing errors for advanced registers (`YieldThisYear`, `errorhistory`, …) are normal and non-fatal. If the **entire bus** is silent, double-check `network_device` and physical wiring.

---

## 4. Install the MQTT discovery side

LukasGrebe's add-on publishes to whatever MQTT broker you have. If you don't have one yet, install the **Mosquitto broker** add-on (official, one-click).

Once Mosquitto is running, Home Assistant will auto-discover the MQTT-published entities created by `ebusd`. They appear as:

```
sensor.ebusd_hmu_currentyieldpower
sensor.ebusd_hmu_currentconsumedpower
sensor.ebusd_hmu_state_state
sensor.ebusd_hmu_currentcompressorutil
sensor.ebusd_hmu_waterthroughput
sensor.ebusd_hmu_currenterror_error
sensor.ebusd_hmu_status01_temp1       ← flow temp
sensor.ebusd_hmu_status01_temp1_2     ← return temp
sensor.ebusd_ctls2_maintenancedue_yesno
...
```

If you renamed the MQTT topic prefix (default `ebusd`) or the circuit names (`hmu`, `ctls2`, ...) in the add-on configuration, you must adjust [`packages/heat_pump_genia_air.yaml`](../packages/heat_pump_genia_air.yaml) accordingly — a global search-and-replace works.

---

## 5. Install this pack

1. Copy [`packages/heat_pump_genia_air.yaml`](../packages/heat_pump_genia_air.yaml) to `<config>/packages/heat_pump_genia_air.yaml` (create the `packages/` directory if it doesn't exist).
2. In `configuration.yaml`, enable the packages directory:
   ```yaml
   homeassistant:
     packages: !include_dir_named packages
   ```
3. *Developer tools* → *YAML* → **Check Configuration**. Should report no errors.
4. **Restart Home Assistant** (not just a reload — template sensors need a full restart on first install).

After restart, check that the new entities exist:

- `sensor.heat_pump_heating_delta_t`
- `sensor.heat_pump_cop_instantaneous`
- `sensor.heat_pump_compressor_state`
- `sensor.heat_pump_power_input`
- `sensor.heat_pump_power_output`
- `binary_sensor.heat_pump_low_water_flow`
- `binary_sensor.heat_pump_delta_t_anomaly`
- `binary_sensor.heat_pump_maintenance_due`
- `binary_sensor.heat_pump_error_active`

Most will be `unavailable` until the compressor next runs — that's by design (we don't want to compute COP from idle samples).

---

## 6. (Optional) install the Spanish 2.0TD tariff template

If you're on the Spanish 2.0TD ToU electricity tariff, copy [`extras/tariff-spain-2-0-td.yaml`](../extras/tariff-spain-2-0-td.yaml) to `<config>/packages/tariff-spain-2-0-td.yaml` and **edit the placeholder prices** to your own retailer's values. Optional helper `input_boolean.force_holiday_today` is documented inside that file.

---

## 7. (Recommended) install AI Energy Optimizer

The full point of having instantaneous COP visible is to make better heating decisions with it. The companion add-on [AI Energy Optimizer](https://github.com/hirofairlane/ha-energy-optimizer) is built to consume these sensors as ML features and as inputs to its tariff-aware battery + HVAC control. Highly recommended.

---

Troubleshooting parsing errors and missing entities is documented in [`TROUBLESHOOTING.md`](TROUBLESHOOTING.md).
