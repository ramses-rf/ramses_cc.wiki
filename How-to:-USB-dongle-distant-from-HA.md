## Add an extra MQTT or Zigbee bridge to the HGI Pool
Since Ramses RF 0.59.0, the integration allows you to use multiple HGI bridges. Even a mix of USB-connected bridges such as the HGI80, and MQTT bridges like those running ramses_esp are possible.

## Legacy 0.42.0 solution

Use **ser2net** (this tool is not part of Hass OS, and not supported by Ramses RF since 2025).

You install ser2net on both the system running HA, and the remote system with the USB dongle attached.

See: https://github.com/zxdavb/ramses_rf/blob/master/misc/ser2net.yaml

We understand that **usbip** support may be coming to Hass OS.



