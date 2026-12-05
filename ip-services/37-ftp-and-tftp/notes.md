# FTP & TFTP

- **Date:** 2026-12-05
- **Topic area:** IP services (TFTP and FTP file transfers, Cisco IOS upgrade)
- **Difficulty:** Easy

## Objective
Give the network addresses and routing, copy an IOS image from SRV1 to R1 using TFTP and to R2 using FTP, boot each router from the new image, and delete the old image from flash.

## Topology
![Starting-state topology with SRV1 and SW1 on the left, R1 in the centre and R2 on the right, with red indicators on the SW1 to R1 link and on the R1 to R2 WAN link](images/lab37pt1.png)

SRV1 connects to R1 G0/1 through SW1, and R1 G0/0 connects to R2 G0/0 over a WAN link. The screenshot was taken in the starting state, which is why the links to R1 are red (the router interfaces were shut down).


## Starting state
All router interfaces were shut down with no addresses, and neither router had any routes. SRV1 had 0.0.0.0 as its address.

```
R1#show ip interface brief
GigabitEthernet0/0     unassigned      YES unset  administratively down down 
GigabitEthernet0/1     unassigned      YES unset  administratively down down 

R1#show ip route
Gateway of last resort is not set
```

R1 and R2 had the same flash contents and the same IOS version:

```
R1#show flash

System flash directory:
File  Length   Name/status
  3   33591768 c2900-universalk9-mz.SPA.151-4.M4.bin
  2   28282    sigdef-category.xml
  1   227537   sigdef-default.xml
[33847587 bytes used, 221896413 available, 255744000 total]

R1#show version
Cisco IOS Software, C2900 Software (C2900-UNIVERSALK9-M), Version 15.1(4)M4, RELEASE SOFTWARE (fc2)
System image file is "flash0:c2900-universalk9-mz.SPA.151-1.M4.bin"
```

The TFTP and FTP services on SRV1 were both already set up, and both host the same list of image files, including `c2900-universalk9-mz.SPA.155-3.M4a.bin`. The FTP credentials table had the default `cisco` / `cisco` with permission RWDNL. I added my own, `2SSim` / `ccna` with permission RWDNL.

## Key configuration

### IP Addresses and dynamic routing configs:

On SRV1, I went to Desktop > IP Configuration and set the address 10.0.0.1, the mask 255.255.255.0, and the default gateway 10.0.0.254.

I used OSPF between the routers. G0/1 on R1 is passive because SRV1 is the only thing on that link.

```
R1(config)# interface gigabitethernet0/1
R1(config-if)# ip address 10.0.0.254 255.255.255.0
R1(config-if)# no shutdown
R1(config-if)# interface gigabitethernet0/0
R1(config-if)# ip address 192.168.12.1 255.255.255.252
R1(config-if)# no shutdown
R1(config-if)# exit
R1(config)# router ospf 1
R1(config-router)# network 10.0.0.0 0.0.0.255 area 0
R1(config-router)# network 192.168.12.0 0.0.0.3 area 0
R1(config-router)# passive-interface gigabitethernet0/1
R1(config-router)# exit
```

```
R2(config)# interface gigabitethernet0/0
R2(config-if)# ip address 192.168.12.2 255.255.255.252
R2(config-if)# no shutdown
R2(config-if)# exit
R2(config)# router ospf 1
R2(config-router)# network 192.168.12.0 0.0.0.3 area 0
R2(config-router)# exit
18:24:57: %OSPF-5-ADJCHG: Process 1, Nbr 192.168.12.1 on GigabitEthernet0/0 from LOADING to FULL, Loading Done
```

When I enabled R1 G0/0, only the `%LINK-5-CHANGED` message printed. R2's end was still shut down at that point.

### TFTP on R1:

The row of `!` marks is shortened here.

```
R1# copy tftp: flash:
Address or name of remote host []? 10.0.0.1
Source filename []? c2900-universalk9-mz.SPA.155-3.M4a.bin
Destination filename [c2900-universalk9-mz.SPA.155-3.M4a.bin]? 

Accessing tftp://10.0.0.1/c2900-universalk9-mz.SPA.155-3.M4a.bin...
Loading c2900-universalk9-mz.SPA.155-3.M4a.bin from 10.0.0.1: !!!!!!!!!!!!!!!!!!!!
[OK - 33591768 bytes]

33591768 bytes copied in 1.458 secs (2419065 bytes/sec)
```

### Upgrading R1 and deleting the old image:

I told R1 to boot from the new file, then reloaded. It asked to save the configuration, and I answered `yes`.

```
R1(config)# boot system flash:c2900-universalk9-mz.SPA.155-3.M4a.bin
R1(config)# exit
R1# reload
System configuration has been modified. Save? [yes/no]:yes
Building configuration...
[OK]
Proceed with reload? [confirm]
```

After the reload, I logged in and deleted the old image:

```
R1> enable
R1#
00:00:50: %OSPF-5-ADJCHG: Process 1, Nbr 192.168.12.2 on GigabitEthernet0/0 from LOADING to FULL, Loading Done

R1# delete flash:c2900-universalk9-mz.SPA.151-4.M4.bin
Delete filename [c2900-universalk9-mz.SPA.151-4.M4.bin]?
Delete flash:/c2900-universalk9-mz.SPA.151-4.M4.bin? [confirm]
```

### FTP on R2:

I set the FTP username and password on R2. The username matches the one I added on SRV1.

```
R2(config)# ip ftp username 2SSim
R2(config)# ip ftp password ccna
R2(config)# exit
R2# copy ftp: flash:
Address or name of remote host []? 10.0.0.1
Source filename []? c2900-universalk9-mz.SPA.155-3.M4a.bin
Destination filename [c2900-universalk9-mz.SPA.155-3.M4a.bin]? 

Accessing ftp://10.0.0.1/c2900-universalk9-mz.SPA.155-3.M4a.bin...
[OK - 33591768 bytes]

33591768 bytes copied in 86.923 secs (40576 bytes/sec)
```

### Upgrading R2 and deleting the old image:

This time I saved first, so the reload only asked me to confirm.

```
R2(config)# boot system flash:c2900-universalk9-mz.SPA.155-3.M4a.bin
R2(config)# exit
R2# write memory
Building configuration...
[OK]
R2# reload
Proceed with reload? [confirm]
```

```
R2> enable
R2# delete flash:c2900-universalk9-mz.SPA.151-4.M4.bin
Delete filename [c2900-universalk9-mz.SPA.151-4.M4.bin]?
Delete flash:/c2900-universalk9-mz.SPA.151-4.M4.bin? [confirm]

R2#
00:00:55: %OSPF-5-ADJCHG: Process 1, Nbr 192.168.12.1 on GigabitEthernet0/0 from LOADING to FULL, Loading Done
```

## Verification

### IP Addresses and routing:

Cropped to the relevant lines. R1 shows no OSPF routes, and R2 only has the WAN link configured.

```
R1#show ip interface brief
GigabitEthernet0/0     192.168.12.1    YES manual up                    up 
GigabitEthernet0/1     10.0.0.254      YES manual up                    up 

R1#show ip route
Gateway of last resort is not set
C       10.0.0.0/24 is directly connected, GigabitEthernet0/1
L       10.0.0.254/32 is directly connected, GigabitEthernet0/1
C       192.168.12.0/30 is directly connected, GigabitEthernet0/0
L       192.168.12.1/32 is directly connected, GigabitEthernet0/0
```

```
R2#show ip interface brief
GigabitEthernet0/0     192.168.12.2    YES manual up                    up 

R2#show ip route
Gateway of last resort is not set
O       10.0.0.0/24 [110/2] via 192.168.12.1, 00:02:09, GigabitEthernet0/0
C       192.168.12.0/30 is directly connected, GigabitEthernet0/0
L       192.168.12.2/32 is directly connected, GigabitEthernet0/0
```

```
SRV1: C:\>ipconfig /all
   IPv4 Address....................: 10.0.0.1
   Subnet Mask.....................: 255.255.255.0
   Default Gateway.................: ::
                                     10.0.0.254
```

### TFTP:

The new image is in flash next to the old one:

```
R1#show flash

System flash directory:
File  Length   Name/status
  3   33591768 c2900-universalk9-mz.SPA.151-4.M4.bin
  4   33591768 c2900-universalk9-mz.SPA.155-3.M4a.bin
  2   28282    sigdef-category.xml
  1   227537   sigdef-default.xml
[67439355 bytes used, 188304645 available, 255744000 total]
```

### R1 upgrade:

The boot banner after the reload shows the new version:

```
Cisco IOS Software, C2900 Software (C2900-UNIVERSALK9-M), Version 15.5(3)M4a, RELEASE SOFTWARE (fc1)
```

After the delete, only the new image is left:

```
R1#show flash

System flash directory:
File  Length   Name/status
  4   33591768 c2900-universalk9-mz.SPA.155-3.M4a.bin
  2   28282    sigdef-category.xml
  1   227537   sigdef-default.xml
[33847587 bytes used, 221896413 available, 255744000 total]
```

### FTP:
```
R2#show flash

System flash directory:
File  Length   Name/status
  3   33591768 c2900-universalk9-mz.SPA.151-4.M4.bin
  4   33591768 c2900-universalk9-mz.SPA.155-3.M4a.bin
  2   28282    sigdef-category.xml
  1   227537   sigdef-default.xml
[67439355 bytes used, 188304645 available, 255744000 total]
```

The same file took very different times with the two protocols:

| Protocol | Router | Time | Rate |
|---|---|---|---|
| TFTP | R1 | 1.458 secs | 2419065 bytes/sec |
| FTP | R2 | 86.923 secs | 40576 bytes/sec |

### R2 upgrade:

R2's boot banner showed the same version as R1's, `Version 15.5(3)M4a`. After the delete:

```
R2#show flash

System flash directory:
File  Length   Name/status
  4   33591768 c2900-universalk9-mz.SPA.155-3.M4a.bin
  2   28282    sigdef-category.xml
  1   227537   sigdef-default.xml
[33847587 bytes used, 221896413 available, 255744000 total]
```

## Things to note
- On R1, the reload asked me to save first, and I answered `yes`. On R2, I ran `write memory` first, and the reload only asked me to confirm.
- I only checked the new version from the boot banner after each reload, not with `show version`.
- OSPF came back by itself after each reload, with `LOADING to FULL`.
- After each delete, the used space in flash went back to 33847587 bytes, the same as at the start.
- The new image was file 4 in flash and the old one was file 3. After the delete, only file 4 is left.
