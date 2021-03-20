These are useful, but you need to construct them manually.

> `climate.controller` is the name of the CH/DHW (or HVAC) controller.

```yaml
sensor:
  - platform: template
    sensors:
      f9_heat_demand:
        friendly_name: "DHW Heating Demand"
        unit_of_measurement: "%"
        value_template: "{{ state_attr('climate.controller', 'heat_demands').F9 }}"

      fa_heat_demand:
        friendly_name: "DHW Hotwater Demand"
        unit_of_measurement: "%"
        value_template: "{{ state_attr('climate.controller', 'heat_demands').FA }}"

      fc_heat_demand:
        friendly_name: "Boiler Demand"
        unit_of_measurement: "%"
        value_template: "{{ state_attr('climate.controller', 'heat_demands').FC }}"

      fc_relay_demand:
        friendly_name: "Boiler Relay"
        unit_of_measurement: "%"
        value_template: "{{ state_attr('climate.controller', 'relay_demands').FC }}"
```