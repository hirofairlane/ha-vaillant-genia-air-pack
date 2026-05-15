# Configuration & customization

## Translating friendly names (multi-language)

All entity `unique_id`s are in English on purpose — that way your Home Assistant **history database stays portable** and a future translation of friendly names won't break dashboards or automations.

The **visible names** (the `name:` field in the package) can be overridden per-language via the standard `customize` mechanism. Example for Spanish:

In `configuration.yaml`:
```yaml
homeassistant:
  customize: !include customize.yaml
```

In `customize.yaml`:
```yaml
sensor.heat_pump_cop_instantaneous:
  friendly_name: "Aerotermia COP instantáneo"
sensor.heat_pump_compressor_state:
  friendly_name: "Aerotermia estado compresor"
sensor.heat_pump_power_input:
  friendly_name: "Aerotermia consumo eléctrico"
sensor.heat_pump_power_output:
  friendly_name: "Aerotermia potencia térmica"
sensor.heat_pump_heating_delta_t:
  friendly_name: "Aerotermia ΔT calefacción"
binary_sensor.heat_pump_low_water_flow:
  friendly_name: "Aerotermia caudal bajo"
binary_sensor.heat_pump_delta_t_anomaly:
  friendly_name: "Aerotermia ΔT anómalo"
binary_sensor.heat_pump_maintenance_due:
  friendly_name: "Aerotermia mantenimiento pendiente"
binary_sensor.heat_pump_error_active:
  friendly_name: "Aerotermia con error"
```

Then *Developer tools* → *Services* → `homeassistant.reload_core_config` (no full restart needed).

Contribute your translation to the repo by adding `docs/customize.<lang>.yaml` and opening a PR.

---

## Adjusting thresholds in alerts

The four `binary_sensor` alerts have a few magic numbers baked in. If they're noisy on your unit, edit [`packages/heat_pump_genia_air.yaml`](../packages/heat_pump_genia_air.yaml) directly:

| Alert | Default threshold | Where |
|---|---|---|
| `low_water_flow` | flow < 200 L/h AND util > 20 % | `state:` line of the binary_sensor |
| `delta_t_anomaly` | abs(ΔT) > 10 K AND util > 20 % | same |
| `maintenance_due` | direct read from CTLS2 register | no threshold to tweak |
| `error_active` | state == 11 OR currenterror non-empty | same |

The `20 %` floor on compressor utilisation is what prevents false positives when the unit is just coming online or doing a defrost.

---

## Using non-default MQTT topic / circuit names

The package assumes the `ebusd` add-on publishes under `ebusd/hmu/...` and `ebusd/ctls2/...`. If you changed:

- The MQTT topic prefix (add-on option `--mqtttopic=foo` → entities become `sensor.foo_hmu_...`)
- The eBUS circuit alias (renamed `hmu` to e.g. `genia` in the CSV's circuit column → entities become `sensor.ebusd_genia_...`)

…then you must search-and-replace the source entity names inside the package YAML. A single `sed` does the job:

```bash
sed -i 's/sensor\.ebusd_hmu_/sensor.foo_genia_/g' packages/heat_pump_genia_air.yaml
sed -i 's/sensor\.ebusd_ctls2_/sensor.foo_controller_/g' packages/heat_pump_genia_air.yaml
```

After editing, reload YAML configuration or restart HA.

---

## Adapting for non-Genia-Air Vaillant heat pumps

The package itself only depends on a small set of named registers (`currentconsumedpower`, `currentyieldpower`, `state_state`, etc.). If your unit publishes the same names through `ebusd`, the package works unchanged. If not, the most useful thing to do is open an issue with your unit's `MF=…;ID=…;SW=…;HW=…` line from `ebusd`'s startup log; we'll know whether the CSVs upstream cover your model.

For *aroTHERM* and *aroTHERM split* series the eBUS schema is closely related and tends to work after minor tweaks. For Vaillant **gas boilers** this pack is not the right tool — try `ebusd-configuration` directly.
