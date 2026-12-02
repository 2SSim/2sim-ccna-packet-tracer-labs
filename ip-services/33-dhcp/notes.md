# DHCP

- **Date:** 2026-12-02
- **Topic area:** IP services (DHCP server, DHCP client on a router, DHCP relay)
- **Difficulty:** Medium

## Objective
Set up R2 as a DHCP server for three subnets, make R1's WAN interface get its address by DHCP, and make R1 relay DHCP requests from its LAN to R2 so PC1 can get an address from a server on a different subnet.

## Topology
![Starting-state topology with R2 on the left and R1 on the right joined by a WAN link with red indicators, each router connected to a switch and a PC](images/lab33pt1.png)

Two routers joined by a WAN link on 203.0.113.0/30. Each router has one LAN with a switch and a PC. R2 is the DHCP server for everything. The screenshot was taken in the starting state, which is why the WAN link is red.


## Starting state
R1 G0/0 was shut down and had no address, and R2 G0/0 was up with the line protocol down.

```
R1#show ip interface brief
GigabitEthernet0/0     unassigned      YES unset  administratively down down 
GigabitEthernet0/1     192.168.1.1     YES manual up                    up 

R2#show ip interface brief
GigabitEthernet0/0     203.0.113.1     YES manual up                    down 
GigabitEthernet0/1     192.168.2.1     YES manual up                    up 
```

Static routes to each other's LAN were already configured, using the WAN interface as the exit interface.

```
R1: ip route 192.168.2.0 255.255.255.0 GigabitEthernet0/0
R2: ip route 192.168.1.0 255.255.255.0 GigabitEthernet0/0
```

`show ip dhcp binding` and `show ip dhcp pool` printed nothing on either router.

PC1 started with a 169.254 address and PC2 with 0.0.0.0:

```
PC1: C:\>ipconfig /all
   Autoconfiguration IP Address....: 169.254.134.144
   Subnet Mask.....................: 255.255.0.0
   DHCP Servers....................: 0.0.0.0

PC2: C:\>ipconfig /all
   IPv4 Address....................: 0.0.0.0
   Subnet Mask.....................: 0.0.0.0
   DHCP Servers....................: 0.0.0.0
```

## Key configuration

### DHCP server config on R2:

The first ten addresses of each LAN are excluded, and so is R2's own WAN address.

```
R2(config)# service dhcp
R2(config)# ip dhcp excluded-address 192.168.1.1 192.168.1.10
R2(config)# ip dhcp excluded-address 192.168.2.1 192.168.2.10
R2(config)# ip dhcp excluded-address 203.0.113.1
R2(config)# ip dhcp pool POOL1
R2(dhcp-config)# network 192.168.1.0 255.255.255.0
R2(dhcp-config)# dns-server 8.8.8.8
R2(dhcp-config)# domain-name 2SSim.com
R2(dhcp-config)# default-router 192.168.1.1
R2(dhcp-config)# exit
R2(config)# ip dhcp pool POOL2
R2(dhcp-config)# network 192.168.2.0 255.255.255.0
R2(dhcp-config)# dns-server 8.8.8.8
R2(dhcp-config)# domain-name 2SSim.com
R2(dhcp-config)# default-router 192.168.2.1
R2(dhcp-config)# exit
R2(config)# ip dhcp pool POOL3
R2(dhcp-config)# network 203.0.113.0 255.255.255.252
R2(dhcp-config)# exit
```

POOL1's default router is R1's LAN address, and POOL2's is R2's.

### R1 G0/0 as a DHCP client:

R1 G0/0 was shut down, so I also had to enable it.

```
R1(config)# interface gigabitethernet0/0
R1(config-if)# ip address dhcp
R1(config-if)# no shutdown
```

### R1 as a DHCP relay for 192.168.1.0/24:

The helper address is R2's WAN address, and it goes on the interface facing the LAN.

```
R1(config)# interface gigabitethernet0/1
R1(config-if)# ip helper-address 203.0.113.1
```

## Verification

### DHCP pools on R2:

Cropped to the DHCP lines of the running config:

```
ip dhcp excluded-address 192.168.1.1 192.168.1.10
ip dhcp excluded-address 192.168.2.1 192.168.2.10
ip dhcp excluded-address 203.0.113.1
!
ip dhcp pool POOL1
 network 192.168.1.0 255.255.255.0
 default-router 192.168.1.1
 dns-server 8.8.8.8
 domain-name 2SSim.com
ip dhcp pool POOL2
 network 192.168.2.0 255.255.255.0
 default-router 192.168.2.1
 dns-server 8.8.8.8
 domain-name 2SSim.com
ip dhcp pool POOL3
 network 203.0.113.0 255.255.255.252
```

POOL1 and POOL3 from `show ip dhcp pool` (POOL2 matched POOL1 with 192.168.2.x addresses):

```
R2#show ip dhcp pool

Pool POOL1 :
 Total addresses                : 254
 Leased addresses               : 0
 Excluded addresses             : 3
 Current index        IP address range                    Leased/Excluded/Total
 192.168.1.1          192.168.1.1      - 192.168.1.254     0    / 3     / 254

Pool POOL3 :
 Total addresses                : 2
 Leased addresses               : 0
 Excluded addresses             : 3
 Current index        IP address range                    Leased/Excluded/Total
 203.0.113.1          203.0.113.1      - 203.0.113.2       0    / 3     / 2
```

### R1 G0/0 as a client:

The lab asks what address R1 G0/0 has configured. It got 203.0.113.2.

```
R1#show ip interface brief
GigabitEthernet0/0     203.0.113.2     YES DHCP   up                    up 
GigabitEthernet0/1     192.168.1.1     YES manual up                    up 
```

On R2, the binding for that address is listed with R1 G0/0's MAC address:

```
R2#show ip dhcp binding
IP address       Client-ID/              Lease expiration        Type
                 Hardware address
203.0.113.2      0001.63B0.5601           --                     Automatic
```

### DHCP relay on R1:

Cropped to the relevant lines:

```
R1#show running-config
interface GigabitEthernet0/0
 ip address dhcp
interface GigabitEthernet0/1
 ip address 192.168.1.1 255.255.255.0
 ip helper-address 203.0.113.1

R1#show ip interface gigabitethernet0/1
GigabitEthernet0/1 is up, line protocol is up (connected)
  Internet address is 192.168.1.1/24
  Helper address is 203.0.113.1
```

### PC1 and PC2 DHCP requests:

I ran `ipconfig /renew` on both PCs.

| PC | IPv4 address | Mask | Default gateway | DNS | DHCP server | DNS suffix |
|---|---|---|---|---|---|---|
| PC1 | 192.168.1.12 | 255.255.255.0 | 192.168.1.1 | 8.8.8.8 | 203.0.113.1 | 2SSim.com |
| PC2 | 192.168.2.11 | 255.255.255.0 | 192.168.2.1 | 8.8.8.8 | 192.168.2.1 | 2SSim.com |

```
PC1: C:\>ipconfig /renew
   IP Address......................: 192.168.1.12
   Subnet Mask.....................: 255.255.255.0
   Default Gateway.................: 192.168.1.1
   DNS Server......................: 8.8.8.8
```

```
PC1: C:\>ipconfig /all
FastEthernet0 Connection:(default port)
   Connection-specific DNS Suffix..: 2SSim.com
   Physical Address................: 0030.F238.8690
   IPv4 Address....................: 192.168.1.12
   Subnet Mask.....................: 255.255.255.0
   Default Gateway.................: ::
                                     192.168.1.1
   DHCP Servers....................: 203.0.113.1
   DNS Servers.....................: ::
                                     8.8.8.8
```

PC2 matched, with its own values from the table.

R2's binding table now lists all three clients: PC1, PC2 and R1 G0/0.

```
R2#show ip dhcp binding
IP address       Client-ID/              Lease expiration        Type
                 Hardware address
192.168.1.12     0030.F238.8690           --                     Automatic
192.168.2.11     00E0.B087.76E5           --                     Automatic
203.0.113.2      0001.63B0.5601           --                     Automatic
```

I captured PC1's exchange in simulation mode. The event list shows the whole DORA exchange. The window next to it is the inbound DHCP PDU at PC1 at 1.520 seconds, the last event I captured.

![Simulation mode at PC1 showing the DHCP events in the event list and the inbound DHCP PDU details window](images/lab33pt2.png)

Fields from the DHCP header of that inbound PDU:

| Field | Value |
|---|---|
| OP | 2 |
| HW TYPE / HW LEN | 1 / 6 |
| HOPS | 0 |
| FLAGS | 0x8000 |
| CLIENT ADDRESS | 0.0.0.0 |
| YOUR CLIENT ADDRESS | 192.168.1.12 |
| SERVER ADDRESS | 203.0.113.1 |
| RELAY AGENT ADDRESS | 0.0.0.0 |
| CLIENT HARDWARE ADDRESS | 0030.F238.8690 |

The address in the PDU matches what `ipconfig /renew` gave PC1, and the client hardware address is PC1's MAC.

## Where I struggled
After configuring the DHCP server on R2, I enabled R1 G0/0 and set its IP address to DHCP, but I wasn't getting an IP address. I looked in simulation mode and saw that R2 was dropping R1's DHCP Discover packets. I had forgotten to add the 203.0.113.0/30 subnet to a DHCP pool (POOL3), so R2 G0/0 didn't know what to do with the packet.

I bounced R1 G0/0 twice. The first bounce happened before I had properly configured POOL3, and nothing was assigned. The second happened after, and R1 got its address.

```
R1(config)# interface gigabitethernet0/0
R1(config-if)# shutdown
R1(config-if)# no shutdown

%LINK-5-CHANGED: Interface GigabitEthernet0/0, changed state to administratively down
%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet0/0, changed state to down
%LINK-5-CHANGED: Interface GigabitEthernet0/0, changed state to up
%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet0/0, changed state to up
%DHCP-6-ADDRESS_ASSIGN: Interface GigabitEthernet0/0 assigned DHCP address 203.0.113.2, mask 255.255.255.252, hostname R1
```


## Things to note
- The PCs show 2SSim.com as their DNS suffix because that is the domain I put in the pools.
- PC1's DHCP server shows as 203.0.113.1 (R2's WAN address), while PC2's shows 192.168.2.1 (R2's address on PC2's LAN).
- PC1 got 192.168.1.12, not 192.168.1.11. PC2 got 192.168.2.11, the first address after the excluded range. I didn't look into why PC1 skipped .11.
- `Excluded addresses` shows 3 on every pool, including POOL3 where I excluded one address and POOL1 where I excluded ten. I didn't look into why.
- Every binding shows `--` as the lease expiration and `Automatic` as the type. I didn't look into why.
- The relay agent address in the reply PDU at PC1 is 0.0.0.0, and the hop count is 0. I didn't look into why.
