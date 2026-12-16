# Wireless LANs

- **Date:** 2026-12-16
- **Topic area:** Network Fundamentals
- **Difficulty:** Hard

## Objective
Log into the GUI of a wireless LAN controller (WLC1), look around it, create dynamic interfaces for the Internal and Guest WLANs, create both WLANs with WPA2-PSK, and join a wireless client to an access point.

## Topology
![Starting-state topology: WLC1 on SW1 G1/0/1, AP1 on G1/0/2, AP2 on G1/0/3 and PC1 on G1/0/4](images/lab47pt1.png)

WLC1 connects to SW1, a multilayer switch, and so do the two access points and PC1.

## Starting state

SW1 was already configured with the three VLANs, SVIs for each, a trunk to WLC1, and a DHCP pool per VLAN. Cropped to the relevant lines:

```
ip dhcp excluded-address 10.0.0.1 10.0.0.10
ip dhcp excluded-address 10.1.0.1 10.1.0.10
ip dhcp excluded-address 172.16.1.1 172.16.1.10
!
ip dhcp pool VLAN10
 network 172.16.1.0 255.255.255.0
 default-router 172.16.1.1
 option 43 ip 172.16.1.10
ip dhcp pool VLAN100
 network 10.0.0.0 255.255.255.0
 default-router 10.0.0.1
ip dhcp pool VLAN200
 network 10.1.0.0 255.255.255.0
 default-router 10.1.0.1
!
vlan 10
 name Management
vlan 100
 name Internal
vlan 200
 name Guest
!
interface GigabitEthernet1/0/1
 switchport trunk native vlan 10
 switchport trunk allowed vlan 10,100,200
 switchport mode trunk
!
interface GigabitEthernet1/0/2
 switchport access vlan 10
 switchport mode access
 switchport nonegotiate
 spanning-tree portfast
```

G1/0/3 and G1/0/4 matched G1/0/2 (access VLAN 10, portfast). The SVIs:

```
interface Vlan10
 ip address 172.16.1.1 255.255.255.0
!
interface Vlan100
 ip address 10.0.0.1 255.255.255.0
!
interface Vlan200
 ip address 10.1.0.1 255.255.255.0
```

```
SW1#show vlan brief
10   Management                       active    Gig1/0/2, Gig1/0/3, Gig1/0/4
100  Internal                         active    
200  Guest                            active    
```

```
SW1#show ip route
     10.0.0.0/8 is variably subnetted, 4 subnets, 2 masks
C       10.0.0.0/24 is directly connected, Vlan100
C       10.1.0.0/24 is directly connected, Vlan200
     172.16.0.0/16 is variably subnetted, 2 subnets, 2 masks
C       172.16.1.0/24 is directly connected, Vlan10
```

SW1 had three DHCP bindings already. They are PC1 and the two APs, all from the VLAN 10 pool:

```
SW1#show ip dhcp binding
IP address       Client-ID/              Lease expiration        Type
                 Hardware address
172.16.1.11      0060.4732.4E03           --                     Automatic
172.16.1.12      0030.A399.BE01           --                     Automatic
172.16.1.13      00E0.A3CD.6601           --                     Automatic
```

PC1's addressing:

```
C:\>ipconfig /all

FastEthernet0 Connection:(default port)

   Physical Address................: 0060.4732.4E03
   IPv4 Address....................: 172.16.1.11
   Subnet Mask.....................: 255.255.255.0
   Default Gateway.................: ::
                                     172.16.1.1
   DHCP Servers....................: 172.16.1.1
```

## Key configuration

All of this is done in the WLC GUI. I didn't type any commands on the WLC.

### Dynamic interfaces:

Controller tab > Interfaces > New. On the New page, I only filled in the interface name and the VLAN ID, which took me straight to Interfaces > Edit. On that page, I only used the Physical Information, Interface Address, and DHCP Information sections, then clicked Apply and Back.

| Field | Internal | Guest |
|---|---|---|
| Interface Name | Internal | Guest |
| VLAN ID | 100 | 200 |
| Port Number | 1 | 1 |
| IP Address | 10.0.0.10 | 10.1.0.10 |
| Netmask | 255.255.255.0 | 255.255.255.0 |
| Gateway | 10.0.0.1 | 10.1.0.1 |
| Primary DHCP Server | 10.0.0.1 | 10.1.0.1 |

The management interface stayed untagged. See where I struggled.

### WLANs:

WLANs tab > Create New > Go. On WLANs > New, I set Type to WLAN and filled in the profile name, SSID, and ID. That took me to WLANs > Edit.

| Field | Internal | Guest |
|---|---|---|
| Type | WLAN | WLAN |
| Profile Name | Internal | Guest |
| WLAN SSID | Internal | Guest |
| ID | 1 | 2 |

Security tab > Layer 2, on each WLAN:
1. Layer 2 Security: WPA+WPA2. This made the WPA+WPA2 Parameters and Authentication Key Management sections appear.
2. WPA2 Policy: ticked. This made WPA2 Encryption appear, and I ticked AES.
3. Authentication Key Management: PSK ticked, PSK Format ASCII, key `Cisco123`.
4. Apply.

General tab, on each WLAN:
1. Status: Enabled.
2. Interface/Interface Group(G): Internal for the Internal WLAN, Guest for the Guest WLAN.
3. Apply, then Apply once more and Back.

I didn't touch the Layer 3, AAA Servers, QoS, Policy-Mapping or Advanced tabs. I then saved the configuration.

### Wireless client:

I added a SMARTPHONE-PT (Smartphone0) and went to Config > Wireless0:
- SSID: `Guest`
- Authentication: WPA2-PSK, with the PSK I gave the Guest WLAN (`Cisco123`)
- IP configuration: DHCP (the default)

## Verification

### Accessing the WLC GUI:

On PC1, I went to Desktop > Web Browser and typed `https://172.16.1.10`. The Cisco WLC login page came up. I logged in with username `admin` and password `Cisco123`.

![WLC1 GUI landing page after logging in](images/lab47pt2.png)

### Looking around the WLC GUI:

**What information can be viewed from each tab?**

| Tab | What I saw |
|---|---|
| Monitor | Summary page with a controller diagram (150 Access Points Supported), Controller Summary, Access Point Summary and Client Summary. Sidebar: Summary, Access Points, Cisco CleanAir, Statistics, CDP, Rogues, Clients, Sleeping Clients, Multicast, Applications, Local Profiling. |
| WLANs | A table of WLANs (ID, Type, Profile Name, SSID, Admin Status, Security Policies) and a Create New dropdown. Sidebar: WLANs, Advanced (AP Groups). |
| Controller | General settings such as the controller name, AP multicast mode and AP fallback. Sidebar: General, Inventory, Interfaces, Interface Groups, Multicast, Internal DHCP Server, Mobility Management, Ports, NTP, CDP, Tunneling, IPv6, mDNS, Advanced. |
| Wireless | The list of access points (name, IP address, model, MAC, up time, admin and operational status, PoE status). Sidebar: Access Points, Advanced, ATF, RF Profiles, FlexConnect Groups, OEAP ACLs, Network Lists, 802.11a/n/ac, 802.11b/g/n, Media Stream, Application Visibility And Control, Country, Timers, Netflow, QoS. |
| Security | AAA settings. It opened on the RADIUS Authentication page. Sidebar: AAA, Local EAP, Advanced EAP, Priority Order, Certificate, Access Control Lists, Wireless Protection Policies, Web Auth, TrustSec SXP, Local Policies, Advanced. |
| Management | Summary of SNMP, syslog, HTTP, HTTPS, Telnet and SSH status. Sidebar: Summary, SNMP, HTTP-HTTPS, IPSEC, Telnet-SSH, Serial Port, Local Management Users, User Sessions, Logs, Mgmt Via Wireless, Cloud Services, Software Activation, Tech Support. |
| Commands | Maintenance actions. It opened on Set Time. Sidebar: Download File, Upload File, Reboot, Config Boot, Scheduled Reboot, Reset to Factory Default, Set Time, Login Banner. |
| Help and Feedback | In the top bar next to the other tabs. I didn't capture what they show. |

Links in the top right: Save Configuration, Ping, Logout, Refresh, Home.

Details from the screens I opened:
- **Monitor > Summary:** management IP 172.16.1.10, system name WLC1, software version 8.3.111.0, up time 26 minutes 22 seconds, CPU 0%, memory 46%. Both the 802.11a and 802.11b/g networks were Enabled. Client Summary showed 0 current, 0 excluded and 0 disabled clients.
- **WLANs:** `Entries 0 - 0 of 0`.
- **Controller > General:** name WLC1, AP Multicast Mode Multicast, AP Fallback Enabled, CAPWAP Preferred Mode ipv4, LAG mode Disabled.
- **Wireless > All APs:** two access points, both with Admin Status Enabled and Operational Status REG:

| AP Name | IP Address | AP Model | AP MAC |
|---|---|---|---|
| AP2 | 172.16.1.12 | PT-AIR-CAP1000I-A-K9 | 00:30:A3:99:BE:01 |
| AP1 | 172.16.1.13 | PT-AIR-CAP1000I-A-K9 | 00:E0:A3:CD:66:01 |

- **Security > AAA > RADIUS > Authentication:** Auth Called Station ID Type IP Address, MAC Delimiter Hyphen, Framed MTU 1300, and no RADIUS servers in the table.
- **Management > Summary:** SNMP v1, v2c and v3 Enabled, Syslog Disabled, HTTP Mode Disabled, HTTPS Mode Enabled, new Telnet and SSH sessions not allowed, Management via Wireless Disabled.
- **Commands > Set Time:** current time Sat Oct 23 20:06:18 2021, timezone GMT +9:00 Tokyo, Osaka, Sapporo.

**What is the current state of the network?** WLC1 (172.16.1.10) was up and had two registered access points, AP1 and AP2. Both radios (802.11a/n/ac and 802.11b/g/n) were up on both APs; there were 0 clients, and no WLANs were configured yet. I hadn't changed anything at this point, so this is the starting state of the WLC.

### Dynamic interfaces:

Before I added anything, Controller > Interfaces had two rows:

| Interface Name | VLAN Identifier | IP Address | Interface Type | Dynamic AP Management | IPv6 Address |
|---|---|---|---|---|---|
| management | untagged | 172.16.1.10 | Static | Enabled | ::/128 |
| virtual | N/A | 192.0.2.1 | Static | Not Supported | |

The interface table after config:

| Interface Name | VLAN Identifier | IP Address | Interface Type | Dynamic AP Management | IPv6 Address |
|---|---|---|---|---|---|
| Guest | 200 | 10.1.0.10 | Dynamic | Disabled | |
| Internal | 100 | 10.0.0.10 | Dynamic | Disabled | |
| management | untagged | 172.16.1.10 | Static | Enabled | ::/128 |
| virtual | N/A | 192.0.2.1 | Static | Not Supported | |

![Controller > Interfaces table with the Guest, Internal, management and virtual interfaces](images/lab47pt3.png)

### WLANs:

The WLAN table after creating both:

| WLAN ID | Type | Profile Name | WLAN SSID | Admin Status | Security Policies |
|---|---|---|---|---|---|
| 1 | WLAN | Internal | Internal | Enabled | [WPA2][Auth(PSK)] |
| 2 | WLAN | Guest | Guest | Enabled | [WPA2][Auth(PSK)] |

![WLANs table showing the Internal and Guest WLANs, both Enabled with WPA2 and PSK](images/lab47pt4.png)

### The wireless client:

Smartphone0 is associated with an access point. Its addressing, from its Desktop > Command Prompt:

```
C:\>ipconfig /all

Wireless0 Connection:(default port)

   Physical Address................: 0002.1659.4E0E
   IPv4 Address....................: 172.16.1.14
   Subnet Mask.....................: 255.255.255.0
   Default Gateway.................: ::
                                     172.16.1.1
   DHCP Servers....................: 172.16.1.1
```

![Topology with Smartphone0 and its association link to an access point, and the command prompt below showing ipconfig /all](images/lab47pt5.png)

The Guest WLAN is mapped to the Guest interface (VLAN 200, 10.1.0.0/24), but the smartphone got 172.16.1.14 from the management VLAN's DHCP pool (server 172.16.1.1).

## Where I struggled
I changed the management interface's VLAN identifier from untagged to 10, because SW1's management VLAN is 10. That was a mistake. I think Packet Tracer needs the management interface to stay untagged for the GUI to load, but I haven't tested it. After the change, the request timed out and I was locked out, and I hadn't saved the WLC configuration yet.

To get back in, I changed SW1's G1/0/1 (the port to WLC1) to an access port in VLAN 10:

```
SW1#configure terminal
SW1(config)#interface gigabitethernet1/0/1
SW1(config-if)#switchport mode access
SW1(config-if)#switchport access vlan 10
```

I then logged back into the GUI, changed the VLAN identifier back to untagged, and saved the configuration. After that, I went back onto SW1 and changed the config on G1/0/1 back to what it was before.

I also assigned physical ports 2 and 3 to the Internal and Guest dynamic interfaces and enabled Dynamic AP Management on them. That was wrong, and it tripped me up when I tried to assign the WLANs. I put both on port 1 along with the management interface, where they should be, and left Dynamic AP Management disabled.

## Things to note
- SW1 had a DHCP pool for each VLAN already, and each pool excludes .1 to .10, which includes the WLC's address in that subnet. The VLAN 10 pool also has `option 43 ip 172.16.1.10`, the WLC's address. I think that's how the APs find the WLC, but I haven't tested it.
- PC1 and both APs got their addresses from the VLAN 10 pool, and the AP addresses and MACs in the WLC's AP table match SW1's DHCP bindings.
- The WLC's Management > Summary shows HTTP Mode Disabled and HTTPS Mode Enabled. I think that's why the lab says to use HTTPS, but I haven't tested HTTP.
- Smartphone0 got an address from the management VLAN's pool even though it joined the Guest WLAN. I think this is a Packet Tracer quirk and not a mistake in my configuration, but I haven't tested it.
