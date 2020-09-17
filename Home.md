# Install & Configuration

This is a HA custom component.

Download [evohome_cc](github.com/zxdavb/evohome_cc) repo (note: CC) to **custom_components\evohome_rf** (note: RF) and add something much like the following to your **configuration.yaml**:
```yaml
evohome_rf:
  scan_interval: 60
  serial_port: /dev/ttyUSB0
  packet_log: packet.log
  schema:
    controller: 01:145038
  ignore_list:
    - 13:237335
    - 01:032820
    - 12:207082
    - 12:227486
```