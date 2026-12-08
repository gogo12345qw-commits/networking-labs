# Lab 02 — Dynamic Routing with RIPv2

**Tools:** Cisco IOS, Cisco Packet Tracer  
**Focus:** Multi-router dynamic routing using Routing Information Protocol Version 2 (RIPv2) with redundant paths.

---

## 1. Objective
Configure **RIPv2** across five interconnected Cisco 2911 routers so that all five LAN subnets can dynamically discover routes to one another, including redundant equal-cost paths.

---

## 2. Topology Overview
Five Cisco 2911 routers (`Router1`–`Router5`) are interconnected in a ring/mesh over transit links (`10.0.0.0/8`, `11.0.0.0/8`, `12.0.0.0/24`, `13.0.0.0/8`, `14.0.0.0/8`), each serving a dedicated LAN (`192.168.1.0/24` through `192.168.5.0/24`) with end hosts (`PC0`–`PC4`).

<p align="center">
  <img src="./screenshots/step_02.png" alt="RIPv2 Packet Tracer Topology" width="850" />
</p>

---

## 3. Step-by-Step Implementation

### Step 1 — Configure Router Interfaces & IP Addressing
Assigned IP addresses to each LAN and transit GigabitEthernet interface (for example, on `Router2`):
- `GigabitEthernet0/0` → `192.168.2.1 /24` (LAN)
- `GigabitEthernet0/1` → `10.0.0.2 /8` (Link to `Router1`)
- `GigabitEthernet0/2` → `11.0.0.1 /8` (Link to `Router3`)

### Step 2 — Enable RIPv2 & Advertise Connected Networks
Enabled `router rip` with `version 2` on all routers and advertised their directly connected networks:
```ios
router rip
 version 2
 network 10.0.0.0
 network 11.0.0.0
 network 192.168.2.0
```

<p align="center">
  <img src="./screenshots/step_01.png" alt="Router2 RIPv2 running configuration" width="520" />
</p>

### Step 3 — Verify RIP Database & Route Propagation
Inspected the RIP routing database using `show ip rip database` to confirm all remote LANs and transit links were learned dynamically with accurate hop counts and next-hop gateways.

<p align="center">
  <img src="./screenshots/step_03.png" alt="show ip rip database output" width="760" />
</p>

---

## 4. Outcome
- All five LAN subnets (`192.168.1.0/24` – `192.168.5.0/24`) converged in the RIPv2 database.
- Equal-cost load balancing is confirmed in `show ip rip database` (e.g., `13.0.0.0/8` reachable at `[2]` hops via both `11.0.0.2` on `Gig0/2` and `10.0.0.1` on `Gig0/1`).
