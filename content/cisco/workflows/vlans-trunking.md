+++
title = 'VLANs and trunking'
date = '2026-11-27T21:55:34-05:00'
weight = 40
draft = false
+++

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
