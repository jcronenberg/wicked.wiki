# NAME

ifcfg-vxlan - Virtual eXtended LAN interface configuration

# SYNOPSIS

**/etc/sysconfig/network/ifcfg-\***

# VXLANs

To setup a vxlan interface, you need a configuration file that contains
the following variable set to **yes**:

  - **VXLAN { yes | no }**  

It may contain also the following options:

  - **VXLAN\_ID { 0..16777215 }**  
    Specifies the VXLAN Network Identifier (Segment Identifier).

<!-- end list -->

  - **VXLAN\_DEVICE { \<name\> }**  
    Specifies the link device name to use for tunnel endpoint
    communication.

<!-- end list -->

  - **VXLAN\_REMOTE\_IP { \<IPv4\> | \<IPv6\> }**  
    Specifies the unicast or multicast destination IP address. A
    multicast address requires a link device in via **VXLAN\_DEVICE**.

<!-- end list -->

  - **VXLAN\_LOCAL\_IP { \<IPv4\> | \<IPv6\> }**  
    Specifies source IP address to use in outgoing packets.

<!-- end list -->

  - **VXLAN\_DST\_PORT { 0..65535 }**  
    The UDP destination port of the remote tunnel endpoint. IANA
    assigned port is 4789 while the linux kernel is using port 8472.

<!-- end list -->

  - **VXLAN\_SRC\_PORT\_LOW { 0..65535 }**  

  - **VXLAN\_SRC\_PORT\_HIGH { 0..65535 }**  
    The UDP source port range to use in communication with tunnel
    endpoint.

<!-- end list -->

  - **VXLAN\_TTL { 0..255 }**  
    The TTL aka hop-limit for to use in outgoing packets.

<!-- end list -->

  - **VXLAN\_TOS { 0..255 }**  
    The TOS to set in outgoing packets.

<!-- end list -->

  - **VXLAN\_AGEING { 0 | \<secs\> }**  
    Lifetime in seconds of the FDB entries in the kernel.

<!-- end list -->

  - **VXLAN\_MAX\_ADDRS { 0 | \<max\> }**  
    Maximal number of addresses/entries in the FDB.

<!-- end list -->

  - **VXLAN\_LEARNING { yes | no }**  
    Disables to not learn unknown source link layer address.

<!-- end list -->

  - **VXLAN\_PROXY { yes | no }**  
    Enables ARP/NDP proxy.

<!-- end list -->

  - **VXLAN\_RSC { yes | no }**  
    Enables route short circuit.

<!-- end list -->

  - **VXLAN\_L2MISS { yes | no }**  
    Enables netlink link-layer address miss notification generation.

<!-- end list -->

  - **VXLAN\_L3MISS { yes | no }**  
    Enables netlink ip address miss notification generation.

<!-- end list -->

  - **VXLAN\_UDP\_CSUM { yes | no }**  
    Enables to calculate UDP checksums.

<!-- end list -->

  - **VXLAN\_UDP6\_ZERO\_CSUM\_TX { yes | no }**  
    Enables to calculate UDP checksums.

<!-- end list -->

  - **VXLAN\_UDP6\_ZERO\_CSUM\_RX { yes | no }**  
    Specified if UDP checksums are received.

<!-- end list -->

  - **VXLAN\_REM\_CSUM\_TX { yes | no }**  
    Enables/disables transmit checksum offloading.

<!-- end list -->

  - **VXLAN\_REM\_CSUM\_RX { yes | no }**  
    Enables/disables receive checksum offloading.

<!-- end list -->

  - **VXLAN\_REM\_CSUM\_PARTIAL { yes | no }**  
    Disables partial gro checksum handling.

<!-- end list -->

  - **VXLAN\_COLLECT\_METADATA { yes | no }**  
    Whether to collect metadata on external control plane of internal
    FDB.

<!-- end list -->

  - **VXLAN\_GBP { yes | no }**  
    Enables Group Policy extension.

An ifcfg- file for the interface specified by **VXLAN\_DEVICE** must
also be provided. In the most basic case, it should at least contain
STARTMODE='auto'.

The rest of the VXLAN interface IP and routes configuration do not
differ from ordinary interfaces. See also *man ifcfg* and *man routes*
for details.

# EXAMPLES

  - Sets up *vxlan0* vxlan interface on top of **eth0**:  

*ifcfg-vxlan0*

``` 
   STARTMODE='auto'
   VXLAN='yes'
   IPADDR='192.168.3.27/24'
```

  - Sets up *vxlan0* vxlan interface with an ID/VNI 1 and linked to the
    **eth0** device:  

*ifcfg-vxlan0*

``` 
   STARTMODE='auto'
   VXLAN='yes'
   VXLAN_DEVICE='eth0'
```

# COPYRIGHT

Copyright (C) 2017 SUSE LINUX, Nuernberg, Germany.

# BUGS

Please report bugs as described at \<@PACKAGE\_BUGREPORT@\>

# AUTHORS

    Marius Tomaschewski

# SEE ALSO

**ifcfg**(5), **routes**(5), **wicked**(8).
