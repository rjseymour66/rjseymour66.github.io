+++
title = 'Interfaces'
date = '2026-11-27T21:55:34-05:00'
weight = 30
draft = false
+++

## Find configured interfaces

Run `show ip interface brief` to list each interface with its IP address and status in a single table. Use this command to check which interfaces have addresses and which are up. An interface with no IP address shows `unassigned` in the **IP-Address** column. An interface that's shut down shows `administratively down` in the **Status** column. The example uses the abbreviated form, `sh ip int brief`.

```text
R1#sh ip int brief
Interface              IP-Address      OK? Method Status                Protocol 
GigabitEthernet0/0     10.10.10.1      YES manual up                    up 
GigabitEthernet0/1     unassigned      YES unset  administratively down down 
GigabitEthernet0/2     unassigned      YES unset  administratively down down 
Vlan1                  unassigned      YES unset  administratively down down
```

## Find an interface MAC address

Run `show interface <interface>` to display an interface's status and hardware details, including its MAC address. Find the line that begins with `Hardware is`. The value after `address is` is the MAC address the interface currently uses. The `bia` value in parentheses is the burned-in address, which the manufacturer assigned. The two values match unless someone configures a different MAC address on the interface.

```text
R1#show interface g0/0
GigabitEthernet0/0 is up, line protocol is up (connected)
  Hardware is CN Gigabit Ethernet, address is 0090.2b82.ab01 (bia 0090.2b82.ab01)
...
```

## Add an interface description

Run `description <text>` in interface configuration mode to label an interface. A description records what the interface connects to, so you and other administrators can identify links without tracing cables. The description has no effect on how the interface forwards traffic. It appears in `show running-config`, `show interfaces`, and `show interfaces description`.

```text
R1#conf t
Enter configuration commands, one per line.  End with CNTL/Z.
R1(config)#int f0/0
R1(config-if)#description Link to SW1
```

## Find an interface's speed and duplex

Run `show interfaces <interface>` to check the speed and duplex that an interface is using. Find the line that shows the duplex setting and speed, such as `Full-duplex, 100Mb/s`. Both ends of a link must use the same duplex setting. Don't confuse this line with the `BW` value, which is a configurable bandwidth that routing protocols use to calculate metrics. The `Description` line shows the label you set with the `description` command.

```text
SW1#sh int f0/1
FastEthernet0/1 is up, line protocol is up (connected)
  Hardware is Lance, address is 00e0.8fd6.8901 (bia 00e0.8fd6.8901)
  Description: Link to R1
 BW 100000 Kbit, DLY 100 usec,
     reliability 255/255, txload 1/255, rxload 1/255
  Encapsulation ARPA, loopback not set
  Keepalive set (10 sec)
  Full-duplex, 100Mb/s
```

## Set an interface's speed and duplex

By default, Ethernet interfaces autonegotiate speed and duplex with the device on the other end of the link. To set them manually, run `duplex <full|half>` and `speed <10|100|1000>` in interface configuration mode. Configure both values on both ends of the link. If you set both values on one end only, that end stops autonegotiating. The other end can sense the speed but defaults to half duplex at 10 or 100 Mbps, which causes a duplex mismatch.

```text
SW1#conf t
Enter configuration commands, one per line.  End with CNTL/Z.
SW1(config)#int f0/2
SW1(config-if)#duplex full
SW1(config-if)#speed 100
```

## Create a loopback interface

Run `interface loopback <number>` in global configuration mode to create a **loopback interface**. A loopback is a virtual interface that isn't tied to a physical port. It stays up unless you shut it down, so it doesn't depend on any physical link. Assign it an IP address with a /32 mask (`255.255.255.255`), then run `do sh ip route` to confirm that the router added the route.

```text
R1(config)#interface loopback0

R1(config-if)#
%LINK-3-UPDOWN: Interface Loopback0, changed state to down

%LINEPROTO-5-UPDOWN: Line protocol on Interface Loopback0, changed state to up

R1(config-if)#ip address 192.168.0.1 255.255.255.255
R1(config-if)#do sh ip route
Codes: L - local, C - connected, S - static, R - RIP, M - mobile, B - BGP
       D - EIGRP, EX - EIGRP external, O - OSPF, IA - OSPF inter area
       N1 - OSPF NSSA external type 1, N2 - OSPF NSSA external type 2
       E1 - OSPF external type 1, E2 - OSPF external type 2, E - EGP
       i - IS-IS, L1 - IS-IS level-1, L2 - IS-IS level-2, ia - IS-IS inter area
       * - candidate default, U - per-user static route, o - ODR
       P - periodic downloaded static route

Gateway of last resort is not set

     10.0.0.0/8 is variably subnetted, 13 subnets, 3 masks
C       10.0.0.0/24 is directly connected, FastEthernet0/0
L       10.0.0.1/32 is directly connected, FastEthernet0/0
C       10.0.1.0/24 is directly connected, FastEthernet0/1
L       10.0.1.1/32 is directly connected, FastEthernet0/1
C       10.0.2.0/24 is directly connected, FastEthernet1/0
L       10.0.2.1/32 is directly connected, FastEthernet1/0
C       10.0.3.0/24 is directly connected, FastEthernet1/1
L       10.0.3.1/32 is directly connected, FastEthernet1/1
S       10.1.0.0/16 [95/0] via 10.0.3.2
D       10.1.0.0/24 [90/30720] via 10.0.0.2, 00:12:36, FastEthernet0/0
D       10.1.1.0/24 [90/33280] via 10.0.0.2, 00:12:36, FastEthernet0/0
D       10.1.2.0/24 [90/35840] via 10.0.0.2, 00:12:36, FastEthernet0/0
D       10.1.3.0/24 [90/289280] via 10.0.0.2, 00:12:36, FastEthernet0/0
     192.168.0.0/32 is subnetted, 1 subnets
C       192.168.0.1/32 is directly connected, Loopback0
```

The last two lines show the new route. The router lists `192.168.0.1/32` as a connected (`C`) route on `Loopback0`. Each physical interface has a connected route for its /24 subnet and a separate local (`L`) /32 route for its own address. The loopback has only the connected route, because its /32 subnet already matches its single address.

## Get an interface IP address from DHCP

A router interface can get its IP address from a DHCP server instead of a static address. ISPs commonly assign the address on the link to a customer's router this way. To make an interface a DHCP client, run `ip address dhcp` in interface configuration mode. This example sets R1's Fa0/0, which is administratively down with no address, to get its address from DHCP:

```text
R1#sh ip int brief
Interface              IP-Address      OK? Method Status                Protocol 
FastEthernet0/0        unassigned      YES unset  administratively down down 
FastEthernet0/1        10.10.10.1      YES manual up                    up 
FastEthernet1/0        10.10.20.1      YES manual up                    up 
FastEthernet1/1        unassigned      YES unset  administratively down down 
Vlan1                  unassigned      YES unset  administratively down down
R1#conf t
Enter configuration commands, one per line.  End with CNTL/Z.
R1(config)#int f0/0
R1(config-if)#ip address dhcp
R1(config-if)#no shutdown
```

The interface must be up before it can request an address, so run `no shutdown` if the interface is administratively down. To verify, run `show ip interface brief`:

```text
R1#sh ip int brief
Interface              IP-Address      OK? Method Status                Protocol 
FastEthernet0/0        203.0.113.2     YES DHCP   up                    up 
FastEthernet0/1        10.10.10.1      YES manual up                    up 
FastEthernet1/0        10.10.20.1      YES manual up                    up 
FastEthernet1/1        unassigned      YES unset  administratively down down 
Vlan1                  unassigned      YES unset  administratively down down
```

Fa0/0 is `up`/`up` with the address 203.0.113.2. The **Method** column shows `DHCP`, which means the router learned the address from a DHCP server. The other interfaces show `manual` because you configured their addresses.

## Change an interface from a static address to DHCP

To switch an interface from a static address to DHCP, remove the static address before you enable DHCP. Shut the interface down first, so it doesn't send traffic with the wrong address during the change. Then bring it back up so it sends a new DHCP request:

1. Run `shutdown` on the interface.
2. Run `no ip address` to remove the static address.
3. Run `ip address dhcp` to make the interface a DHCP client.
4. Run `no shutdown`. The interface comes up and requests an address from the DHCP server.

This example changes R1's Fa0/0 from a static address to DHCP:

```text
R1(config)#int f0/0
R1(config-if)#shutdown

R1(config-if)#
*Feb 28, 12:34:52.3434: %LINK-5-CHANGED: Interface FastEthernet0/0, changed state to administratively down
*Feb 28, 12:34:52.3434: %LINEPROTO-5-UPDOWN: Line protocol on Interface FastEthernet0/0, changed state to down
R1(config-if)#no ip address
R1(config-if)#ip address dhcp
R1(config-if)#no shutdown

R1(config-if)#
*Feb 28, 12:35:20.3535: %LINK-5-CHANGED: Interface FastEthernet0/0, changed state to up
*Feb 28, 12:35:20.3535: %LINEPROTO-5-UPDOWN: Line protocol on Interface FastEthernet0/0, changed state to up
R1(config-if)#end
```

To verify, run `show ip interface brief`:

```text
R1#sh ip int brief
Interface              IP-Address      OK? Method Status                Protocol 
FastEthernet0/0        203.0.113.13    YES DHCP   up                    up 
FastEthernet0/1        10.0.1.1        YES manual up                    up 
FastEthernet1/0        10.0.2.1        YES manual up                    up 
FastEthernet1/1        unassigned      YES manual administratively down down 
Vlan1                  unassigned      YES unset  administratively down down
```

Fa0/0 has the address 203.0.113.13, and the **Method** column shows `DHCP`. The other interfaces keep their static addresses and show `manual`.

### Use the DHCP address for PAT

When the ISP assigns the outside address with DHCP, you don't know the address in advance, and it can change. Instead of a pool, configure PAT to use whatever address the outside interface has. Run `ip nat inside source list <acl> interface <interface> overload`. This is the most common NAT configuration on small office and home routers.

Mark the inside and outside interfaces:

```text
R1(config)#int f0/0
R1(config-if)#ip nat outside
R1(config-if)#exit
R1(config)#int f1/0
R1(config-if)#ip nat inside
R1(config-if)#exit
```

Then create the ACL that selects the inside hosts and tie it to the outside interface:

```text
R1(config)#access-list 1 permit 10.0.2.0 0.0.0.255
R1(config)#ip nat inside source list 1 interface f0/0 overload
```

R1 now translates traffic from 10.0.2.0/24 to Fa0/0's DHCP address, 203.0.113.13, with a unique port for each connection. If the ISP assigns a new address, R1 uses the new address automatically.

To watch the translations, run `debug ip nat` and send traffic from an inside host. This output shows 10.0.2.10 sending traffic to 203.0.113.20:

```text
R1(config)#
*Feb 28, 12:40:13.4040: NAT: s=10.0.2.10->203.0.113.13, d=203.0.113.20 [5]
R1(config)#
*Feb 28, 12:40:13.4040: NAT*: s=10.0.2.10->203.0.113.13, d=203.0.113.20 [6]
*Feb 28, 12:40:13.4040: NAT*: s=203.0.113.20, d=203.0.113.13->10.0.2.10 [16]
*Feb 28, 12:40:13.4040: NAT*: s=10.0.2.10->203.0.113.13, d=203.0.113.20 [7]
*Feb 28, 12:40:13.4040: NAT*: s=10.0.2.10->203.0.113.13, d=203.0.113.20 [8]
*Feb 28, 12:40:13.4040: NAT*: s=203.0.113.20, d=203.0.113.13->10.0.2.10 [17]
*Feb 28, 12:40:13.4040: NAT*: s=10.0.2.10->203.0.113.13, d=203.0.113.20 [9]
*Feb 28, 12:40:13.4040: NAT*: s=203.0.113.20, d=203.0.113.13->10.0.2.10 [18]
*Feb 28, 12:40:13.4040: NAT*: s=10.0.2.10->203.0.113.13, d=203.0.113.20 [10]
```

- **s=10.0.2.10->203.0.113.13:** outbound packets leave with Fa0/0's DHCP address as the source.
- **d=203.0.113.13->10.0.2.10:** R1 translates the replies back to the inside host.
- **NAT and NAT\*:** the first packet shows `NAT:`, and the later packets show `NAT*:`. The asterisk means R1 translated the packet in the fast-switching path, using the translation it already built for the first packet.

Traffic from a second inside host, 10.0.2.11, translates to the same address:

```text
R1(config)#
*Feb 28, 12:41:24.4141: NAT: s=10.0.2.11->203.0.113.13, d=203.0.113.20 [1]
*Feb 28, 12:41:24.4141: NAT*: s=203.0.113.20, d=203.0.113.13->10.0.2.11 [19]
*Feb 28, 12:41:24.4141: NAT*: s=10.0.2.11->203.0.113.13, d=203.0.113.20 [2]
*Feb 28, 12:41:24.4141: NAT*: s=10.0.2.11->203.0.113.13, d=203.0.113.20 [3]
*Feb 28, 12:41:24.4141: NAT*: s=203.0.113.20, d=203.0.113.13->10.0.2.11 [20]
*Feb 28, 12:41:24.4141: NAT*: s=10.0.2.11->203.0.113.13, d=203.0.113.20 [4]
*Feb 28, 12:41:24.4141: NAT*: s=203.0.113.20, d=203.0.113.13->10.0.2.11 [21]
*Feb 28, 12:41:24.4141: NAT*: s=10.0.2.11->203.0.113.13, d=203.0.113.20 [5]
```

Both 10.0.2.10 and 10.0.2.11 leave as 203.0.113.13, and each one gets its replies back. That's PAT: R1 keeps the two hosts' connections apart by port number, so they can share one public address. To see the port numbers R1 assigned, run `show ip nat translations`:

```text
R1#sh ip nat translation
Pro  Inside global     Inside local       Outside local      Outside global
tcp 203.0.113.13:1024  10.0.2.11:1025     203.0.113.20:80    203.0.113.20:80
tcp 203.0.113.13:1025  10.0.2.10:1025     203.0.113.20:80    203.0.113.20:80
```

Both hosts opened an HTTP connection (port 80) to 203.0.113.20, and both used source port 1025. If R1 translated both to 203.0.113.13:1025, it couldn't tell which host a reply belongs to. R1 keeps port 1025 for 10.0.2.10 and changes 10.0.2.11's port to 1024. Every inside global address and port pair in the table is unique.

To see totals for the whole NAT configuration, run `show ip nat statistics`:

```text
R1#sh ip nat statistics
Total translations: 2 (0 static, 2 dynamic, 2 extended)
Outside Interfaces: FastEthernet0/0
Inside Interfaces: FastEthernet1/0
Hits: 30  Misses: 15
Expired translations: 12
Dynamic mappings:
```

- **Total translations: 2 (0 static, 2 dynamic, 2 extended):** two active translations, both dynamic. **Extended** means the translation includes port numbers, which PAT always uses.
- **Outside Interfaces** and **Inside Interfaces:** confirm that `ip nat outside` and `ip nat inside` are on the right interfaces. Check these first when NAT doesn't work.
- **Hits** and **Misses:** a hit is a packet that matched an existing translation. A miss is a packet that needed a new translation.
- **Expired translations: 12:** translations that timed out after their traffic stopped, such as the earlier pings.

Turn off debugging with `undebug all` when you finish.
