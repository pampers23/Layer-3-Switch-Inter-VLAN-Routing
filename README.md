# Day 18 — Layer 3 Switch Inter-VLAN Routing

## Overview

This lab demonstrates how to configure a Cisco multilayer switch to perform inter-VLAN routing using Switch Virtual Interfaces (SVIs).

Unlike Router-on-a-Stick, which relies on an external router and subinterfaces, a Layer 3 switch can route between VLANs internally using `ip routing`.

## Objectives

- Create and configure multiple VLANs.
- Configure access ports on Layer 2 switches.
- Configure 802.1Q trunk links.
- Configure SVIs on a multilayer switch.
- Enable IP routing on the multilayer switch.
- Configure PCs with static IP addresses and default gateways.
- Verify communication between different VLANs.

## Network Topology

**Devices:**
- 1 Cisco 3560-24PS Multilayer Switch (MLS1)
- 2 Cisco 2960 Layer 2 Switches (SW1 and SW2)
- 3 PCs (PC-HR, PC-FIN, PC-IT)

**Connections:**

| Device | Interface | Connected Device | Interface |
|---|---|---|---|
| MLS1 | G0/1 | SW1 | G0/1 |
| MLS1 | G0/2 | SW2 | G0/1 |
| SW1 | Fa0/1 | PC-HR | Fa0 |
| SW1 | Fa0/2 | PC-FIN | Fa0 |
| SW2 | Fa0/1 | PC-IT | Fa0 |

## VLAN and IP Addressing

| VLAN | Department | Network | Default Gateway |
|---|---|---|---|
| 10 | HR | 192.168.10.0/24 | 192.168.10.1 |
| 20 | Finance | 192.168.20.0/24 | 192.168.20.1 |
| 30 | IT | 192.168.30.0/24 | 192.168.30.1 |

### PC Configuration

| PC | VLAN | IP Address | Subnet Mask | Default Gateway |
|---|---|---|---|---|
| PC-HR | 10 | 192.168.10.10 | 255.255.255.0 | 192.168.10.1 |
| PC-FIN | 20 | 192.168.20.10 | 255.255.255.0 | 192.168.20.1 |
| PC-IT | 30 | 192.168.30.10 | 255.255.255.0 | 192.168.30.1 |

## Configuration

### 1. MLS1 — Multilayer Switch

Create the VLANs:

```cisco
enable
configure terminal

vlan 10
 name HR

vlan 20
 name FINANCE

vlan 30
 name IT
```

Enable Layer 3 routing:

```cisco
ip routing
```

Configure the SVIs:

```cisco
interface vlan 10
 ip address 192.168.10.1 255.255.255.0
 no shutdown

interface vlan 20
 ip address 192.168.20.1 255.255.255.0
 no shutdown

interface vlan 30
 ip address 192.168.30.1 255.255.255.0
 no shutdown
```

Configure the trunk links:

```cisco
interface gigabitEthernet 0/1
 switchport trunk encapsulation dot1q
 switchport mode trunk

interface gigabitEthernet 0/2
 switchport trunk encapsulation dot1q
 switchport mode trunk

end
```

### 2. SW1 — HR and Finance Access Switch

Create the VLANs:

```cisco
enable
configure terminal

vlan 10
 name HR

vlan 20
 name FINANCE

vlan 30
 name IT
```

Configure the access ports:

```cisco
interface fastEthernet 0/1
 switchport mode access
 switchport access vlan 10

interface fastEthernet 0/2
 switchport mode access
 switchport access vlan 20
```

Configure the trunk uplink:

```cisco
interface gigabitEthernet 0/1
 switchport mode trunk

end
```

### 3. SW2 — IT Access Switch

Create the VLANs:

```cisco
enable
configure terminal

vlan 10
 name HR

vlan 20
 name FINANCE

vlan 30
 name IT
```

Configure the IT access port:

```cisco
interface fastEthernet 0/1
 switchport mode access
 switchport access vlan 30
```

Configure the trunk uplink:

```cisco
interface gigabitEthernet 0/1
 switchport mode trunk

end
```

## Verification

### Trunk Verification

Command:

```cisco
show interfaces trunk
```

Expected results:
- MLS1 G0/1 and G0/2 are trunking.
- SW1 G0/1 is trunking.
- SW2 G0/1 is trunking.
- VLANs 10, 20, and 30 are active and forwarding.

### SVI Verification

On MLS1:

```cisco
show ip interface brief
```

Expected SVI status:

| Interface | IP Address | Status |
|---|---|---|
| Vlan10 | 192.168.10.1 | up/up |
| Vlan20 | 192.168.20.1 | up/up |
| Vlan30 | 192.168.30.1 | up/up |

### Inter-VLAN Connectivity Tests

The following ping tests were completed successfully:

| Source | Destination | Result |
|---|---|---|
| PC-HR | PC-FIN | SUCCESS |
| PC-HR | PC-IT | SUCCESS |
| PC-FIN | PC-IT | SUCCESS |

All three tests returned:

- Packets sent: 4
- Packets received: 4
- Packet loss: 0%

## Key Learnings

1. A Layer 2 switch forwards frames within VLANs but does not perform inter-VLAN routing.
2. A multilayer switch supports both Layer 2 switching and Layer 3 routing.
3. SVIs provide Layer 3 gateway interfaces for VLANs.
4. The `ip routing` command enables IPv4 routing on a multilayer switch.
5. Trunk links carry traffic from multiple VLANs between switches.
6. Devices in different VLANs can communicate through the multilayer switch when routing and addressing are configured correctly.

## Project Files

- `Day-18-Layer-3-Switch-Inter-VLAN-Routing-Lab.pkt` — Cisco Packet Tracer topology and configuration.

## Result

**Successfully completed Layer 3 Switch Inter-VLAN Routing.**

All three VLANs communicated successfully through the multilayer switch with zero packet loss in the tested connections.
