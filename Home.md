## Welcome to the **ramses_cc** wiki!

> **Note:** some of these pages may be dated: YMMV! _Please update anything that you think could be corrected / improved._

## Overview
This is a HA custom component that works with some Honeywell RF-based systems such as **Evohome**, **Sundial**, **Hometronic**, and many others. 

HVAC systems from **Orcon**, **Nuaire**, **Vasco**, **ClimaRad** and **Itho Daalderop** are also known to use the RAMSES II protocol.

It requires a serial-to-RF device, either a Honeywell HGI80 (rare, expensive), or a [USB dongle](https://indalo-tech.onlineweb.shop/product/ssm-d2) running [evofw3](https://github.com/ghoti57/evofw3) (more features, recommended).

It uses the [ramses_rf](https://github.com/zxdavb/ramses_rf) client library to decode the RAMSES II (Room Apartment Manager System Engineering Specification) protocol used by these devices. Note that other systems, such as HVAC, also use this protocol, YMMV.

The forum for help/feedback is: https://community.home-assistant.io/t/honeywell-evohome-via-rf-hgi80-hgs80/151584

For CH/DHW-based systems, the simplest way to know if it will work with your (868 MHz-based) system is to identify the box connected to your heat source equivalent to one of (there will be other systems that also work):
 - R8810A: OpenTherm Bridge
 - BDR91A: Wireless Relay
 - HC60NG: Wireless Relay (older hardware version)

For HVAC systems, anything based upon an Airios chip will do.

