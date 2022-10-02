# Zone Card 

Design inspired by the Evohome controller.


![ha_zone_card](https://user-images.githubusercontent.com/1820167/193478525-fc99f03f-84c4-4bf0-8ecb-d8368ec7e435.jpg)

Above example with nine zones displayed

***

## Prerequisites
* HACS Community Store https://hacs.xyz/docs/setup/download
* Button Card by @RomRider https://github.com/custom-cards/button-card

***
## Single Zone Example

The below code block is for a one zone called "living_room". Simply create a new manual lovelace card and copy the code block and then update the climate entity for your zone in just two (2) places, that's it. For a more complete installation see then nine zone example beneath.
```
type: custom:stack-in-card
keep:
  background: 'true'
cards:
  - type: custom:button-card
    entity: climate.living_room
    name: |
      [[[ return entity.attributes.friendly_name; ]]]
    show_name: true
    show_state: false
    show_icon: false
    show_label: true
    label: |
      [[[ return entity.attributes.current_temperature + ' °C'; ]]]
    tooltip: |
      [[[ return 'Preset Mode (' + entity.attributes.preset_mode + ') '; ]]]
    styles:
      card:
        - height: 100px
      label:
        - font-size: 28px
      name:
        - font-size: 16px
        - padding: 0px 0px 10px 0px
      tooltip:
        - font-size: 12px
  - type: custom:button-card
    entity: climate.living_room
    name: Setpoint
    show_name: false
    show_state: false
    show_icon: true
    show_label: true
    color_type: card
    layout: icon_label
    size: 100%
    icon: |
      [[[
        if (entity.attributes.hvac_action == 'off') return 'mdi:power';
        if (entity.attributes.mode.mode == 'temporary_override') return 'mdi:timer';
        if (entity.attributes.mode.mode == 'permanent_override') return 'mdi:autorenew';
        if (entity.attributes.preset_mode == 'eco') return 'mdi:home-analytics';
        if (entity.attributes.preset_mode == 'home') return 'mdi:home-account';
        if (entity.attributes.preset_mode == 'away') return 'mdi:plane-car';
        if (entity.attributes.preset_mode == 'custom') return 'mdi:cog';
        else return 'mdi:radiator';
      ]]]
    label: |
      [[[ return entity.attributes.temperature + ' °C'; ]]]
    tooltip: |
      [[[ return 'Climate Mode (' + entity.attributes.mode.mode + ') '; ]]]
    styles:
      card:
        - height: 36px
        - font-size: 16px
        - color: '#FAFAFA'
        - background-color: |
            [[[
              if (entity.attributes.temperature < '5') return 'dimgray';
              if (entity.attributes.temperature >= '5' && entity.attributes.temperature < '16') return 'steelblue';
              if (entity.attributes.temperature >= '16' && entity.attributes.temperature < '18.5') return 'seagreen';
              if (entity.attributes.temperature >= '18.5' && entity.attributes.temperature < '21.5') return 'darkorange';
              if (entity.attributes.temperature >= '21.5') return 'firebrick';
              else return 'indigo';
            ]]]
      tooltip:
        - font-size: 12px


```

***
## Multi Zone Example

As above create a new manual lovelace card and copy the code block and then update the climate "living_room" entities with your own. It is easier just to save the manual card first and then re-edit using the GUI configuration, that way you can see the graphical updates as you update the entities. The number of zones can be increased or decreased as required.

```
type: grid
title: Evohome Zone Card
cards:
  - type: custom:stack-in-card
    keep:
      background: 'true'
    cards:
      - type: custom:button-card
        entity: climate.living_room
        name: |
          [[[ return entity.attributes.friendly_name; ]]]
        show_name: true
        show_state: false
        show_icon: false
        show_label: true
        label: |
          [[[ return entity.attributes.current_temperature + ' °C'; ]]]
        tooltip: |
          [[[ return 'Preset Mode (' + entity.attributes.preset_mode + ') '; ]]]
        styles:
          card:
            - height: 100px
          label:
            - font-size: 28px
          name:
            - font-size: 16px
            - padding: 0px 0px 10px 0px
          tooltip:
            - font-size: 12px
      - type: custom:button-card
        entity: climate.living_room
        name: Setpoint
        show_name: false
        show_state: false
        show_icon: true
        show_label: true
        color_type: card
        layout: icon_label
        size: 100%
        icon: |
          [[[
            if (entity.attributes.hvac_action == 'off') return 'mdi:power';
            if (entity.attributes.mode.mode == 'temporary_override') return 'mdi:timer';
            if (entity.attributes.mode.mode == 'permanent_override') return 'mdi:autorenew';
            if (entity.attributes.preset_mode == 'eco') return 'mdi:home-analytics';
            if (entity.attributes.preset_mode == 'home') return 'mdi:home-account';
            if (entity.attributes.preset_mode == 'away') return 'mdi:plane-car';
            if (entity.attributes.preset_mode == 'custom') return 'mdi:cog';
            else return 'mdi:radiator';
          ]]]
        label: |
          [[[ return entity.attributes.temperature + ' °C'; ]]]
        tooltip: |
          [[[ return 'Climate Mode (' + entity.attributes.mode.mode + ') '; ]]]
        styles:
          card:
            - height: 36px
            - font-size: 16px
            - color: '#FAFAFA'
            - background-color: |
                [[[
                  if (entity.attributes.temperature < '5') return 'dimgray';
                  if (entity.attributes.temperature >= '5' && entity.attributes.temperature < '16') return 'steelblue';
                  if (entity.attributes.temperature >= '16' && entity.attributes.temperature < '18.5') return 'seagreen';
                  if (entity.attributes.temperature >= '18.5' && entity.attributes.temperature < '21.5') return 'darkorange';
                  if (entity.attributes.temperature >= '21.5') return 'firebrick';
                  else return 'indigo';
                ]]]
          tooltip:
            - font-size: 12px
  - type: custom:stack-in-card
    keep:
      background: 'true'
    cards:
      - type: custom:button-card
        entity: climate.living_room
        name: |
          [[[ return entity.attributes.friendly_name; ]]]
        show_name: true
        show_state: false
        show_icon: false
        show_label: true
        label: |
          [[[ return entity.attributes.current_temperature + ' °C'; ]]]
        tooltip: |
          [[[ return 'Preset Mode (' + entity.attributes.preset_mode + ') '; ]]]
        styles:
          card:
            - height: 100px
          label:
            - font-size: 28px
          name:
            - font-size: 16px
            - padding: 0px 0px 10px 0px
          tooltip:
            - font-size: 12px
      - type: custom:button-card
        entity: climate.living_room
        name: Setpoint
        show_name: false
        show_state: false
        show_icon: true
        show_label: true
        color_type: card
        layout: icon_label
        size: 100%
        icon: |
          [[[
            if (entity.attributes.hvac_action == 'off') return 'mdi:power';
            if (entity.attributes.mode.mode == 'temporary_override') return 'mdi:timer';
            if (entity.attributes.mode.mode == 'permanent_override') return 'mdi:autorenew';
            if (entity.attributes.preset_mode == 'eco') return 'mdi:home-analytics';
            if (entity.attributes.preset_mode == 'home') return 'mdi:home-account';
            if (entity.attributes.preset_mode == 'away') return 'mdi:plane-car';
            if (entity.attributes.preset_mode == 'custom') return 'mdi:cog';
            else return 'mdi:radiator';
          ]]]
        label: |
          [[[ return entity.attributes.temperature + ' °C'; ]]]
        tooltip: |
          [[[ return 'Climate Mode (' + entity.attributes.mode.mode + ') '; ]]]
        styles:
          card:
            - height: 36px
            - font-size: 16px
            - color: '#FAFAFA'
            - background-color: |
                [[[
                  if (entity.attributes.temperature < '5') return 'dimgray';
                  if (entity.attributes.temperature >= '5' && entity.attributes.temperature < '16') return 'steelblue';
                  if (entity.attributes.temperature >= '16' && entity.attributes.temperature < '18.5') return 'seagreen';
                  if (entity.attributes.temperature >= '18.5' && entity.attributes.temperature < '21.5') return 'darkorange';
                  if (entity.attributes.temperature >= '21.5') return 'firebrick';
                  else return 'indigo';
                ]]]
          tooltip:
            - font-size: 12px
  - type: custom:stack-in-card
    keep:
      background: 'true'
    cards:
      - type: custom:button-card
        entity: climate.living_room
        name: |
          [[[ return entity.attributes.friendly_name; ]]]
        show_name: true
        show_state: false
        show_icon: false
        show_label: true
        label: |
          [[[ return entity.attributes.current_temperature + ' °C'; ]]]
        tooltip: |
          [[[ return 'Preset Mode (' + entity.attributes.preset_mode + ') '; ]]]
        styles:
          card:
            - height: 100px
          label:
            - font-size: 28px
          name:
            - font-size: 16px
            - padding: 0px 0px 10px 0px
          tooltip:
            - font-size: 12px
      - type: custom:button-card
        entity: climate.living_room
        name: Setpoint
        show_name: false
        show_state: false
        show_icon: true
        show_label: true
        color_type: card
        layout: icon_label
        size: 100%
        icon: |
          [[[
            if (entity.attributes.hvac_action == 'off') return 'mdi:power';
            if (entity.attributes.mode.mode == 'temporary_override') return 'mdi:timer';
            if (entity.attributes.mode.mode == 'permanent_override') return 'mdi:autorenew';
            if (entity.attributes.preset_mode == 'eco') return 'mdi:home-analytics';
            if (entity.attributes.preset_mode == 'home') return 'mdi:home-account';
            if (entity.attributes.preset_mode == 'away') return 'mdi:plane-car';
            if (entity.attributes.preset_mode == 'custom') return 'mdi:cog';
            else return 'mdi:radiator';
          ]]]
        label: |
          [[[ return entity.attributes.temperature + ' °C'; ]]]
        tooltip: |
          [[[ return 'Climate Mode (' + entity.attributes.mode.mode + ') '; ]]]
        styles:
          card:
            - height: 36px
            - font-size: 16px
            - color: '#FAFAFA'
            - background-color: |
                [[[
                  if (entity.attributes.temperature < '5') return 'dimgray';
                  if (entity.attributes.temperature >= '5' && entity.attributes.temperature < '16') return 'steelblue';
                  if (entity.attributes.temperature >= '16' && entity.attributes.temperature < '18.5') return 'seagreen';
                  if (entity.attributes.temperature >= '18.5' && entity.attributes.temperature < '21.5') return 'darkorange';
                  if (entity.attributes.temperature >= '21.5') return 'firebrick';
                  else return 'indigo';
                ]]]
          tooltip:
            - font-size: 12px
  - type: custom:stack-in-card
    keep:
      background: 'true'
    cards:
      - type: custom:button-card
        entity: climate.living_room
        name: |
          [[[ return entity.attributes.friendly_name; ]]]
        show_name: true
        show_state: false
        show_icon: false
        show_label: true
        label: |
          [[[ return entity.attributes.current_temperature + ' °C'; ]]]
        tooltip: |
          [[[ return 'Preset Mode (' + entity.attributes.preset_mode + ') '; ]]]
        styles:
          card:
            - height: 100px
          label:
            - font-size: 28px
          name:
            - font-size: 16px
            - padding: 0px 0px 10px 0px
          tooltip:
            - font-size: 12px
      - type: custom:button-card
        entity: climate.living_room
        name: Setpoint
        show_name: false
        show_state: false
        show_icon: true
        show_label: true
        color_type: card
        layout: icon_label
        size: 100%
        icon: |
          [[[
            if (entity.attributes.hvac_action == 'off') return 'mdi:power';
            if (entity.attributes.mode.mode == 'temporary_override') return 'mdi:timer';
            if (entity.attributes.mode.mode == 'permanent_override') return 'mdi:autorenew';
            if (entity.attributes.preset_mode == 'eco') return 'mdi:home-analytics';
            if (entity.attributes.preset_mode == 'home') return 'mdi:home-account';
            if (entity.attributes.preset_mode == 'away') return 'mdi:plane-car';
            if (entity.attributes.preset_mode == 'custom') return 'mdi:cog';
            else return 'mdi:radiator';
          ]]]
        label: |
          [[[ return entity.attributes.temperature + ' °C'; ]]]
        tooltip: |
          [[[ return 'Climate Mode (' + entity.attributes.mode.mode + ') '; ]]]
        styles:
          card:
            - height: 36px
            - font-size: 16px
            - color: '#FAFAFA'
            - background-color: |
                [[[
                  if (entity.attributes.temperature < '5') return 'dimgray';
                  if (entity.attributes.temperature >= '5' && entity.attributes.temperature < '16') return 'steelblue';
                  if (entity.attributes.temperature >= '16' && entity.attributes.temperature < '18.5') return 'seagreen';
                  if (entity.attributes.temperature >= '18.5' && entity.attributes.temperature < '21.5') return 'darkorange';
                  if (entity.attributes.temperature >= '21.5') return 'firebrick';
                  else return 'indigo';
                ]]]
          tooltip:
            - font-size: 12px
  - type: custom:stack-in-card
    keep:
      background: 'true'
    cards:
      - type: custom:button-card
        entity: climate.living_room
        name: |
          [[[ return entity.attributes.friendly_name; ]]]
        show_name: true
        show_state: false
        show_icon: false
        show_label: true
        label: |
          [[[ return entity.attributes.current_temperature + ' °C'; ]]]
        tooltip: |
          [[[ return 'Preset Mode (' + entity.attributes.preset_mode + ') '; ]]]
        styles:
          card:
            - height: 100px
          label:
            - font-size: 28px
          name:
            - font-size: 16px
            - padding: 0px 0px 10px 0px
          tooltip:
            - font-size: 12px
      - type: custom:button-card
        entity: climate.living_room
        name: Setpoint
        show_name: false
        show_state: false
        show_icon: true
        show_label: true
        color_type: card
        layout: icon_label
        size: 100%
        icon: |
          [[[
            if (entity.attributes.hvac_action == 'off') return 'mdi:power';
            if (entity.attributes.mode.mode == 'temporary_override') return 'mdi:timer';
            if (entity.attributes.mode.mode == 'permanent_override') return 'mdi:autorenew';
            if (entity.attributes.preset_mode == 'eco') return 'mdi:home-analytics';
            if (entity.attributes.preset_mode == 'home') return 'mdi:home-account';
            if (entity.attributes.preset_mode == 'away') return 'mdi:plane-car';
            if (entity.attributes.preset_mode == 'custom') return 'mdi:cog';
            else return 'mdi:radiator';
          ]]]
        label: |
          [[[ return entity.attributes.temperature + ' °C'; ]]]
        tooltip: |
          [[[ return 'Climate Mode (' + entity.attributes.mode.mode + ') '; ]]]
        styles:
          card:
            - height: 36px
            - font-size: 16px
            - color: '#FAFAFA'
            - background-color: |
                [[[
                  if (entity.attributes.temperature < '5') return 'dimgray';
                  if (entity.attributes.temperature >= '5' && entity.attributes.temperature < '16') return 'steelblue';
                  if (entity.attributes.temperature >= '16' && entity.attributes.temperature < '18.5') return 'seagreen';
                  if (entity.attributes.temperature >= '18.5' && entity.attributes.temperature < '21.5') return 'darkorange';
                  if (entity.attributes.temperature >= '21.5') return 'firebrick';
                  else return 'indigo';
                ]]]
          tooltip:
            - font-size: 12px
  - type: custom:stack-in-card
    keep:
      background: 'true'
    cards:
      - type: custom:button-card
        entity: climate.living_room
        name: |
          [[[ return entity.attributes.friendly_name; ]]]
        show_name: true
        show_state: false
        show_icon: false
        show_label: true
        label: |
          [[[ return entity.attributes.current_temperature + ' °C'; ]]]
        tooltip: |
          [[[ return 'Preset Mode (' + entity.attributes.preset_mode + ') '; ]]]
        styles:
          card:
            - height: 100px
          label:
            - font-size: 28px
          name:
            - font-size: 16px
            - padding: 0px 0px 10px 0px
          tooltip:
            - font-size: 12px
      - type: custom:button-card
        entity: climate.living_room
        name: Setpoint
        show_name: false
        show_state: false
        show_icon: true
        show_label: true
        color_type: card
        layout: icon_label
        size: 100%
        icon: |
          [[[
            if (entity.attributes.hvac_action == 'off') return 'mdi:power';
            if (entity.attributes.mode.mode == 'temporary_override') return 'mdi:timer';
            if (entity.attributes.mode.mode == 'permanent_override') return 'mdi:autorenew';
            if (entity.attributes.preset_mode == 'eco') return 'mdi:home-analytics';
            if (entity.attributes.preset_mode == 'home') return 'mdi:home-account';
            if (entity.attributes.preset_mode == 'away') return 'mdi:plane-car';
            if (entity.attributes.preset_mode == 'custom') return 'mdi:cog';
            else return 'mdi:radiator';
          ]]]
        label: |
          [[[ return entity.attributes.temperature + ' °C'; ]]]
        tooltip: |
          [[[ return 'Climate Mode (' + entity.attributes.mode.mode + ') '; ]]]
        styles:
          card:
            - height: 36px
            - font-size: 16px
            - color: '#FAFAFA'
            - background-color: |
                [[[
                  if (entity.attributes.temperature < '5') return 'dimgray';
                  if (entity.attributes.temperature >= '5' && entity.attributes.temperature < '16') return 'steelblue';
                  if (entity.attributes.temperature >= '16' && entity.attributes.temperature < '18.5') return 'seagreen';
                  if (entity.attributes.temperature >= '18.5' && entity.attributes.temperature < '21.5') return 'darkorange';
                  if (entity.attributes.temperature >= '21.5') return 'firebrick';
                  else return 'indigo';
                ]]]
          tooltip:
            - font-size: 12px
  - type: custom:stack-in-card
    keep:
      background: 'true'
    cards:
      - type: custom:button-card
        entity: climate.living_room
        name: |
          [[[ return entity.attributes.friendly_name; ]]]
        show_name: true
        show_state: false
        show_icon: false
        show_label: true
        label: |
          [[[ return entity.attributes.current_temperature + ' °C'; ]]]
        tooltip: |
          [[[ return 'Preset Mode (' + entity.attributes.preset_mode + ') '; ]]]
        styles:
          card:
            - height: 100px
          label:
            - font-size: 28px
          name:
            - font-size: 16px
            - padding: 0px 0px 10px 0px
          tooltip:
            - font-size: 12px
      - type: custom:button-card
        entity: climate.living_room
        name: Setpoint
        show_name: false
        show_state: false
        show_icon: true
        show_label: true
        color_type: card
        layout: icon_label
        size: 100%
        icon: |
          [[[
            if (entity.attributes.hvac_action == 'off') return 'mdi:power';
            if (entity.attributes.mode.mode == 'temporary_override') return 'mdi:timer';
            if (entity.attributes.mode.mode == 'permanent_override') return 'mdi:autorenew';
            if (entity.attributes.preset_mode == 'eco') return 'mdi:home-analytics';
            if (entity.attributes.preset_mode == 'home') return 'mdi:home-account';
            if (entity.attributes.preset_mode == 'away') return 'mdi:plane-car';
            if (entity.attributes.preset_mode == 'custom') return 'mdi:cog';
            else return 'mdi:radiator';
          ]]]
        label: |
          [[[ return entity.attributes.temperature + ' °C'; ]]]
        tooltip: |
          [[[ return 'Climate Mode (' + entity.attributes.mode.mode + ') '; ]]]
        styles:
          card:
            - height: 36px
            - font-size: 16px
            - color: '#FAFAFA'
            - background-color: |
                [[[
                  if (entity.attributes.temperature < '5') return 'dimgray';
                  if (entity.attributes.temperature >= '5' && entity.attributes.temperature < '16') return 'steelblue';
                  if (entity.attributes.temperature >= '16' && entity.attributes.temperature < '18.5') return 'seagreen';
                  if (entity.attributes.temperature >= '18.5' && entity.attributes.temperature < '21.5') return 'darkorange';
                  if (entity.attributes.temperature >= '21.5') return 'firebrick';
                  else return 'indigo';
                ]]]
          tooltip:
            - font-size: 12px
  - type: custom:stack-in-card
    keep:
      background: 'true'
    cards:
      - type: custom:button-card
        entity: climate.living_room
        name: |
          [[[ return entity.attributes.friendly_name; ]]]
        show_name: true
        show_state: false
        show_icon: false
        show_label: true
        label: |
          [[[ return entity.attributes.current_temperature + ' °C'; ]]]
        tooltip: |
          [[[ return 'Preset Mode (' + entity.attributes.preset_mode + ') '; ]]]
        styles:
          card:
            - height: 100px
          label:
            - font-size: 28px
          name:
            - font-size: 16px
            - padding: 0px 0px 10px 0px
          tooltip:
            - font-size: 12px
      - type: custom:button-card
        entity: climate.living_room
        name: Setpoint
        show_name: false
        show_state: false
        show_icon: true
        show_label: true
        color_type: card
        layout: icon_label
        size: 100%
        icon: |
          [[[
            if (entity.attributes.hvac_action == 'off') return 'mdi:power';
            if (entity.attributes.mode.mode == 'temporary_override') return 'mdi:timer';
            if (entity.attributes.mode.mode == 'permanent_override') return 'mdi:autorenew';
            if (entity.attributes.preset_mode == 'eco') return 'mdi:home-analytics';
            if (entity.attributes.preset_mode == 'home') return 'mdi:home-account';
            if (entity.attributes.preset_mode == 'away') return 'mdi:plane-car';
            if (entity.attributes.preset_mode == 'custom') return 'mdi:cog';
            else return 'mdi:radiator';
          ]]]
        label: |
          [[[ return entity.attributes.temperature + ' °C'; ]]]
        tooltip: |
          [[[ return 'Climate Mode (' + entity.attributes.mode.mode + ') '; ]]]
        styles:
          card:
            - height: 36px
            - font-size: 16px
            - color: '#FAFAFA'
            - background-color: |
                [[[
                  if (entity.attributes.temperature < '5') return 'dimgray';
                  if (entity.attributes.temperature >= '5' && entity.attributes.temperature < '16') return 'steelblue';
                  if (entity.attributes.temperature >= '16' && entity.attributes.temperature < '18.5') return 'seagreen';
                  if (entity.attributes.temperature >= '18.5' && entity.attributes.temperature < '21.5') return 'darkorange';
                  if (entity.attributes.temperature >= '21.5') return 'firebrick';
                  else return 'indigo';
                ]]]
          tooltip:
            - font-size: 12px
  - type: custom:stack-in-card
    keep:
      background: 'true'
    cards:
      - type: custom:button-card
        entity: climate.living_room
        name: |
          [[[ return entity.attributes.friendly_name; ]]]
        show_name: true
        show_state: false
        show_icon: false
        show_label: true
        label: |
          [[[ return entity.attributes.current_temperature + ' °C'; ]]]
        tooltip: |
          [[[ return 'Preset Mode (' + entity.attributes.preset_mode + ') '; ]]]
        styles:
          card:
            - height: 100px
          label:
            - font-size: 28px
          name:
            - font-size: 16px
            - padding: 0px 0px 10px 0px
          tooltip:
            - font-size: 12px
      - type: custom:button-card
        entity: climate.living_room
        name: Setpoint
        show_name: false
        show_state: false
        show_icon: true
        show_label: true
        color_type: card
        layout: icon_label
        size: 100%
        icon: |
          [[[
            if (entity.attributes.hvac_action == 'off') return 'mdi:power';
            if (entity.attributes.mode.mode == 'temporary_override') return 'mdi:timer';
            if (entity.attributes.mode.mode == 'permanent_override') return 'mdi:autorenew';
            if (entity.attributes.preset_mode == 'eco') return 'mdi:home-analytics';
            if (entity.attributes.preset_mode == 'home') return 'mdi:home-account';
            if (entity.attributes.preset_mode == 'away') return 'mdi:plane-car';
            if (entity.attributes.preset_mode == 'custom') return 'mdi:cog';
            else return 'mdi:radiator';
          ]]]
        label: |
          [[[ return entity.attributes.temperature + ' °C'; ]]]
        tooltip: |
          [[[ return 'Climate Mode (' + entity.attributes.mode.mode + ') '; ]]]
        styles:
          card:
            - height: 36px
            - font-size: 16px
            - color: '#FAFAFA'
            - background-color: |
                [[[
                  if (entity.attributes.temperature < '5') return 'dimgray';
                  if (entity.attributes.temperature >= '5' && entity.attributes.temperature < '16') return 'steelblue';
                  if (entity.attributes.temperature >= '16' && entity.attributes.temperature < '18.5') return 'seagreen';
                  if (entity.attributes.temperature >= '18.5' && entity.attributes.temperature < '21.5') return 'darkorange';
                  if (entity.attributes.temperature >= '21.5') return 'firebrick';
                  else return 'indigo';
                ]]]
          tooltip:
            - font-size: 12px

```