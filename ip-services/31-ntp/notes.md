# NTP

- **Date:** 2026-11-30
- **Topic area:** IP services, NTP
- **Difficulty:** Easy

## Objective
Set the clocks on three routers, set their time zone, and synchronize R1 to an NTP server on the Internet. Then make R1 an NTP master at stratum 8, synchronize R2 and R3 to R1 with authentication, and set the routers to update their hardware calendars from NTP.

## Topology
![Topology with SRV1 connected through an INTERNET cloud to R1 G0/0. R1 connects to R2 and to R3, and R2 and R3 connect to each other, forming a triangle.](images/lab31pt1.png)

SRV1 sits behind an INTERNET cloud and is the NTP server, 1.1.1.1, with 1.1.1.2 as its default gateway. R1 is the edge router, and R2 and R3 sit behind it in a triangle.


## Starting state
Routing was preconfigured: OSPF on all three routers and a default route on R1 towards the Internet. Cropped from the running config:

```
R1# show running-config
router ospf 1
 log-adjacency-changes
 network 0.0.0.0 255.255.255.255 area 0
!
ip classless
ip route 0.0.0.0 0.0.0.0 203.0.113.2
```

R2 and R3 had the same `router ospf 1` block and no default route (`Gateway of last resort is not set`).

None of the routers had NTP enabled, and their clocks were wrong:

```
R1# show clock detail
*16:7:57.953 UTC Sun Feb 28 1993
Time source is hardware calendar
```

```
R1# show ntp status
%NTP is not enabled.
```

`show ntp associations` printed nothing. R2 and R3 matched R1, with clocks at 16:9 and 16:10 on the same day in 1993.

## Key configuration

### Setting the clock:

Run on all three routers in privileged EXEC mode. R1 shown.

```
R1# clock set 12:00:00 30 December 2020
```

### Setting the time zone:

I live in Nigeria, so I used WAT, which is UTC+1. Run on all three routers.

```
R1# configure terminal
R1(config)# clock timezone WAT 1
```

### Synchronizing R1 to the NTP server:

```
R1# configure terminal
R1(config)# ntp server 1.1.1.1
```

### R1 as NTP master, R2 and R3 synchronized to R1 with authentication:

R1 uses key 1 for authentication. R2 and R3 are given the same key and point at the R1 interface facing them, since the `ntp source` command doesn't work in Packet Tracer.

On R1:

```
R1# configure terminal
R1(config)# ntp master 8
R1(config)# ntp authenticate
R1(config)# ntp authentication-key 1 md5 ccna
R1(config)# ntp trusted-key 1
```

On R2:

```
R2# configure terminal
R2(config)# ntp authenticate
R2(config)# ntp authentication-key 1 md5 ccna
R2(config)# ntp trusted-key 1
R2(config)# ntp server 192.168.12.1 key 1
```

On R3, the same, but with the R1 address on its own link:

```
R3# configure terminal
R3(config)# ntp authenticate
R3(config)# ntp authentication-key 1 md5 ccna
R3(config)# ntp trusted-key 1
R3(config)# ntp server 192.168.13.1 key 1
```

### Updating the hardware calendar:

Run on all three routers. R1 shown.

```
R1# configure terminal
R1(config)# ntp update-calendar
```

## Verification

### Clock set:

After setting the clock, the time source changed from the hardware calendar to my configuration. R1 shown:

```
R1# show clock detail
12:0:4.175 UTC Wed Dec 30 2020
Time source is user configuration
```

R2 read 12:0:4.872 and R3 read 12:0:7.435, with the same source and date.

### Time zone:
```
R1# show clock detail
13:5:9.5 WAT Wed Dec 30 2020
Time source is user configuration
```

R2 and R3 matched (13:5:55 and 13:5:47 WAT).

### Synchronized to the NTP server:

After entering the command, the clock stayed unsynchronized. I saved the running config and saved everything, then closed Packet Tracer and opened it again, then fast-forwarded some minutes.

```
R1# show ntp associations
address         ref clock       st   when     poll    reach  delay          offset            disp
*~1.1.1.1       127.127.1.1     1    9        16      377    31.00          -30.00            0.12
 * sys.peer, # selected, + candidate, - outlyer, x falseticker, ~ configured
```

```
R1# show ntp status
Clock is synchronized, stratum 2, reference is 1.1.1.1
```

```
R1# show clock detail
6:13:34.929 WAT Wed Dec 30 2020
Time source is NTP
```

The NTP server is stratum 1, and R1 is stratum 2.

### R1 as master, R2 and R3 synchronized to R1:

On R1, the local clock (127.127.1.1) now appears as a second source, at stratum 7. R1 still prefers 1.1.1.1 (the `*`) and is still stratum 2:

```
R1# show ntp associations
address         ref clock       st   when     poll    reach  delay          offset            disp
*~1.1.1.1       127.127.1.1     1    1        16      377    33.00          0.00              0.12
 ~127.127.1.1   .LOCL.          7    12       64      3      0.00           0.00              0.01
 * sys.peer, # selected, + candidate, - outlyer, x falseticker, ~ configured
```

```
R1# show ntp status
Clock is synchronized, stratum 2, reference is 1.1.1.1
```

On R2 (R3 matched, with 192.168.13.1 as its server):

```
R2# show ntp associations
address         ref clock       st   when     poll    reach  delay          offset            disp
*~192.168.12.1  1.1.1.1         2    39       64      377    0.00           0.00              0.49
 * sys.peer, # selected, + candidate, - outlyer, x falseticker, ~ configured
```

```
R2# show ntp status
Clock is synchronized, stratum 3, reference is 192.168.12.1
```

```
R3# show ntp status
Clock is synchronized, stratum 3, reference is 192.168.13.1
```

The three routers' clocks, captured one after another:

| Router | Time | Time source |
|---|---|---|
| R1 | 7:23:27.699 WAT Wed Dec 30 2020 | NTP |
| R2 | 7:23:32.478 WAT Wed Dec 30 2020 | NTP |
| R3 | 7:23:30.538 WAT Wed Dec 30 2020 | NTP |

### Update calendar:

`show calendar` doesn't work in Packet Tracer, so I checked the running configs. `ntp update-calendar` is there on all three routers, along with the rest of the NTP configuration. R1 and R2 cropped (R3 matched R2, with `ntp server 192.168.13.1 key 1`):

```
R1# show running-config
clock timezone WAT 1

ntp authentication-key 1 md5 08224F4008 7
ntp authenticate
ntp trusted-key 1
ntp server 1.1.1.1
ntp master
ntp update-calendar
```

```
R2# show running-config
clock timezone WAT 1

ntp authentication-key 1 md5 08224F4008 7
ntp authenticate
ntp trusted-key 1
ntp server 192.168.12.1 key 1
ntp update-calendar
```

## Things to note
- The time source in `show clock detail` went from hardware calendar to user configuration after `clock set`, to NTP after syncing.
- After syncing, R1 showed 6:13 WAT. That is earlier in the day than the 12:00 UTC I set initially, so R1 took the server's time, not mine.
- Packet Tracer's NTP didn't sync at first, twice. The clock stayed unsynchronized until I relaunched. R2's NTP server stayed in the INIT state, and the clock was unsynced until I fast-forwarded quite a bit. I don't know why.
- Stratum went 1 (SRV1), 2 (R1), 3 (R2 and R3). Each one is one more than the device it synchronized to.
- R1 stayed at stratum 2 after `ntp master 8`, so I never saw it at stratum 8. I think it keeps using 1.1.1.1 because that source has the lower stratum number, but I haven't tested it.
- I typed `ntp master 8`, but the running config shows `ntp master` with no number. I think 8 is the default and so isn't displayed, but I haven't checked.
- `ntp authenticate` is on R1, but its `ntp server 1.1.1.1` line has no key, and R1 stayed synchronized to it. I didn't look into why.
- The running config shows the key as `08224F4008 7`, not as `ccna`.
