You can get HA to send a faked current (measured) temperature to the evohome controller. This can be the case for any temperature sensor, but is useful only when that sensor is configured as a zone's sensor (check your schema).

First, you use the **`evohome_cc.fake_device`** service call to either:
 - create a (new, emulated) fake device *and* bind it to the controller. Let's assume you name it: **`03:123456`** (I recommend 03:xxxxxx, but use any of 03: 12:, 22: or 34:), or
 - enable faking for an existing Honeywell device, that you should then turn off (to avoid any confusion). NB: this is not useful in itself, you can simply add `{faked: true}` to that device's entry in the `known_list`

> Don't enable faking for a TRV, since you will need to deactivate it (and it won't then be functioning as an ), instead bind a new emulated device as above.

Before the next step - review the system schema to confirm that you know which device is the sensor for your zone. For example:
```yaml
schema:
  controller: '01:054173'
  system:
    heating_control: '13:049798'
...
  zones:
    '01':
      _name: Bedroom
      sensor: '03:123456'
```

Second, you will need to put that device in your **configuration.yaml**, so that **evohome_cc** can remember it is faked:
```yaml
evohome_cc:
  known_list:
    - 03:123456: {faked: true}
```

If you are adding a new device, beware if you have device filtering enabled, you may have to add the above (and restart HA) *before* the first step, above.

Finally, you then use the **`evohome_cc.put_zone_temp`** service call to push that zone's current temperature to the controller (for now, this will also enable faking for the corresponding device).

This can be done by automations by - for example - using the output from a Bluetooth temperature sensor.

This may be helpful to appreciate that however you configure **evohome_cc**, it wont change the controller's opinion of reality

The **`faked`** hint just allows **evohome_cc** to be able to send temp packets when you make the **`put_zone_temp`** service call.  That is, **evohome_cc** knows which device is each zone's sensor, and you merely need to tell it which of those sensors should have faking enabled.

There is nothing stopping you from enabling faking on a real sensor, but you'd better turn off the physical device, else confusion will ensue when the controller is hearing from a sensor that keeps changing its mind as the the current temperature!

### Automation

```yaml
- id: kitchen_temp_faking
  mode: single
  trigger:
    - platform: state
      entity_id: sensor.other_temperature
  action:
    - service: evohome_cc.put_zone_temp
      data:
        entity_id: climate.kitchen
        temperature: '{{ states("sensor.other_temperature") | float }}'
    - delay: 00:00:01
    - service: homeassistant.update_entity
      data: {}
      target:
        entity_id: sensor.03_123001_temperature
    - service: homeassistant.update_entity
      data: {}
      target:
        entity_id: climate.kitchen
```
