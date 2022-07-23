**ramses_cc** supports HVAC systems (HRUs, CVEs, and PIVs), such as from Itho Daalderop and Orcon. Support extends to their remotes, and their sensors.

At the time of writing, this is a work in progress.

### configuration.yaml
#### Orphans
HVAC devices that are not specified elsewhere in the schema should be added as orphans. This creates these entities without having to wait for that information to be eavesdropped (a packet from the device is received by the USB dongle). 
```yaml
schema:
    orphans_hvac:
        29:123456
```

- to be added

#### Known list and classes
To creation of a known list is not required but strongly recommended. 

1. Enforcing the known list will prevent unknown device id's to end up in your schema. 

2. For HVAC devices, it is required to specify the class of the device because, unlike Heat devices, you cannot infer the device class (type) from the device ID. 

> Note that known devices are not instantiated unless they are either discovered, eavesdropped, or in the schema (config schema, or cached schema).


An example of a known list is shown here:
```yaml
known_list:
  - 18:005904: {class: HGI}
  - 29:158183: {class: REM}
  - 32:155617: {class: FAN, _note: HRC-400}
```

> Beware: For _your_ system, a `29:` may be a fan, and not a remote, or a `32:` may be a sensor and not a fan, etc..

### Supported remotes and commands
- to be added

### Climate data
Supported fans return data structures (31DA and 31D9) that contain climate information like temperature, humidity and CO2 levels.

### Dashboard example
- to be added