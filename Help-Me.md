## Something is wrong with my system/configuration:

### Is your `known_list` configuration correct? 

The device id of:
 - your devices, 
 - _all_ your devices (includes your gateway), and 
 - _nothing but_ your devices 

... _must_ be in the `known_list`, _before_ you set `enforce_known_list: true`.

> Your gateway device id starts with `18:` but is _not_ `18:000730` - that is a sentinel value.

### Is your **schema** correct? 

For **evohome** (CH/DHW) systems, only:
 - the controller (and only if it is a zone sensor) and 
 - the OTB (if you have one) 

... should be in the schema - very rarely, there are exceptions to this rule.

For HVAC, it can be useful to add them to the schema as orphans.