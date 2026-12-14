+++
title = 'MAC and ARP tables'
date = '2026-11-27T21:55:34-05:00'
weight = 70
draft = false
+++

## View and clear the MAC address table

Run `show mac address-table dynamic` to list the MAC addresses the switch has learned and the port where it learned each one. Each entry maps a MAC address to a VLAN and a port. A port with several entries, like `Fa0/24` in this example, often connects to another switch or router.

```text
SW1#show mac address-table dynamic 
          Mac Address Table
-------------------------------------------

Vlan    Mac Address       Type        Ports
----    -----------       --------    -----

   1    0001.9626.8970    DYNAMIC      Fa0/24
   1    000c.cf84.8418    DYNAMIC      Fa0/24
   1    0060.2fb3.9152    DYNAMIC      Fa0/2
   1    0090.2b82.ab01    DYNAMIC      Fa0/1
   1    00d0.9701.02a9    DYNAMIC      Fa0/24
```

Run `clear mac address-table dynamic` to remove all dynamic entries. Clear the table when you want the switch to relearn addresses, for example after you move a device to a different port. The table stays empty until the switch receives new frames.

```text
SW1#clear mac address-table dynamic
SW1#show mac address-table dynamic 
          Mac Address Table
-------------------------------------------

Vlan    Mac Address       Type        Ports
----    -----------       --------    -----
```

## Configure port security on access ports

**Port security** limits which MAC addresses can send traffic into a switch port, and how many. If an unknown device connects to the port, or too many devices connect through it, the switch takes action against the port. By default, the switch shuts the port down.

Before you configure port security, find the MAC address of each host. On a Windows host, run `ipconfig /all` and read the **Physical Address** line. This example shows PC1, which connects to Fa0/1:

```text
C:\>ipconfig /all

FastEthernet0 Connection:(default port)

   Connection-specific DNS Suffix..: 
   Physical Address................: 0000.1111.1111
   Link-local IPv6 Address.........: FE80::200:CFF:FEA0:A359
   IPv6 Address....................: ::
   IPv4 Address....................: 10.10.10.10
   Subnet Mask.....................: 255.255.255.0
   Default Gateway.................: ::
```

You can also run `show mac-address-table` on the switch to see which MAC address it learned on each port:

```text
SW1#sh mac-address-table 
          Mac Address Table
-------------------------------------------

Vlan    Mac Address       Type        Ports
----    -----------       --------    -----

   1    0000.1111.1111    DYNAMIC     Fa0/1
   1    0000.2222.2222    DYNAMIC     Fa0/2
```

To configure port security:

1. Run `switchport mode access`. Port security doesn't work on a port that negotiates its mode with DTP, so set the mode explicitly.
2. Run `switchport port-security` to enable port security on the port. With no other settings, the port allows one MAC address, learns it from the first frame it receives, and shuts down if a second MAC address appears.
3. Optional: run `switchport port-security maximum <number>` to allow more than one MAC address.
4. Optional: run `switchport port-security mac-address <mac>` to configure an allowed MAC address manually.

This example allows two MAC addresses on Fa0/1, one configured manually as 0000.1111.1111. Fa0/2 uses the defaults:

```text
SW1(config)#int f0/1
SW1(config-if)#switchport mode access
SW1(config-if)#switchport port-security
SW1(config-if)#switchport port-security maximum 2
SW1(config-if)#switchport port-security mac-address 0000.1111.1111
SW1(config-if)#int f0/2
SW1(config-if)#switchport mode access
SW1(config-if)#switchport port-security
```

Send traffic between the hosts so the switch learns their MAC addresses. This example pings PC1 (10.10.10.10, on Fa0/1) from PC2 (10.10.10.11, on Fa0/2):

```text
C:\>ping 10.10.10.10

Pinging 10.10.10.10 with 32 bytes of data:

Reply from 10.10.10.10: bytes=32 time<1ms TTL=128
Reply from 10.10.10.10: bytes=32 time<1ms TTL=128
Reply from 10.10.10.10: bytes=32 time<1ms TTL=128
Reply from 10.10.10.10: bytes=32 time<1ms TTL=128

Ping statistics for 10.10.10.10:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 0ms, Maximum = 0ms, Average = 0ms
```

To verify, run `show port-security address` to list the secure MAC addresses on every port:

```text
SW1#sh port-security address
               Secure Mac Address Table
-----------------------------------------------------------------------------
Vlan    Mac Address       Type                          Ports   Remaining Age
                                                                   (mins)
----    -----------       ----                          -----   -------------
   1    0000.1111.1111    SecureConfigured              Fa0/1        -
   1    0000.2222.2222    DynamicConfigured             Fa0/2        -
-----------------------------------------------------------------------------
Total Addresses in System (excluding one mac per port)     : 0
Max Addresses limit in System (excluding one mac per port) : 1024
```

- **SecureConfigured:** you configured 0000.1111.1111 on Fa0/1 manually.
- **DynamicConfigured:** the switch learned 0000.2222.2222 on Fa0/2 from the host's traffic.

Run `show port-security interface <interface>` to see the settings and status of one port:

```text
SW1#sh port-security interface f0/1
Port Security              : Enabled
Port Status                : Secure-up
Violation Mode             : Shutdown
Aging Time                 : 0 mins
Aging Type                 : Absolute
SecureStatic Address Aging : Disabled
Maximum MAC Addresses      : 2
Total MAC Addresses        : 1
Configured MAC Addresses   : 1
Sticky MAC Addresses       : 0
Last Source Address:Vlan   : 0000.1111.1111:1
Security Violation Count   : 0
```

```text
SW1#sh port-security interface f0/2
Port Security              : Enabled
Port Status                : Secure-up
Violation Mode             : Shutdown
Aging Time                 : 0 mins
Aging Type                 : Absolute
SecureStatic Address Aging : Disabled
Maximum MAC Addresses      : 1
Total MAC Addresses        : 1
Configured MAC Addresses   : 0
Sticky MAC Addresses       : 0
Last Source Address:Vlan   : 0000.2222.2222:1
Security Violation Count   : 0
```

- **Port Status: Secure-up:** port security is on and the port is forwarding traffic.
- **Violation Mode: Shutdown:** the default action. If a violation occurs, the switch puts the port in the err-disabled state.
- **Maximum MAC Addresses:** Fa0/1 allows 2 addresses, as configured. Fa0/2 allows the default of 1.
- **Total MAC Addresses** and **Configured MAC Addresses:** Fa0/1 has one address, the one you configured. It can still learn one more. Fa0/2 has one learned address and no configured addresses, so it has reached its maximum.
- **Security Violation Count: 0:** no unauthorized device has tried to send traffic on either port.

## View the ARP table

Run `show arp` to list the IP-to-MAC address mappings the router has learned on its connected subnets. Use this command to confirm that the router can reach a neighbor at Layer 2, such as its next-hop router or a server. The **Age (min)** column shows how many minutes ago the router learned each entry. A `-` in that column marks the router's own interface address.

```text
R1#show arp
Protocol  Address          Age (min)  Hardware Addr   Type   Interface
Internet  10.10.10.1              -   0090.0CD7.0D01  ARPA   FastEthernet0/0
Internet  10.10.10.2              2   0004.9A96.A9A5  ARPA   FastEthernet0/0
Internet  10.10.10.10             2   0090.21C6.D284  ARPA   FastEthernet0/0
```
