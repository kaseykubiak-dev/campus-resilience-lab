# Validation Outputs

Captured `show` command outputs documenting correct protocol behavior at each phase of the Campus Resilience Lab build. These outputs serve as the baseline reference for the lab's steady state and as evidence for the case study.

---

## Phase 1: L2 Foundation

### VLAN Configuration

**ASW-1 -- `show vlan brief`:**
```
(paste output here)
```

**DSW-1 -- `show vlan brief`:**
```
(paste output here)
```

### Trunk Verification

**ASW-1 -- `show interfaces trunk`:**
```
(paste output here)
```

**DSW-1 -- `show interfaces trunk`:**
```
(paste output here)
```

### CDP Neighbors (Topology Verification)

**DSW-1 -- `show cdp neighbors`:**
```
(paste output here)
```

**CORE-1 -- `show cdp neighbors`:**
```
(paste output here)
```

---

## Phase 2: EtherChannel, STP & HSRP

### EtherChannel

**ASW-1 -- `show etherchannel summary`:**
```
(paste output here)
```

**DSW-1 -- `show etherchannel summary`:**
```
(paste output here)
```

**DSW-2 -- `show etherchannel summary`:**
```
(paste output here)
```

### STP Root Bridge Assignment

**DSW-1 -- `show spanning-tree root`:**
```
(paste output here)
```
> Expected: Root for VLANs 10, 30, 50, 99 (priority 4096); secondary for 20, 40 (priority 8192)

**DSW-2 -- `show spanning-tree root`:**
```
(paste output here)
```
> Expected: Root for VLANs 20, 40 (priority 4096); secondary for 10, 30, 50, 99 (priority 8192)

### HSRPv2

**DSW-1 -- `show standby brief`:**
```
(paste output here)
```
> Expected: Active for VLANs 10, 30, 50; Standby for 20, 40

**DSW-2 -- `show standby brief`:**
```
(paste output here)
```
> Expected: Active for VLANs 20, 40; Standby for 10, 30, 50

### End-to-End Reachability

**PC1 (VLAN 10) -- `trace 10.1.20.10` (PC2, VLAN 20):**
```
(paste output here)
```
> Expected: Hop 1 = 10.1.10.2 (DSW-1, Active for VLAN 10)

**PC2 (VLAN 20) -- `trace 10.1.50.10` (PC3, VLAN 50):**
```
(paste output here)
```
> Expected: Hop 1 = 10.1.20.3 (DSW-2, Active for VLAN 20)

---

## Phase 3: OSPF Multi-Area

### OSPF Adjacencies

**CORE-1 -- `show ip ospf neighbor`:**
```
(paste output here)
```
> Expected: 2.2.2.2 (DSW-1) FULL on Fa0/1, 3.3.3.3 (DSW-2) FULL on Fa1/0

**DSW-1 -- `show ip ospf neighbor`:**
```
(paste output here)
```
> Expected: 1.1.1.1 (CORE-1) FULL on Gi0/0

### OSPF Database (Area Summarization)

**CORE-1 -- `show ip ospf database`:**
```
(paste output here)
```
> Expected: Type 3 Summary LSAs showing 10.1.0.0/16 from both ABRs (not individual /24s)

### Routing Table

**CORE-1 -- `show ip route ospf`:**
```
(paste output here)
```
> Expected: O IA 10.1.0.0/16 [110/2] via 10.1.0.1 and 10.1.0.5 (ECMP)

**CORE-1 -- `show ip route 10.1.0.0 255.255.0.0`:**
```
(paste output here)
```
> Expected: Two routing paths (ECMP dual next-hop)

### OSPF Interface Summary

**DSW-1 -- `show ip ospf interface brief`:**
```
(paste output here)
```
> Expected: Gi0/0 in Area 0, SVIs (Vlan10-50) in Area 1

### End-to-End from Core

**CORE-1 -- `ping 10.1.10.10` (PC1):**
```
(paste output here)
```

**CORE-1 -- `ping 10.1.50.10` (PC3):**
```
(paste output here)
```

### Cross-VLAN Traceroute

**PC1 -- `trace 10.1.50.10` (PC3, VLAN 50):**
```
(paste output here)
```
> Expected: 2 hops (gateway SVI + destination). Traffic stays at distribution layer.

---

## Phase 4: Failure Scenarios

Detailed before/after outputs for each failure scenario are in [`failure-scenarios.md`](failure-scenarios.md).

### Baseline Snapshot (Pre-Testing)

Capture this complete set before running any failure scenarios. This is the known-good state that all recovery should return to.

**CORE-1:**
```
show ip ospf neighbor
show ip route ospf
show ip route 10.1.0.0 255.255.0.0
```
```
(paste output here)
```

**DSW-1:**
```
show standby brief
show spanning-tree root
show ip ospf neighbor
show etherchannel summary
```
```
(paste output here)
```

**DSW-2:**
```
show standby brief
show spanning-tree root
show ip ospf neighbor
show etherchannel summary
```
```
(paste output here)
```

**ASW-1:**
```
show spanning-tree root
show etherchannel summary
```
```
(paste output here)
```

**Endpoint reachability:**
```
PC1: ping 10.1.20.10, ping 10.1.50.10
PC2: ping 10.1.10.10, ping 10.1.50.10
PC3: ping 10.1.10.10, ping 10.1.20.10
```
```
(paste output here)
```
