# Troubleshooting

A practical guide to the errors you'll most likely encounter, in rough order of frequency.

---

## All `heat_pump_*` entities are `unavailable`

**Compressor is simply off.** Most of these sensors deliberately go `unavailable` when the unit isn't running (look at the `availability:` clause on each one). This is **by design** to keep the COP curve and the alert thresholds clean from idle-state noise.

Check by hand:
1. `sensor.ebusd_hmu_currentconsumedpower` → should be `0.0` when idle, `1.5–3.5` when heating.
2. `sensor.ebusd_hmu_state_state` → `0` = idle, `9` = heating, `17` = cooling, `129` = DHW.

If the underlying `ebusd_hmu_*` entities are also `unavailable` or stuck at the same value forever, the problem is upstream — see next sections.

---

## `ebusd` log: `initial scan failed: ERR: read timeout` (repeats forever)

Common. `ebusd` is trying to enumerate a device address that isn't on your bus. **Non-fatal**. It will retry forever in the background but doesn't block the registers it does find from being polled and published.

If it's loud in your logs, narrow the scan: in the add-on configuration, set `--scanconfig=0` (we already recommend this) and limit which addresses are scanned with `--access=...`.

---

## `ebusd` log: `unable to parse poll-read hmu YieldThisYear9 ... ERR: invalid position`

Means the CSV definition for that register doesn't match what your firmware actually publishes — usually because the register has a different byte length on your revision than what the CSV expects.

**Non-fatal** for the rest of the bus. The specific register won't be available in HA, but everything else continues working.

What to do:
- If the missing register isn't one we use (`YieldThisYear*` and `ConsumptionThisYear*` are *not* used by this pack), **ignore the error**.
- If it's one we use (any of the ones listed at the top of [`packages/heat_pump_genia_air.yaml`](../packages/heat_pump_genia_air.yaml)), open an issue with the exact log line and your unit's `MF=…;SW=…;HW=…` startup string. We may have a different CSV variant from upstream that works on your firmware.

---

## `ebusd` log: `bus error: poll ... failed: ERR: SYN received`

A collision on the eBUS. The bus is half-duplex, multi-master; if two devices try to send at the same time, you get this. **Non-fatal** as a one-off, but if it's persistent (>10 per minute) you likely have either:

- A cabling problem (long unshielded run picking up interference)
- A second eBUS adapter on the line trying to poll the same registers
- A `--pollinterval` too aggressive — raise it from `10` to `20` or `30` seconds.

---

## `ebusd` log: `prepare poll message: ERR: end of input reached`

Almost always **a transient adapter glitch**. If sustained, restart the add-on. If it persists, the adapter hardware is the cause — see the hardware notes in [INSTALL.md](INSTALL.md) and [README](../README.md) about using LukasGrebe's adapter rather than a generic one.

---

## `binary_sensor.heat_pump_low_water_flow` is permanently `on`

Two possible causes:

1. **Actual low flow** — your pump is undersized, a strainer is clogged, or a valve is partially closed. Investigate physically. This is exactly the case the alert is designed to catch.
2. **Stale `waterthroughput` reading** — the eBUS register has reported a small non-zero value (e.g. 80 L/h) and hasn't refreshed. Check `sensor.ebusd_hmu_waterthroughput` history. If it's flat-lined for hours while the compressor is active, increase `--pollinterval` is *not* the answer (we want more polls of this one). Instead, force-restart the add-on to refresh.

If you want to tune the threshold, see [CONFIGURATION.md](CONFIGURATION.md).

---

## `sensor.heat_pump_cop_instantaneous` shows values > 7 or < 1

Heat-pump COP outside `[1.5, 6.5]` is physically implausible for an air-water unit. If you see persistent extreme values it's a sensor problem upstream — most likely `currentyieldpower` is reporting zero or a stale value while the compressor is actually running.

The companion analysis script [`07_cop_analysis.py`](https://github.com/hirofairlane/ha-energy-optimizer/blob/main/roi_pipeline/07_cop_analysis.py) in the **AI Energy Optimizer** repo filters these noisy samples; the live sensor here doesn't — it shows raw data so you can spot the upstream problem.

---

## I configured the add-on with a custom topic prefix or circuit name

See [CONFIGURATION.md → "Using non-default MQTT topic / circuit names"](CONFIGURATION.md#using-non-default-mqtt-topic--circuit-names).

---

## Still stuck?

[Open an issue](https://github.com/hirofairlane/ha-vaillant-genia-air-pack/issues/new) with:

- Your unit's startup string (`MF=…;ID=…;SW=…;HW=…` from `ebusd` boot logs)
- The first 50 lines of `ebusd` logs after a clean restart
- The states of `sensor.ebusd_hmu_state_state`, `sensor.ebusd_hmu_currentconsumedpower` and `sensor.ebusd_hmu_currentyieldpower`
- A description of what you see vs what you expected
