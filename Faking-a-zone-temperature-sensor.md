You can get HA to send a faked current (measured) temperature to the evohome controller. 

First, you use the **`evohome_cc.fake_device`** service call to either:
 - create a (new, emulated) fake device *and* bind it to the controller. Let's assume you name it: **`03:123456`**, or
 - enabled faking for an existing Honeywell device, that you should then turn off (to avoid any confusion) - don't do this if it is a TRV, instead bind a new emulated device as above

Second, yYou will need to put that device in your **configuration.yaml**, so that **evohome_cc** can remember it is faked:
```yaml
evohome_cc:
  known_list:
    - 03:123456: {faked: true}
```

Beware if you have device id filters enabled.

Finally, you then use the **`evohome_cc.put_zone_temp`** service call to push that zone's current temperature to the controller.

This can be done by automations by - for example - using the output from a Bluetooth temperature sensor.
