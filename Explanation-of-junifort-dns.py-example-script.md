The [``junifort-dns.py``](https://github.com/logicvein/NetLD-SDK/blob/master/Examples/Python/junifort-dns.py) script was created for a specific customer, and solves a specific need.  As an example script, it demonstrates the use of several different SDK APIs and capabilities, but this page will focus on how it is used.

#### The Problem Statement
The customer wished to have a mechanism to update the DNS servers across their Juniper ScreenOS and Fortinet devices, en mass.

Prior to doing so, the customer wanted to execute several commands to obtain the existing DNS settings, as well as the IP address of the centralized management server, and export the result to an Excel spreadsheet.

The provided commands (and example output) to collect the centralized management server for Juniper ScreenOS and Fortinet devices are:

**Juniper**
```
ssg-> get nsm | i server
<Primary server> host: <MGR-IP>, port: 7800, src-interface: ethernet0/0
```
**Fortinet**
```
Fortinet # show | grep 'set fmg'
set fmg "<MGR-IP>"
```
