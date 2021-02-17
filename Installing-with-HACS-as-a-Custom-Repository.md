If you’re running HACS:

- Go to Community 
- Integrations
- 3 dots
- Custom Repository
- Add below as Integration

https://github.com/zxdavb/evohome_cc

- Install ‘Honeywell RF (RAMSES II protocol)’ in HACS
- Add the appropriate lines to your configuration.yml as per the 'Example Configuration:

https://github.com/zxdavb/evohome_cc/wiki/3.-Installation-&-Configuration 2’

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

The `controller` is optional, but is recommended - you need to get _your own_ controller ID from the evohome controller's UI:
 - from the main screen off your controller, press `SETTINGS`, then
 - hold down `DEVICE SETTINGS` for 10 seconds 
 - look for the `Device ID`, which will start `01:`

The `ignore_list` is optional, but will help if your system picks up devices belonging to your neighbors.
