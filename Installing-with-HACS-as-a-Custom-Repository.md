If you’re not running HACS, install it by following the guide: (https://hacs.xyz/docs/installation/prerequisites)


Once you are running HACS:
- Go to Community 
- Integrations
- 3 dots
- Custom Repository
- Add below as Integration

https://github.com/zxdavb/evohome_cc

- Install ‘Honeywell RF (RAMSES II protocol)’ in HACS
- Add the appropriate lines to your configuration.yml, more details below

Additional information on HACS custom respositories: https://hacs.xyz/docs/faq/custom_repositories

### Example Configuration
Add something _much like_ the following to your **configuration.yaml** (_use your own controller id, not mine_):
```yaml
evohome_cc:
  scan_interval: 60
  serial_port: /dev/ttyUSB0
  config:
    packet_log: /home/user/packet.log
  schema:
    controller: 01:145038
  ignore_list:
    - 13:237335
    - 01:032820
    - 12:207082
    - 12:227486
```
note: for HASSIO users the packet_log must have a different path somewhere in your /config directory.

### What serial port? 
If are not sure of the serial port your device is using, run the below:

`ls /dev/serial/by-id/`

Something similar to the below will be returned, the Nano CUL is easily identifiable:

`usb-0658_0200-if00  usb-RFXCOM_RFXtrx433_A1XHB1PC-if00-port0  usb-SHK_NANO_CUL_868-if00-port0`

So the serial_port becomes:

`/dev/serial/by-id/usb-SHK_NANO_CUL_868-if00-port0`

The added benefit of using the 'by-id' is that the path will not change, if the devices re-numerate or the port utilised changes.

### What is the controller ID?
The `controller` is optional, but is recommended - you need to get _your own_ controller ID from the evohome controller's UI:
 - from the main screen off your controller, press `SETTINGS`, then
 - hold down `DEVICE SETTINGS` for 10 seconds 
 - look for the `Device ID`, which will start `01:`

The `ignore_list` is optional, but will help if your system picks up devices belonging to your neighbors.
