# Troubleshooting #1: Finance Floor Cut Off After a Router Swap

_Level: Easy — BuildTheNet 3D Sandbox troubleshooting — Interfaces_

**Status: Verified.** Completed on 2026-12-14; every requirement was machine-checked against the network built in BuildTheNet and passed.

Snapshot taken 2026-12-14. Built in a simulation — no physical or production equipment was involved.

## The ticket

**Reported symptom:** Finance PCs reach each other but nothing beyond their own floor.

Helpdesk Ticket #101: Router-1 was swapped for a refurbished unit last night. This morning nobody on the second-floor finance LAN can open FileServer or anything else off the floor, although PCs on the floor still see each other's shared printers.

_Area: Interfaces_

## Required resolution

Get PC-1 and PC-2 back to FileServer through Router-1 without changing any addressing, and keep the floor working as it does now.

## Checks

| # | Check | Status | Checked by |
|---|---|---|---|
| 1 | PC-1 to FileServer works | Passed | Sandbox check |
| 2 | PC-2 to FileServer works | Passed | Sandbox check |
| 3 | PC-1 to PC-2 still works | Passed | Sandbox check |
| 4 | PC-1 keeps its documented addressing | Passed | Sandbox check |
| 5 | PC-2 keeps its documented addressing | Passed | Sandbox check |
| 6 | FileServer keeps its documented addressing | Passed | Sandbox check |
| 7 | Router-1 keeps its documented addressing | Passed | Sandbox check |

## Root cause

Router-1 GigabitEthernet0/0 (the finance LAN gateway) is administratively down.

## The fix

What was changed to resolve the ticket, compared with the network as it was reported:

Compared with the starting topology, the learner changed the configuration of 3 devices.

**Router-1**

```diff
  interface GigabitEthernet0/0
-  shutdown
+  no shutdown
```

**PC-1**

```diff
+ dns-server 10.5.0.53
```

**FileServer**

```diff
+ dns-server 10.5.0.53
```

## Result

Every check passed on this snapshot:

> Both finance PCs reach FileServer through Router-1 again, and the floor still works locally.

## Topology

![Topology diagram](topology.svg)

## Addressing

| Device | Interface | Address | Mask | Mode | Gateway |
|---|---|---|---|---|---|
| Router-1 | GigabitEthernet0/0 | 192.168.1.1/24 | 255.255.255.0 | routed |  |
| Router-1 | GigabitEthernet0/1 | 10.10.0.1/24 | 255.255.255.0 | routed |  |
| PC-1 | FastEthernet0 | 192.168.1.10/24 | 255.255.255.0 | VLAN 1 | 192.168.1.1 |
| PC-2 | FastEthernet0 | 192.168.1.11/24 | 255.255.255.0 | VLAN 1 | 192.168.1.1 |
| FileServer | FastEthernet0 | 10.10.0.20/24 | 255.255.255.0 | VLAN 1 | 10.10.0.1 |

## Device configurations

Running-configs as `show running-config` prints them in the BuildTheNet sandbox. Passwords, secrets, keys and SNMP communities are replaced with `<removed>`.

- [Router-1](configs/Router-1.txt)
- [SW-Floor2](configs/SW-Floor2.txt)

---

Built on [BuildTheNet](https://www.buildthenet.io/sandbox)
