+++
title = 'Configuration management'
date = '2026-11-27T21:55:34-05:00'
weight = 130
draft = false
+++

## Filter the running configuration by section

The full running configuration is long, so finding one setting means scrolling through every line. Pipe `show running-config` to `section` to display only the lines that match a pattern, along with any indented lines under them. The pattern can match anywhere in a line:

```text
R1#sh run | section version
version 15.1
 version 2
ip flow-export version 9
R1#sh run | section interface
interface FastEthernet0/0
 ip address 10.0.0.1 255.255.255.0
 duplex auto
 speed auto
 shutdown
interface FastEthernet0/1
 ip address 10.0.1.1 255.255.255.0
 duplex auto
 speed auto
interface FastEthernet1/0
 ip address 10.0.2.1 255.255.255.0
 duplex auto
 speed auto
interface FastEthernet1/1
 bandwidth 10000
 ip address 10.0.3.1 255.255.255.0
 duplex auto
 speed auto
interface Vlan1
 no ip address
 shutdown
```

- `section version` matches three lines: the IOS version (`version 15.1`), the RIP version under `router rip` (` version 2`), and the NetFlow export version (`ip flow-export version 9`). The indented ` version 2` line appears without its parent `router rip` line, so you need to know where it belongs.
- `section interface` matches each `interface` line and displays every command configured under it. This is a quick way to check addresses, shutdown state, and other settings for all interfaces at once.

## Reset a router and save its configuration

Run `show running-config | exclude !` to view the running configuration without the `!` separator lines. The `exclude` filter hides every line that contains the string you specify, so the output is shorter and easier to scan:

```text
R1#sh running-config | exclude !
Building configuration...

Current configuration : 700 bytes
version 15.1
no service timestamps log datetime msec
no service timestamps debug datetime msec
no service password-encryption
hostname R1
ip cef
no ipv6 cef
license udi pid CISCO2911/K9 sn FTX152447Z1
spanning-tree mode pvst
interface GigabitEthernet0/0
 ip address 10.10.10.1 255.255.255.0
 duplex auto
 speed auto
interface GigabitEthernet0/1
 no ip address
 duplex auto
 speed auto
 shutdown
interface GigabitEthernet0/2
 no ip address
 duplex auto
 speed auto
 shutdown
interface Vlan1
 no ip address
 shutdown
ip classless
ip flow-export version 9
line con 0
line aux 0
line vty 0 4
 login
end
```

To reset the router to a blank configuration, run `write erase` to erase the startup configuration from NVRAM. Then run `reload` to restart the router. The router boots with no saved configuration:

```text
R1#write erase
Erasing the nvram filesystem will remove all configuration files! Continue? [confirm]y[OK]
Erase of nvram: complete
%SYS-7-NV_BLOCK_INIT: Initialized the geometry of nvram
R1#reload
Proceed with reload? [confirm]ySystem Bootstrap, Version 15.1(4)M4, RELEASE SOFTWARE (fc1)
```

The `exec-timeout` command sets how long an idle console session stays open before the router logs you out. The first value is minutes and the second is seconds, so `exec-timeout 30 0` sets a 30-minute timeout. After you change the configuration, run `copy run start` to save the running configuration to the startup configuration. Changes you don't save are lost when the router reloads:

```text
R1(config)#line con 0
R1(config-line)#exec-timeout 30 0
R1(config-line)#end
R1#
%SYS-5-CONFIG_I: Configured from console by console

R1#copy run start
Destination filename [startup-config]? 
Building configuration...
[OK]
```

## Back up the configuration to flash and a TFTP server

Back up the configuration before you make major changes so you can restore it if something goes wrong. You can save a copy to the router's flash memory or to a server on the network.

Run `copy run flash` to save the running configuration as a file in flash. At the prompt, enter a filename. Then run `show flash` to confirm that the file exists. The output lists each file with its size in bytes. Here, `bak1` is 722 bytes, and the IOS image `c2900-universalk9-mz.SPA.151-4.M4.bin` is stored in the same directory:

```text
R1#copy run flash
Destination filename [running-config]? bak1
Building configuration...
[OK]
R1#show flash

System flash directory:
File  Length   Name/status
  6   722      bak1
  3   33591768 c2900-universalk9-mz.SPA.151-4.M4.bin
  4   696      demo
  5   722      running-config
  2   28282    sigdef-category.xml
  1   227537   sigdef-default.xml
[33849727 bytes used, 221894273 available, 255744000 total]
249856K bytes of processor board System flash (Read/Write)
```

A backup in flash is lost if the router fails. To keep a copy off the router, run `copy start tftp` to send the startup configuration to a Trivial File Transfer Protocol (TFTP) server. Enter the server's address and a filename. The router suggests `R1-confg` as the default name. This example saves the file as `bak2` on the server at 10.10.10.10:

```text
R1#copy start tftp
Address or name of remote host []? 10.10.10.10
Destination filename [R1-confg]? bak2

Writing startup-config....!!
[OK - 722 bytes]

722 bytes copied in 3.028 secs (238 bytes/sec)
```

## Recover a lost enable password

If you lose the enable password, you can't enter privileged EXEC mode. To recover access without losing the saved configuration, you change the **configuration register** so the router ignores the startup configuration at boot. The configuration register is a 16-bit value that controls how the router boots. You then load the saved configuration, remove or replace the password, and set the register back to its default.

These are the general steps:

1. Boot the router into ROMMON.
2. Set the configuration register to `0x2142` with `confreg`, then restart with `reset`.
3. Answer `no` to the initial configuration dialog.
4. Load the saved configuration with `copy start run`.
5. Remove or replace the enable secret.
6. Run `no shutdown` on G0/0.
7. Set the configuration register back to `0x2102`.
8. Save the configuration and reload.

### How the configuration register controls booting

| Value    | Boot behavior                                      |
| -------- | -------------------------------------------------- |
| `0x2102` | Default. Loads IOS and the startup configuration.  |
| `0x2142` | Loads IOS but ignores the startup configuration.   |
| `0x2120` | Boots into ROMMON instead of IOS.                  |

The last hex digit is the boot field. A `0` boots the router into ROMMON. The `4` in `0x2142` tells the router to ignore the startup configuration in NVRAM.

### Set a password to recover

This example first sets an enable secret and saves it, so there's a password to recover. The `do` prefix runs a privileged EXEC command from configuration mode:

```text
R1(config)#enable secret ExamplePassword1
R1(config)#do copy run start
Destination filename [startup-config]? 
Building configuration...
[OK]
```

### Boot into ROMMON

Set the configuration register to `0x2120` and reload. The router boots into **ROMMON** (ROM monitor), a minimal environment that runs before IOS loads. On a real router you're locked out of, you can't run `config-register`. Instead, you send a break signal from the console during boot to reach ROMMON:

```text
R1(config)#config-register 0x2120
R1(config)#end
R1#
%SYS-5-CONFIG_I: Configured from console by console

R1#reload
```

### Bypass the startup configuration

In ROMMON, `confreg 0x2142` sets the register to ignore the startup configuration, and `reset` restarts the router. IOS boots with a blank running configuration, so the router starts the initial configuration dialog. Answer `no`:

```text
rommon 1 > confreg 0x2142
rommon 2 > reset

Would you like to enter the initial configuration dialog? [yes/no]: no
```

The running configuration is blank. The hostname is the default `Router`, and G0/0 has no IP address:

```text
Router#sh run | exclude !
Building configuration...

Current configuration : 695 bytes
version 15.1
no service timestamps log datetime msec
no service timestamps debug datetime msec
no service password-encryption
hostname Router
no ip cef
no ipv6 cef
license udi pid CISCO2911/K9 sn FTX152447Z1
spanning-tree mode pvst
interface GigabitEthernet0/0
 no ip address
 duplex auto
 speed auto
 shutdown
```

The startup configuration is still in NVRAM. It contains the hostname `R1`, the enable secret, and the G0/0 address:

```text
Router#sh start
Using 771 bytes
version 15.1
no service timestamps log datetime msec
no service timestamps debug datetime msec
no service password-encryption
hostname R1
enable secret 5 $1$mERr$J2XZHMOgpVVXdLjC9lYtE1
no ip cef
no ipv6 cef
license udi pid CISCO2911/K9 sn FTX152447Z1
spanning-tree mode pvst
interface GigabitEthernet0/0
 ip address 10.10.10.1 255.255.255.0
 duplex auto
 speed auto
interface GigabitEthernet0/1
 no ip address
 duplex auto
 speed auto
 shutdown
interface GigabitEthernet0/2
 no ip address
 duplex auto
 speed auto
 shutdown
interface Vlan1
 no ip address
 shutdown
ip classless
ip flow-export version 9
line con 0
 exec-timeout 30 0
line aux 0
line vty 0 4
 login
end
```

### Restore the saved configuration

Run `copy start run` to load the startup configuration into the running configuration. The prompt changes to `R1` because the router applies the saved hostname:

```text
Router#copy start run
Destination filename [running-config]? 

771 bytes copied in 0.416 secs (1853 bytes/sec)
R1#
```

The `copy start run` command merges the startup configuration into the running configuration instead of replacing it. G0/0 gets its IP address, but it keeps the `shutdown` command from the blank configuration because the startup configuration contains no `no shutdown` to remove it. G0/0 is administratively down:

```text
R1#sh ip int brief
Interface              IP-Address      OK? Method Status                Protocol 
GigabitEthernet0/0     10.10.10.1      YES manual administratively down down 
GigabitEthernet0/1     unassigned      YES unset  administratively down down 
GigabitEthernet0/2     unassigned      YES unset  administratively down down 
Vlan1                  unassigned      YES unset  administratively down down
R1#sh run
Building configuration...

Current configuration : 781 bytes
version 15.1
no service timestamps log datetime msec
no service timestamps debug datetime msec
no service password-encryption
hostname R1
enable secret 5 $1$mERr$J2XZHMOgpVVXdLjC9lYtE1
no ip cef
no ipv6 cef
license udi pid CISCO2911/K9 sn FTX152447Z1
spanning-tree mode pvst
interface GigabitEthernet0/0
 ip address 10.10.10.1 255.255.255.0
 duplex auto
 speed auto
 shutdown
```

### Remove the password and restore the register

Bring up G0/0 with `no shutdown`, then remove the forgotten password with `no enable secret`. IOS accepts the global command from interface configuration mode and returns you to global configuration mode. Set the configuration register back to `0x2102` so the router loads the startup configuration on the next boot. If you leave it at `0x2142`, the router ignores the saved configuration every time it reloads. Save the configuration and reload:

```text
R1#conf t
Enter configuration commands, one per line.  End with CNTL/Z.
R1(config)#int g0/0
R1(config-if)#no shutdown

R1(config-if)#
%LINK-5-CHANGED: Interface GigabitEthernet0/0, changed state to up

%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet0/0, changed state to up

R1(config-if)#no enable secret
R1(config)#config-register 0x2102
R1(config)#end
R1#
%SYS-5-CONFIG_I: Configured from console by console

R1#copy run start
Destination filename [startup-config]? 
Building configuration...
[OK]
R1#reload
Proceed with reload? [confirm]
```

### Verify the recovery

After the reload, R1 loads its saved configuration. The `enable` command doesn't prompt for a password, the running configuration has no enable secret, and G0/0 is up/up. The `NVRAM` method shows that G0/0 got its address from the startup configuration:

```text
R1>en
R1#sh run
Building configuration...

Current configuration : 722 bytes
version 15.1
no service timestamps log datetime msec
no service timestamps debug datetime msec
no service password-encryption
hostname R1
no ip cef
no ipv6 cef
license udi pid CISCO2911/K9 sn FTX152447Z1
spanning-tree mode pvst
interface GigabitEthernet0/0
 ip address 10.10.10.1 255.255.255.0
 duplex auto
 speed auto
R1#sh ip int brief
Interface              IP-Address      OK? Method Status                Protocol 
GigabitEthernet0/0     10.10.10.1      YES NVRAM  up                    up 
```
