On this page, different deployment scenarios are collected, in hope to be useful in the discussion of finding which means of discovery to recommend in which scenarios.

"Opportunistic RDs" are a use case described in [resource-directory-extensions](https://tools.ietf.org/html/draft-amsuess-core-resource-directory-extensions-01).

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