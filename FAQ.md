### Why can't I see the Controller's temperature sensor
[quote="iMiMx, post:1104, topic:151584"]
I use the controller sensor for the ... zone. So being able to see [the] value [of the controller sensor] would be useful ... ?
[/quote]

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