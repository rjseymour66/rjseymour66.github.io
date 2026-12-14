+++
title = 'Device security and management'
date = '2026-11-27T21:55:34-05:00'
weight = 20
draft = false
+++

## Set the enable password and encrypt stored passwords

Two commands protect privileged EXEC mode:

- `enable password <password>` stores the password in plain text in the running configuration.
- `enable secret <password>` stores an MD5 hash of the password. The `5` before the hash marks the type, and the `$1$` prefix identifies an MD5 crypt hash.

If you configure both, the router uses the enable secret and ignores the enable password. In this example, `Password2` opens privileged EXEC mode and `Password1` doesn't:

```text
R1(config)#enable password Password1
R1(config)#enable secret Password2
R1#sh run
Building configuration...

Current configuration : 786 bytes
!
version 15.1
no service timestamps log datetime msec
no service timestamps debug datetime msec
no service password-encryption
!
hostname R1
!
!
!
enable secret 5 $1$mERr$J2XZHMOgpVVXdLjC9lYtE1
enable password Password1
```

Anyone who can view the configuration can read `Password1`. To hide plain-text passwords, run `service password-encryption` in global configuration mode:

```text
R1(config)#service password-encryption
R1(config)#
R1#
%SYS-5-CONFIG_I: Configured from console by console

R1#sh run
Building configuration...

Current configuration : 796 bytes
!
version 15.1
no service timestamps log datetime msec
no service timestamps debug datetime msec
service password-encryption
!
hostname R1
!
!
!
enable secret 5 $1$mERr$J2XZHMOgpVVXdLjC9lYtE1
enable password 7 0807404F0A1207180A59
```

The enable password now shows as type `7`, and the enable secret doesn't change. Type 7 is a weak, reversible cipher that only stops someone from reading the password over your shoulder. Tools can decode it in seconds, so use `enable secret` for privileged EXEC access.

## Set the console and VTY line options

Two line options make the CLI easier to use on the console and on remote sessions:

- `logging synchronous` reprints your command line after a log message interrupts it, so the message doesn't split what you're typing.
- `exec-timeout <minutes> [<seconds>]` ends an idle session after the time you set. This example ends a session after 15 idle minutes.

Set both options on the console line and on all 16 VTY lines:

```text
R1(config)#line console 0
R1(config-line)#logging synchronous
R1(config-line)#exec-timeout 15
R1(config-line)#exit
R1(config)#line vty 0 15
R1(config-line)#logging synchronous
R1(config-line)#exec-timeout 15
```

## Set a console password

By default, anyone with a cable to the console port gets user EXEC access without a password. To require one, run `login` and `password <password>` on the console line. IOS warns that login stays disabled until you set the password:

```text
R1(config)#line console 0
R1(config-line)#login
% Login disabled on line 0, until 'password' is set
R1(config-line)#password Example3
```

To test the password, run `logout` to end your session. The router prompts for the console password when you press Enter to start a new one:

```text
R1#logout
```

## Restrict VTY access with a password and an ACL

The **virtual terminal (VTY)** lines accept remote Telnet and SSH sessions. To require a password and allow sessions from one host only, follow these steps:

1. Create a standard ACL that permits the management host. This example permits 10.0.0.10.
2. Run `login` on the VTY lines to require a password. IOS warns that login stays disabled on each line until you set a password.
3. Run `password <password>` to set the VTY password.
4. Run `access-class <acl> in` to apply the ACL to incoming sessions. The ACL's implicit deny blocks every other source.

```text
R1(config)#access-list 1 permit host 10.0.0.10
R1(config)#line vty 0 15
R1(config-line)#login
% Login disabled on line 388, until 'password' is set
% Login disabled on line 389, until 'password' is set
...
% Login disabled on line 403, until 'password' is set
R1(config-line)#password Example1
R1(config-line)#access-class 1 in
```

IOS numbers the lines internally, so VTY 0 through 15 appear as lines 388 through 403 in the warnings.

## Display a banner before login

Run `banner login <delimiter>` to set a message that the router displays before the login prompt. The **delimiter** is a character that marks where the message ends. IOS prompts for the text, and you end it by entering the delimiter again. This example uses `"`:

```text
R1(config)#banner login "
Enter TEXT message.  End with the character '"'.
Authorized users only"
```

## Authenticate VTY users with a local username

A line password is shared by everyone who connects. To give each administrator their own credentials, create a local user with `username <name> secret <password>`. Then run `login local` on the VTY lines. The router then prompts for a username and password from its local database and ignores the line password:

```text
R1(config)#username admin secret Example2
R1(config)#line vty 0 15
R1(config-line)#login local
```

`secret` stores the password as a hash, the same way `enable secret` does.

## Enable SSH on a router

**Secure Shell (SSH)** encrypts remote sessions, but Telnet sends everything in plain text. To enable SSH, the router needs an RSA key pair. IOS names the key pair from the hostname and the domain name, so set both before you generate the keys. R1 already has its hostname, so set the domain name:

```text
R1(config)#ip domain-name example.com
```

Run `crypto key generate rsa` in global configuration mode, then enter the key size in bits. SSH version 2 requires a key of at least 768 bits:

```text
R1(config)#crypto key generate rsa
The name for the keys will be: R1.example.com
Choose the size of the key modulus in the range of 360 to 4096 for your
  General Purpose Keys. Choosing a key modulus greater than 512 may take
  a few minutes.

How many bits in the modulus [512]: 768
% Generating 768 bit RSA keys, keys will be non-exportable...[OK]
```

SSH starts as soon as the keys exist. To test it, connect from a host with `ssh -l <username> <address>`. The VTY lines use `login local`, so log in with the local username and secret:

```text
C:\>ssh -l admin 10.0.0.1

Password: 



R1>exit
```

The VTY lines still accept Telnet, which sends the session in plain text. To allow SSH only, run `transport input ssh` on the VTY lines. Then run `ip ssh version 2` in global configuration mode. By default, IOS accepts both SSH version 1 and version 2, and this command limits the router to the more secure version 2:

```text
R1(config)#line vty 0 15
R1(config-line)#transport input ssh
R1(config-line)#exit
R1(config)#ip ssh version 2
```

## Sync the clock with an NTP server

**Network Time Protocol (NTP)** syncs the router's clock with a time server, so that log messages and timestamps on every device line up. Run `clock timezone <name> <hours-offset>` to set the local time zone, then run `ntp server <address>` to point the router at the server:

```text
R1(config)#clock timezone PST -8
R1(config)#ntp server 10.0.1.100
```

The time zone only changes how the router displays time. NTP always works in UTC. The clock doesn't sync right away, because NTP exchanges several messages with the server before it trusts the time. Wait a few minutes, then run `show ntp status`:

```text
R1#sh clock
7:6:8.478 PST Fri Dec 11 2026
R1#sh ntp status 
Clock is synchronized, stratum 2, reference is 10.0.1.100
nominal freq is 250.0000 Hz, actual freq is 249.9990 Hz, precision is 2**24
reference time is FFFFFFFFEE986B70.000003BE (15:6:24.958 UTC Fri Dec 11 2026)
clock offset is 1.00 msec, root delay is 0.00  msec
root dispersion is 41.53 msec, peer dispersion is 0.12 msec.
loopfilter state is 'CTRL' (Normal Controlled Loop), drift is - 0.000001193 s/s system poll interval is 4, last update was 3 sec ago.
```

The first line confirms the sync:

- **Clock is synchronized:** R1 accepted the server's time.
- **Stratum 2:** The **stratum** is the number of hops from an authoritative time source. R1 is one level below the server, so the server is stratum 1.
- **Reference is 10.0.1.100:** R1 syncs to this server.

The reference time is 15:06 UTC, and `show clock` displays 7:06 PST, eight hours earlier. Packet Tracer shows the time as `7:6:8.478` instead of zero-padding each field like `07:06:08.478`.

Until the clock syncs, `show ntp status` shows `Clock is unsynchronized, stratum 16` and `never updated`. If the clock stays that way, ping the server to check reachability, and run `show ntp associations` to see whether R1 gets replies.

## Enable SNMP with community strings

**Simple Network Management Protocol (SNMP)** lets a management station read a device's status and change its settings. SNMPv2c authenticates requests with a **community string**, which works like a password. Run `snmp-server community <string> <ro|rw>` in global configuration mode:

- `ro` (read-only) lets the station read values from the router.
- `rw` (read-write) also lets the station change the router's configuration.

The first community string starts the SNMP agent, and IOS logs a warm start message:

```text
R1(config)#snmp-server community Example4 ro
%SNMP-5-WARMSTART: SNMP agent on host R1 is undergoing a warm start
R1(config)#snmp-server community Example5 rw
```

SNMPv2c sends community strings in plain text. Anyone who captures the read-write string can change the router's configuration, so limit `rw` access or use SNMPv3, which adds authentication and encryption.

## Send log messages to a syslog server

By default, the router logs messages to the console and to a buffer in memory. To keep logs after a reload and collect them from every device in one place, send them to a **syslog server**. Run `logging <address>` to set the server, then run `logging trap <level>` to set the lowest severity that the router sends:

```text
R1(config)#logging 10.0.0.100
R1(config)#logging trap debugging
```

The router sends messages at the level you set and every more severe level. `debugging` is the least severe level, so R1 sends all messages:

| Level | Keyword | Description |
| --- | --- | --- |
| 0 | emergencies | System is unusable |
| 1 | alerts | Immediate action needed |
| 2 | critical | Critical conditions |
| 3 | errors | Error conditions |
| 4 | warnings | Warning conditions |
| 5 | notifications | Normal but significant conditions |
| 6 | informational | Informational messages |
| 7 | debugging | Debugging messages |

To verify the setup, run `show logging` and read the **Trap logging** section:

```text
R1#sh logging
Syslog logging: enabled (0 messages dropped, 0 messages rate-limited,
          0 flushes, 0 overruns, xml disabled, filtering disabled)

No Active Message Discriminator.


No Inactive Message Discriminator.


    Console logging: level debugging, 3 messages logged, xml disabled,
          filtering disabled
    Monitor logging: level debugging, 3 messages logged, xml disabled,
          filtering disabled
    Buffer logging:  level debugging, 0 messages logged, xml disabled,
          filtering disabled

    Logging Exception size (4096 bytes) 
    Count and timestamp logging messages: disabled
    Persistent logging: disabled

No active filter modules.

ESM: 0 messages dropped
    Trap logging: level debugging, 3 message lines logged
        Logging to 10.0.0.100  (udp port 514,  audit disabled,
             authentication disabled, encryption disabled, link up),
             2 message lines logged,
             0 message lines rate-limited,
             0 message lines dropped-by-MD,
             xml disabled, sequence number disabled
             filtering disabled

Log Buffer (4096 bytes):
```

The **Trap logging** line shows level `debugging`. R1 sends to 10.0.0.100 on UDP port 514, the standard syslog port, and has sent 2 messages to the server so far.
