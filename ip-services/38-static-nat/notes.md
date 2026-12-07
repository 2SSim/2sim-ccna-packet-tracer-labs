# Static NAT

- **Date:** 2026-12-07
- **Topic area:** IP services (static NAT, inside and outside interfaces)
- **Difficulty:** Easy

## Objective
Check that PCs on a private LAN can't reach a server on the "internet", then configure static NAT on R1 so each PC maps to its own address in 100.0.0.0/24, and look at the NAT translation table before and after traffic.

## Topology
![Starting-state topology with PC1, PC2 and PC3 connected to SW1, R1 to the right of SW1, a cloud labelled INTERNET and the server 8.8.8.8 on the far right, all links green](images/lab38pt1.png)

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

## Key configuration

### Static NAT config on R1:

Each PC gets its own address in 100.0.0.0/24, matching its last octet. G0/1 faces the LAN, so it is the inside interface. G0/0 faces INTERNET, so it is the outside interface.

```
R1(config)# ip nat inside source static 172.16.0.1 100.0.0.1
R1(config)# ip nat inside source static 172.16.0.2 100.0.0.2
R1(config)# ip nat inside source static 172.16.0.3 100.0.0.3
R1(config)# interface gigabitethernet0/1
R1(config-if)# ip nat inside
R1(config-if)# interface gigabitethernet0/0
R1(config-if)# ip nat outside
R1(config-if)# exit
R1(config)# exit
```

### Clearing the Dynamic NAT translations:
```
R1# clear ip nat translation *
```


## Verification

### Running Configuration and NAT translation table:

Cropped to the relevant lines of the running config:

```
R1#show running-config
interface GigabitEthernet0/0
 ip address 203.0.113.1 255.255.255.252
 ip nat outside
interface GigabitEthernet0/1
 ip address 172.16.0.254 255.255.255.0
 ip nat inside
ip nat inside source static 172.16.0.1 100.0.0.1
ip nat inside source static 172.16.0.2 100.0.0.2
ip nat inside source static 172.16.0.3 100.0.0.3
```

The three static entries were in the table straight away, before any traffic:

```
R1#show ip nat translations
Pro  Inside global     Inside local       Outside local      Outside global
---  100.0.0.1         172.16.0.1         ---                ---
---  100.0.0.2         172.16.0.2         ---                ---
---  100.0.0.3         172.16.0.3         ---                ---

R1#show ip nat statistics
Total translations: 3 (3 static, 0 dynamic, 0 extended)
Outside Interfaces: GigabitEthernet0/0
Inside Interfaces: GigabitEthernet0/1
Hits: 0  Misses: 0
Expired translations: 0
Dynamic mappings:
```
### Ping attempt before NAT:
From PC1:

```
C:\> ping 8.8.8.8

Pinging 8.8.8.8 with 32 bytes of data:

Request timed out.
Request timed out.
Request timed out.
Request timed out.

Ping statistics for 8.8.8.8:
    Packets: Sent = 4, Received = 0, Lost = 4 (100% loss),
```

The ping did not work. It was the same on PC2 and PC3.

### Ping attempt after NAT:
From PC1:

```
C:\> ping 8.8.8.8

Pinging 8.8.8.8 with 32 bytes of data:

Reply from 8.8.8.8: bytes=32 time=11ms TTL=126
Reply from 8.8.8.8: bytes=32 time=1ms TTL=126
Reply from 8.8.8.8: bytes=32 time<1ms TTL=126
Reply from 8.8.8.8: bytes=32 time<1ms TTL=126

Ping statistics for 8.8.8.8:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
```

The ping works now. It was the same on PC2 and PC3.

| State | From | Target | Result | TTL |
|---|---|---|---|---|
| before NAT | PC1 | 8.8.8.8 | 0/4, 100% loss | none |
| after NAT | PC1 | 8.8.8.8 | 4/4, no loss | 126 |

### Pinging google.com from each PC:

`ping google.com` resolved to 172.217.175.238 on every PC.

| PC | Result | TTL | First reply time |
|---|---|---|---|
| PC1 | 4/4, 0% loss | 254 | 10ms |
| PC2 | 4/4, 0% loss | 254 | 10ms |
| PC3 | 4/4, 0% loss | 254 | 17ms |

One example, from PC1:

```
C:\> ping google.com

Pinging 172.217.175.238 with 32 bytes of data:

Reply from 172.217.175.238: bytes=32 time=10ms TTL=254
Reply from 172.217.175.238: bytes=32 time<1ms TTL=254
Reply from 172.217.175.238: bytes=32 time<1ms TTL=254
Reply from 172.217.175.238: bytes=32 time<1ms TTL=254

Ping statistics for 172.217.175.238:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
```

I waited for the dynamic NAT entries from the ICMP pings to expire before checking the translation table, so only the DNS entries showed:

```
R1#show ip nat translations
Pro  Inside global     Inside local       Outside local      Outside global
---  100.0.0.1         172.16.0.1         ---                ---
---  100.0.0.2         172.16.0.2         ---                ---
---  100.0.0.3         172.16.0.3         ---                ---
udp 100.0.0.1:1025     172.16.0.1:1025    8.8.8.8:53         8.8.8.8:53
udp 100.0.0.2:1025     172.16.0.2:1025    8.8.8.8:53         8.8.8.8:53
udp 100.0.0.3:1025     172.16.0.3:1025    8.8.8.8:53         8.8.8.8:53
```

There are some new dynamic entries in the translation table. The outside port on each is UDP 53, which is DNS. That tracks, because I pinged google.com on each PC, so each PC made a standard DNS query.

### After clearing Dynamic entries:

Only the static entries remain:

```
R1#clear ip nat translation *
R1#show ip nat translations
Pro  Inside global     Inside local       Outside local      Outside global
---  100.0.0.1         172.16.0.1         ---                ---
---  100.0.0.2         172.16.0.2         ---                ---
---  100.0.0.3         172.16.0.3         ---                ---
```

## Things to note
- The static entries show `---` for the protocol and the ports, and they are in the table before any traffic has gone through R1.
- `show ip nat statistics` showed `Hits: 0  Misses: 0` straight after the configuration. I didn't run it again after the pings.
- The ICMP pings created dynamic entries too, but they had expired by the time I checked the table, so only the DNS entries were left. The DNS entries hadn't expired yet. When I checked again, PC1's had expired.
