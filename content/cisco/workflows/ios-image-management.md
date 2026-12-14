+++
title = 'IOS image management'
date = '2026-11-27T21:55:34-05:00'
weight = 140
draft = false
+++

## Restore a deleted IOS image from a TFTP server

The router loads IOS from an image file in flash. If that file is deleted or corrupted, the router can't boot IOS and stops at **ROMMON** (ROM monitor), a minimal environment with no IOS commands and no interface configuration. ROMMON's `tftpdnld` command downloads an IOS image from a TFTP server and writes it to flash. To use it, you need a copy of the image on a TFTP server before the failure happens.

These are the general steps:

1. Back up the configuration to flash and to the TFTP server.
2. Copy the IOS image to the TFTP server with `copy flash tftp`.
3. Delete the image and reload. The router can't boot and stops at ROMMON.
4. Set the ROMMON variables that tell `tftpdnld` how to reach the TFTP server.
5. Run `tftpdnld` to download the image to flash.
6. Run `reset` to boot the restored image.

### Back up the configuration

Save the running configuration to flash as `Backup-1`:

```text
R1#copy run flash
Destination filename [running-config]? Backup-1
Building configuration...
[OK]
R1#show flash
System flash directory:
File Length Name/status
5 728 Backup-1
```

Save the startup configuration to the TFTP server at 10.10.10.10 as `Backup-2`. This copy matters most. The `tftpdnld` warning later in this workflow says it erases all data on flash, which includes `Backup-1`:

```text
R1#copy start tftp
Address or name of remote host []? 10.10.10.10
Destination filename [R1-confg]? Backup-2
Writing startup-config....!!
[OK - 698 bytes]
698 bytes copied in 3.007 secs (242 bytes/sec)
```

### Back up the IOS image

Run `show flash` to find the IOS image filename. Here it's `c2900-universalk9-mz.SPA.151-4.M4.bin`. Then run `copy flash tftp` and enter the source filename, the server address, and the destination filename. Press Enter at the destination prompt to keep the original name:

```text
R1#show flash
System flash directory:
File Length Name/status
5 728 Backup-1
3 33591768 c2900-universalk9-mz.SPA.151-4.M4.bin
2 28282 sigdef-category.xml
1 227537 sigdef-default.xml
[33848315 bytes used, 221895685 available, 255744000 total]
249856K bytes of processor board System flash (Read/Write)
R1#copy flash tftp
Source filename []? c2900-universalk9-mz.SPA.151-4.M4.bin
Address or name of remote host []? 10.10.10.10
Destination filename [c2900-universalk9-mz.SPA.151-
4.M4.bin]?
```

### Delete the image and reload

This lab deletes the IOS image to simulate a lost or corrupted file. After the reload, the router finds no bootable image and stops at the `rommon 1 >` prompt:

```text
R1#delete flash:c2900-universalk9-mz.SPA.151-4.M4.bin
Delete filename [c2900-universalk9-mz.SPA.151-4.M4.bin]?
Delete flash:/c2900-universalk9-mz.SPA.151-4.M4.bin?
[confirm]
R1#reload
Proceed with reload? [confirm]
Boot process failed...
The system is unable to boot automatically. The BOOT
environment variable needs to be set to a bootable
image.
rommon 1 >
```

### Set the ROMMON variables

ROMMON doesn't read the IOS configuration, so it doesn't know the router's IP address or where the TFTP server is. You supply that information with environment variables. Set each one with `VARIABLE=value`:

| Variable          | Value in this example                   | Purpose                                     |
| ----------------- | --------------------------------------- | ------------------------------------------- |
| `IP_ADDRESS`      | `10.10.10.1`                            | IP address the router uses for the download |
| `IP_SUBNET_MASK`  | `255.255.255.0`                         | Subnet mask for `IP_ADDRESS`                |
| `DEFAULT_GATEWAY` | `10.10.10.1`                            | Gateway to reach a server on another subnet |
| `TFTP_SERVER`     | `10.10.10.10`                           | Address of the TFTP server                  |
| `TFTP_FILE`       | `c2900-universalk9-mz.SPA.151-4.M4.bin` | Image filename on the TFTP server           |

The TFTP server is on the router's own subnet, so the router reaches it directly and doesn't use the gateway. This example sets `DEFAULT_GATEWAY` to the router's own address.

### Download the image with tftpdnld

Run `tftpdnld`. ROMMON lists the variables so you can check them, then warns that the command erases all data on flash. Enter `y` to continue:

```text
rommon 2 > IP_ADDRESS=10.10.10.1
rommon 3 > IP_SUBNET_MASK=255.255.255.0
rommon 4 > DEFAULT_GATEWAY=10.10.10.1
rommon 5 > TFTP_SERVER=10.10.10.10
rommon 6 > TFTP_FILE=c2900-universalk9-mz.SPA.151-4.M4.bin
rommon 7 > tftpdnld
IP_ADDRESS: 10.10.10.1
IP_SUBNET_MASK: 255.255.255.0
DEFAULT_GATEWAY: 10.10.10.1
TFTP_SERVER: 10.10.10.10
TFTP_FILE: c2900-universalk9-mz.SPA.151-4.M4.bin
Invoke this command for disaster recovery only.
WARNING: all existing data in all partitions on flash will
be lost!
Do you wish to continue? y/n: [n]: y
```

### Boot the restored image

After the download finishes, run `reset` to restart the router. The router boots the restored IOS image from flash:

```text
rommon 8 > reset
```

## Upgrade the IOS image on a switch

To upgrade a switch, copy the new IOS image from a TFTP server to flash, point the switch at the new image, and reload. Run `show version` before and after the upgrade to confirm which version the switch runs.

These are the general steps:

1. Check the current IOS version with `show version`.
2. Copy the new image from the TFTP server to flash with `copy tftp flash`.
3. Set the image the switch boots with `boot system`.
4. Save the configuration with `copy run start`.
5. Reload the switch.
6. Confirm the new version with `show version`.

Run `show version` to see which IOS version the switch runs now:

```text
SW1>en
SW1#sh version
```

Run `copy tftp flash` and enter the TFTP server address and the image filename. Press Enter at the destination prompt to keep the same filename in flash:

```text
SW1#copy tftp flash
Address or name of remote host []? 10.10.10.10
Source filename []? c2960-lanbasek9-mz.150-2.SE4.bin
Destination filename [c2960-lanbasek9-mz.150-2.SE4.bin]? 
```

If flash holds more than one image, use the `boot system` command to tell the switch which one to load. Save the configuration with `copy run start` so the `boot system` command persists through the reload. Then reload the switch:

```text
SW1#config t
SW1(config)#boot system c2960-lanbasek9-mz.150-2.SE4.bin
SW1(config)#end
SW1#copy run start
SW1#reload
```

After the reload, `show version` confirms that the switch runs Version 15.0(2)SE4, the image you copied:

```text
SW1>en
SW1#show version
Cisco IOS Software, C2960 Software (C2960-LANBASEK9-M), Version 15.0(2)SE4, RELEASE SOFTWARE (fc1)
...
```
