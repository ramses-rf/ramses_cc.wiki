### Why can't I see the Controller's temperature sensor
Q: I use the controller as the sensor for the zone. So being able to see [the] value [of the controller sensor] would be useful?

TL;DR: **it is simply not possible to see the value of the controller's temperature sensor**

Or maybe you started with the wrong premise:
 - "the value of the zone temperature is useful" (yes, or course it is), *versus*
 - "so the value of the controller's temperature sensor is useful" (N/A)

I am sorry, I have failed to explain this before...

The [u]zone[/u] temperatures are all easily determined via *discovery*:  **evohome_rf** just has to *ask* the temperature control system (TCS) for them.

In addition, many evohome [u]devices[/u] have a temperature sensor - **evohome_rf** will pick these up by *eavesdropping* the announcements sent between those devices and the TCS (most of these devices are battery-powered and will not respond to any request for data)

There is one [u]device[/u] which has a temperature sensor, but it does not make any such announcement - the controller (which is why you cannot get this value - there is nothing to eavesdrop).

Oh, and the TCS is also the controller.

This is why the temperature Sensor entities have names like
- **`34:123456 (temperature)`** instead of **`Kitchen (temperature)`**

BTW, there are other devices that have temperature sensors that have nothing to do with zones, such as the DHW sensor.

### One or more devices show as the wrong type (i.e. radiator valve, underfloor heating)
Q: I see that one or more of my devices in Home Assistant doesn't match with my setup (probably a zone setup changed in your controller), how to fix this?

A new schema has to be build by Evohome CC. To initiate this you need to add 'restore_state: false' to your configuration and restart Home Assistant. After the restart your entities should match with your heating setup. You can remove the line so that the state will be restored in the future (or set the value to true).

Example configuration:
```
evohome_cc:
  (...)
  restore_state: false