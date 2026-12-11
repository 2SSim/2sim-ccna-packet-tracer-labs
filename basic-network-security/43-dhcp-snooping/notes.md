# DHCP Snooping

- **Date:** 2026-12-11
- **Topic area:** Basic Network Security
- **Difficulty:** Easy

## Objective
Make R1 a DHCP server, turn on DHCP snooping on SW1 and SW2 with the uplinks trusted, and check whether a PC can still get an address through both switches.

## Topology
![Starting-state topology: R1 G0/0 to SW1 G0/2, SW1 G0/1 to SW2 G0/1, PC1, PC2 and PC3 on SW2 F0/1 to F0/3, all on 192.168.1.0/24](images/lab43pt1.png)

One LAN, 192.168.1.0/24. R1 connects to SW1, SW1 connects to SW2, and the three PCs connect to SW2. The PCs are DHCP clients and start with no address.

## Starting state:

R1 had its LAN address and nothing else, and no DHCP bindings:

```
R1#show ip interface brief
Interface              IP-Address      OK? Method Status                Protocol 
GigabitEthernet0/0     192.168.1.1     YES manual up                    up 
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

Both switches had an empty DHCP snooping binding table:

```
SW1#show ip dhcp snooping binding
MacAddress          IpAddress        Lease(sec)  Type           VLAN  Interface
------------------  ---------------  ----------  -------------  ----  -----------------
Total number of bindings: 0
```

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

## Key configuration:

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

### Configuring DHCP snooping on SW1 and SW2:

Snooping on for VLAN 1, option 82 insertion off, and the uplink trusted. On SW1, the uplink is G0/2 (towards R1).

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

SW2 got the same commands, but its uplink is G0/1 (towards SW1):

```
SW2(config)#interface gigabitethernet0/1
SW2(config-if)#ip dhcp snooping trust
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

No bindings yet, since no client had asked:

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

SW2's matched, except the trusted interface is G0/1:

```
interface GigabitEthernet0/1
 ip dhcp snooping trust
```

Both binding tables were still empty.

### ipconfig /renew on PC1:

```
C:\>ipconfig /renew

   IP Address......................: 192.168.1.10
   Subnet Mask.....................: 255.255.255.0
   Default Gateway.................: 192.168.1.1
   DNS Server......................: 0.0.0.0
```

**Does it work?** Yes. It worked because my DHCP and DHCP snooping configurations are correct, and DHCP snooping accepted the DHCP traffic from PC1 on the untrusted ports.

```
C:\>ipconfig /all

FastEthernet0 Connection:(default port)

   Physical Address................: 0001.6432.B922
   IPv4 Address....................: 192.168.1.10
   Subnet Mask.....................: 255.255.255.0
   Default Gateway.................: ::
                                     192.168.1.1
   DHCP Servers....................: 192.168.1.1
```

Both switches recorded a binding for PC1, each on a different interface:

```
SW1#show ip dhcp snooping binding
MacAddress          IpAddress        Lease(sec)  Type           VLAN  Interface
------------------  ---------------  ----------  -------------  ----  -----------------
00:01:64:32:B9:22   192.168.1.10     86400       dhcp-snooping  1     GigabitEthernet0/1
Total number of bindings: 1
```

```
SW2#show ip dhcp snooping binding
MacAddress          IpAddress        Lease(sec)  Type           VLAN  Interface
------------------  ---------------  ----------  -------------  ----  -----------------
00:01:64:32:B9:22   192.168.1.10     86400       dhcp-snooping  1     FastEthernet0/1
Total number of bindings: 1
```

```
R1#show ip dhcp binding
IP address       Client-ID/              Lease expiration        Type
                 Hardware address
192.168.1.10     0001.6432.B922           --                     Automatic
```

### PC2 and PC3:

I then ran `ipconfig /renew` on PC2 and PC3 so they'd have their own addresses. PC2 got 192.168.1.11, and PC3 got 192.168.1.12, both with gateway 192.168.1.1 and DHCP server 192.168.1.1.

```
R1#show ip dhcp binding
IP address       Client-ID/              Lease expiration        Type
                 Hardware address
192.168.1.10     0001.6432.B922           --                     Automatic
192.168.1.11     0060.70DB.6A23           --                     Automatic
192.168.1.12     000A.41A6.B60E           --                     Automatic
```

```
SW1#show ip dhcp snooping binding
MacAddress          IpAddress        Lease(sec)  Type           VLAN  Interface
------------------  ---------------  ----------  -------------  ----  -----------------
00:01:64:32:B9:22   192.168.1.10     86400       dhcp-snooping  1     GigabitEthernet0/1
00:60:70:DB:6A:23   192.168.1.11     86400       dhcp-snooping  1     GigabitEthernet0/1
00:0A:41:A6:B6:0E   192.168.1.12     86400       dhcp-snooping  1     GigabitEthernet0/1
Total number of bindings: 3
```

```
SW2#show ip dhcp snooping binding
MacAddress          IpAddress        Lease(sec)  Type           VLAN  Interface
------------------  ---------------  ----------  -------------  ----  -----------------
00:01:64:32:B9:22   192.168.1.10     86400       dhcp-snooping  1     FastEthernet0/1
00:60:70:DB:6A:23   192.168.1.11     86400       dhcp-snooping  1     FastEthernet0/2
00:0A:41:A6:B6:0E   192.168.1.12     86400       dhcp-snooping  1     FastEthernet0/3
Total number of bindings: 3
```

## Things to note
- Only the uplinks are trusted: SW1 G0/2 and SW2 G0/1. SW1's G0/1, the link to SW2, is untrusted.
- Each switch recorded the bindings on the interface where it saw the client: SW2 on each PC's own port, SW1 on G0/1 for all three, since all three PCs sit behind SW2.
- PC1 got 192.168.1.10, the first address after the excluded range. PC2 and PC3 got .11 and .12 in the order I renewed them.
- If DHCP had failed, I think it would be because a Cisco switch with DHCP snooping enabled adds option 82 (the information option) to DHCP Discover messages, and a Cisco router acting as a DHCP server or relay that sees option 82 with a giaddr of 0.0.0.0 treats the message as malformed or spoofed and drops it. I haven't tested it. I prevented that by running `no ip dhcp snooping information option` on both switches.
- A Google search told me I could also run `ip dhcp relay information trusted` on the router interface, or `ip dhcp relay information trust-all` globally on the router. I haven't tested either.
- Other things that could stop a Discover from reaching the server: DHCP snooping rate limiting, which err-disables the interface when the limit is exceeded (I didn't configure it in this lab), or DHCP or DHCP snooping not being configured properly.
