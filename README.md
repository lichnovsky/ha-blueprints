# ha-blueprints

Home Assistant blueprints.

## Blueprints

### Switches

| Blueprint | Device | Integration | Import |
| --- | --- | --- | --- |
| [IKEA E1743 – light with themes](switches/ikea_tradfri_e1743.yaml) | IKEA TRADFRI on/off switch (E1743) | Zigbee2MQTT | [![Import blueprint](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Flichnovsky%2Fha-blueprints%2Fblob%2Fmain%2Fswitches%2Fikea_tradfri_e1743.yaml) |
| [IKEA STYRBAR – light with themes](switches/ikea_styrbar_e2001.yaml) | IKEA STYRBAR remote (E2001/E2002) | Zigbee2MQTT | [![Import blueprint](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Flichnovsky%2Fha-blueprints%2Fblob%2Fmain%2Fswitches%2Fikea_styrbar_e2001.yaml) |
| [Hue dimmer gen 1 – room with scenes](switches/philips_hue_dimmer_rwl021.yaml) | Philips Hue dimmer switch gen 1 (RWL020/RWL021) | Zigbee2MQTT | [![Import blueprint](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Flichnovsky%2Fha-blueprints%2Fblob%2Fmain%2Fswitches%2Fphilips_hue_dimmer_rwl021.yaml) |

### Lights

| Blueprint | Description | Import |
| --- | --- | --- |
| [Wake-up light](lights/wakeup_light.yaml) | Gradually brightens lights before the earliest alarm (input_datetime) within a time window; stops on manual change | [![Import blueprint](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Flichnovsky%2Fha-blueprints%2Fblob%2Fmain%2Flights%2Fwakeup_light.yaml) |

### Scripts

| Blueprint | Description | Import |
| --- | --- | --- |
| [iPhone alarm sync](scripts/ios_alarm_sync.yaml) | Stores the next iPhone alarm within a time window (sent by an iOS shortcut) in an input_datetime helper | [![Import blueprint](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Flichnovsky%2Fha-blueprints%2Fblob%2Fmain%2Fscripts%2Fios_alarm_sync.yaml) |
| [Hue light – pairing via smart plug](scripts/hue_power_cycle_pairing.yaml) | Factory resets a Philips Hue light by power cycling its smart plug (5× off 2 s / on 8 s) and opens Zigbee2MQTT for joining | [![Import blueprint](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Flichnovsky%2Fha-blueprints%2Fblob%2Fmain%2Fscripts%2Fhue_power_cycle_pairing.yaml) |

### Climate

| Blueprint | Description | Import |
| --- | --- | --- |
| [Heating modes](climate/heating_mode_controller.yaml) | Switches heating modes (sleep, morning by alarms, home, away, out of town) in an input_select and turns on a scene per mode | [![Import blueprint](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Flichnovsky%2Fha-blueprints%2Fblob%2Fmain%2Fclimate%2Fheating_mode_controller.yaml) |

#### Heating setup

Copy these files to your Home Assistant config under the same paths:

- [scenes/heating_modes.yaml](scenes/heating_modes.yaml): one scene per mode with the temperature of each radiator. Replace the `climate.*` entities with your thermostats.
- [helpers/heating_modes.yaml](helpers/heating_modes.yaml): the mode helper (`input_select.rezim_topeni`).

Then add to `configuration.yaml`:

```yaml
scene manual: !include scenes/heating_modes.yaml
input_select: !include helpers/heating_modes.yaml
```

If `configuration.yaml` already has an `input_select:` key, move the content of the helper file under it instead.

Keep `state: heat` in the scenes: `off` would switch the thermostat off. After editing a scene, reload scenes (Developer tools → YAML → Scenes); the new temperature applies at the next mode change.

Out-of-town calendar: add the **Local Calendar** integration (Settings → Devices & services → Add integration; it cannot be set up in YAML) and name it e.g. `Topení`. Every event in it is an out-of-town period, so keep it for this only.

Alarms: date-and-time helpers (`input_datetime`), one per person, e.g. filled by [iPhone alarm sync](scripts/ios_alarm_sync.yaml). The earliest one counts.
