## Introduction to HGI Pool
Add an extra MQTT or Zigbee bridge to the HGI Pool to improve RF Coverage.
Since Ramses RF 0.59.0, the integration allows you to use multiple HGI bridges. Even a mix of USB-connected bridges such as the HGI80, and MQTT bridges like those running ramses_esp are possible. Add an extra MQTT or Zigbee bridge to the HGI Pool to improve RF Coverage.

### Background
Find details of the HGI Pool inner workings [here](https://github.com/ramses-rf/ramses_cc/issues/1119#issuecomment-5496295408).

<img width="588" height="661" alt="cc06010-config-hgi-pool" src="https://github.com/user-attachments/assets/9f19700b-6da1-4ed9-b148-f72961742d13" />

More to come

## Legacy 0.42.0 solution

Use **ser2net** (this tool is not part of Hass OS, and not supported by Ramses RF since 2025).

Install ser2net on both the system running HA, and the remote system with the USB dongle attached.

See: https://github.com/ramses-rf/ramses_rf/blob/master/misc/ser2net.yaml



