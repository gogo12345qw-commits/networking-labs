# Lab 01 — VLAN Segmentation & Router-on-a-Stick

**Tools:** Cisco IOS, Cisco Packet Tracer  
**Focus:** Layer 2 VLAN segmentation, redundant switched topology with STP, and inter-VLAN routing via 802.1Q subinterfaces.

---

## 1. Objective
Segment end-user hosts into isolated Layer 2 broadcast domains (`VLAN 2` and `VLAN 3`) across a multi-switch enterprise topology and enable controlled inter-VLAN communication through a single router uplink (**Router-on-a-Stick**).

---

## 2. Topology Overview
The network uses a hierarchical 3-tier switched design built with Cisco 2960-24TT switches and a Cisco 2911 router (`Router0`):
- **Core / Distribution:** Top switch uplinked to `Router0` (`Fa0/3` ↔ `Gig0/0`), connected to two distribution switches with redundant cross-links (Spanning Tree Protocol blocks redundant paths to prevent Layer 2 loops).
- **Access Layer (`Switch1`, `Switch2`, `Switch3`):**
  - `Fa0/24` → **VLAN 2** (`PC0vlan2`, `PC2vlan2`, `PC4vlan2` — `192.168.1.0/24`)
  - `Fa0/23` → **VLAN 3** (`PC1vlan3`, `PC3vlan3`, `PC5vlan3` — `172.16.0.0/16`)

<p align="center">
  <img src="./screenshots/step_02.png" alt="VLAN Packet Tracer Topology" width="820" />
</p>

---

## 3. Step-by-Step Implementation

### Step 1 — Create VLANs and Assign Access Ports on Switches
Created `VLAN2` and `VLAN3` on the switches and assigned access ports `Fa0/24` (`VLAN2`) and `Fa0/23` (`VLAN3`), keeping uplinks configured as trunks toward distribution/core switches.

<p align="center">
  <img src="./screenshots/step_01.png" alt="Switch show vlan brief output" width="700" />
</p>

### Step 2 — Configure 802.1Q Subinterfaces on `Router0` (Router-on-a-Stick)
Configured subinterfaces on `GigabitEthernet0/0` to act as default gateways for each VLAN:
```ios
interface GigabitEthernet0/0.1
 encapsulation dot1Q 2
 ip address 192.168.1.1 255.255.255.0
!
interface GigabitEthernet0/0.2
 encapsulation dot1Q 3
 ip address 172.16.1.1 255.255.0.0
```

<p align="center">
  <img src="./screenshots/step_03.png" alt="Router0 subinterface configuration" width="520" />
</p>

---

## 4. Outcome
- Verified `VLAN2` (`Fa0/24`) and `VLAN3` (`Fa0/23`) are active via `show vlan brief`.
- Redundant switch uplinks remain loop-free via Spanning Tree Protocol (orange blocking ports visible on redundant links).
- Hosts in `VLAN 2` (`192.168.1.0/24`) and `VLAN 3` (`172.16.0.0/16`) are isolated at Layer 2 and route between subnets through `Router0`.
