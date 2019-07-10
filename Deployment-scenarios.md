On this page, different deployment scenarios are collected, in hope to be useful in the discussion of finding which means of discovery to recommend in which scenarios.

Managed networks
================

in which the devices are preconfigured for that particular deployment scenario

(From -23):

```
   o  In managed networks with border routers that need stand-alone
      operation, the RDAO option is recommended (e.g. operational phase
      described in Section 3.6).

   o  In managed networks without border router (no Internet services
      available), the use of a preconfigured anycast address is
      recommended (e.g. installation phase described in Section 3.6)
```

Semi-managed networks
=====================

for lack of a better term: Networks with managed infrastructure but devices being brought in in an uncoordinated fashion, eg. campus networks

* Devices receive RDAOs
* Devices find the the RD using the "All CoRE Resource Directories" multicast address
  * Can the network keep nodes from joining that group?

Home networks
=============

* Routers may ship an RD like they ship a DHCP server
* opportunistic RDs

Ad-hoc networks
===============

a la "opening an access point from my phone"

* opportunistic RDs

Opportunistic RDs
=================

(This was planned for [resource-directory-extensions](https://tools.ietf.org/html/draft-amsuess-core-resource-directory-extensions-00) but is described here for the time being)

Devices that can't claim to be central to the network but capable enough to do it may run an "opportunistic RD": Try listening for an RDAO and asking on All CoRE Resource Directories, and of nobody answers, start and RD and announce themselves. They should poll for RDs regularly, find a leader and might even want to forward their own registrations.