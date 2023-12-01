Here is a checklist that will solve most problems:
 - to start, you _must_ have a [packet log](https://github.com/zxdavb/ramses_cc/wiki/Help-Me#do-you-have-packetlog) that is being populated with data
 - if you have one, check your configured [schema](https://github.com/zxdavb/ramses_cc/wiki/Help-Me#is-your-schema-configured-correctly)
 - if you have one, check your configured [known_list](https://github.com/zxdavb/ramses_cc/wiki/Help-Me#is-your-known_list-configured-correctly)

If required, have a look at the [troubleshooting](https://github.com/zxdavb/ramses_cc/wiki/4.-Troubleshooting-&-Logging) wiki.

If you still have issues, and can't find an answer on this wiki, reach out on the HA forum, or raise an issue on this repo. If you notice any issues with this wiki, please report them, so they can be corrected.

## Do you have packets being logged?

Once you have a packet log, you can confirm packets are being Rx/Tx, and get useful information from it.

For example:
```
> cat packet.log | grep ' 01:' | head  # for HVAC, try ' 18:' 
...
> cat packet.log | grep ' 1F09 ' | head  # for HVAC, use ' 31D' 
...
```

> **NOTE:** You need to get this working before bothering with anything else.

You could start with this _absolute minimal_ configuration (NB: your serial port name may be different).

For _example_ (i.e. _your_ serial port name may be different):
```yaml
ramses_cc:
  serial_port: /dev/serial/by-id/usb-SparkFun_evofw3_atmega32u4-if00
  packet_log: packet.log
```

Is your `serial_port` configured correctly? For more information, see [serial_port configuration](https://github.com/zxdavb/ramses_cc/wiki/2.-configuration.yaml#serial_port).

Is your `packet_log` configured correctly? For more information, see [packet_log configuration](https://github.com/zxdavb/ramses_cc/wiki/2.-configuration.yaml#packet_log).

## Is your **schema** configured correctly? 

> **NOTE:** The system will build a schema automatically, except as below. Many problems are caused when a schema is over-configured. 

The schema should be minimal: as simple as required, and exclude all information that can be auto-discovered.

For **evohome** (CH/DHW) systems, this means _only_:
 - the controller (and only if it is a zone sensor) and 
 - the OTB (if you have one) 

... should be in the schema - very rarely, there are exceptions to this rule.

For example (_your_ device ids will be different):
```yaml
ramses_cc:
  01:123456:
    system:
      appliance_control: 10:123456
    zones:
      "01": {sensor: 01:123456}
```

For HVAC (but not so much for CH/DHW), it can be useful to add them to the schema as orphans.

For example (_your_ device ids will be different):
```yaml
ramses_cc:
  orphans_hvac: [20:123456, 24:12356, 37:123456]
```

The above is not _required_ (the system will be no more effective), but will be beneficial (the system will be more efficient).

For more information, see [schema configuration](https://github.com/zxdavb/ramses_cc/wiki/2.-configuration.yaml#system-schemas).

## Is your **`known_list`** configured correctly? 

> **NOTE:** _Enforcing_ a *valid* `known_list` is strongly recommended, but mis-configuring it <u>will</u> cause real headaches. 

The obvious thing to do is to have `enforce_known_list: false` (the default), and to remove the `block_list`, and see what happens (there shouldn't be any need to remove a `known_list`).

_Before_ you set `enforce_known_list: true`, the device id of:
 - your devices, 
 - _all_ your devices (includes your gateway), and 
 - _nothing but_ your devices 

... _must_ be in the `known_list`.

> **NOTE:** your gateway device id starts with `18:` but is _not_ `18:000730` - that is a sentinel value ().

For more information, see [known_list configuration](https://github.com/zxdavb/ramses_cc/wiki/2.-configuration.yaml#known_list).
