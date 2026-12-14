+++
title = 'HSRP'
date = '2026-11-27T21:55:34-05:00'
weight = 120
draft = false
+++

## Configure HSRP for a redundant default gateway

Hosts can have only one default gateway, so a single gateway router is a single point of failure. The **Hot Standby Router Protocol (HSRP)** is a Cisco-proprietary first hop redundancy protocol (FHRP) that lets two or more routers share a **virtual IP address**. Hosts use the virtual IP as their default gateway. One router is **active** and forwards traffic sent to the virtual IP. Another is **standby** and takes over if the active router fails, so hosts keep working without any change to their gateway.

To configure HSRP, give each router its own address on the subnet, then run `standby <group> ip <virtual-ip>` on the interface. Use the same group number and virtual IP on every router in the group. Before you start, check R1's interfaces with `show ip interface brief`:

```text
R1#sh ip int brief
Interface              IP-Address      OK? Method Status                Protocol 
GigabitEthernet0/0     203.0.113.2     YES manual up                    up 
GigabitEthernet0/1     unassigned      YES unset  administratively down down 
GigabitEthernet0/2     10.10.20.1      YES manual up                    up 
Vlan1                  unassigned      YES unset  administratively down down
```

This example gives R1's Gi0/1 the address 10.10.10.2 and R2's Gi0/1 the address 10.10.10.3. Both routers join HSRP group 1 with the virtual IP 10.10.10.1:

```text
R1(config)#int g0/1
R1(config-if)#ip address 10.10.10.2 255.255.255.0
R1(config-if)#no shutdown
R1(config-if)#standby 1 i 10.10.10.1
```

```text
R2#conf t
Enter configuration commands, one per line.  End with CNTL/Z.
R2(config)#int g0/1
R2(config-if)#ip add 10.10.10.3 255.255.255.0
R2(config-if)#no shut
R2(config-if)#standby 1 ip 10.10.10.1
```

To verify, run `show standby`:

```text
R1#show standby
GigabitEthernet0/1 - Group 1
  State is Active
    4 state changes, last state change 00:06:00
  Virtual IP address is 10.10.10.1
  Active virtual MAC address is 0000.0C07.AC01
    Local virtual MAC address is 0000.0C07.AC01 (v1 default)
  Hello time 3 sec, hold time 10 sec
    Next hello sent in 0.538 secs
  Preemption disabled
  Active router is local
  Standby router is 10.10.10.3
  Priority 100 (default 100)
  Group name is hsrp-Gig0/1-1 (default)
```

- **State is Active** and **Active router is local:** R1 is the active router and forwards traffic for the group.
- **Standby router is 10.10.10.3:** R2 is the standby router.
- **Virtual IP address is 10.10.10.1:** hosts on 10.10.10.0/24 use this address as their default gateway.
- **Active virtual MAC address is 0000.0C07.AC01:** the active router answers ARP requests for the virtual IP with this MAC address. HSRP version 1 builds it from `0000.0C07.AC` plus the group number in hex, so group 1 ends in `01`. When R2 takes over, it uses the same MAC, so hosts don't need to update their ARP caches.
- **Hello time 3 sec, hold time 10 sec:** the routers exchange hellos every 3 seconds. If the standby router doesn't hear from the active router for 10 seconds, it becomes active.
- **Priority 100 (default 100):** the router with the highest priority becomes active. If priorities tie, the router with the highest interface IP address wins.
- **Preemption disabled:** a router with a higher priority or IP address doesn't take over from the current active router. R2 has the higher IP address, but R1 stays active because R1 became active first and preemption is off.

## Verify that hosts use the HSRP virtual MAC address

HSRP works only if hosts send their traffic to the virtual MAC address instead of to one router's physical MAC. The active router answers ARP requests for the virtual IP with the virtual MAC, so every router in the group must agree on both. Run `show standby` on the standby router, R2, to confirm that it uses the same virtual IP and virtual MAC as R1:

```text
R2#show standby
GigabitEthernet0/1 - Group 1
  State is Standby
    4 state changes, last state change 00:07:29
  Virtual IP address is 10.10.10.1
  Active virtual MAC address is 0000.0C07.AC01
    Local virtual MAC address is 0000.0C07.AC01 (v1 default)
  Hello time 3 sec, hold time 10 sec
    Next hello sent in 0.782 secs
  Preemption disabled
  Active router is 10.10.10.2
  Standby router is local
  Priority 100 (default 100)
  Group name is hsrp-Gig0/1-1 (default)
```

R2 reports the same group from the other side. Its state is `Standby`, the active router is 10.10.10.2 (R1), and the standby router is `local`. Both routers agree on the virtual IP and the virtual MAC.

To confirm that hosts use the virtual gateway, run `arp -a` on a host after it sends traffic to another subnet:

```text
C:\>arp -a
  Internet Address      Physical Address      Type
  10.10.10.1            0000.0c07.ac01        dynamic
```

The host maps its default gateway, 10.10.10.1, to the virtual MAC address 0000.0c07.ac01, not to the physical MAC of R1's Gi0/1. If R1 fails, R2 takes over the same virtual MAC, so the host's ARP entry stays correct and traffic continues without the host doing anything.

## Set the HSRP priority and preemption

HSRP picks the active router by priority. The router with the highest priority becomes active, and the default priority is 100. To choose which router is active, run `standby <group> priority <0-255>` on that router's interface. This example raises R1's priority to 110:

```text
R1#conf t
Enter configuration commands, one per line.  End with CNTL/Z.
R1(config)#int g0/1
R1(config-if)#standby 1 priority 110
R1#show standby
GigabitEthernet0/1 - Group 1
  State is Active
    4 state changes, last state change 00:06:00
  Virtual IP address is 10.10.10.1
  Active virtual MAC address is 0000.0C07.AC01
    Local virtual MAC address is 0000.0C07.AC01 (v1 default)
  Hello time 3 sec, hold time 10 sec
    Next hello sent in 2.034 secs
  Preemption disabled
  Active router is local
  Standby router is 10.10.10.3
  Priority 110 (configured 110)
  Group name is hsrp-Gig0/1-1 (default)
```

The `Priority 110 (configured 110)` line confirms the new priority. `Preemption disabled` means the priority alone isn't enough. Without preemption, a router with a higher priority doesn't take over from the current active router. If R1 fails and recovers, R2 stays active even though R1 has the higher priority.

To let R1 take back the active role whenever it has the highest priority, run `standby <group> preempt`:

```text
R1#conf t
Enter configuration commands, one per line.  End with CNTL/Z.
R1(config)#int g0/1
R1(config-if)#standby 1 preempt
R1#show standby
GigabitEthernet0/1 - Group 1
  State is Active
    4 state changes, last state change 00:06:00
  Virtual IP address is 10.10.10.1
  Active virtual MAC address is 0000.0C07.AC01
    Local virtual MAC address is 0000.0C07.AC01 (v1 default)
  Hello time 3 sec, hold time 10 sec
    Next hello sent in 2.37 secs
  Preemption enabled
  Active router is local
  Standby router is 10.10.10.3
  Priority 110 (configured 110)
  Group name is hsrp-Gig0/1-1 (default)
```

`Preemption enabled` confirms the change. R1 is already active, so nothing changes now. If R1 fails, R2 becomes active. When R1 recovers, it preempts R2 and becomes active again because its priority of 110 is higher than R2's priority of 100.

## Test HSRP failover with a continuous ping

To prove that HSRP works, fail the active router while a host pings the gateway, and watch the standby router take over. On Windows, `ping <address> -n <count>` sends `<count>` pings, one per second, so a large count keeps the ping running for the whole test. Press `Ctrl+C` to stop it early.

This test uses the setup from the previous workflows. R1 is active with priority 110 and preemption enabled, R2 is standby, and a PC on 10.10.10.0/24 uses the virtual IP 10.10.10.1 as its default gateway.

1. On the PC, start a continuous ping to the virtual IP:

   ```text
   C:\>ping 10.10.10.1 -n 10000
   ```

2. On R1, shut down the interface in the HSRP group to simulate a failure:

   ```text
   R1(config)#int g0/1
   R1(config-if)#shutdown
   ```

   On the PC, a few pings fail with `Request timed out`, then replies resume. R2 becomes active when it stops receiving hellos from R1, so the outage lasts up to the 10-second hold time.

3. On R2, confirm that it took over:

   ```text
   R2#show standby
   ```

   The output shows `State is Active` and `Active router is local`.

4. On R1, bring the interface back up:

   ```text
   R1(config-if)#no shutdown
   ```

   Because preemption is enabled and R1 has the higher priority, R1 takes back the active role. The ping might drop a reply or two during the switch.

5. On R1, confirm that it's active again:

   ```text
   R1#show standby
   ```

   The output shows `State is Active` and `Standby router is 10.10.10.3`.

6. On the PC, press `Ctrl+C` to stop the ping. The statistics at the end show how many pings were lost during the two failovers.

The PC's default gateway never changed during the test. Both routers answered for the same virtual IP and virtual MAC, so the PC kept sending to 10.10.10.1 the whole time.
