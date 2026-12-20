# ha-blueprints

Home Assistant blueprints.

## Blueprints

### Switches

| Blueprint | Device | Integration | Import |
| --- | --- | --- | --- |
| [IKEA E1743 – light with themes](switches/ikea_tradfri_e1743.yaml) | IKEA TRADFRI on/off switch (E1743) | Zigbee2MQTT | [![Import blueprint](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Flichnovsky%2Fha-blueprints%2Fblob%2Fmain%2Fswitches%2Fikea_tradfri_e1743.yaml) |
| [IKEA STYRBAR – light with themes](switches/ikea_styrbar_e2001.yaml) | IKEA STYRBAR remote (E2001/E2002) | Zigbee2MQTT | [![Import blueprint](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Flichnovsky%2Fha-blueprints%2Fblob%2Fmain%2Fswitches%2Fikea_styrbar_e2001.yaml) |

### Lights

| Blueprint | Description | Import |
| --- | --- | --- |
| [Wake-up light](lights/wakeup_light.yaml) | Gradually brightens lights before the earliest alarm (input_datetime) within a time window; stops on manual change | [![Import blueprint](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Flichnovsky%2Fha-blueprints%2Fblob%2Fmain%2Flights%2Fwakeup_light.yaml) |

### Scripts

| Blueprint | Description | Import |
| --- | --- | --- |
| [iPhone alarm sync](scripts/ios_alarm_sync.yaml) | Stores the next iPhone alarm within a time window (sent by an iOS shortcut) in an input_datetime helper | [![Import blueprint](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Flichnovsky%2Fha-blueprints%2Fblob%2Fmain%2Fscripts%2Fios_alarm_sync.yaml) |

### Climate

| Blueprint | Description | Import |
| --- | --- | --- |
| [Heating modes](climate/heating_mode_controller.yaml) | Switches heating modes (sleep, morning by alarms, home, away, out of town) in an input_select and turns on a scene per mode | [![Import blueprint](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Flichnovsky%2Fha-blueprints%2Fblob%2Fmain%2Fclimate%2Fheating_mode_controller.yaml) |

#### Heating scenes

[scenes/heating_modes.yaml](scenes/heating_modes.yaml) holds one scene per mode with the temperature of each radiator. Replace `climate.loznice` and `climate.obyvak` with your thermostats, save the file in your Home Assistant config as `heating_modes.yaml` and add to `configuration.yaml`:

```yaml
scene manual: !include heating_modes.yaml
```

Keep `state: heat` in the scenes: `off` would switch the thermostat off. After editing a scene, reload scenes (Developer tools → YAML → Scenes); the new temperature applies at the next mode change.

Helpers the blueprint needs:

- `input_select` with the options `Spánek`, `Ráno`, `Doma`, `Pryč`, `Mimo město` (or your own names, set in the blueprint)
- two time helpers (`input_datetime`, time only): sleep time and afternoon time
- two date-and-time helpers (`input_datetime`, date and time): out of town from and to
- alarms: date-and-time helpers, e.g. filled by [iPhone alarm sync](scripts/ios_alarm_sync.yaml)
