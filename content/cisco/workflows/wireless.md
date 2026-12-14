+++
title = 'Wireless'
date = '2026-11-27T21:55:34-05:00'
weight = 200
draft = false
+++

## Create the VLANs and SVIs for the WLANs

A wireless network needs a VLAN for WLC and AP management and a VLAN for each WLAN's client traffic. On the Layer 3 switch, create each VLAN and an SVI that acts as the VLAN's default gateway. This lab uses three VLANs:

| VLAN | Name | Gateway | Purpose |
| --- | --- | --- | --- |
| 10 | Management | 192.168.10.1 | WLC and AP management |
| 22 | Corporate | 192.168.22.1 | Corporate WLAN clients |
| 23 | Guest | 192.168.23.1 | Guest WLAN clients |

You can run `int vlan <id>` directly from VLAN configuration mode, without returning to global configuration mode. Create the management VLAN and its SVI:

```text
Switch(config)#vlan 10
Switch(config-vlan)#name Management
Switch(config-vlan)#int vlan 10
Switch(config-if)#%LINK-5-CHANGED: Interface Vlan10, changed state to up

%LINEPROTO-5-UPDOWN: Line protocol on Interface Vlan10, changed state to up

Switch(config-if)#ip add 192.168.10.1 255.255.255.0
```

Create the VLANs and SVIs for the Corporate and Guest WLANs. Then run `show vlan brief` to confirm the VLANs:

```text
Switch(config)#vlan 22
Switch(config-vlan)#name Corporate
Switch(config-vlan)#int vlan 22
Switch(config-if)#
%LINK-5-CHANGED: Interface Vlan22, changed state to up

%LINEPROTO-5-UPDOWN: Line protocol on Interface Vlan22, changed state to up

Switch(config-if)#ip add 192.168.22.1 255.255.255.0
Switch(config-if)#vlan 23
Switch(config-vlan)#name Guest
Switch(config-vlan)#int vlan 23
Switch(config-if)#
%LINK-5-CHANGED: Interface Vlan23, changed state to up

%LINEPROTO-5-UPDOWN: Line protocol on Interface Vlan23, changed state to up
Switch(config-if)#ip add 192.168.23.1 255.255.255.0
Switch(config-if)#end
Switch#sh vlan brief

VLAN Name                             Status    Ports
---- -------------------------------- --------- -------------------------------
1    default                          active    Gig1/0/3, Gig1/0/4, Gig1/0/5, Gig1/0/8
                                                Gig1/0/9, Gig1/0/10, Gig1/0/11, Gig1/0/12
                                                Gig1/0/13, Gig1/0/14, Gig1/0/15, Gig1/0/16
                                                Gig1/0/17, Gig1/0/18, Gig1/0/19, Gig1/0/20
                                                Gig1/0/21, Gig1/0/22, Gig1/0/23, Gig1/0/24
                                                Gig1/1/1, Gig1/1/2, Gig1/1/3, Gig1/1/4
10   Management                       active    
11   Server                           active    Gig1/0/2
21   Admin                            active    Gig1/0/1
22   Corporate                        active    
23   Guest                            active
```

VLANs 10, 22, and 23 have no access ports yet. VLANs 11 and 21 are from earlier in the lab. To confirm that each SVI has its address and is up, filter `show ip interface brief` for `Vlan`:

```text
Switch#sh ip int brief | include Vlan
Vlan1                  unassigned      YES unset  administratively down down 
Vlan10                 192.168.10.1    YES manual up                    up 
Vlan11                 192.168.11.1    YES manual up                    up 
Vlan21                 192.168.21.1    YES manual up                    up 
Vlan22                 192.168.22.1    YES manual up                    up 
Vlan23                 192.168.23.1    YES manual up                    up
```

Each SVI shows `up`/`up`. Vlan1 stays `administratively down` because the lab doesn't use VLAN 1.

## Configure the trunk to the wireless controller

The WLC sends management traffic and each WLAN's client traffic over one link, so the switch port that connects to it must be a trunk. Follow these steps on the port:

1. Run `switchport mode trunk` to make the port a trunk.
2. Run `switchport trunk allowed vlan <list>` to carry only the management VLAN and the WLAN VLANs.
3. Run `spanning-tree portfast trunk` so the port starts forwarding without waiting for spanning tree.

```text
Switch(config)#interface GigabitEthernet1/0/5
Switch(config-if)#switchport trunk encapsulation dot1q
                                   ^
% Invalid input detected at '^' marker.
    
Switch(config-if)#switchport mode trunk
Switch(config-if)#switchport trunk allowed vlan 10,22,23
Switch(config-if)#spanning-tree portfast trunk
```

This switch rejects `switchport trunk encapsulation dot1q` because it supports only 802.1Q trunking. Skip the command on a switch like this one. A switch that also supports ISL needs the command before it accepts `switchport mode trunk`.

The allowed list keeps VLANs that the WLC doesn't use off the link. VLAN 10 carries WLC management traffic, and VLANs 22 and 23 carry Corporate and Guest client traffic.

Plain `spanning-tree portfast` has no effect on a trunk, so you need the `trunk` keyword. Use `spanning-tree portfast trunk` only on a trunk to a device that doesn't run spanning tree, such as a WLC or a server. On a trunk to another switch, PortFast can cause a loop.

## Configure the access ports for the APs

A lightweight AP in local mode tunnels its client traffic to the WLC in CAPWAP, so the AP needs only an access port in the management VLAN. The WLC places each client's traffic in the WLAN's VLAN. Follow these steps on the AP ports:

1. Run `switchport mode access` to make the ports access ports.
2. Run `switchport access vlan 10` to put the ports in the management VLAN.
3. Run `spanning-tree portfast` so the ports start forwarding as soon as an AP connects.

This example configures Gig1/0/3 and Gig1/0/4 together with `interface range`:

```text
Switch(config)#int range g1/0/3-4
Switch(config-if-range)#switchport mode access
Switch(config-if-range)#switchport access vlan 10
Switch(config-if-range)#spanning-tree portfast
```

## Verify the DNS record for wireless controller discovery

A lightweight AP needs the WLC's address before it can join the controller. One way an AP finds the WLC is with DNS. The AP looks up the name `cisco-capwap-controller` in its local domain, then contacts the address in the reply. Add an A record for that name on your DNS server, pointing to the WLC's management address.

To verify the record, run `nslookup cisco-capwap-controller` from a host that uses the same DNS server:

```text
C:\>nslookup cisco-capwap-controller

Server: [192.168.11.10]
Address:  192.168.11.10

Non-authoritative answer:
Name:   cisco-capwap-controller
Address:   192.168.10.11
```

The DNS server at 192.168.11.10 resolves the name to 192.168.10.11, the WLC's address in the management VLAN. An AP that uses this DNS server finds the WLC at that address.
