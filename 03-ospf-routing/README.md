# Lab 03 — Single-Area OSPF Multi-Access Routing

**Tools:** Cisco IOS, Cisco Packet Tracer  
**Focus:** Link-state routing with OSPF Area 0 across a multi-access broadcast segment, DR/DROTHER elections, and LSDB verification.

---

## 1. Objective
Configure **Single-Area OSPF (Area 0)** across six Cisco 2911 routers sharing a central multi-access switch segment (`10.0.0.0/8`) and verify full neighbor adjacencies and Link-State Database (LSDB) synchronization.

---

## 2. Topology Overview
Six Cisco 2911 routers (`Router1`–`Router6`) connect through a central 2960-24TT switch on the `10.0.0.0/8` broadcast network (`10.0.0.1` – `10.0.0.6`). Each router connects to a separate `192.168.x.0/24` LAN (`PC0`–`PC5`).

<p align="center">
  <img src="./screenshots/step_01.png" alt="OSPF Multi-Access Topology" width="850" />
</p>

---

## 3. Step-by-Step Implementation

### Step 1 — Configure Interfaces & Enable OSPF Process 1
Configured each router's LAN and multi-access interfaces (for example, `Router5`: `Gig0/0` `192.168.5.1/24` and `Gig0/1` `10.0.0.5/8`), then enabled OSPF Process ID `1` in `Area 0`:
```ios
router ospf 1
 log-adjacency-changes
 network 10.0.0.0 0.255.255.255 area 0
 network 192.0.0.0 0.255.255.255 area 0
```

<p align="center">
  <img src="./screenshots/step_02.png" alt="Router5 OSPF configuration" width="540" />
</p>

### Step 2 — Inspect the OSPF Link-State Database (LSDB)
Verified with `show ip ospf database` (Router ID `192.168.5.1`) that all six Router Link States (`192.168.1.1` through `192.168.6.1`) and the Network Link State (`10.0.0.6`, advertised by `192.168.6.1`) are synchronized in `Area 0`.

<p align="center">
  <img src="./screenshots/step_03.png" alt="show ip ospf database output" width="700" />
</p>

### Step 3 — Verify OSPF Neighbor Adjacencies & DR Election
Confirmed with `show ip ospf neighbor` that `Router5` established `FULL` adjacencies with all five peers over `GigabitEthernet0/1`, with `192.168.6.1` (`10.0.0.6`) elected as **DR** (`FULL/DR`) and the remaining peers in `FULL/DROTHER` state.

<p align="center">
  <img src="./screenshots/step_04.png" alt="show ip ospf neighbor output" width="720" />
</p>

---

## 4. Outcome
- Full OSPF `Area 0` convergence across all 6 routers on the multi-access broadcast segment.
- Designated Router (`192.168.6.1`) elected cleanly, and all Router + Network LSAs verified in the LSDB.
