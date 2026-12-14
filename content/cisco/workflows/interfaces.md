+++
title = 'Interfaces'
date = '2026-11-27T21:55:34-05:00'
weight = 20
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

## Bundle links into an EtherChannel with LACP

If you connect two switches with more than one link, STP blocks all but one link to prevent a loop. An **EtherChannel** bundles the links into one logical interface, called a **port channel**. STP treats the port channel as a single link, so every link in the bundle forwards traffic. The bundle adds bandwidth, and it keeps working if one link fails.

The **Link Aggregation Control Protocol (LACP)** is an open standard (IEEE 802.3ad) that negotiates the bundle between the two switches. To add ports to an EtherChannel with LACP, run `channel-group <number> mode active` in interface configuration mode. In `active` mode, the port starts LACP negotiation. The other end must use `active` or `passive` mode for the bundle to form.

This example bundles Fa0/23 and Fa0/24 on Acc3 into port channel 1, then configures the port channel as a trunk to CD1:

```text
Acc3(config)#int range f0/23-24
Acc3(config-if-range)#channel-group 1 mode active
%EC-5-L3DONTBNDL2: Fa0/23 suspended: LACP currently not enabled on the remote port.
%EC-5-L3DONTBNDL2: Fa0/24 suspended: LACP currently not enabled on the remote port.
Acc3(config-if-range)#
Creating a port-channel interface Port-channel 1

%LINEPROTO-5-UPDOWN: Line protocol on Interface FastEthernet0/23, changed state to down

%LINEPROTO-5-UPDOWN: Line protocol on Interface FastEthernet0/23, changed state to up

%LINEPROTO-5-UPDOWN: Line protocol on Interface FastEthernet0/24, changed state to down

%LINEPROTO-5-UPDOWN: Line protocol on Interface FastEthernet0/24, changed state to up

Acc3(config-if-range)#exit
Acc3(config)#interface port-channel 1
Acc3(config-if)#description Link to CD1
Acc3(config-if)#switchport mode trunk
Acc3(config-if)#
%LINEPROTO-5-UPDOWN: Line protocol on Interface FastEthernet0/23, changed state to down

%LINEPROTO-5-UPDOWN: Line protocol on Interface FastEthernet0/23, changed state to up

%LINEPROTO-5-UPDOWN: Line protocol on Interface FastEthernet0/24, changed state to down

%LINEPROTO-5-UPDOWN: Line protocol on Interface FastEthernet0/24, changed state to up

Acc3(config-if)#switchport trunk native vlan 199
```

- **%EC-5-L3DONTBNDL2 ... suspended:** CD1's ports don't run LACP yet, so Acc3 suspends Fa0/23 and Fa0/24 until the other end joins the bundle. Configure the matching EtherChannel on CD1 to bring the bundle up.
- **Creating a port-channel interface Port-channel 1:** IOS creates the logical interface `Port-channel1` automatically when you add the first port to channel group 1.
- **interface port-channel 1:** configure trunking, the native VLAN, and the description on the port channel, not on the member ports. IOS applies the port channel's settings to every member port. The member ports flap after `switchport mode trunk` because IOS applies the trunk setting to them.

Configure the matching EtherChannel on CD1. The channel group number is local to each switch, but using the same number on both ends makes the link easier to follow:

```text
CD1(config)#int range f0/23-24
CD1(config-if-range)#channel-group 1 mode active
%EC-5-L3DONTBNDL2: Fa0/23 suspended: LACP currently not enabled on the remote port.
%EC-5-L3DONTBNDL2: Fa0/24 suspended: LACP currently not enabled on the remote port.
CD1(config-if-range)#
Creating a port-channel interface Port-channel 1

%LINEPROTO-5-UPDOWN: Line protocol on Interface FastEthernet0/23, changed state to down

%LINEPROTO-5-UPDOWN: Line protocol on Interface FastEthernet0/23, changed state to up

%LINEPROTO-5-UPDOWN: Line protocol on Interface FastEthernet0/24, changed state to down

%LINEPROTO-5-UPDOWN: Line protocol on Interface FastEthernet0/24, changed state to up

%LINK-5-CHANGED: Interface Port-channel1, changed state to up

%LINEPROTO-5-UPDOWN: Line protocol on Interface Port-channel1, changed state to up

CD1(config-if-range)#exit
CD1(config)#int port-channel 1
CD1(config-if)#description Link to Acc3
CD1(config-if)#switchport mode trunk
CD1(config-if)#
%LINEPROTO-5-UPDOWN: Line protocol on Interface FastEthernet0/23, changed state to down

%LINEPROTO-5-UPDOWN: Line protocol on Interface FastEthernet0/23, changed state to up

%LINK-3-UPDOWN: Interface Port-channel1, changed state to down

%LINEPROTO-5-UPDOWN: Line protocol on Interface Port-channel1, changed state to down

%LINEPROTO-5-UPDOWN: Line protocol on Interface FastEthernet0/24, changed state to down

%LINEPROTO-5-UPDOWN: Line protocol on Interface FastEthernet0/24, changed state to up

%LINK-5-CHANGED: Interface Port-channel1, changed state to up

%LINEPROTO-5-UPDOWN: Line protocol on Interface Port-channel1, changed state to up

CD1(config-if)#switchport trunk native vlan 199
```

CD1 logs the same `suspended` messages briefly, but this time LACP negotiation with Acc3 succeeds. `Port-channel1` changes state to up, which shows that both ends formed the bundle. When you set the port channel to trunk mode, `Port-channel1` goes down and comes back up while IOS applies the setting to its member ports.

Repeat the steps to bundle Acc3's uplinks to CD2. This example bundles Fa0/21 and Fa0/22 into port channel 2 on both switches:

```text
Acc3(config)#int range f0/21-22
Acc3(config-if-range)#channel-group 2 mode active
%EC-5-L3DONTBNDL2: Fa0/21 suspended: LACP currently not enabled on the remote port.
%EC-5-L3DONTBNDL2: Fa0/22 suspended: LACP currently not enabled on the remote port.
Acc3(config-if-range)#
Creating a port-channel interface Port-channel 2

%LINEPROTO-5-UPDOWN: Line protocol on Interface FastEthernet0/21, changed state to down

%LINEPROTO-5-UPDOWN: Line protocol on Interface FastEthernet0/21, changed state to up

%LINEPROTO-5-UPDOWN: Line protocol on Interface FastEthernet0/22, changed state to down

%LINEPROTO-5-UPDOWN: Line protocol on Interface FastEthernet0/22, changed state to up

Acc3(config-if-range)#exit
Acc3(config)#int port-channel 2
Acc3(config-if)#description Link to CD2
Acc3(config-if)#switchport mode trunk
Acc3(config-if)#
%LINEPROTO-5-UPDOWN: Line protocol on Interface FastEthernet0/21, changed state to down

%LINEPROTO-5-UPDOWN: Line protocol on Interface FastEthernet0/21, changed state to up

%LINEPROTO-5-UPDOWN: Line protocol on Interface FastEthernet0/22, changed state to down

%LINEPROTO-5-UPDOWN: Line protocol on Interface FastEthernet0/22, changed state to up

Acc3(config-if)#switchport trunk native vlan 199
```

```text
CD2(config)#int range f0/21-22
CD2(config-if-range)#channel-group 2 mode active
%EC-5-L3DONTBNDL2: Fa0/21 suspended: LACP currently not enabled on the remote port.
%EC-5-L3DONTBNDL2: Fa0/22 suspended: LACP currently not enabled on the remote port.
CD2(config-if-range)#
Creating a port-channel interface Port-channel 2

%LINEPROTO-5-UPDOWN: Line protocol on Interface FastEthernet0/21, changed state to down

%LINEPROTO-5-UPDOWN: Line protocol on Interface FastEthernet0/21, changed state to up

%LINEPROTO-5-UPDOWN: Line protocol on Interface FastEthernet0/22, changed state to down

%LINEPROTO-5-UPDOWN: Line protocol on Interface FastEthernet0/22, changed state to up

%LINK-5-CHANGED: Interface Port-channel2, changed state to up

%LINEPROTO-5-UPDOWN: Line protocol on Interface Port-channel2, changed state to up

CD2(config-if-range)#exit
CD2(config)#int port-channel 2
CD2(config-if)#description Link to Acc3
CD2(config-if)#switchport mode trunk
CD2(config-if)#
%LINEPROTO-5-UPDOWN: Line protocol on Interface FastEthernet0/21, changed state to down

%LINEPROTO-5-UPDOWN: Line protocol on Interface FastEthernet0/21, changed state to up

%LINK-3-UPDOWN: Interface Port-channel2, changed state to down

%LINEPROTO-5-UPDOWN: Line protocol on Interface Port-channel2, changed state to down

%LINEPROTO-5-UPDOWN: Line protocol on Interface FastEthernet0/22, changed state to down

%LINEPROTO-5-UPDOWN: Line protocol on Interface FastEthernet0/22, changed state to up

%LINK-5-CHANGED: Interface Port-channel2, changed state to up

%LINEPROTO-5-UPDOWN: Line protocol on Interface Port-channel2, changed state to up

CD2(config-if)#switchport trunk native vlan 199
```

To verify, run `show etherchannel summary` on each switch. Acc3 has both port channels:

```text
Acc3#sh etherchannel summary
Flags:  D - down        P - in port-channel
        I - stand-alone s - suspended
        H - Hot-standby (LACP only)
        R - Layer3      S - Layer2
        U - in use      f - failed to allocate aggregator
        u - unsuitable for bundling
        w - waiting to be aggregated
        d - default port


Number of channel-groups in use: 2
Number of aggregators:           2

Group  Port-channel  Protocol    Ports
------+-------------+-----------+----------------------------------------------

1      Po1(SU)           LACP   Fa0/23(P) Fa0/24(P) 
2      Po2(SU)           LACP   Fa0/21(P) Fa0/22(P)
```

CD1 and CD2 each have one port channel to Acc3:

```text
CD1#sh etherchannel summary 
Flags:  D - down        P - in port-channel
        I - stand-alone s - suspended
        H - Hot-standby (LACP only)
        R - Layer3      S - Layer2
        U - in use      f - failed to allocate aggregator
        u - unsuitable for bundling
        w - waiting to be aggregated
        d - default port


Number of channel-groups in use: 1
Number of aggregators:           1

Group  Port-channel  Protocol    Ports
------+-------------+-----------+----------------------------------------------

1      Po1(SU)           LACP   Fa0/23(P) Fa0/24(P) 
```

```text
CD2#sh etherchannel summary 
Flags:  D - down        P - in port-channel
        I - stand-alone s - suspended
        H - Hot-standby (LACP only)
        R - Layer3      S - Layer2
        U - in use      f - failed to allocate aggregator
        u - unsuitable for bundling
        w - waiting to be aggregated
        d - default port


Number of channel-groups in use: 1
Number of aggregators:           1

Group  Port-channel  Protocol    Ports
------+-------------+-----------+----------------------------------------------

2      Po2(SU)           LACP   Fa0/21(P) Fa0/22(P)
```

- **Po1(SU) and Po2(SU):** `S` means the port channel is a Layer 2 interface, and `U` means it's in use. A healthy Layer 2 bundle shows `(SU)`.
- **(P):** each member port is in the port channel. A port that shows `(s)` is suspended, `(I)` is stand-alone, and `(D)` is down. Any of these means the port isn't carrying traffic in the bundle.
- **Protocol LACP:** the bundle uses LACP.

Member ports must match each other in speed, duplex, and switchport settings, such as the trunk mode and native VLAN. If one port doesn't match, IOS leaves it out of the bundle.

## Bundle links into an EtherChannel with PAgP

The **Port Aggregation Protocol (PAgP)** is Cisco's proprietary alternative to LACP. It negotiates the bundle the same way, but works only between Cisco devices. To add ports to an EtherChannel with PAgP, run `channel-group <number> mode desirable`. In `desirable` mode, the port starts PAgP negotiation. The other end must use `desirable` or `auto` mode for the bundle to form. Two `auto` ports never start negotiation, so they don't form a bundle.

| PAgP mode | LACP mode | Behavior |
| --- | --- | --- |
| `desirable` | `active` | Starts negotiation |
| `auto` | `passive` | Responds to negotiation but doesn't start it |

Configure everything else the same way as an LACP bundle: create the channel group on the member ports, then set the trunk mode, native VLAN, and description on the port channel. This example bundles Acc4's uplinks into port channel 1 to CD2 and port channel 2 to CD1:

```text
Acc4#conf t
Enter configuration commands, one per line.  End with CNTL/Z.
Acc4(config)#int range f0/23-24
Acc4(config-if-range)#channel-group 1 mode desirable
%EC-5-L3DONTBNDL2: Fa0/23 suspended: PAGP currently not enabled on the remote port.
%EC-5-L3DONTBNDL2: Fa0/24 suspended: PAGP currently not enabled on the remote port.
Acc4(config-if-range)#
Creating a port-channel interface Port-channel 1

%LINEPROTO-5-UPDOWN: Line protocol on Interface FastEthernet0/23, changed state to down

%LINEPROTO-5-UPDOWN: Line protocol on Interface FastEthernet0/23, changed state to up

%LINEPROTO-5-UPDOWN: Line protocol on Interface FastEthernet0/24, changed state to down

%LINEPROTO-5-UPDOWN: Line protocol on Interface FastEthernet0/24, changed state to up

Acc4(config-if-range)#exit
Acc4(config)#interface port-channel 1
Acc4(config-if)#description Link to CD2
Acc4(config-if)#switchport mode trunk
Acc4(config-if)#switchport trunk native vlan 199
Acc4(config-if)#
%LINK-5-CHANGED: Interface Port-channel1, changed state to up

%LINEPROTO-5-UPDOWN: Line protocol on Interface Port-channel1, changed state to up

Acc4(config-if)#exit
Acc4(config)#int range f0/21-22
Acc4(config-if-range)#channel-group 2 mode desirable
%EC-5-L3DONTBNDL2: Fa0/21 suspended: PAGP currently not enabled on the remote port.
%EC-5-L3DONTBNDL2: Fa0/22 suspended: PAGP currently not enabled on the remote port.
Acc4(config-if-range)#
Creating a port-channel interface Port-channel 2

%LINEPROTO-5-UPDOWN: Line protocol on Interface FastEthernet0/21, changed state to down

%LINEPROTO-5-UPDOWN: Line protocol on Interface FastEthernet0/21, changed state to up

%LINEPROTO-5-UPDOWN: Line protocol on Interface FastEthernet0/22, changed state to down

%LINEPROTO-5-UPDOWN: Line protocol on Interface FastEthernet0/22, changed state to up

Acc4(config-if-range)#exit
Acc4(config)#interface port-channel 2
Acc4(config-if)#description Link to CD1
Acc4(config-if)#switchport mode trunk
Acc4(config-if)#switchport trunk native vlan 199
```

Configure the matching bundles on CD2 and CD1. Each end of a bundle must use the same protocol:

```text
CD2#conf t
Enter configuration commands, one per line.  End with CNTL/Z.
CD2(config)#int range f0/23-24
CD2(config-if-range)#channel-group 1 mode desirable
%EC-5-L3DONTBNDL2: Fa0/23 suspended: PAGP currently not enabled on the remote port.
%EC-5-L3DONTBNDL2: Fa0/24 suspended: PAGP currently not enabled on the remote port.
CD2(config-if-range)#
Creating a port-channel interface Port-channel 1

%LINEPROTO-5-UPDOWN: Line protocol on Interface FastEthernet0/23, changed state to down

%LINEPROTO-5-UPDOWN: Line protocol on Interface FastEthernet0/23, changed state to up

%LINEPROTO-5-UPDOWN: Line protocol on Interface FastEthernet0/24, changed state to down

%LINEPROTO-5-UPDOWN: Line protocol on Interface FastEthernet0/24, changed state to up

%LINK-5-CHANGED: Interface Port-channel1, changed state to up

%LINEPROTO-5-UPDOWN: Line protocol on Interface Port-channel1, changed state to up

CD2(config-if-range)#exit
CD2(config)#interface port-channel 1
CD2(config-if)#description Link to Acc4
CD2(config-if)#switchport mode trunk
CD2(config-if)#
%LINK-3-UPDOWN: Interface Port-channel1, changed state to down
%LINEPROTO-5-UPDOWN: Line protocol on Interface Port-channel1, changed state to down
CD2(config-if)#switchport trunk native vlan 199
```

```text
CD1(config)#int range f0/21-22
CD1(config-if-range)#channel-group 2 mode desirable
%EC-5-L3DONTBNDL2: Fa0/21 suspended: PAGP currently not enabled on the remote port.
%EC-5-L3DONTBNDL2: Fa0/22 suspended: PAGP currently not enabled on the remote port.
CD1(config-if-range)#
Creating a port-channel interface Port-channel 2

%LINEPROTO-5-UPDOWN: Line protocol on Interface FastEthernet0/21, changed state to down

%LINEPROTO-5-UPDOWN: Line protocol on Interface FastEthernet0/21, changed state to up

%LINEPROTO-5-UPDOWN: Line protocol on Interface FastEthernet0/22, changed state to down

%LINEPROTO-5-UPDOWN: Line protocol on Interface FastEthernet0/22, changed state to up

%LINK-5-CHANGED: Interface Port-channel2, changed state to up

%LINEPROTO-5-UPDOWN: Line protocol on Interface Port-channel2, changed state to up

CD1(config-if-range)#exit
CD1(config)#int port-channel 2
CD1(config-if)#description Link to Acc4
CD1(config-if)#switchport mode trunk
CD1(config-if)#
%LINK-3-UPDOWN: Interface Port-channel2, changed state to down

%LINEPROTO-5-UPDOWN: Line protocol on Interface Port-channel2, changed state to down

CD1(config-if)#switchport trunk native vlan 199
```

The port channel on CD2 and CD1 goes down after `switchport mode trunk`. It comes back up when both ends of the bundle have matching trunk settings. On Acc4, `Port-channel1` comes up after you set the native VLAN to 199 on both ends.

To verify, run `show etherchannel summary` on each switch:

```text
CD1#sh etherchannel summary 
Flags:  D - down        P - in port-channel
        I - stand-alone s - suspended
        H - Hot-standby (LACP only)
        R - Layer3      S - Layer2
        U - in use      f - failed to allocate aggregator
        u - unsuitable for bundling
        w - waiting to be aggregated
        d - default port


Number of channel-groups in use: 2
Number of aggregators:           2

Group  Port-channel  Protocol    Ports
------+-------------+-----------+----------------------------------------------

1      Po1(SU)           LACP   Fa0/23(P) Fa0/24(P) 
2      Po2(SU)           PAgP   Fa0/21(P) Fa0/22(P) 
```

```text
CD2#sh etherchannel summary 
Flags:  D - down        P - in port-channel
        I - stand-alone s - suspended
        H - Hot-standby (LACP only)
        R - Layer3      S - Layer2
        U - in use      f - failed to allocate aggregator
        u - unsuitable for bundling
        w - waiting to be aggregated
        d - default port


Number of channel-groups in use: 2
Number of aggregators:           2

Group  Port-channel  Protocol    Ports
------+-------------+-----------+----------------------------------------------

1      Po1(SU)           PAgP   Fa0/23(P) Fa0/24(P) 
2      Po2(SU)           LACP   Fa0/21(P) Fa0/22(P)
```

```text
Acc4#sh etherchannel summary 
Flags:  D - down        P - in port-channel
        I - stand-alone s - suspended
        H - Hot-standby (LACP only)
        R - Layer3      S - Layer2
        U - in use      f - failed to allocate aggregator
        u - unsuitable for bundling
        w - waiting to be aggregated
        d - default port


Number of channel-groups in use: 2
Number of aggregators:           2

Group  Port-channel  Protocol    Ports
------+-------------+-----------+----------------------------------------------

1      Po1(SU)           PAgP   Fa0/23(P) Fa0/24(P) 
2      Po2(SU)           PAgP   Fa0/21(P) Fa0/22(P)
```

- **Acc4:** both port channels use PAgP, and every member port shows `(P)`.
- **CD1 and CD2:** each switch runs one LACP bundle to Acc3 and one PAgP bundle to Acc4. A switch can run different protocols on different bundles, as long as both ends of each bundle use the same protocol.

## Bundle links into a static EtherChannel

A **static EtherChannel** bundles ports without a negotiation protocol. To create one, run `channel-group <number> mode on` on the member ports. The switch forces the ports into the bundle without sending LACP or PAgP messages, so both ends must use `mode on`. A port in `on` mode doesn't negotiate with a port in `active`, `passive`, `desirable`, or `auto` mode, so mixing them doesn't form a bundle.

Because the switches don't negotiate, they can't detect a misconfiguration, like a cable connected to the wrong switch or a member port that doesn't match. A static bundle with a mistake on one end can cause a loop or drop traffic. Use LACP when both devices support it.

This example bundles Gi0/1 and Gi0/2 between CD1 and CD2 into port channel 3:

```text
CD1(config)#int range g0/1-2
CD1(config-if-range)#channel-group 3 mode on
CD1(config-if-range)#
Creating a port-channel interface Port-channel 3

%LINK-5-CHANGED: Interface Port-channel3, changed state to up

%LINEPROTO-5-UPDOWN: Line protocol on Interface Port-channel3, changed state to up

CD1(config-if-range)#exit
CD1(config)#int port-channel 3
CD1(config-if)#description Link to CD2
CD1(config-if)#switchport mode trunk
CD1(config-if)#switchport trunk native vlan 199
```

```text
CD2(config)#int range g0/1-2
CD2(config-if-range)#channel-group 3 mode on
CD2(config-if-range)#
Creating a port-channel interface Port-channel 3

%LINK-5-CHANGED: Interface Port-channel3, changed state to up

%LINEPROTO-5-UPDOWN: Line protocol on Interface Port-channel3, changed state to up

CD2(config-if-range)#exit
CD2(config)#int port-channel 3
CD2(config-if)#description Link to CD1
CD2(config-if)#switchport mode trunk
CD2(config-if)#switchport trunk native vlan 199
```

Unlike the LACP and PAgP examples, IOS doesn't log any `suspended` messages. `Port-channel3` comes up as soon as you create it, because the switch doesn't wait for the other end to agree.

To verify, run `show etherchannel summary`:

```text
CD1#sh etherchannel summary 
Flags:  D - down        P - in port-channel
        I - stand-alone s - suspended
        H - Hot-standby (LACP only)
        R - Layer3      S - Layer2
        U - in use      f - failed to allocate aggregator
        u - unsuitable for bundling
        w - waiting to be aggregated
        d - default port


Number of channel-groups in use: 3
Number of aggregators:           3

Group  Port-channel  Protocol    Ports
------+-------------+-----------+----------------------------------------------

1      Po1(SU)           LACP   Fa0/23(P) Fa0/24(P) 
2      Po2(SU)           PAgP   Fa0/21(P) Fa0/22(P) 
3      Po3(SU)           -      Gig0/1(P) Gig0/2(P) 
```

```text
CD2#sh etherchannel summary 
Flags:  D - down        P - in port-channel
        I - stand-alone s - suspended
        H - Hot-standby (LACP only)
        R - Layer3      S - Layer2
        U - in use      f - failed to allocate aggregator
        u - unsuitable for bundling
        w - waiting to be aggregated
        d - default port


Number of channel-groups in use: 3
Number of aggregators:           3

Group  Port-channel  Protocol    Ports
------+-------------+-----------+----------------------------------------------

1      Po1(SU)           PAgP   Fa0/23(P) Fa0/24(P) 
2      Po2(SU)           LACP   Fa0/21(P) Fa0/22(P) 
3      Po3(SU)           -      Gig0/1(P) Gig0/2(P) 
```

Po3 shows `-` in the **Protocol** column because a static bundle doesn't use LACP or PAgP. Both member ports show `(P)`, so the bundle is up and carrying traffic.

### How the EtherChannel changes spanning tree

Without the bundle, Gi0/1 and Gi0/2 are two parallel links between CD1 and CD2. STP sees a loop and blocks one of the links on CD2, so only one GigabitEthernet link carries traffic. The blocked link sits idle until the other link fails.

With the bundle, STP sees `Po3` as a single port instead of two. There's no loop to break, so STP doesn't block either member link, and both links forward traffic:

- **Root bridge:** CD1 is still the root bridge for VLAN 10, because the bundle doesn't change any bridge priority. CD1's `Po3` is a designated port. On CD2, `Po3` becomes the root port, the path to CD1, and replaces the single Gi0/2 root port.
- **Bandwidth:** the bundle has a combined bandwidth of 2 Gbps, twice the bandwidth of one link. STP calculates a lower cost for the port channel than for a single link. With the default short path cost method, a single GigabitEthernet link costs 4 and a two-port GigabitEthernet bundle costs 3. The same applies to the FastEthernet bundles to the access switches, which have 200 Mbps each.
- **Per-flow traffic:** the switch spreads traffic across member links by hashing addresses in each frame, such as the source and destination MAC addresses. Each flow uses one member link, so a single flow never gets more than 1 Gbps. The extra bandwidth helps when many flows share the bundle.
- **Link failure:** if one member link fails, the bundle stays up on the other link. STP doesn't recalculate the topology, so traffic keeps flowing without the 30-second or longer STP delay. Only the bandwidth drops.

To check the result, run `show spanning-tree vlan 10` on CD2. `Po3` appears as a single interface with the role `Root`, and Gi0/1 and Gi0/2 no longer appear on their own.

## Bundle routed ports into a Layer 3 EtherChannel

A **Layer 3 EtherChannel** bundles routed ports instead of switchports. The port channel acts as a single routed interface with its own IP address, like a router interface with extra bandwidth. Use it to connect Layer 3 switches when you route between them instead of trunking VLANs.

To create one:

1. Run `no switchport` on the member ports to turn them into routed ports. Do this before you add them to the channel group, so IOS creates a Layer 3 port channel.
2. Run `channel-group <number> mode active` to bundle the ports with LACP.
3. Run `interface port-channel <number>`, then `ip address <address> <mask>` to address the port channel. Put the IP address on the port channel, not on the member ports.
4. Run `no shutdown` on the port channel.

This example connects three Layer 3 switches in a triangle. Each link is a two-port bundle with its own /30 subnet:

| Link | Port channel | Subnet | Addresses |
| --- | --- | --- | --- |
| Switch1 to Switch2 | Po1 | 192.168.0.0/30 | Switch1 .1, Switch2 .2 |
| Switch1 to Switch3 | Po2 | 192.168.0.4/30 | Switch1 .5, Switch3 .6 |
| Switch2 to Switch3 | Po3 | 192.168.0.8/30 | Switch2 .9, Switch3 .10 |

Switch1 bundles Gi1/0/1-2 into Po1 to Switch2 and Gi1/0/3-4 into Po2 to Switch3:

```text
Switch1(config)#int range g1/0/1-2
Switch1(config-if-range)#no switchport
Switch1(config-if-range)#
%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet1/0/1, changed state to down

%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet1/0/1, changed state to up

%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet1/0/2, changed state to down

%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet1/0/2, changed state to up

Switch1(config-if-range)#channel-group 1 mode active
%EC-5-L3DONTBNDL2: Gig1/0/1 suspended: LACP currently not enabled on the remote port.
%EC-5-L3DONTBNDL2: Gig1/0/2 suspended: LACP currently not enabled on the remote port.
Switch1(config-if-range)#
Creating a port-channel interface Port-channel 1

%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet1/0/1, changed state to down

%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet1/0/1, changed state to up

%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet1/0/2, changed state to down

%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet1/0/2, changed state to up

Switch1(config-if-range)#exit
Switch1(config)#int port-channel 1
Switch1(config-if)#ip add 192.168.0.1 255.255.255.252
Switch1(config-if)#no shut
Switch1(config-if)#
%LINK-5-CHANGED: Interface Port-channel1, changed state to up

%LINEPROTO-5-UPDOWN: Line protocol on Interface Port-channel1, changed state to up

Switch1(config-if)#exit
Switch1(config)#int range g1/0/3-4
Switch1(config-if-range)#no switchport
Switch1(config-if-range)#
%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet1/0/3, changed state to down

%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet1/0/3, changed state to up

%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet1/0/4, changed state to down

%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet1/0/4, changed state to up

Switch1(config-if-range)#channel-group 2 mode active
%EC-5-L3DONTBNDL2: Gig1/0/3 suspended: LACP currently not enabled on the remote port.
%EC-5-L3DONTBNDL2: Gig1/0/4 suspended: LACP currently not enabled on the remote port.
Switch1(config-if-range)#
Creating a port-channel interface Port-channel 2

%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet1/0/3, changed state to down

%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet1/0/3, changed state to up

%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet1/0/4, changed state to down

%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet1/0/4, changed state to up

Switch1(config-if-range)#exit
Switch1(config)#int port-channel 2
Switch1(config-if)#ip add 192.168.0.5 255.255.255.252
Switch1(config-if)#no shut
```

Switch2 bundles Gi1/0/1-2 into Po1 to Switch1 and Gi1/0/5-6 into Po3 to Switch3:

```text
Switch2(config)#int range g1/0/1-2
Switch2(config-if-range)#no switchport
Switch2(config-if-range)#
%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet1/0/1, changed state to down

%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet1/0/1, changed state to up

%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet1/0/2, changed state to down

%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet1/0/2, changed state to up

Switch2(config-if-range)#channel-group 1 mode active
%EC-5-L3DONTBNDL2: Gig1/0/1 suspended: LACP currently not enabled on the remote port.
%EC-5-L3DONTBNDL2: Gig1/0/2 suspended: LACP currently not enabled on the remote port.
Switch2(config-if-range)#
Creating a port-channel interface Port-channel 1

%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet1/0/1, changed state to down

%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet1/0/1, changed state to up

%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet1/0/2, changed state to down

%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet1/0/2, changed state to up

%LINK-5-CHANGED: Interface Port-channel1, changed state to up

%LINEPROTO-5-UPDOWN: Line protocol on Interface Port-channel1, changed state to up

Switch2(config-if-range)#exit
Switch2(config)#int port-channel 1
Switch2(config-if)#ip add 192.168.0.2 255.255.255.252
Switch2(config-if)#no shut
```

```text
Switch2(config)#int range g1/0/5-6
Switch2(config-if-range)#no switchport
Switch2(config-if-range)#
%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet1/0/5, changed state to down

%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet1/0/5, changed state to up

%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet1/0/6, changed state to down

%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet1/0/6, changed state to up

Switch2(config-if-range)#channel-group 3 mode active
%EC-5-L3DONTBNDL2: Gig1/0/5 suspended: LACP currently not enabled on the remote port.
%EC-5-L3DONTBNDL2: Gig1/0/6 suspended: LACP currently not enabled on the remote port.
Switch2(config-if-range)#
Creating a port-channel interface Port-channel 3

%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet1/0/5, changed state to down

%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet1/0/5, changed state to up

%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet1/0/6, changed state to down

%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet1/0/6, changed state to up

Switch2(config-if-range)#exit
Switch2(config)#int port-channel 3
Switch2(config-if)#ip add 192.168.0.9 255.255.255.252
Switch2(config-if)#no shut
```

Switch3 bundles Gi1/0/3-4 into Po2 to Switch1 and Gi1/0/5-6 into Po3 to Switch2:

```text
Switch3(config)#int range g1/0/3-4
Switch3(config-if-range)#no switchport
Switch3(config-if-range)#
%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet1/0/3, changed state to down

%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet1/0/3, changed state to up

%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet1/0/4, changed state to down

%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet1/0/4, changed state to up

Switch3(config-if-range)#channel-group 2 mode active
%EC-5-L3DONTBNDL2: Gig1/0/3 suspended: LACP currently not enabled on the remote port.
%EC-5-L3DONTBNDL2: Gig1/0/4 suspended: LACP currently not enabled on the remote port.
Switch3(config-if-range)#
Creating a port-channel interface Port-channel 2

%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet1/0/3, changed state to down

%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet1/0/3, changed state to up

%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet1/0/4, changed state to down

%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet1/0/4, changed state to up

%LINK-5-CHANGED: Interface Port-channel2, changed state to up

%LINEPROTO-5-UPDOWN: Line protocol on Interface Port-channel2, changed state to up

Switch3(config-if-range)#exit
Switch3(config)#int port-channel 2
Switch3(config-if)#ip add 192.168.0.6 255.255.255.252
Switch3(config-if)#no shut
```

```text
Switch3(config)#int range g1/0/5-6
Switch3(config-if-range)#no switchport
Switch3(config-if-range)#
%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet1/0/5, changed state to down

%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet1/0/5, changed state to up

%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet1/0/6, changed state to down

%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet1/0/6, changed state to up

Switch3(config-if-range)#channel-group 3 mode active
%EC-5-L3DONTBNDL2: Gig1/0/5 suspended: LACP currently not enabled on the remote port.
%EC-5-L3DONTBNDL2: Gig1/0/6 suspended: LACP currently not enabled on the remote port.
Switch3(config-if-range)#
Creating a port-channel interface Port-channel 3

%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet1/0/5, changed state to down

%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet1/0/5, changed state to up

%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet1/0/6, changed state to down

%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet1/0/6, changed state to up

%LINK-5-CHANGED: Interface Port-channel3, changed state to up

%LINEPROTO-5-UPDOWN: Line protocol on Interface Port-channel3, changed state to up

Switch3(config-if-range)#exit
Switch3(config)#int port-channel 3
Switch3(config-if)#ip add 192.168.0.10 255.255.255.252
Switch3(config-if)#no shut
```

To verify, run `show etherchannel summary` on each switch:

```text
Switch1#sh etherchannel summary 
Flags:  D - down        P - in port-channel
        I - stand-alone s - suspended
        H - Hot-standby (LACP only)
        R - Layer3      S - Layer2
        U - in use      f - failed to allocate aggregator
        u - unsuitable for bundling
        w - waiting to be aggregated
        d - default port


Number of channel-groups in use: 2
Number of aggregators:           2

Group  Port-channel  Protocol    Ports
------+-------------+-----------+----------------------------------------------

1      Po1(RU)           LACP   Gig1/0/1(P) Gig1/0/2(P) 
2      Po2(RU)           LACP   Gig1/0/3(P) Gig1/0/4(P) 
```

```text
Switch2#sh etherchannel summary 
Flags:  D - down        P - in port-channel
        I - stand-alone s - suspended
        H - Hot-standby (LACP only)
        R - Layer3      S - Layer2
        U - in use      f - failed to allocate aggregator
        u - unsuitable for bundling
        w - waiting to be aggregated
        d - default port


Number of channel-groups in use: 2
Number of aggregators:           2

Group  Port-channel  Protocol    Ports
------+-------------+-----------+----------------------------------------------

1      Po1(RU)           LACP   Gig1/0/1(P) Gig1/0/2(P) 
3      Po3(RU)           LACP   Gig1/0/5(P) Gig1/0/6(P) 
```

```text
Switch3#sh etherchannel summary 
Flags:  D - down        P - in port-channel
        I - stand-alone s - suspended
        H - Hot-standby (LACP only)
        R - Layer3      S - Layer2
        U - in use      f - failed to allocate aggregator
        u - unsuitable for bundling
        w - waiting to be aggregated
        d - default port


Number of channel-groups in use: 2
Number of aggregators:           2

Group  Port-channel  Protocol    Ports
------+-------------+-----------+----------------------------------------------

2      Po2(RU)           LACP   Gig1/0/3(P) Gig1/0/4(P) 
3      Po3(RU)           LACP   Gig1/0/5(P) Gig1/0/6(P) 
```

Each port channel shows `(RU)`. `R` means the port channel is a Layer 3 interface, and `U` means it's in use. A Layer 2 bundle shows `(SU)` instead. If a port channel shows `(SU)` when you expect `(RU)`, you added the member ports to the channel group before you ran `no switchport`.

Routed links don't carry VLANs, so spanning tree doesn't run on them and never blocks any of the three bundles. To send traffic between the switches, configure a routing protocol such as OSPF, or static routes, on the port channel subnets.


## Configure a trunk between switches

A **trunk** carries traffic for multiple VLANs over one link between switches. Before you configure one, run `show interfaces <interface> switchport` to check the port's current mode:

```text
SW1#sh int g0/1 switchport 
Name: Gig0/1
Switchport: Enabled
Administrative Mode: dynamic auto
Operational Mode: static access
Administrative Trunking Encapsulation: dot1q
Operational Trunking Encapsulation: native
Negotiation of Trunking: On
Access Mode VLAN: 1 (default)
Trunking Native Mode VLAN: 1 (default)
Voice VLAN: none
```

- **Administrative Mode: dynamic auto:** the port uses the **Dynamic Trunking Protocol (DTP)** and becomes a trunk only if the other end asks for one. A `dynamic auto` port never asks, so if both ends are `dynamic auto`, the link stays an access link.
- **Operational Mode: static access:** the port is working as an access port, not a trunk.
- **Operational Trunking Encapsulation: native:** the port isn't trunking, so it doesn't tag frames.
- **Negotiation of Trunking: On:** the port sends and answers DTP messages.
- **Access Mode VLAN: 1:** the port carries only VLAN 1.

To make the port a trunk, run `switchport mode trunk` in interface configuration mode on both ends of the link. Some switches support two trunking encapsulations, ISL and 802.1Q. On those switches, run `switchport trunk encapsulation dot1q` first, because IOS rejects `switchport mode trunk` while the encapsulation is set to negotiate. Switches that support only 802.1Q, like SW1 and SW3 in this example, don't have that command. SW2 needs it on both of its trunk ports:

```text
SW1(config)#int g0/1
SW1(config-if)#switch mode trunk
SW2(config)#int g0/1
SW2(config-if)#switch trunk encap dot1q
SW2(config-if)#switch mode trunk
SW2(config-if)#int g0/2
SW2(config-if)#switch trunk encap dot1q
SW2(config-if)#switch mode trunk
SW3(config)#int g0/2
SW3(config-if)#switch mode trunk
```

To verify, run `show interfaces trunk`. Each trunk port appears with its encapsulation, its native VLAN, and the VLANs it carries. You can also run `show interfaces <interface> switchport` again. **Administrative Mode** and **Operational Mode** both show `trunk`.

## Set the VTP domain and mode

The **VLAN Trunking Protocol (VTP)** shares VLAN configuration between switches over trunk links. You create a VLAN once on a switch in **server** mode, and VTP sends it to the other switches in the same **VTP domain**. Run `vtp domain <name>` to set the domain name and `vtp mode <mode>` to set the switch's role. This example sets SW1's domain to `ExampleDomain` and confirms that SW1 is a VTP server:

```text
SW1#conf t
Enter configuration commands, one per line.  End with CNTL/Z.
SW1(config)#vtp domain ExampleDomain
Changing VTP domain name from NULL to ExampleDomain
SW1(config)#%SW_VLAN-6-VTP_DOMAIN_NAME_CHG: VTP domain name changed to ExampleDomain.

SW1(config)#vtp mode server
Device mode already VTP SERVER.
```

- **from NULL to ExampleDomain:** SW1 had no domain name before this change. The name is case-sensitive, so every switch in the domain must use exactly `ExampleDomain`.
- **Device mode already VTP SERVER:** server is the default mode, so SW1 was already a server.

VTP has three modes:

| Mode | Creates and changes VLANs | Syncs VLANs from other switches | Forwards VTP messages |
| --- | --- | --- | --- |
| Server | Yes | Yes | Yes |
| Client | No | Yes | Yes |
| Transparent | Yes, locally only | No | Yes |

Set the mode on each of the other switches. This example makes SW2 transparent:

```text
SW2#conf t
Enter configuration commands, one per line.  End with CNTL/Z.
SW2(config)#vtp mode transparent
Setting device to VTP TRANSPARENT mode.
```

This example makes SW3 a client and sets its domain:

```text
SW3#conf t
Enter configuration commands, one per line.  End with CNTL/Z.
SW3(config)#vtp mode client
Setting device to VTP CLIENT mode.
SW3(config)#vtp domain ExampleDomain
Domain name already set to ExampleDomain.
```

SW3 already had the `ExampleDomain` domain name before you set it. A switch with no domain name takes the domain name from the first VTP advertisement it receives on a trunk, so SW3 learned `ExampleDomain` from the other switches.

To verify, run `show vtp status`. It shows the domain name, the mode, and the **configuration revision** number, which increases each time you change a VLAN on a server.

{{< admonition "Warning" error >}}
Switches in a VTP domain sync to the VLAN database with the highest configuration revision number. If you connect a switch with a higher revision number and the same domain name, its VLANs overwrite the VLANs on every other switch in the domain, even when it's a client. Ports assigned to deleted VLANs stop forwarding traffic. Before you add a switch to a production domain, reset its revision number to 0. To reset it, set the switch to transparent mode and then back, or change its domain name and then change it back.
{{< /admonition >}}

## Create and name VLANs

To create a VLAN, run `vlan <id>` in global configuration mode. IOS enters VLAN configuration mode, where `name <name>` gives the VLAN a descriptive name. You can run `vlan <id>` again from VLAN configuration mode to create the next VLAN without returning to global configuration mode. This example creates VLAN 10 for engineering, VLAN 20 for sales, and VLAN 199 for the trunk native VLAN:

```text
SW1(config)#vlan 10
SW1(config-vlan)#name Eng
SW1(config-vlan)#vlan 20
SW1(config-vlan)#name Sales
SW1(config-vlan)#vlan 199
SW1(config-vlan)#name Native
SW1#
%SYS-5-CONFIG_I: Configured from console by console

SW1#sh vlan brief

VLAN Name                             Status    Ports
---- -------------------------------- --------- -------------------------------
1    default                          active    Fa0/1, Fa0/2, Fa0/3, Fa0/4
                                                Fa0/5, Fa0/6, Fa0/7, Fa0/8
                                                Fa0/9, Fa0/10, Fa0/11, Fa0/12
                                                Fa0/13, Fa0/14, Fa0/15, Fa0/16
                                                Fa0/17, Fa0/18, Fa0/19, Fa0/20
                                                Fa0/21, Fa0/22, Fa0/23, Fa0/24
                                                Gig0/2
10   Eng                              active    
20   Sales                            active    
199  Native                           active 
```

- **VLANs 10, 20, and 199:** each VLAN is `active` with its new name, but has no ports. A new VLAN has no ports until you assign access ports to it.
- **VLAN 1:** every access port is still in the default VLAN.
- **Gig0/1 is missing:** `show vlan brief` lists only access ports, and Gig0/1 is the trunk to SW2.

SW1 is a VTP server, so VTP sends the new VLANs to SW3, the client. SW2 is transparent, so it forwards the VTP messages but doesn't add the VLANs to its own database.

## Assign access ports to a VLAN

An **access port** carries traffic for a single VLAN, usually to an end device like a PC. To assign a port to a VLAN, run `switchport mode access` and then `switchport access vlan <id>` in interface configuration mode. `switchport mode access` makes the port a permanent access port, so it never negotiates a trunk. To configure several ports at once, run `interface range <first>-<last>`. This example puts SW1's Fa0/1 and Fa0/2 in VLAN 10 (Eng) and Fa0/3 in VLAN 20 (Sales):

```text
SW1#conf t
Enter configuration commands, one per line.  End with CNTL/Z.
SW1(config)#int range f0/1-2
SW1(config-if-range)#switch mode access
SW1(config-if-range)#switch access vlan 10
SW1(config-if-range)#int f0/3
SW1(config-if)#switch mode access
SW1(config-if)#switch access vlan 20
```

On SW3, Fa0/1 and Fa0/2 go in VLAN 20 (Sales) and Fa0/3 goes in VLAN 10 (Eng). SW3 is a VTP client, so it learned VLANs 10 and 20 from SW1 and you don't need to create them:

```text
SW3#conf t
Enter configuration commands, one per line.  End with CNTL/Z.
SW3(config)#int range f0/1-2
SW3(config-if-range)#switch mode access
SW3(config-if-range)#switch access vlan 20
SW3(config-if-range)#int f0/3
SW3(config-if)#switch mode access
SW3(config-if)#switch access vlan 10
```

To verify, run `show vlan brief`. Each port appears in the **Ports** column of its new VLAN instead of VLAN 1.

## Change the native VLAN on a trunk

An 802.1Q trunk sends frames in its **native VLAN** without a VLAN tag. The native VLAN is VLAN 1 by default. To change it, run `switchport trunk native vlan <id>` in interface configuration mode on both ends of the trunk. The native VLAN must match on both ends. If it doesn't, untagged frames from one VLAN arrive in a different VLAN on the other switch, and CDP logs a `NATIVE_VLAN_MISMATCH` message. This example sets the native VLAN to 199 on every trunk:

```text
SW1(config)#int g0/1
SW1(config-if)#switch trunk native vlan 199
```

```text
SW2(config-if)#int g0/2
SW2(config-if)#switch trunk native vlan 199
SW2(config-if)#
%CDP-4-NATIVE_VLAN_MISMATCH: Native VLAN mismatch discovered on GigabitEthernet0/2 (199), with SW3 GigabitEthernet0/2 (1).
```

```text
SW3#conf t
Enter configuration commands, one per line.  End with CNTL/Z.
SW3(config)#int g0/2
SW3(config-if)#
%CDP-4-NATIVE_VLAN_MISMATCH: Native VLAN mismatch discovered on GigabitEthernet0/2 (1), with SW2 GigabitEthernet0/2 (199).

SW3(config-if)#switch trunk native vlan 199
SW3(config-if)#%SPANTREE-2-UNBLOCK_CONSIST_PORT: Unblocking GigabitEthernet0/2 on VLAN0199. Port consistency restored.

%SPANTREE-2-UNBLOCK_CONSIST_PORT: Unblocking GigabitEthernet0/2 on VLAN0001. Port consistency restored.
```

The logs show what happens while the two ends of a trunk don't match:

- **`%CDP-4-NATIVE_VLAN_MISMATCH` on SW2:** after you change SW2's Gi0/2, CDP reports that SW2 uses native VLAN 199 and SW3 still uses VLAN 1. SW3 logs the same mismatch from its side.
- **`%SPANTREE-2-UNBLOCK_CONSIST_PORT` on SW3:** while the native VLANs didn't match, spanning tree blocked Gi0/2 on VLAN 1 and VLAN 199 to prevent frames from leaking between the two VLANs. After you set SW3's native VLAN to 199, both ends match, and spanning tree unblocks the port on both VLANs.

To verify, run `show interfaces trunk` on each switch and check the **Native vlan** column. Each trunk port shows `199`. SW2 is in VTP transparent mode, so VTP doesn't send it VLAN 199. Create VLAN 199 on SW2 with `vlan 199` so the VLAN exists on every switch that uses it.

## Route between VLANs with router on a stick

Hosts in different VLANs are in different subnets, so they need a router to reach each other. In a **router on a stick** design, one physical router interface connects to a switch trunk and routes for every VLAN. You split that interface into **subinterfaces**, one per VLAN. Each subinterface tags its traffic with a VLAN ID and acts as the default gateway for that VLAN's subnet.

A **subinterface** is a logical interface that IOS creates on top of a physical interface. Each subinterface has its own IP address, its own VLAN, and its own connected route, but it shares the physical port's link and bandwidth. A router needs an interface in each subnet it routes between, and a physical interface has only one primary IP address. The trunk carries frames from every VLAN on the same wire, each with an 802.1Q tag. When a frame arrives, the router reads its tag and hands it to the subinterface with the matching `encapsulation dot1q` VLAN ID. The router routes the packet, then sends it back out the subinterface for the destination VLAN, tagged with that VLAN's ID.

Subinterfaces let one router port serve many VLANs without a separate cable and port for each one. The tradeoff is that all routed traffic between VLANs crosses the same link twice, once in and once out. In larger networks, a Layer 3 switch with a switch virtual interface (SVI) for each VLAN usually does this job instead.

Start by checking the router's interfaces with `show ip interface brief`:

```text
R1#sh ip int brief
Interface              IP-Address      OK? Method Status                Protocol 
FastEthernet0/0        unassigned      YES unset  administratively down down 
FastEthernet0/1        unassigned      YES unset  administratively down down 
Vlan1                  unassigned      YES unset  administratively down down
```

To configure router on a stick:

1. Enter interface configuration mode for the physical interface and run `no ip address`. The physical interface doesn't need an address because the subinterfaces carry the IP addresses.
2. Run `no shutdown` on the physical interface. Subinterfaces stay down while the physical interface is shut down.
3. Run `interface <interface>.<number>` to create a subinterface. The number after the dot can be any value, but matching it to the VLAN ID makes the configuration easier to read.
4. Run `encapsulation dot1q <vlan-id>` to tag the subinterface's traffic with the VLAN ID.
5. Run `ip address <address> <mask>` to set the default gateway address for that VLAN.

This example creates subinterfaces for VLAN 10 (10.10.10.0/24) and VLAN 20 (10.10.20.0/24) on Fa0/0:

```text
R1#conf t
Enter configuration commands, one per line.  End with CNTL/Z.
R1(config)#int f0/0
R1(config-if)#no ip address
R1(config-if)#no shutdown

R1(config-if)#
%LINK-5-CHANGED: Interface FastEthernet0/0, changed state to up

%LINEPROTO-5-UPDOWN: Line protocol on Interface FastEthernet0/0, changed state to up

R1(config-if)#int f0/0.10
R1(config-subif)#
%LINK-3-UPDOWN: Interface FastEthernet0/0.10, changed state to down

%LINEPROTO-5-UPDOWN: Line protocol on Interface FastEthernet0/0.10, changed state to up

R1(config-subif)#encapsulation dot1q 10
R1(config-subif)#ip address 10.10.10.1 255.255.255.0
R1(config-subif)#int f0/0.20
R1(config-subif)#
%LINK-3-UPDOWN: Interface FastEthernet0/0.20, changed state to down

%LINEPROTO-5-UPDOWN: Line protocol on Interface FastEthernet0/0.20, changed state to up
```

Run `encapsulation dot1q` before `ip address`. If the subinterface has no encapsulation, IOS rejects the IP address with this error:

```text
% Configuring IP routing on a LAN subinterface is only allowed if that
subinterface is already configured as part of an IEEE 802.10, IEEE 802.1Q,
or ISL vLAN.
```

The router's subinterfaces send and receive tagged frames, so the switch port that connects to the router must be a trunk. In this example, SW2's Fa0/1 connects to R1. SW2 supports both ISL and 802.1Q, so it needs `switchport trunk encapsulation dot1q` before `switchport mode trunk`:

```text
SW2#conf t
Enter configuration commands, one per line.  End with CNTL/Z.
SW2(config)#int f0/1
SW2(config-if)#switch trunk encap dot1q
SW2(config-if)#switchport mode trunk
```

To verify, run `show ip interface brief` on the router. Each subinterface shows its gateway address and is `up`/`up`:

```text
R1#sh ip int brief
Interface              IP-Address      OK? Method Status                Protocol 
FastEthernet0/0        unassigned      YES unset  up                    up 
FastEthernet0/0.10     10.10.10.1      YES manual up                    up 
FastEthernet0/0.20     10.10.20.1      YES manual up                    up 
FastEthernet0/1        unassigned      YES unset  administratively down down 
Vlan1                  unassigned      YES unset  administratively down down
```

Fa0/0 has no IP address, but it's `up`/`up`. Fa0/0.10 is the gateway for VLAN 10 at 10.10.10.1, and Fa0/0.20 is the gateway for VLAN 20 at 10.10.20.1.

### Delete a subinterface

To delete a subinterface, run `no interface <interface>.<number>` in global configuration mode. This removes the subinterface and its configuration, including its IP address and encapsulation. For example, to delete a subinterface you created by mistake, like Fa0/0.120:

```text
R1(config)#no int f0/0.120
```

On real IOS, the deleted subinterface can stay in `show ip interface brief` with the status `deleted` until you reload the router. It no longer routes traffic. If you create a subinterface with the same number before the reload, IOS reuses that entry.

## Route between VLANs with a Layer 3 switch

A **Layer 3 switch** can route between VLANs itself, so traffic doesn't need to cross a trunk to an external router and back. Instead of router subinterfaces, you create a **switch virtual interface (SVI)** for each VLAN and give it the VLAN's default gateway address. The switch routes between the SVIs internally.

To configure a Layer 3 switch:

1. Run `ip routing` in global configuration mode. Routing is turned off by default, so without this command the switch doesn't route between its SVIs.
2. Run `interface vlan <vlan-id>` to create the SVI for a VLAN.
3. Run `ip address <address> <mask>` to set the default gateway address for that VLAN.

This example enables routing on SW2 and creates SVIs for VLAN 10 and VLAN 20:

```text
SW2#conf t
Enter configuration commands, one per line.  End with CNTL/Z.
SW2(config)#ip routing
SW2(config)#int vlan 10
SW2(config-if)#
%LINK-5-CHANGED: Interface Vlan10, changed state to up

%LINEPROTO-5-UPDOWN: Line protocol on Interface Vlan10, changed state to up

SW2(config-if)#ip add 10.10.10.1 255.255.255.0
SW2(config-if)#int vlan 20
SW2(config-if)#
%LINK-5-CHANGED: Interface Vlan20, changed state to up

%LINEPROTO-5-UPDOWN: Line protocol on Interface Vlan20, changed state to up
```

Vlan10 and Vlan20 come up as soon as you create them. An SVI is up only when its VLAN exists on the switch and at least one port in that VLAN is up, either an access port or a trunk that carries the VLAN. Vlan10 uses the gateway address 10.10.10.1, the same address that R1's Fa0/0.10 used in the router on a stick workflow. Hosts keep the same default gateway when you move routing from the router to the switch.
