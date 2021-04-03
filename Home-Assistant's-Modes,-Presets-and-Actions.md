(the following ignores cooling for now) 

HA Climate entities may be any of the `Idle` / `Heating` (verbs) is what the system is actually doing (all this is further complicated if your system can cool as well as heat).

HA Modes (nouns): 
 - `Off`: will never act to raise the current temp to a setpoint: `Idle` or / `Heating` is not applicable
 - `Heat`: when required, will move from `Idle` to `Heating` to raise the temp to the setpoint
 - `Auto`: same as `Heat`, but the setpoint cannot be changed by the user (without first changing to `Heat` mode)

** everything else ** is a PRESET - the archetype being Away mode.

For example, if your TCS (an evohome term, aka controller, system, house, location) is in:
 - evohome's **Away** mode, you can't change the setpoints of the zones, so that is `Auto` rather than `Heat`
 - evohome's **Eco/Boost** mode, you can change the zone setpoints, so that is `Heat` rather than `Auto`
 - evohome's **HeatingOff** mode, then it is Off for HA

With the the exception of HeatOff, all evohome modes will map to Auto or Heat - you will need to look at the PRESET to know. (edited) 