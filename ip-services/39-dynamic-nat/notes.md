# Dynamic NAT

- **Date:** 2026-12-08
- **Topic area:** IP services (dynamic NAT with a pool, PAT with overload)
- **Difficulty:** Easy

## Objective
Configure dynamic NAT on R1 with a pool of two public addresses, see what happens when three PCs try to use it, then clear it, remove it, and switch to PAT using R1's own public address.

## Topology
![Starting-state topology with PC1, PC2 and PC3 connected to SW1, R1 to the right of SW1, a cloud labelled INTERNET and the server 8.8.8.8 on the far right, all links green](images/lab39pt1.png)

A LAN on 172.16.0.0/24 with three PCs behind SW1 and R1. R1 connects to a device labelled INTERNET, which connects to the server 8.8.8.8. The screenshot was taken in the starting state.


## Starting state
Everything was preconfigured. R1 had a default route to INTERNET, and INTERNET had a static route for 100.0.0.0/24 back to R1.

```
R1#show ip route
Gateway of last resort is 203.0.113.2 to network 0.0.0.0
C       172.16.0.0/24 is directly connected, GigabitEthernet0/1
L       172.16.0.254/32 is directly connected, GigabitEthernet0/1
C       203.0.113.0/30 is directly connected, GigabitEthernet0/0
L       203.0.113.1/32 is directly connected, GigabitEthernet0/0
S*   0.0.0.0/0 [1/0] via 203.0.113.2
```

```
INTERNET#show ip route
Gateway of last resort is not set
C       8.8.8.0/24 is directly connected, GigabitEthernet0/1
L       8.8.8.1/32 is directly connected, GigabitEthernet0/1
S       100.0.0.0/24 [1/0] via 203.0.113.1
C       172.217.175.238/32 is directly connected, Loopback0
C       203.0.113.0/30 is directly connected, GigabitEthernet0/0
L       203.0.113.2/32 is directly connected, GigabitEthernet0/0
```

The server 8.8.8.8 runs DNS, with a single A record: `google.com` is 172.217.175.238, the address on INTERNET's loopback.

`show ip nat translations` and `show ip nat statistics` printed nothing on R1 or INTERNET.

I pinged R1's WAN address and INTERNET's address from each PC. R1's address answered and INTERNET's did not.

| From | `ping 203.0.113.1` | `ping 203.0.113.2` |
|---|---|---|
| PC1 | 4/4, TTL 255 | 0/4, 100% loss |
| PC2 | 4/4, TTL 255 | 0/4, 100% loss |
| PC3 | 4/4, TTL 255 | 0/4, 100% loss |

```
PC1: C:\> ping 203.0.113.2

Pinging 203.0.113.2 with 32 bytes of data:

Request timed out.
Request timed out.
Request timed out.
Request timed out.

Ping statistics for 203.0.113.2:
    Packets: Sent = 4, Received = 0, Lost = 4 (100% loss),
```

## Key configuration

### Dynamic NAT config on R1:

G0/1 faces the LAN, so it is the inside interface. G0/0 faces INTERNET, so it is the outside interface. Access list 1 picks the addresses to translate (all of 172.16.0.0/24), and the pool has two addresses from 100.0.0.0/24.

```
R1(config)# interface gigabitethernet0/1
R1(config-if)# ip nat inside
R1(config-if)# interface gigabitethernet0/0
R1(config-if)# ip nat outside
R1(config-if)# exit
R1(config)# access-list 1 permit 172.16.0.0 0.0.0.255
R1(config)# access-list 1 deny any
R1(config)# ip nat pool POOL1 100.0.0.1 100.0.0.2 netmask 255.255.255.0
R1(config)# ip nat inside source list 1 pool POOL1
R1(config)# exit
```

### Remove dynamic NAT and switch to PAT:

I cleared the translations, then tried to remove the pool, and it was refused. I removed the `ip nat inside source` line first, then the pool, and then added PAT using G0/0's address with `overload`.

```
R1# clear ip nat translation *
R1# configure terminal
R1(config)# no ip nat pool POOL1 100.0.0.1 100.0.0.2 netmask 255.255.255.0
%Pool POOL1 in use, cannot destroy
R1(config)# no ip nat inside source list 1 pool POOL1
R1(config)# no ip nat pool POOL1 100.0.0.1 100.0.0.2 netmask 255.255.255.0
R1(config)# ip nat inside source list 1 interface gigabitethernet0/0 overload
R1(config)# exit
```

## Verification

### Dynamic NAT:

Cropped to the relevant lines of the running config:

```
R1#show running-config
interface GigabitEthernet0/0
 ip address 203.0.113.1 255.255.255.252
 ip nat outside
interface GigabitEthernet0/1
 ip address 172.16.0.254 255.255.255.0
 ip nat inside
ip nat pool POOL1 100.0.0.1 100.0.0.2 netmask 255.255.255.0
ip nat inside source list 1 pool POOL1
access-list 1 permit 172.16.0.0 0.0.0.255
access-list 1 deny any
```

Before any traffic, the translation table printed nothing and the statistics showed the pool with nothing allocated:

```
R1#show ip nat statistics
Total translations: 0 (0 static, 0 dynamic, 0 extended)
Outside Interfaces: GigabitEthernet0/0
Inside Interfaces: GigabitEthernet0/1
Hits: 0  Misses: 0
Expired translations: 0
Dynamic mappings:
-- Inside Source
access-list 1 pool POOL1 refCount 0
 pool POOL1: netmask 255.255.255.0
       start 100.0.0.1 end 100.0.0.2
       type generic, total addresses 2 , allocated 0 (0%), misses 0
```

### Pinging google.com from PC1, PC2 and PC3:

I pinged from PC1 and PC2 first, then from PC3.

| PC | Result | TTL | First reply time |
|---|---|---|---|
| PC1 | 4/4, 0% loss | 254 | 16ms |
| PC2 | 4/4, 0% loss | 254 | 1ms |
| PC3 | failed, name not resolved | none | none |

```
PC1: C:\> ping google.com

Pinging 172.217.175.238 with 32 bytes of data:

Reply from 172.217.175.238: bytes=32 time=16ms TTL=254
Reply from 172.217.175.238: bytes=32 time<1ms TTL=254
Reply from 172.217.175.238: bytes=32 time<1ms TTL=254
Reply from 172.217.175.238: bytes=32 time<1ms TTL=254

Ping statistics for 172.217.175.238:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
```

PC3's ping did not get as far as sending echo requests:

```
PC3: C:\> ping google.com
Ping request could not find host google.com. Please check the name and try again.
```

The ping failed because the pool only has two usable public addresses, and PC1 and PC2 were already using both.

The translation table on R1 right after the pings. All of PC1's entries use 100.0.0.1 and all of PC2's use 100.0.0.2:

```
R1#show ip nat translations
Pro  Inside global     Inside local       Outside local      Outside global
icmp 100.0.0.1:10      172.16.0.1:10      172.217.175.238:10 172.217.175.238:10
icmp 100.0.0.1:11      172.16.0.1:11      172.217.175.238:11 172.217.175.238:11
icmp 100.0.0.1:12      172.16.0.1:12      172.217.175.238:12 172.217.175.238:12
icmp 100.0.0.1:9       172.16.0.1:9       172.217.175.238:9  172.217.175.238:9
icmp 100.0.0.2:10      172.16.0.2:10      172.217.175.238:10 172.217.175.238:10
icmp 100.0.0.2:11      172.16.0.2:11      172.217.175.238:11 172.217.175.238:11
icmp 100.0.0.2:12      172.16.0.2:12      172.217.175.238:12 172.217.175.238:12
icmp 100.0.0.2:9       172.16.0.2:9       172.217.175.238:9  172.217.175.238:9
udp 100.0.0.1:1025     172.16.0.1:1025    8.8.8.8:53         8.8.8.8:53
udp 100.0.0.2:1025     172.16.0.2:1025    8.8.8.8:53         8.8.8.8:53
```

I checked the table a few times. The ICMP entries expired first, and the UDP DNS entries stayed until they expired a little later. Two of the checks:

```
R1#show ip nat translations
Pro  Inside global     Inside local       Outside local      Outside global
icmp 100.0.0.2:11      172.16.0.2:11      172.217.175.238:11 172.217.175.238:11
icmp 100.0.0.2:12      172.16.0.2:12      172.217.175.238:12 172.217.175.238:12
udp 100.0.0.1:1025     172.16.0.1:1025    8.8.8.8:53         8.8.8.8:53
udp 100.0.0.2:1025     172.16.0.2:1025    8.8.8.8:53         8.8.8.8:53

R1#show ip nat translations
Pro  Inside global     Inside local       Outside local      Outside global
udp 100.0.0.1:1025     172.16.0.1:1025    8.8.8.8:53         8.8.8.8:53
udp 100.0.0.2:1025     172.16.0.2:1025    8.8.8.8:53         8.8.8.8:53
```

After a few more checks, the table printed nothing. This is the statistics output from when only the two UDP entries were left:

```
R1#show ip nat statistics
Total translations: 2 (0 static, 2 dynamic, 2 extended)
Outside Interfaces: GigabitEthernet0/0
Inside Interfaces: GigabitEthernet0/1
Hits: 10  Misses: 14
Expired translations: 8
Dynamic mappings:
-- Inside Source
access-list 1 pool POOL1 refCount 2
 pool POOL1: netmask 255.255.255.0
       start 100.0.0.1 end 100.0.0.2
       type generic, total addresses 2 , allocated 0 (0%), misses 4
```

### PAT:

Cropped to the relevant lines of the running config. The interface roles and access list 1 were still there, and the pool was gone.

```
R1#show running-config
interface GigabitEthernet0/0
 ip nat outside
interface GigabitEthernet0/1
 ip nat inside
ip nat inside source list 1 interface GigabitEthernet0/0 overload
access-list 1 permit 172.16.0.0 0.0.0.255
access-list 1 deny any
```

The translation table printed nothing, and there were no dynamic mappings listed:

```
R1#show ip nat statistics
Total translations: 0 (0 static, 0 dynamic, 0 extended)
Outside Interfaces: GigabitEthernet0/0
Inside Interfaces: GigabitEthernet0/1
Hits: 10  Misses: 14
Expired translations: 10
Dynamic mappings:
```

### Pinging google.com from each PC after PAT config:

All three PCs got replies.

| PC | Result | TTL | Reply times |
|---|---|---|---|
| PC1 | 4/4, 0% loss | 254 | all under 1ms |
| PC2 | 4/4, 0% loss | 254 | all under 1ms |
| PC3 | 4/4, 0% loss | 254 | all under 1ms |

```
PC3: C:\> ping google.com

Pinging 172.217.175.238 with 32 bytes of data:

Reply from 172.217.175.238: bytes=32 time<1ms TTL=254
Reply from 172.217.175.238: bytes=32 time<1ms TTL=254
Reply from 172.217.175.238: bytes=32 time<1ms TTL=254
Reply from 172.217.175.238: bytes=32 time<1ms TTL=254

Ping statistics for 172.217.175.238:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
```

The translation table on R1 straight after the pings. A second check right after was identical.

```
R1#show ip nat translations
Pro  Inside global     Inside local       Outside local      Outside global
icmp 203.0.113.1:1024  172.16.0.2:13      172.217.175.238:13 172.217.175.238:1024
icmp 203.0.113.1:1025  172.16.0.2:14      172.217.175.238:14 172.217.175.238:1025
icmp 203.0.113.1:1026  172.16.0.2:15      172.217.175.238:15 172.217.175.238:1026
icmp 203.0.113.1:1027  172.16.0.2:16      172.217.175.238:16 172.217.175.238:1027
icmp 203.0.113.1:10    172.16.0.3:10      172.217.175.238:10 172.217.175.238:10
icmp 203.0.113.1:11    172.16.0.3:11      172.217.175.238:11 172.217.175.238:11
icmp 203.0.113.1:12    172.16.0.3:12      172.217.175.238:12 172.217.175.238:12
icmp 203.0.113.1:13    172.16.0.1:13      172.217.175.238:13 172.217.175.238:13
icmp 203.0.113.1:14    172.16.0.1:14      172.217.175.238:14 172.217.175.238:14
icmp 203.0.113.1:15    172.16.0.1:15      172.217.175.238:15 172.217.175.238:15
icmp 203.0.113.1:16    172.16.0.1:16      172.217.175.238:16 172.217.175.238:16
icmp 203.0.113.1:9     172.16.0.3:9       172.217.175.238:9  172.217.175.238:9
udp 203.0.113.1:1024   172.16.0.2:1026    8.8.8.8:53         8.8.8.8:53
udp 203.0.113.1:1025   172.16.0.3:1026    8.8.8.8:53         8.8.8.8:53
udp 203.0.113.1:1026   172.16.0.1:1026    8.8.8.8:53         8.8.8.8:53
```

All three PCs share one inside global address, R1's G0/0 address 203.0.113.1, and each entry has a different inside global port. The three UDP DNS entries have the same inside local port, 1026, and got 1024, 1025 and 1026. I think that's why the ports are different, but I haven't tested it.

A later check showed only the UDP entries, and then the statistics:

```
R1#show ip nat translations
Pro  Inside global     Inside local       Outside local      Outside global
udp 203.0.113.1:1024   172.16.0.2:1026    8.8.8.8:53         8.8.8.8:53
udp 203.0.113.1:1025   172.16.0.3:1026    8.8.8.8:53         8.8.8.8:53
udp 203.0.113.1:1026   172.16.0.1:1026    8.8.8.8:53         8.8.8.8:53

R1#show ip nat statistics
Total translations: 3 (0 static, 3 dynamic, 3 extended)
Outside Interfaces: GigabitEthernet0/0
Inside Interfaces: GigabitEthernet0/1
Hits: 25  Misses: 29
Expired translations: 22
Dynamic mappings:
```

## Things to note
- The table only ever showed `icmp` and `udp` entries for the dynamic mappings. The `---` entries I saw for the static mappings in the [previous lab](.../ip-services/38-static-nat/notes.md) never appeared here.
- The pool line in `show ip nat statistics` showed `misses 4` and `allocated 0 (0%)` while `refCount` was 2. I didn't look into what the 4 counts meant or why allocated shows 0.
- The table was already empty before I manually cleared the NAT translations, so `clear ip nat translation *` had nothing to clear. `no ip nat pool` was still refused with `Pool POOL1 in use`, and it only worked after I removed the `ip nat inside source` line.
