Use a **schema** to specify your controller ID:
```text
evohome_cc:
  serial_port: /dev/ttyUSB1
  scan_interval: 10
  config:
    packet_log: /folder/packet.log
  schema:
    controller: 01:145038
```

Where required, use a more complete schema (instructions for this will follow).

The next version of **evohome_cc** will include **allow_list:** (white list) functionality, and this will be recommended too (RF is relatively unreliable, and spurious IDs are often seen, which cause issues).