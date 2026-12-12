# Dynamic ARP Inspection

- **Date:** 2026-12-12
- **Topic area:** Basic Network Security
- **Difficulty:** Easy

## Objective
Make R1 a DHCP server, turn on DHCP snooping on SW1 and SW2, then configure Dynamic ARP Inspection (DAI) on both switches with all the extra validation checks on and the ports facing the router and the other switch trusted.

## Topology
![Starting-state topology: R1 G0/0 to SW1 G0/2, SW1 G0/1 to SW2 G0/1, PC1, PC2 and PC3 on SW2 F0/1 to F0/3, all on 192.168.1.0/24](images/lab44pt1.png)

One LAN, 192.168.1.0/24. R1 connects to SW1, SW1 connects to SW2, and the three PCs connect to SW2. The PCs are DHCP clients and start with no address.


## Starting state

R1 had its LAN address, a loopback of 8.8.8.8/32 that was already configured, and no DHCP bindings:

```
R1#show ip interface brief
Interface              IP-Address      OK? Method Status                Protocol 
GigabitEthernet0/0     192.168.1.1     YES manual up                    up 
Loopback0              8.8.8.8         YES manual up                    up 
```

```
R1#show ip dhcp binding
IP address       Client-ID/              Lease expiration        Type
                 Hardware address
R1#
```

Interfaces up on the switches:

```
SW1#show ip interface brief
Interface              IP-Address      OK? Method Status                Protocol 
GigabitEthernet0/1     unassigned      YES manual up                    up 
GigabitEthernet0/2     unassigned      YES manual up                    up 
```

```
SW2#show ip interface brief
Interface              IP-Address      OK? Method Status                Protocol 
FastEthernet0/1        unassigned      YES manual up                    up 
FastEthernet0/2        unassigned      YES manual up                    up 
FastEthernet0/3        unassigned      YES manual up                    up 
GigabitEthernet0/1     unassigned      YES manual up                    up 
```

SW2's G0/2 was down. Neither switch had any DHCP snooping bindings or DAI configured:

```
SW1#show ip dhcp snooping binding
MacAddress          IpAddress        Lease(sec)  Type           VLAN  Interface
------------------  ---------------  ----------  -------------  ----  -----------------
Total number of bindings: 0
```

```
SW1#show ip arp inspection

Source Mac Validation      : Disabled
Destination Mac Validation : Disabled
IP Address Validation      : Disabled
No active or enabled vlans on switch.
```

SW2 showed the same two outputs.

PC1 had no IPv4 address (PC2 and PC3 were the same apart from their MACs):

```
C:\>ipconfig /all

FastEthernet0 Connection:(default port)

   Physical Address................: 0001.6432.B922
   IPv4 Address....................: 0.0.0.0
   Subnet Mask.....................: 0.0.0.0
   Default Gateway.................: ::
                                     0.0.0.0
   DHCP Servers....................: 0.0.0.0
```

## Key configuration

### R1 as a DHCP server:

Exclude 192.168.1.1 to 192.168.1.9, with R1 as the default gateway.

```
R1#configure terminal
R1(config)#ip dhcp excluded-address 192.168.1.1 192.168.1.9
R1(config)#ip dhcp pool POOL1
R1(dhcp-config)#network 192.168.1.0 255.255.255.0
R1(dhcp-config)#default-router 192.168.1.1
R1(dhcp-config)#exit
R1(config)#exit
```

### Configuring DHCP snooping on SW1:

Snooping on for VLAN 1, option 82 insertion off, and the port towards R1 trusted.

```
SW1#configure terminal
SW1(config)#ip dhcp snooping
SW1(config)#ip dhcp snooping vlan 1
SW1(config)#no ip dhcp snooping information option
SW1(config)#interface gigabitethernet0/2
SW1(config-if)#ip dhcp snooping trust
SW1(config-if)#exit
SW1(config)#exit
```

### Configuring DHCP snooping on SW2:

The same commands, but the trusted port is G0/1, the uplink towards SW1.

```
SW2#configure terminal
SW2(config)#ip dhcp snooping
SW2(config)#ip dhcp snooping vlan 1
SW2(config)#no ip dhcp snooping information option
SW2(config)#interface gigabitethernet0/1
SW2(config-if)#ip dhcp snooping trust
SW2(config-if)#exit
SW2(config)#exit
```

### DAI config on SW1:

DAI is enabled for VLAN 1 with all three extra validation checks, and both of SW1's connected ports (the router and the other switch) are trusted.

```
SW1#configure terminal
SW1(config)#ip arp inspection vlan 1
SW1(config)#ip arp inspection validate ip src-mac dst-mac
SW1(config)#interface range gigabitethernet0/1 - 2
SW1(config-if-range)#ip arp inspection trust
SW1(config-if-range)#exit
SW1(config)#exit
```

### DAI config on SW2:

The same, but only G0/1 (towards SW1) is trusted.

```
SW2#configure terminal
SW2(config)#ip arp inspection vlan 1
SW2(config)#ip arp inspection validate ip src-mac dst-mac
SW2(config)#interface gigabitethernet0/1
SW2(config-if)#ip arp inspection trust
SW2(config-if)#exit
SW2(config)#exit
```

## Verification

### R1's DHCP config:

```
ip dhcp excluded-address 192.168.1.1 192.168.1.9
!
ip dhcp pool POOL1
 network 192.168.1.0 255.255.255.0
 default-router 192.168.1.1
```

```
R1#show ip dhcp binding
IP address       Client-ID/              Lease expiration        Type
                 Hardware address
R1#
```

### DHCP snooping on the switches:

SW1's running-config:

```
ip dhcp snooping vlan 1
no ip dhcp snooping information option
ip dhcp snooping
!
interface GigabitEthernet0/2
 ip dhcp snooping trust
```

```
SW1#show ip dhcp snooping
Switch DHCP snooping is enabled
DHCP snooping is configured on following VLANs:
1
Insertion of option 82 is disabled
Option 82 on untrusted port is not allowed
Verification of hwaddr field is enabled
Interface                  Trusted    Rate limit (pps)
-----------------------    -------    ----------------
GigabitEthernet0/2         yes        unlimited       
```

SW2 matched, except the trusted interface is G0/1:

```
SW2#show ip dhcp snooping
Interface                  Trusted    Rate limit (pps)
-----------------------    -------    ----------------
GigabitEthernet0/1         yes        unlimited       
```

Both binding tables were still empty (`Total number of bindings: 0`).

### DAI on SW1:

SW1's running-config:

```
ip arp inspection vlan 1
ip arp inspection validate src-mac dst-mac ip
!
interface GigabitEthernet0/1
 ip arp inspection trust
!
interface GigabitEthernet0/2
 ip arp inspection trust
 ip dhcp snooping trust
```

```
SW1#show ip arp inspection

Source Mac Validation      : Enabled
Destination Mac Validation : Enabled
IP Address Validation      : Enabled

 Vlan     Configuration    Operation   ACL Match          Static ACL
 ----     -------------    ---------   ---------          ----------
    1     Enabled          Active

 Vlan     ACL Logging      DHCP Logging      Probe Logging
 ----     -----------      ------------      -------------
    1     Deny             Deny              Off
```

All the counters for VLAN 1 (forwarded, dropped, DHCP drops, ACL drops, permits and the validation failures) were 0.

```
SW1#show ip arp inspection interfaces
Interface        Trust State     Rate(pps)    Burst Interval
---------------  -----------     ---------    --------------
Fa0/1            Untrusted              15                 1
Gig0/1           Trusted                15                 1
Gig0/2           Trusted                15                 1
```

Fa0/2 to Fa0/24 matched Fa0/1 (Untrusted, 15, 1).

### DAI on SW2:

SW2's running-config:

```
ip arp inspection vlan 1
ip arp inspection validate src-mac dst-mac ip
!
interface GigabitEthernet0/1
 ip arp inspection trust
 ip dhcp snooping trust
```

`show ip arp inspection` matched SW1's: all three validation checks Enabled, VLAN 1 Enabled and Active, ACL Logging and DHCP Logging both Deny, and all the counters at 0.

```
SW2#show ip arp inspection interfaces
Interface        Trust State     Rate(pps)    Burst Interval
---------------  -----------     ---------    --------------
Fa0/1            Untrusted              15                 1
Gig0/1           Trusted                15                 1
Gig0/2           Untrusted              15                 1
```

Fa0/2 to Fa0/24 matched Fa0/1.

## Things to note
- This lab was only to practice and get used to the configs. I didn't test any DAI functionality. No PC requested an address, so R1 has no bindings, both switches have no snooping bindings, and every DAI counter is still 0.
- I typed the validation keywords as `ip src-mac dst-mac`, but the running-config shows them as `src-mac dst-mac ip`.
- SW1's G0/1 is trusted for DAI but not for DHCP snooping. Only G0/2 is trusted for DHCP snooping on SW1, and only G0/1 on SW2.
- The trusted ports still show a rate limit of 15 pps in `show ip arp inspection interfaces`, the same as the untrusted ports. I think real Cisco devices don't rate-limit trusted ports by default and Packet Tracer does it differently, but I haven't checked that.
