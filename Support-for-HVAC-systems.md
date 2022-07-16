**ramses_cc** supports HVAC systems (HRUs, CVEs, and PIVs), such as from Itho Daalderop and Orcon. At the time of writing, this is a work in progress.

### configuration.yaml
#### orphans_hvac
Orphans can be added to your schema. By doing so, all entities will be created without having to wait for that information to be eavesdropped  a packet from the device is received by the USB dongle). 
```yaml
schema:
    orphans_hvac:
        29:123456
```

- to be added

#### Known list and classes
To creation of a known list is not required but strongly recommended. It will prevent unknown device id's to end up in your schema. For fan systems, it is required to specify the class of the device id. `29:xxxxxx` and `37:xxxxxx` devices are remotes and have class id `REM`. 32:xxxxxx devices are fans and have class id `FAN`. An example of a known list is shown here:
```yaml
known_list:
  - 18:005904: {class: HGI}
  - 29:158183: {class: REM}
  - 32:155617: {class: FAN, _note: HRC-400}
```

### Supported remotes and commands
- to be added

### Climate data
Supported fans return data structures (31DA and 31D9) that contain climate information like temperature, humidity and CO2 levels.

### Dashboard example
- to be added