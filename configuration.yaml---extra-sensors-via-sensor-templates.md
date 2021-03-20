These are useful, but you need to construct them manually.

> `climate.controller` is the name of the CH/DHW (or HVAC) controller.

```yaml
sensor:
  - platform: template
    sensors:
      f9_heat_demand:
        friendly_name: "F9 Heat Demand"
        unit_of_measurement: "%"
        value_template: "{{ state_attr('climate.controller', 'heat_demands').F9 }}"

      fa_heat_demand:
        friendly_name: "FA Heat Demand"
        unit_of_measurement: "%"
        value_template: "{{ state_attr('climate.controller', 'heat_demands').FA }}"

      fc_heat_demand:
        friendly_name: "FC Heat Demand"
        unit_of_measurement: "%"
        value_template: "{{ state_attr('climate.controller', 'heat_demands').FC }}"

      fc_relay_demand:
        friendly_name: "FC Relay Demand"
        unit_of_measurement: "%"
        value_template: "{{ state_attr('climate.controller', 'relay_demands').FC }}"
```