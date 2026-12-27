# esphome-pool

## Purpose
Smaller additions that belong to no other topic: AC current and voltage sensors (ACS712, ZMPT101B) with RMS measured
from ADS1115 burst samples, ESP32-S31 support of the ADC, an S/PDIF speaker on a single GPIO, select option changes
with a revision, WS2801 LED strips, a time zone from the NVS, and small changes to light, text, json, switch and
IR / RF components.

## How it works
- `acs712` / `zmpt101b` read an `ads1115` channel: `ads1115` takes the samples of one measurement as a burst on one
  channel (no channel switch in between), the sensors compute RMS current / voltage and optionally power.
- `adc` gains ESP32-S31 support (variant guards, line-fitting calibration).
- `spdif` encodes IEC 60958 in its own task and sends it out of one GPIO through the PARLIO peripheral.
- `spi_led_strip` drives WS2801 strips too; `time` takes its time zone from the NVS when one is stored there.
- `select`, `text`, `light`, `switch`, `json`, `internal_temperature`, `esp32_rmt_led_strip`, `ir_rf_base` and
  `ir_rf_proxy` are ESPHome's components with small changes.

## Quick start
Chips: ESP32, ESP32-S2, ESP32-S3, ESP32-P4
Needs: no other topic.

```yaml
external_components:
  - source: github://p1ngb4ck/esphome-pool@main
    components: [ads1115, acs712]
i2c: {sda: GPIO4, scl: GPIO5}
ads1115: [{address: 0x48}]
sensor:
  - {platform: ads1115, id: acs_raw, multiplexer: A0_GND, gain: 6.144}
  - platform: acs712
    sensor: acs_raw
    name: Current
    model: 20A
    line_voltage: 230
```

Use your board's pins. S/PDIF out (ESP32-P4): `speaker:` `platform: spdif`, `pin:`.

## Main options

| Option | What it does | Default |
|---|---|---|
| [`acs712: sensor`](CONFIGURATION.md#acs712-sensor) | the voltage sampler (an `ads1115` sensor) | required |
| [`acs712: model`](CONFIGURATION.md#acs712-sensor) | `5A`, `20A`, `30A` (sensitivity) | `20A` |
| [`line_voltage` / `line_voltage_sensor`](CONFIGURATION.md#acs712-sensor) | fixed or measured voltage for `power` | - |
| [`zmpt101b: sensitivity`](CONFIGURATION.md#zmpt101b-sensor) | calibration factor, 0.1-100 | - |
| [`zmpt101b: frequency`](CONFIGURATION.md#zmpt101b-sensor) | mains frequency, 50 or 60 | `50` |
| [`spdif: pin`](CONFIGURATION.md#spdif-speaker) | the output GPIO | required |
| [`spdif: sample_rate`](CONFIGURATION.md#spdif-speaker) | `32000`, `44100` or `48000` | `48000` |
| [`spi_led_strip: chipset`](CONFIGURATION.md#spi_led_strip-light) | `APA102`, `SK9822` or `WS2801` | `APA102` |
| [`spi_led_strip: rgb_order`](CONFIGURATION.md#spi_led_strip-light) | order of the colors on the strip | by chipset |
| [`select.option_read`](CONFIGURATION.md#other-changes), `text.is_empty` | read a select's option; is a text empty | - |
| [other changes](CONFIGURATION.md#other-changes) | adc, ads1115 burst, select revision, time zone, json ... | - |

## Catalog
- Components (folders on main; what they do):
  - [acs712](https://github.com/p1ngb4ck/esphome-pool/tree/main/components/acs712): AC current from an ACS712 sensor
    ([options](CONFIGURATION.md#acs712-sensor)).
  - [zmpt101b](https://github.com/p1ngb4ck/esphome-pool/tree/main/components/zmpt101b): AC voltage from a ZMPT101B
    module ([options](CONFIGURATION.md#zmpt101b-sensor)).
  - [spdif](https://github.com/p1ngb4ck/esphome-pool/tree/main/components/spdif): S/PDIF speaker on one GPIO
    ([options](CONFIGURATION.md#spdif-speaker)).
  - [spi_led_strip](https://github.com/p1ngb4ck/esphome-pool/tree/main/components/spi_led_strip): SPI LED strips, WS2801
    too ([options](CONFIGURATION.md#spi_led_strip-light)).
  - ESPHome's components with changes ([changes](CONFIGURATION.md#other-changes)):
    [ads1115](https://github.com/p1ngb4ck/esphome-pool/tree/main/components/ads1115) (burst samples),
    [adc](https://github.com/p1ngb4ck/esphome-pool/tree/main/components/adc) (ESP32-S31),
    [select](https://github.com/p1ngb4ck/esphome-pool/tree/main/components/select) (options that change at run time),
    [text](https://github.com/p1ngb4ck/esphome-pool/tree/main/components/text) (condition `text.is_empty`),
    [time](https://github.com/p1ngb4ck/esphome-pool/tree/main/components/time) (time zone from the NVS),
    [json](https://github.com/p1ngb4ck/esphome-pool/tree/main/components/json) (larger documents),
    [light](https://github.com/p1ngb4ck/esphome-pool/tree/main/components/light) (brightness always built in),
    [switch](https://github.com/p1ngb4ck/esphome-pool/tree/main/components/switch) (works as ESPHome's),
    [internal_temperature](https://github.com/p1ngb4ck/esphome-pool/tree/main/components/internal_temperature) (gives its
    hardware back when it stops),
    [esp32_rmt_led_strip](https://github.com/p1ngb4ck/esphome-pool/tree/main/components/esp32_rmt_led_strip) (buffers
    allocated at start),
    [ir_rf_base](https://github.com/p1ngb4ck/esphome-pool/tree/main/components/ir_rf_base) and
    [ir_rf_proxy](https://github.com/p1ngb4ck/esphome-pool/tree/main/components/ir_rf_proxy) (any receiver, not only
    `remote_receiver`).
- Changes to other topics' components are in their owner repos, under the same branch names: `lvgl`
  ([esphome-lvgl](https://github.com/p1ngb4ck/esphome-lvgl): `pr/lvgl-color-picker-setters`, `pr/lvgl-keyboard-text`,
  `pr/lvgl-menu-back-button`), `web_server`
  ([esphome-storage-interface](https://github.com/p1ngb4ck/esphome-storage-interface): `pr/web-server-entity-row-css`,
  in its `main`), `api` ([esphome-network](https://github.com/p1ngb4ck/esphome-network): `pr/api-crash-report-once`,
  in its `main`). This repo's branches of the same names hold no component.
- Branches: [main](https://github.com/p1ngb4ck/esphome-pool/tree/main),
  [pr/acs712](https://github.com/p1ngb4ck/esphome-pool/tree/pr/acs712),
  [pr/adc](https://github.com/p1ngb4ck/esphome-pool/tree/pr/adc),
  [pr/ads1115](https://github.com/p1ngb4ck/esphome-pool/tree/pr/ads1115),
  [pr/api-crash-report-once](https://github.com/p1ngb4ck/esphome-pool/tree/pr/api-crash-report-once),
  [pr/ir-rf-base-define](https://github.com/p1ngb4ck/esphome-pool/tree/pr/ir-rf-base-define),
  [pr/lvgl-color-picker-setters](https://github.com/p1ngb4ck/esphome-pool/tree/pr/lvgl-color-picker-setters),
  [pr/lvgl-keyboard-text](https://github.com/p1ngb4ck/esphome-pool/tree/pr/lvgl-keyboard-text),
  [pr/lvgl-menu-back-button](https://github.com/p1ngb4ck/esphome-pool/tree/pr/lvgl-menu-back-button),
  [pr/select](https://github.com/p1ngb4ck/esphome-pool/tree/pr/select),
  [pr/spdif](https://github.com/p1ngb4ck/esphome-pool/tree/pr/spdif),
  [pr/web-server-entity-row-css](https://github.com/p1ngb4ck/esphome-pool/tree/pr/web-server-entity-row-css),
  [pr/zmpt101b](https://github.com/p1ngb4ck/esphome-pool/tree/pr/zmpt101b).
- Needs, always: no other topic; every component works with ESPHome's own `i2c`, `spi`, `audio` and `esp32`.
- The package system's part of these components is in
  [esphome-package-manager](https://github.com/p1ngb4ck/esphome-package-manager) (`patches/`).
- All topics together: install [p1ngb4ck/esphome](https://github.com/p1ngb4ck/esphome) `dev` as the ESPHome:
  `pip install https://github.com/p1ngb4ck/esphome/archive/dev.zip`.

---

# Detailed version

Smaller additions that belong to no other topic: AC current and voltage sensors (ACS712, ZMPT101B) with RMS measured
from ADS1115 burst samples, burst sampling for the ADS1115 and ESP32-S31 support of the ESP32 ADC, an S/PDIF speaker
on a single GPIO, select option changes sent to the web server as a change, WS2801 LED strips, a time zone from the
NVS, and small changes to other components.

## Examples

Mains current and power with an ACS712 on an ADS1115:

```yaml
external_components:
  - source: github://p1ngb4ck/esphome-pool@main
    components: [ads1115, acs712]

i2c:
  sda: GPIO21
  scl: GPIO22

ads1115:
  - address: 0x48

sensor:
  - platform: ads1115
    id: acs_raw
    multiplexer: A0_GND
    gain: 6.144
  - platform: acs712
    sensor: acs_raw
    name: Current
    model: 20A
    line_voltage: 230
    power:
      name: Power
```

Use your board's pins (GPIO21 / GPIO22 are ESP32 pins).

Digital audio out to an amplifier or receiver over S/PDIF:

```yaml
external_components:
  - source: github://p1ngb4ck/esphome-pool@main
    components: [spdif]

speaker:
  - platform: spdif
    pin: GPIO15
    sample_rate: 48000
```

## More

**[CONFIGURATION.md](CONFIGURATION.md)**: every option of `acs712`, `zmpt101b` and the `spdif` speaker, and what the
other changes do.

## Branches

One branch per change; `main` contains every branch. Base: ESPHome `dev` at `d09d54a773`.

- `pr/adc` (ESP32-S31): adc: ESP32-S31 support (variant guards, line-fitting calibration).
- `pr/acs712` (all): `acs712`: ACS712 current sensor (RMS) from ADS1115 bursts, power with a line voltage.
- `pr/zmpt101b` (all): `zmpt101b`: ZMPT101B AC voltage sensor (RMS) from ADS1115 bursts.
- `pr/ads1115` (all): ads1115: burst measurements on one channel (for RMS sensors) without a channel switch in
  between.
- `pr/select` (all): select: option list changes carry a revision; web_server sends only the change.
- `pr/spdif` (see below): `spdif`: IEC 60958 (S/PDIF) speaker on one GPIO (the PARLIO peripheral).
- `pr/lvgl-color-picker-setters` (all): lvgl color picker: LVGL 9.6's flag setters.
- `pr/lvgl-keyboard-text` (all): lvgl: a keyboard trigger's text is its textarea's (empty without one).
- `pr/lvgl-menu-back-button` (all): lvgl: the menu's root back-button check reads the back buttons and depth itself
  (no deprecated `lv_menu_back_button_is_root`).
- `pr/ir-rf-base-define` (all): ir_rf_base: `USE_IR_RF` whenever the component is loaded.
- `pr/web-server-entity-row-css` (all): web_server: the version 3 entity table's value cell may shrink
  (`min-width: 0`).
- `pr/api-crash-report-once` (all): api: the stored crash report goes only to the connection that subscribes to logs.

`pr/spdif` chips: ESP32 chips with PARLIO (C5, C6, H2, P4). The component has no variant check yet: a build for a
chip without PARLIO fails at compile time, not at validation.

The `pr/lvgl-*` changes are in esphome-lvgl, `pr/web-server-entity-row-css` in esphome-storage-interface and
`pr/api-crash-report-once` in esphome-network, each as upstream plus that change.

`pr/acs712` and `pr/zmpt101b` need `pr/ads1115` (the burst measurement); they are based on `pr/adc`.
`external_components` replaces components only; the ESPHome core of the build host stays as installed.

## License

- ESPHome's own files, also where this repository changes them: the [ESPHome License](LICENSE) (MIT for the Python
  code and everything else, GPLv3 for the C++ runtime files).
- New files written for this repository (new components, their code, tests and documentation): MIT,
  [LICENSE-MIT](LICENSE-MIT).

## Thanks

Everyone this project builds on: [ATTRIBUTIONS.md](https://github.com/p1ngb4ck/esphome/blob/dev/ATTRIBUTIONS.md).

## Branch structure

Every branch holds only this topic's components in `components/` (for `external_components`); the ESPHome core and every other component come from the installed ESPHome or from the topic repos named above. Each `pr/` branch holds one part of this topic and says in its `BRANCH.md` what it is based on.
`main` holds all of them.

| Branch | Based on |
|---|---|
| `pr/acs712` | `pr/adc` (needs `pr/ads1115`) |
| `pr/adc` | upstream only |
| `pr/ads1115` | upstream only |
| `pr/api-crash-report-once` | upstream only |
| `pr/ir-rf-base-define` | upstream only |
| `pr/lvgl-color-picker-setters` | upstream only |
| `pr/lvgl-keyboard-text` | upstream only |
| `pr/lvgl-menu-back-button` | upstream only |
| `pr/select` | upstream only |
| `pr/spdif` | upstream only |
| `pr/web-server-entity-row-css` | upstream only |
| `pr/zmpt101b` | `pr/adc` (needs `pr/ads1115`) |
