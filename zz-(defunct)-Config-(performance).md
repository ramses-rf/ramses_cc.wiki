## Improving Performance
To maximize the performance of **ramses_cc**, the following is strongly recommended:

### Enable Caching
**ramses_cc** will regularly save the latest schema and state (packets). You have the option of restoring them upon startup of Home Assistant.
```yaml
ramses_cc:
  restore_cache:
    restore_schema: true
    restore_state: true
```

It is strongly advised not to keep this disabled:
 - it will restore the system schema, which will save on discovery, and prevent exceeding the RF duty cycle; it will remove any reliance upon eavesdropping, which can be flakey
 - it will restore any sensor state data, which is especially useful for some sensors, especially those with batteries, who wont respond to an RQ, and/or which may send some state data only once a day

> **NOTE:** If you add or remove a zone, or move/add/remove a device, you must rebuild the state cache from scratch (see below).

### Troubleshooting
Only if you have a problem with **ramses_cc**, would you then disable it and reboot HA. The system should hopefully start OK

Then immediately re-enable it, ready for the next restart of HA (the system will then maintain a cache of schema & state for that time).