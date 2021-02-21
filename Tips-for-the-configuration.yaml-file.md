### The Problem
Evohome (and the other Honeywell-RF products supported here) use the RAMSES-II protocol. Unfortunately, RAMSES-II is based upon RF, a relatively error-prone medium and has almost no facility for detecting/rejecting invalid packets.

Here is an example of such a packet, which is obviously invalid (it has 3 device addresses):
```
2021-02-21T09:27:48.425589 056 RP --- 13:237335 01:000730 01:123456 0008 002 000E
```
**evohome_rf** has no problem rejecting these.

Here is an example of a similar packet, which is not obviously invalid (although I'd be instantly, highly, suspicious):
```
2021-02-21T09:27:48.417123 056 RQ --- 01:000730 13:237335 --:------ 0008 002 00
2021-02-21T09:27:48.425589 056 RP --- 13:237335 01:000730 --:------ 0008 002 000E
```
What has happened is that the address of the source in the first packet is corrupt, and the response could cause a `CorruptStateError` (in the case, a relay has appeared to have 'moved' to another controller).

The problem is that the packets *could* be valid/correct - there is not way to know with 100% confidence.

Similar issues also occur at the payload level where corrupted, but ostensibly valid, payload can play havoc.

### Mitigating the Problem
There are several things you can do to help **evohome_rf** improve your experience with RAMSES-II, by increasing the number of packets it can detect as invalid.   This is done through using:
 - a `schema`
 - the `max_zones` parameter
 - an `allow_list` 

```text
evohome_cc:
  serial_port: /dev/ttyUSB1
  config:
    enforce_allowlist: True
    max_zones: 16
  schema:
    controller: 01:145038
  allow_list:
    - 01:145038
    - 04:056053
    - 04:056057
   ...
```

### Schema
...

### Max Zones
...

### Allow List



Where required, use a more complete schema (instructions for this will follow).

The next version of **evohome_cc** will include **allow_list:** (white list) functionality, and this will be recommended too (RF is relatively unreliable, and spurious IDs are often seen, which cause issues).