# Electra AC IR

Home Assistant custom integration for Electra RC-3 air conditioners controlled through Home Assistant's infrared integration layer.

This integration creates an assumed-state `climate` entity. It does not talk directly to a Broadlink, ESPHome, MQTT, or other transmitter. Instead, it consumes an existing `infrared` emitter entity and sends a generated Electra RC-3 raw IR command through that entity.

## Requirements

- Home Assistant 2026.11 or newer.
- An infrared transmitter integration that exposes an `infrared` emitter entity.
- An Electra AC unit compatible with the RC-3 protocol.

## Installation

### HACS

[![Open your Home Assistant instance and open a repository inside the Home Assistant Community Store.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=liads&repository=ha-electra-ac-ir&category=integration)

Click the button above to open this repository in HACS on your Home Assistant instance, then:

1. Install **Electra AC IR**.
2. Restart Home Assistant.

Or add it manually:

1. Add `https://github.com/liads/ha-electra-ac-ir` as a custom integration repository in HACS.
2. Install **Electra AC IR**.
3. Restart Home Assistant.

### Manual

Copy `custom_components/electra_ac_ir` into your Home Assistant `custom_components` directory and restart Home Assistant.

## Setup

1. Go to **Settings > Devices & services > Add integration**.
2. Search for **Electra AC IR**.
3. Select the infrared transmitter entity.
4. Optionally select temperature, humidity, and a power binary sensor.

To change the name, infrared transmitter, or optional sensors later, go to
**Settings > Devices & services > Electra AC IR**, open the entry's three-dot menu,
and select **Reconfigure**.

The entity supports HVAC modes `off`, `auto`, `cool`, `heat`, `fan_only`, and `dry`; fan modes `auto`, `low`, `medium`, and `high`; swing modes `off` and `on`; and target temperatures from 16 C to 30 C.

### Creating a binary Power sensor from a watt reading

The power sensor must be a `binary_sensor` that is `on` while the AC is running. It keeps the climate entity in sync when the AC is switched with the original remote.

If you have a sensor that reports the AC's power in watts, such as an energy meter, convert it with a template in `configuration.yaml`:

```yaml
template:
  - binary_sensor:
      - name: "AC Power"
        unique_id: ac_power
        device_class: power
        state: "{{ states('sensor.ac_power_watts') | float(0) > 3 }}"
        availability: "{{ has_value('sensor.ac_power_watts') }}"
```

Replace `sensor.ac_power_watts` with your sensor, and set the `3` W threshold above the AC's standby draw but below its lowest running draw (for example, fan only on low). The `availability` line prevents the AC from being shown as off when the meter is offline.

Restart Home Assistant, then select the new binary sensor as the power sensor during setup or with **Reconfigure**.

## Development

Run the pure protocol tests with:

```bash
pytest tests/test_protocol.py
```

Home Assistant integration tests require Home Assistant test dependencies.
