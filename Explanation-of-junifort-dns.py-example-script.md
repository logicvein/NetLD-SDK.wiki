The [``junifort-dns.py``](https://github.com/logicvein/NetLD-SDK/blob/master/Examples/Python/junifort-dns.py) script was created for a specific customer, and solves a specific need.  As an example script, it demonstrates the use of several different SDK APIs and capabilities, but this page will focus on how it is used.

### The Problem Statement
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
Fortinet# show | grep 'set fmg'
set fmg "<MGR-IP>"
```
The provides command (and example output) to collect the current DNS servers for Juniper ScreenOS and Fortinet devices are:

**Juniper**
```
ssg-> get conf | i "host dns[1-3]"
set dns host dns1 <DNS-X1>
set dns host dns2 <DNS-X2>
set dns host dns3 <DNS-X3>
```
**Fortinet**
```
Fortinet# Config global

Fortinet# Config system dns

Fortinet# Get
primary             : <DNS-X1>
secondary           : <DNS-X2>
domain              :
ip6-primary         : ::
ip6-secondary       : ::
dns-cache-limit     : 5000
dns-cache-ttl       : 1800
cache-notfound-responses: disable
source-ip           : 0.0.0.0
...
```

### Target Device Input
In order to execute these commands, the list of target devices must be provided to NetLD.  The format chosen for input is also an Excel (.xlsx) file.  The provided Excel file should have the target IP addresses in the A-column (A1:An).

Our image of how this target list can most easily be generated is though an Excel inventory export from within NetLD.  In the scenario depicted in the screenshot below, Juniper ScreenOS and FortiGate devices were previously *tagged* in NetLD with "ScreenOS" and "Fortinet" tags respectively.  By selecting these two tags with the "or" operator, the inventory can be narrowed down to only candidate target devices.  The target devices can then be exported to Excel selecting the *"Export inventory as Excel file..."* menu item.

![](https://raw.githubusercontent.com/wiki/logicvein/NetLD-SDK/images/junifort-search.png)

Unfortunately, NetLD exports inventory as an Excel *.xls* file while Python can only read *.xlsx* files.  The Excel file should be opened and re-saved as a *.xlsx* file by the user.

The exported Excel file resembles the following:
![](https://raw.githubusercontent.com/wiki/logicvein/NetLD-SDK/images/junifort-excel1.png)

With a candidate list of devices we are now ready to execute the above commands, parse the results, and export a new Excel file.  The Excel output desired by the customer contains the management server IP address as well as the DNS servers.  NetLD has its own requirements in order to be able to utilize the Excel spreadsheet to update device settings later.  NetLD's requirements are simply the target device *IP address* and managed *network*.

The Excel file exported by the ``junifort-dns.py`` script resembles the following:
![](https://raw.githubusercontent.com/wiki/logicvein/NetLD-SDK/images/junifort-excel2.png)

### Generating a DNS Settings Excel