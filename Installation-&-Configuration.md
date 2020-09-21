## Overview
This is a HA custom component that works with some Honeywell RF-based systems such as evohome, Sundial, Hometronic, and many others.  

Forum: https://community.home-assistant.io/t/honeywell-evohome-via-rf-hgi80-hgs80/151584

The simplest way to know if it will work with your (868 MHz-based) system is to identify the box connected to your heat source equivalent to one of (there will be other systems that also work):
 - R8810A: OpenTherm Bridge
 - BDR91A: Wireless Relay
 - HC60NG: Wireless Relay (older hardware version)

It requires a serial-to-RF devices, either a Honeywell HGI80 (rare, expensive), or a nanoCUL (eBay, ~EUR25, make sure you get the 868 MHz version, not the 434 MHz version) running [evofw3](https://github.com/ghoti57/evofw3).

It uses the [evohome_rf](https://github.com/zxdavb/evohome_rf) client library to decode the RAMSES-II protocol used by these devices. Note that other systems, such as HVAC, also use this protocol, YMMV.

## Installation & Configuration

Download the [evohome_cc](github.com/zxdavb/evohome_cc) repo (note: CC) to **custom_components\evohome_cc** (best way):
```bash
cd custom_components
git clone https://github.com/zxdavb/evohome_cc evohome_cc
```
...or, if you don't/can't use git:
```bash
cd custom_components
mkdir evohome_cc
curl -L https://api.github.com/repos/zxdavb/evohome_cc/tarball | tar xz -C evohome_cc --strip-components=1


### Example Configuration
Add something _much like_ the following to your **configuration.yaml** (_use your own controller id, not mine_):
```yaml
evohome_cc:
  scan_interval: 60
  serial_port: /dev/ttyUSB0
  packet_log: /home/user/packet.log
  schema:
    controller: 01:145038
  ignore_list:
    - 13:237335
    - 01:032820
    - 12:207082
    - 12:227486
```

The `controller` is optional, but is recommended - you need to get _your own_ controller ID from the evohome controller's UI:
 - from the main screen off your controller, press `SETTINGS`, then
 - hold down `DEVICE SETTINGS` for 10 seconds 
 - look for the `Device ID`, which will start `01:`

The `ignore_list` is optional, but will help if your system picks up devices belonging to your neighbors.

Restart HA, and provide feedback via the HA forum:
https://community.home-assistant.io/t/honeywell-evohome-via-rf-hgi80-hgs80/151584
