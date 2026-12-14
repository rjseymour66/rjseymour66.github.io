+++
title = 'EtherChannel'
date = '2026-11-27T21:55:34-05:00'
weight = 50
draft = false
+++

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
