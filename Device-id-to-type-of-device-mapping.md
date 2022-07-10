Every device id consists of two part two number before the colon (:) and six or more numbers and underscores after the colon sign. The two numbers at the front depict the type of the device.

> Note: Many HVAC devices do not respect this rule. For example, a ventilation fan with a device id starting with **`18:`**.

The following list depicts the known device types:
```
00: Some HR80 radiator controllers
01: Controller
02: Underfloor heating (HCC80, HCE80)
03: Thermostat (maybe HCW82)
04: Thermostatic radiator valve (HR80, HR91, HR92)
07: DHW sensor (CS92)
08: Jasper HVAC Thermostat
10: OpenTherm bridge (R8810)
12: Thermostat with setpoint schedule control (DTS92E)
13: Wireless relay box (BDR91) (HC60NG too?)
17: External sensor i.e. weather sensor
18: Honeywell Gateway Interface (HGI80, HGS80)
20: Fan devices
22: Thermostat with setpoint schedule control (DTS92E)
23: Programmer
29: Fan (remote)
30: Gateway (e.g. RFG100)
32: Ventilation (Nuaire VMS-23HB33, VMN-23LMH23)
34: Thermostat (T87RF)
37: Fan (Orcon remote with display)
39: Switch?
63: Broadcast message 
```

Sources: https://github.com/zxdavb/ramses_protocol/wiki/Decoding-Data-Fields#device-ids, https://github.com/zxdavb/ramses_rf/blob/master/ramses_rf/devices.py (DEVICE_TYPE_TO_KLASS dict)