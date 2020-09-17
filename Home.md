# Install & Configuration

This is a HA custom component.

Download the [evohome_cc](github.com/zxdavb/evohome_cc) repo (note: CC) to **custom_components\evohome_rf** (note: RF to match `evohome_rf`, below).

Add something much like the following to your **configuration.yaml**:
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

The `controller` is optional, but is recommended - you can get the controller ID from the evohome UI.

The `ignore_list` is optional, but will help if your system picks up devices belonging to your neighbors.

