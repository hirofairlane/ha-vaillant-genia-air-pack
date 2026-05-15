# 🔥 Vaillant Genia Air Pack para Home Assistant (Español)

> **Sensores precocinados, alertas y configuración eBUS para monitorizar una bomba de calor Vaillant Genia Air desde Home Assistant — con COP instantáneo, ΔT, estado del compresor y detección de fallos listos para usar.**

⚠️ **Esta página es una traducción parcial del [README en inglés](../README.md)**, que es la documentación canónica. Si encuentras una discrepancia, el README en inglés tiene la última palabra. Las traducciones se mantienen como aportación de la comunidad.

---

## ⚠️ Experimental — usar con precaución

Este paquete ha sido **probado en una sola instalación** (Genia Air HMU00 SW=0901 HW=5103 con controlador CTLS2 SW=0509 HW=1304). Otras revisiones de firmware, controladores distintos o modelos diferentes pueden necesitar ajustes — sobre todo en los archivos CSV de eBUS. **No lo despliegues en producción sin revisar los archivos antes**, y por favor abre una *issue* si algo no parsea bien en tu unidad.

---

## ¿Qué incluye?

Dejas dos archivos en Home Assistant y obtienes:

- **`sensor.heat_pump_cop_instantaneous`** — el COP real de tu Genia Air en tiempo real, calculado como `(potencia_térmica + potencia_eléctrica) / potencia_eléctrica`. Pasa a `unavailable` cuando el compresor está parado, así no ensucia el histórico.
- **`sensor.heat_pump_heating_delta_t`** — temperatura de impulsión menos retorno, el mejor indicador de salud hidráulica.
- **`sensor.heat_pump_compressor_state`** — el *enum* críptico `state` traducido a texto legible: *Standby (ready)*, *Heating (45%)*, *Cooling (60%)*, *Heating DHW*, *⚠️ ERROR*.
- **`sensor.heat_pump_power_input` / `_power_output`** — alias en kW con unidades correctas, listos para el panel Energía de HA o para *features* de modelos ML.
- **Cuatro `binary_sensor` de alerta** (`device_class: problem`): caudal bajo, ΔT anómalo, mantenimiento pendiente, error activo.

En [`extras/`](../extras/) también está, opcional:

- **Plantilla de tarifa española 2.0TD** con calendario de festivos nacionales e *input_boolean* manual para festivos regionales — produce el periodo actual y los precios de compra/venta en €/kWh, listos para automatizaciones o para alimentar el *AI Energy Optimizer*.

---

## 🤝 Construido sobre el trabajo de dos grandes

Este paquete es esencialmente una capa fina sobre el trabajo de dos personas. **Nada de esto existiría sin ellos**, y deberías apoyar sus proyectos directamente:

### john30 — autor de `ebusd`

Todo el ecosistema eBUS sobre Linux es la obra de varios años de [**John Baier (@john30)**](https://github.com/john30). El demonio (`ebusd`), la infraestructura de mensajes y las [definiciones CSV de la comunidad](https://github.com/john30/ebusd-configuration) que enviamos en [`share/vaillant/`](../share/vaillant/) son suyas. Si este paquete te resulta útil, **el proyecto *upstream* es el sitio correcto para agradecer, contribuir un fix o apoyar económicamente**:

- 🌐 [`github.com/john30/ebusd`](https://github.com/john30/ebusd)
- 📚 [`github.com/john30/ebusd-configuration`](https://github.com/john30/ebusd-configuration)

Los archivos CSV que enviamos son trabajo derivado bajo LGPL-3.0+, tracked desde el proyecto original.

### LukasGrebe — addon de Home Assistant, hardware y soporte comunitario

[**Lukas Grebe (@LukasGrebe)**](https://github.com/LukasGrebe) empaqueta `ebusd` como un add-on limpio y fácil de instalar para Home Assistant, mantiene un *fork* enfocado a Vaillant de la configuración y dinamiza una comunidad activa alrededor del hardware eBUS. **Es la persona que hizo accesible eBUS+HA a quien no es desarrollador**, y te recomendamos encarecidamente:

- 🛒 **Comprar tu adaptador eBUS a Lukas** — visita [`lukas.grebe.me`](http://lukas.grebe.me/ref=github). Su interfaz eBUS está específicamente diseñado y soportado. Los adaptadores USB genéricos baratos son notorios por la corrupción intermitente que produce los errores de parseo que este pack intenta evitar.
- ☕ **Apóyale vía [PayPal](https://www.paypal.com/paypalme/lukasgrebe)** — no cobra por el add-on, pero el tiempo que dedica ayudando a principiantes es real.
- ⭐ **Pon estrella a [su repo de add-ons](https://github.com/LukasGrebe/ha-addons)** — hoy es la única manera sensata de hacer correr `ebusd` en Home Assistant OS.

Este paquete asume que tienes su add-on instalado y configurado.

---

## 🤖 Pensado para emparejarse con AI Energy Optimizer

Este paquete es útil de forma independiente — los sensores y alertas funcionan solos. **Pero su intención real** es alimentar al add-on [AI Energy Optimizer](https://github.com/hirofairlane/ha-energy-optimizer) con telemetría de la bomba de calor de alta calidad y baja latencia. El Optimizer puede entonces usar el COP instantáneo y la temperatura exterior para decidir mejor *cuándo* calentar — en particular durante el invierno, cuando calentar a ciegas en horas valle puede salir más caro por kWh útil que calentar al mediodía con COP más alto. **Los dos repositorios son hermanos; instala el que necesites, ambos se llevarán bien.**

---

## 🚀 Inicio rápido

Si ya tienes el stack Vaillant + LukasGrebe ebusd corriendo y los topics bajo `ebusd/hmu/...` y `ebusd/ctls2/...` están fluyendo:

1. Copia [`packages/heat_pump_genia_air.yaml`](../packages/heat_pump_genia_air.yaml) a `<config>/packages/` (crea el directorio si no existe).
2. Asegúrate de que `configuration.yaml` activa el directorio packages:
   ```yaml
   homeassistant:
     packages: !include_dir_named packages
   ```
3. **Reinicia Home Assistant**.
4. Confirma: `sensor.heat_pump_cop_instantaneous` debería ser visible. Estará `unavailable` hasta la próxima vez que el compresor arranque — es lo esperado.

**¿No tienes el stack todavía?** Mira [`docs/INSTALL.md`](INSTALL.md) para la guía completa partiendo de cero.

Para nombres en español en la interfaz: ver [`docs/CONFIGURATION.md`](CONFIGURATION.md#translating-friendly-names-multi-language).

---

## Preguntas frecuentes

Cubierto en el [README en inglés](../README.md#-faq).

---

## Licencia

- **Código (paquetes YAML, docs, extras)**: [MIT](../LICENSE).
- **Archivos CSV de eBUS en `share/vaillant/`**: [LGPL-3.0-or-later](../share/vaillant/LICENSE) (derivado de [`john30/ebusd-configuration`](https://github.com/john30/ebusd-configuration)).

Ver [`NOTICE.md`](../NOTICE.md) para atribución completa.
