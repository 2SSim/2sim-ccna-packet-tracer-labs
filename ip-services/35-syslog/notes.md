# Syslog

- **Date:** 2026-12-03
- **Topic area:** IP services (syslog severity levels, timestamps, logging to a telnet session, the buffer and a syslog server)
- **Difficulty:** Easy

## Objective
Look at the syslog messages R1 produces and their severity level, turn on timestamps, find out why messages don't show in a telnet session at first, resize the logging buffer to 8192 bytes, and send R1's logs to a syslog server (SRV1) at level debugging.

## Topology
![Starting-state topology with R1 on the right, SW1 in the centre, PC1 on the left, SRV1 at the bottom left and PC2 at the top, with a console cable from PC2 to R1](images/lab35pt1.png)

One LAN on 192.168.1.0/24 with PC1, SRV1 and R1 connected through SW1. PC2 is not on the LAN. It connects to R1's console port with a console cable. The screenshot was taken in the starting state.


## Starting state
R1 already had a local username, an enable password, and local login on the console and VTY lines, with telnet allowed on the VTY lines. The password for both is `ccna`.

```
enable password ccna
username 2SSim password 0 ccna
line con 0
 login local
line vty 0 4
 login local
 transport input telnet
line vty 5 15
 login local
 transport input telnet
```


## Key configuration

### Console session, shutdown, timestamps:

On PC2, I went to Desktop > Terminal > Port configuration and clicked OK with the default settings. I logged in with the local username and password, then shut down and re-enabled G0/0:

```
R1> enable
R1# configure terminal
R1(config)# interface gigabitethernet0/0
R1(config-if)# shutdown
R1(config-if)# no shutdown
R1(config-if)# exit
R1(config)# exit
```

Then I enabled timestamps on log messages:

```
R1# configure terminal
R1(config)# service timestamps log datetime msec
R1(config)# exit
```

### Telnet from PC1:

On PC1, I opened Desktop > Command Prompt and telnetted to R1's G0/0 address, then logged in with the same username and password:

```
C:\> telnet 192.168.1.1
Trying 192.168.1.1 ...Open
```

I enabled an unused interface, G0/1, from that session:

```
R1> enable
R1# configure terminal
R1(config)# interface gigabitethernet0/1
R1(config-if)# no shutdown
R1(config-if)# exit
R1(config)# exit
```

No syslog message appeared in the session. The lab says there is no `logging monitor` command in Packet Tracer, but that it is on by default. I then turned on logging for my session and shut G0/1 again:

```
R1# terminal monitor
R1# configure terminal
R1(config)# interface gigabitethernet0/1
R1(config-if)# shutdown
R1(config-if)# exit
R1(config)# exit
```

### Logging buffer size:

I stayed in the telnet session on PC1 for the rest of the lab.

```
R1# configure terminal
R1(config)# logging buffer 8192
R1(config)# exit
```

### Logging to SRV1
```
R1# configure terminal
R1(config)# logging host 192.168.1.100
R1(config)# logging trap debugging
R1(config)# exit
```

## Verification

### Syslog messages and severity:

These printed on the console when I shut down G0/0, re-enabled it, and left config mode:

```
%LINK-5-CHANGED: Interface GigabitEthernet0/0, changed state to administratively down
%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet0/0, changed state to down

%LINK-5-CHANGED: Interface GigabitEthernet0/0, changed state to up
%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet0/0, changed state to up

%SYS-5-CONFIG_I: Configured from console by console
```

The severity level of these messages is 5, which is Notification.

After enabling timestamps, the message I got when I left config mode had a timestamp in front of it. Its severity is still 5.

```
R1(config)# service timestamps log datetime msec
R1(config)# exit
R1#
*Feb 28, 16:52:23.5252: SYS-5-CONFIG_I: Configured from console by console
```

### Telnet session:

After `no shutdown` on G0/1 in the telnet session, no syslog message appeared. I hadn't run `terminal monitor` yet. After I ran it and shut G0/1, the messages appeared in the session, and both have a severity of 5:

```
R1(config-if)#
*Feb 28, 17:03:59.033: %LINK-5-CHANGED: Interface GigabitEthernet0/1, changed state to administratively down
R1(config-if)# exit
R1(config)# exit
R1#
*Feb 28, 17:04:14.044: SYS-5-CONFIG_I: Configured from console by console
```

The command `terminal monitor` has to be run in every new remote session in real networks, but the log messages appear across telnet sessions in Packet Tracer.

### Buffer:

Before the change, cropped to the logging lines and a few buffer entries:

```
R1#show logging
Syslog logging: enabled (0 messages dropped, 0 messages rate-limited,
          0 flushes, 0 overruns, xml disabled, filtering disabled)

    Console logging: level debugging, 14 messages logged, xml disabled,
          filtering disabled
    Monitor logging: level debugging, 3 messages logged, xml disabled,
          filtering disabled
    Buffer logging:  level debugging, 0 messages logged, xml disabled,
          filtering disabled

    Logging Exception size (4096 bytes) 
    Count and timestamp logging messages: disabled
    Persistent logging: disabled

ESM: 0 messages dropped
    Trap logging: level informational, 14 message lines logged

Log Buffer (4096 bytes):

*Feb 28, 16:59:32.5959: %LINK-3-UPDOWN: Interface GigabitEthernet0/1, changed state to down

*Feb 28, 16:59:32.5959: %LINK-3-UPDOWN: Interface GigabitEthernet0/1, changed state to down

*Feb 28, 17:03:59.033: %LINK-5-CHANGED: Interface GigabitEthernet0/1, changed state to administratively down

*Feb 28, 17:03:59.033: %LINK-5-CHANGED: Interface GigabitEthernet0/1, changed state to administratively down

*Feb 28, 17:03:59.033: %LINK-5-CHANGED: Interface GigabitEthernet0/1, changed state to administratively down
```

The `%LINK-3-UPDOWN` message at 16:59:32 is the one from my first `no shutdown` on G0/1. It is in the buffer, but it never printed in my telnet session.

The command also printed a message, with the new size at the end:

```
R1(config)# logging buffer 8192
R1(config)#
*Feb 28, 17:10:01.1010: SYS-5-LOG_CONFIG_CHANGE: Buffer logging: level debugging, xml disabled, filtering disabled, size (8192) 
```

After the change:

```
R1#show logging
    Buffer logging:  level debugging, 0 messages logged, xml disabled,
          filtering disabled

    Logging Exception size (8192 bytes) 
ESM: 0 messages dropped
    Trap logging: level informational, 16 message lines logged

Log Buffer (8192 bytes):

*Feb 28, 17:10:01.1010: SYS-5-LOG_CONFIG_CHANGE: Buffer logging: level debugging, xml disabled, filtering disabled, size (8192) 

*Feb 28, 17:10:01.1010: SYS-5-LOG_CONFIG_CHANGE: Buffer logging: level debugging, xml disabled, filtering disabled, size (8192) 

*Feb 28, 17:10:01.1010: SYS-5-LOG_CONFIG_CHANGE: Buffer logging: level debugging, xml disabled, filtering disabled, size (8192) 

*Feb 28, 17:10:14.1010: SYS-5-CONFIG_I: Configured from console by console
```

The buffer is now 8192 bytes, and the Logging Exception size changed from 4096 to 8192 with it. The buffer now starts at 17:10:01, so the older messages are gone. I think the buffer was cleared when I changed its size, but I haven't tested it.

### Syslog server:

The command printed this on R1:

```
R1(config)# logging host 192.168.1.100
R1(config)# logging trap debugging
R1(config)# exit
R1#
*Feb 28, 17:14:33.1414: SYS-5-CONFIG_I: Configured from console by console
*Feb 28, 17:14:33.1414:  %SYS-6-LOGGINGHOST_STARTSTOP: Logging to host 192.168.1.100 port 514 started - CLI initiated
```

Cropped to the trap lines of `show logging`:

```
R1#show logging
ESM: 0 messages dropped
    Trap logging: level debugging, 18 message lines logged
        Logging to 192.168.1.100  (udp port 514,  audit disabled,
             authentication disabled, encryption disabled, link up),
             2 message lines logged,
             0 message lines rate-limited,
             0 message lines dropped-by-MD,
             xml disabled, sequence number disabled
             filtering disabled
```

The trap level went from informational to debugging.

Right after enabling server logging, I bounced the unused G0/1 interface to see what would arrive. This is the syslog table on SRV1's Services tab afterwards. Three of the four messages are clipped in the screenshot, so the full text is in the table below it.

![SRV1 Services tab showing the syslog table with four entries from 192.168.1.1](images/lab35pt2.png)

| S/N | Time | HostName | Message |
|---|---|---|---|
| 1 | 02.28.1993 05:18:06.114 PM | 192.168.1.1 | %LINK-3-UPDOWN: Interface GigabitEthernet0/1, changed state to down |
| 2 | 02.28.1993 05:18:24.743 PM | 192.168.1.1 | %LINK-5-CHANGED: Interface GigabitEthernet0/1, changed state to administratively down |
| 3 | 02.28.1993 05:18:35.517 PM | 192.168.1.1 | %SYS-5-CONFIG_I: Configured from console by console |
| 4 | 02.28.1993 05:19:03.986 PM | 192.168.1.1 | %LINK-3-UPDOWN: Interface GigabitEthernet0/1, changed state to down |

## Things to note
- The `%LINK-5-CHANGED` and `%LINEPROTO-5-UPDOWN` messages have a `%` in front of them, but the timestamped `SYS-5-CONFIG_I` and `SYS-5-LOG_CONFIG_CHANGE` messages don't. I didn't look into why.
- The milliseconds in the timestamps repeat the minutes, for example, 17:14:33.1414 and 16:52:23.5252. I didn't look into why.
- Enabling G0/1 produced `%LINK-3-UPDOWN` (severity 3), while shutting it down produced `%LINK-5-CHANGED` (severity 5).
- `show logging` reports `Buffer logging: level debugging, 0 messages logged` even when the Log Buffer below it has entries. I didn't look into why.
- The buffer already showed level debugging and a 4096-byte size before I ran `logging buffer 8192`, so the only thing I saw change was the size.
