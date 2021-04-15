Lovelace Evohome

1) You first need to install following lovelace modules. The easiest method is using HACS

- **Button card by @RomRider https://github.com/custom-cards/button-card**
- **Lovelace slider-entity-row https://github.com/thomasloven/lovelace-slider-entity-row**

2) In a second step, you should create one **input_number as slider and one input_text using either helper or configuration.yaml.

The same slider and toggle are used for **all** thermostats

`input_number:`
  `min: 15.0`
  `max: 720.0`
  `name: evohome_duration_slider`
  `icon: "mdi:timer`
  `step: 15.0`
  `unit_of_measurement: minutes`
  `mode: slider`
  `#id: evohome_duration_slider (I think using configuration.yaml it cannot be set, only using helper)`

`input_text:`
  `name: evohome_preset_mode`
  `icon: mdi:radiator`
  `min: 0`
  `max: 20`
  `mode: text`
  `#id: evohome_preset_mode (Again, I believe that entity_id can only be set using helper)`

3) Create the first script for changing permanently the temperature
This script is only executed if you selected permanent preset_mode. The temporary script is also called but will only be executed if the temporary preset_mode has been selected.
This step is necessary, because the data_value duration can only be set in the temporary preset_mode

**Be careful to change the entity_ids of input_text according to your setting**

`alias: Evohome simple thermostat`
`sequence:`
  `- service: script.evohome_simple_thermostat_temporary`
    `data:`
      `entity_id: '{{entity_id}}'`
      `temperature: '{{temperature }}'`
  `- condition: template`
    `value_template: '{{states(''input_text.evohome_preset_mode'') ==''permanent'' }}'`
  `- service: evohome_cc.set_zone_mode`
    `data:`
      `entity_id: '{{entity_id}}'`
      `setpoint: '{{temperature }}'`
      `mode: |-`
        `{% if states('input_text.evohome_preset_mode') =='permanent'  %}`
          `permanent_override`
        `{% else %}`
          `temporary_override`
        `{% endif %}`
`mode: single`


4) Create the second script for the temporary preset_mode
**Be careful to change the entity_ids of input_number (slider) and input_text according to your setting**

`alias: Evohome simple thermostat temporary`
`sequence:`
  `- condition: template`
    `value_template: '{{states(''input_text.evohome_preset_mode'') ==''temporary'' }}'`
  `- service: evohome_cc.set_zone_mode`
    `data:`
      `entity_id: '{{entity_id}}'`
      `setpoint: '{{temperature }}'`
      `mode: temporary_override`
      `duration: '{{states(''input_number.evohome_duration_slider'') | int}}'`
`mode: single`

5) Create the lovelace cards for each thermostat

**Replace xxxxx in climate.xxxxx with the entity_id of your thermostat.**
There are 4 locations to change xxxxx with the id of the thermostat

**Be careful to change the entity_ids of input_number (slider), input_text and both scripts according to your setting**

`type: vertical-stack`
`cards:`
  `- type: 'custom:simple-thermostat'`
    `entity: climate.**xxxxx**`
    `header:`
      `name: Entrance thermostat`
    `sensors:`
      `- entity: binary_sensor.04_003517_battery`
    `service:`
      `domain: script`
      `service: evohome_simple_thermostat`
    `control:`
      `- hvac: false`
      `- preset: false`
  `- type: horizontal-stack`
    `cards:`
      `- type: 'custom:button-card'`
        `color: '#dff4fd'`
        `color_type: card`
        `icon: 'mdi:cancel'`
        `name: Cancel override`
        `entity: input_text.evohome_preset_mode`
        `state:`
          `- operator: template`
            `value: >-`
              `[[[ return ((states['climate.**xxxxx**'].attributes.preset_mode ==`
              `'permanent') || (states['climate.**xxxxx**'].attributes.preset_mode`
              `== 'temporary')) ]]]`
            `color: '#03a9f4'`
            `styles:`
              `icon:`
                `- color: white`
              `name:`
                `- color: white`
        `tap_action:`
          `action: call-service`
          `service: evohome_cc.reset_zone_mode`
          `service_data:`
            `entity_id: climate.**xxxxx**`
        `styles:`
          `card:`
            `- height: 60px`
            `- border-radius: 4px`
            `- color: '#03a9f4'`
          `name:`
            `- font-size: 14px`
            `- padding-bottom: 3px`
      `- type: 'custom:button-card'`
        `color: '#dff4fd'`
        `color_type: card`
        `icon: 'mdi:timer-off-outline'`
        `name: Permanently override`
        `entity: input_text.evohome_preset_mode`
        `state:`
          `- value: permanent`
            `color: '#03a9f4'`
            `styles:`
              `icon:`
                `- color: white`
              `name:`
                `- color: white`
        `tap_action:`
          `action: call-service`
          `service: input_text.set_value`
          `service_data:`
            `entity_id: input_text.evohome_preset_mode`
            `value: permanent`
        `styles:`
          `card:`
            `- height: 60px`
            `- border-radius: 4px`
            `- color: '#03a9f4'`
          `name:`
            `- font-size: 14px`
            `- padding-bottom: 3px`
      `- type: 'custom:button-card'`
        `color: '#dff4fd'`
        `color_type: card`
        `icon: 'mdi:timer-outline'`
        `name: Temporarily override`
        `entity: input_text.evohome_preset_mode`
        `state:`
          `- value: temporary`
            `color: '#03a9f4'`
            `styles:`
              `icon:`
                `- color: white`
              `name:`
                `- color: white`
        `tap_action:`
          `action: call-service`
          `service: input_text.set_value`
          `service_data:`
            `entity_id: input_text.evohome_preset_mode`
            `value: temporary`
        `styles:`
          `card:`
            `- height: 60px`
            `- border-radius: 4px`
            `- color: '#03a9f4'`
          `name:`
            `- font-size: 14px`
            `- padding-bottom: 3px`
  `- type: 'custom:slider-entity-row'`
    `name: Duration`
    `entity: input_number.evohome_duration_slider`
