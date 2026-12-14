+++
title = 'Spanning tree'
date = '2026-11-27T21:55:34-05:00'
weight = 30
draft = false
+++

## Set the spanning tree root bridge for a VLAN

Spanning Tree Protocol (STP) blocks redundant links between switches to prevent loops. Every other switch builds its path toward one switch, the **root bridge**. The switch with the lowest **bridge ID** becomes the root. The bridge ID is the bridge priority plus the switch's MAC address, so if every switch keeps the default priority, the switch with the lowest MAC address wins. That switch might be an old access switch at the edge of the network. Set the root yourself so traffic takes the best paths, and pick a backup root that takes over if the root fails.

Cisco switches run a separate spanning tree for each VLAN, so you set the root per VLAN. Run `spanning-tree vlan <vlan-id> root primary` on the switch that should be the root. This example makes CD1 the root bridge for VLAN 10:

```text
CD1(config)#spanning-tree vlan 10 root primary
CD1#show spanning-tree vlan 10
VLAN0010
  Spanning tree enabled protocol ieee
  Root ID    Priority    24586
             Address     0090.0CA0.3902
             This bridge is the root
             Hello Time  2 sec  Max Age 20 sec  Forward Delay 15 sec

  Bridge ID  Priority    24586  (priority 24576 sys-id-ext 10)
             Address     0090.0CA0.3902
             Hello Time  2 sec  Max Age 20 sec  Forward Delay 15 sec
             Aging Time  20

Interface        Role Sts Cost      Prio.Nbr Type
---------------- ---- --- --------- -------- --------------------------------
Fa0/21           Desg FWD 19        128.21   P2p
Fa0/24           Desg FWD 19        128.24   P2p
Gi0/1            Desg FWD 4         128.25   P2p
Gi0/2            Desg FWD 4         128.26   P2p
```

- **This bridge is the root:** CD1 is the root bridge for VLAN 10. The **Root ID** and **Bridge ID** match.
- **Priority 24586 (priority 24576 sys-id-ext 10):** `root primary` set CD1's priority to 24576, which is lower than the default of 32768. IOS adds the VLAN number, the **system ID extension**, so the bridge ID priority is 24576 + 10 = 24586.
- **Desg FWD:** every port on the root bridge is a **designated port** in the forwarding state. The root bridge never blocks its own ports.

Run `spanning-tree vlan <vlan-id> root secondary` on the switch that should take over if the root fails. This example makes CD2 the backup root:

```text
CD2#conf t
Enter configuration commands, one per line.  End with CNTL/Z.
CD2(config)#spanning-tree vlan 10 root secondary
CD2#show spanning-tree vlan 10
VLAN0010
  Spanning tree enabled protocol ieee
  Root ID    Priority    24586
             Address     0090.0CA0.3902
             Cost        4
             Port        26(GigabitEthernet0/2)
             Hello Time  2 sec  Max Age 20 sec  Forward Delay 15 sec

  Bridge ID  Priority    28682  (priority 28672 sys-id-ext 10)
             Address     0090.0C16.7A9B
             Hello Time  2 sec  Max Age 20 sec  Forward Delay 15 sec
             Aging Time  20

Interface        Role Sts Cost      Prio.Nbr Type
---------------- ---- --- --------- -------- --------------------------------
Fa0/21           Desg FWD 19        128.21   P2p
Fa0/24           Desg FWD 19        128.24   P2p
Gi0/1            Desg FWD 4         128.25   P2p
Gi0/2            Root FWD 4         128.26   P2p
```

- **Priority 28682 (priority 28672 sys-id-ext 10):** `root secondary` set CD2's priority to 28672. That's higher than CD1's 24576 but lower than the default 32768, so CD2 becomes the root only if CD1 fails.
- **Root ID:** CD2 lists CD1's priority and MAC address as the root.
- **Cost 4** and **Port 26(GigabitEthernet0/2):** CD2 reaches the root through Gi0/2 with a cost of 4, the cost of one GigabitEthernet link. Gi0/2 is CD2's **root port**, its best path to the root.

Run `show spanning-tree vlan <vlan-id>` on the access switches to check which links they use and which they block:

```text
Acc3#show spanning-tree vlan 10
VLAN0010
  Spanning tree enabled protocol ieee
  Root ID    Priority    24586
             Address     0090.0CA0.3902
             Cost        19
             Port        24(FastEthernet0/24)
             Hello Time  2 sec  Max Age 20 sec  Forward Delay 15 sec

  Bridge ID  Priority    32778  (priority 32768 sys-id-ext 10)
             Address     0001.C962.D43D
             Hello Time  2 sec  Max Age 20 sec  Forward Delay 15 sec
             Aging Time  20

Interface        Role Sts Cost      Prio.Nbr Type
---------------- ---- --- --------- -------- --------------------------------
Fa0/1            Desg FWD 19        128.1    P2p
Fa0/21           Altn BLK 19        128.21   P2p
Fa0/24           Root FWD 19        128.24   P2p
```

```text
Acc4#show spanning-tree vlan 10
VLAN0010
  Spanning tree enabled protocol ieee
  Root ID    Priority    24586
             Address     0090.0CA0.3902
             Cost        19
             Port        21(FastEthernet0/21)
             Hello Time  2 sec  Max Age 20 sec  Forward Delay 15 sec

  Bridge ID  Priority    32778  (priority 32768 sys-id-ext 10)
             Address     0060.708A.D564
             Hello Time  2 sec  Max Age 20 sec  Forward Delay 15 sec
             Aging Time  20

Interface        Role Sts Cost      Prio.Nbr Type
---------------- ---- --- --------- -------- --------------------------------
Fa0/1            Desg FWD 19        128.1    P2p
Fa0/21           Root FWD 19        128.21   P2p
Fa0/24           Altn BLK 19        128.24   P2p
```

- **Priority 32778 (priority 32768 sys-id-ext 10):** both access switches keep the default priority, so neither can become the root while CD1 or CD2 is up.
- **Cost 19:** each access switch reaches the root over one FastEthernet link, which has a cost of 19. Acc3 uses Fa0/24 as its root port, and Acc4 uses Fa0/21.
- **Altn BLK:** each access switch has a second uplink in the **alternate** role and the **blocking** state. Acc3 blocks Fa0/21 and Acc4 blocks Fa0/24. The alternate port doesn't forward traffic, which prevents a loop. If the root port fails, the alternate port takes over.

## Enable PortFast and BPDU guard on edge ports

When a port comes up, STP holds it in the listening and learning states for 30 seconds before it forwards traffic. On a port that connects to a single host, like a PC, server, or router, that delay serves no purpose and can make the host's DHCP request time out. **PortFast** skips the listening and learning states, so the port forwards traffic as soon as it comes up.

A PortFast port must never connect to another switch, because skipping the listening and learning states can create a loop. **BPDU guard** protects against that mistake. If a BPDU guard port receives a bridge protocol data unit (BPDU), which only switches send, the switch shuts the port down in the **err-disabled** state. Enable both features together on every edge port.

To enable them, run `spanning-tree portfast` and `spanning-tree bpduguard enable` in interface configuration mode. This example enables both on Fa0/1, the host port on Acc3 and Acc4:

```text
Acc3(config-if)#spanning-tree portfast
%Warning: portfast should only be enabled on ports connected to a single
host. Connecting hubs, concentrators, switches, bridges, etc... to this
interface  when portfast is enabled, can cause temporary bridging loops.
Use with CAUTION

%Portfast has been configured on FastEthernet0/1 but will only
have effect when the interface is in a non-trunking mode.
Acc3(config-if)#spanning-tree bpduguard enable
```

```text
Acc4(config-if)#spanning-tree portfast
%Warning: portfast should only be enabled on ports connected to a single
host. Connecting hubs, concentrators, switches, bridges, etc... to this
interface  when portfast is enabled, can cause temporary bridging loops.
Use with CAUTION

%Portfast has been configured on FastEthernet0/1 but will only
have effect when the interface is in a non-trunking mode.
Acc4(config-if)#spanning-tree bpduguard enable
```

This example enables both on Gi0/1 on CD1 and CD2:

```text
CD1(config)#int g0/1
CD1(config-if)#spanning-tree portfast
%Warning: portfast should only be enabled on ports connected to a single
host. Connecting hubs, concentrators, switches, bridges, etc... to this
interface  when portfast is enabled, can cause temporary bridging loops.
Use with CAUTION

%Portfast has been configured on GigabitEthernet0/1 but will only
have effect when the interface is in a non-trunking mode.
CD1(config-if)#spanning-tree bpduguard enable
```

```text
CD2(config)#int g0/1
CD2(config-if)#spanning-tree portfast
%Warning: portfast should only be enabled on ports connected to a single
host. Connecting hubs, concentrators, switches, bridges, etc... to this
interface  when portfast is enabled, can cause temporary bridging loops.
Use with CAUTION

%Portfast has been configured on GigabitEthernet0/1 but will only
have effect when the interface is in a non-trunking mode.
CD2(config-if)#spanning-tree bpduguard enable
```

IOS prints two messages for each `spanning-tree portfast` command:

- **%Warning:** PortFast belongs only on ports that connect to a single host. Connecting a switch, hub, or bridge to a PortFast port can cause a temporary loop.
- **%Portfast has been configured ... non-trunking mode:** PortFast works only on access ports. On a trunk, IOS ignores the command.

To bring an err-disabled port back up, remove the device that sent the BPDU, then run `shutdown` and `no shutdown` on the port.
