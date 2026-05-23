# Phase 4 Runbook: Failure Scenario Testing

Step-by-step commands to run in each GNS3 console. Run every command in the BEFORE block, take a screenshot, introduce the failure, wait for convergence, then run the AFTER block and screenshot again.

**Tip:** Copy each command block, paste into the device console, and capture the terminal output. Use `terminal length 0` on each Cisco device first so output doesn't paginate.

---

## Pre-Flight (run once before starting)

On every Cisco device (CORE-1, DSW-1, DSW-2, ASW-1, ASW-2, ASW-3):

```
terminal length 0
```

On every VPCS (PC1, PC2, PC3), confirm IPs are set:

```
show ip
```

Expected: PC1 = 10.1.10.10/24 gw 10.1.10.1, PC2 = 10.1.20.10/24 gw 10.1.20.1, PC3 = 10.1.50.10/24 gw 10.1.50.1

---

## Scenario 1: Distribution Switch Failure (DSW-1 Down)

**What breaks:** DSW-1 goes offline. HSRP, STP, and OSPF all have to reconverge. DSW-1 is the active HSRP gateway for VLANs 10, 30, 50 and the STP root for VLANs 10, 30, 50, 99. Its OSPF adjacency with CORE-1 drops.

**What should happen:**
- HSRP: DSW-2 becomes Active for VLANs 10, 30, 50 (was already Active for 20, 40)
- STP: DSW-2 becomes root for VLANs 10, 30, 50, 99 (secondary priority 8192 wins)
- OSPF: CORE-1 loses one neighbor; summary route goes from ECMP (two next-hops) to single next-hop via DSW-2
- Traffic: All endpoints should remain reachable through DSW-2

### BEFORE Commands

**DSW-1:**
```
show standby brief
show spanning-tree root
show ip ospf neighbor
show etherchannel summary
```

**DSW-2:**
```
show standby brief
show spanning-tree root
show ip ospf neighbor
show etherchannel summary
```

**CORE-1:**
```
show ip ospf neighbor
show ip route ospf
show ip route 10.1.0.0 255.255.0.0
```

**PC1 (VLAN 10, on ASW-1):**
```
trace 10.1.20.10
trace 10.1.50.10
```

**ASW-1:**
```
show spanning-tree root
show etherchannel summary
```

> **Screenshot checkpoint:** Capture all BEFORE output now.

### INTRODUCE FAILURE

**DSW-1** (pick one method):

Option A -- Shut all interfaces (keeps the device up for comparison):
```
configure terminal
interface range GigabitEthernet0/0 - 3, GigabitEthernet1/0 - 3
shutdown
end
```

Option B -- Shut the whole device from GNS3 GUI:
Right-click DSW-1 in GNS3 > Stop

> **Wait 15-30 seconds** for HSRP hold timer (default 10s), STP reconvergence, and OSPF dead interval (default 40s). Watch DSW-2's console for HSRP state change messages (`%HSRP-5-STATECHANGE`).

### AFTER Commands

**DSW-2:**
```
show standby brief
show spanning-tree root
show ip ospf neighbor
show etherchannel summary
```

**CORE-1:**
```
show ip ospf neighbor
show ip route ospf
show ip route 10.1.0.0 255.255.0.0
```

**PC1:**
```
trace 10.1.20.10
trace 10.1.50.10
ping 10.1.20.10
ping 10.1.50.10
```

**ASW-1:**
```
show spanning-tree root
show spanning-tree vlan 10
show etherchannel summary
```

> **Screenshot checkpoint:** Capture all AFTER output now.

**What to look for in the AFTER output:**
- DSW-2 `show standby brief`: Active on ALL 5 VLANs (was Active for 20/40, now also 10/30/50)
- DSW-2 `show spanning-tree root`: Root for ALL VLANs (priority 8192 wins for 10/30/50/99 with DSW-1 gone)
- CORE-1 `show ip ospf neighbor`: Only one neighbor (3.3.3.3 / DSW-2); DSW-1 (2.2.2.2) gone
- CORE-1 `show ip route ospf`: 10.1.0.0/16 via 10.1.0.5 only (single next-hop, no ECMP)
- PC1 traces: First hop should be DSW-2's IP (10.1.10.3 or 10.1.20.3 depending on VLAN)
- ASW-1 STP: Root port shifted to the path toward DSW-2

### RESTORE

Bring DSW-1 back up (reverse of the failure method):

Option A:
```
configure terminal
interface range GigabitEthernet0/0 - 3, GigabitEthernet1/0 - 3
no shutdown
end
```

Option B: Right-click DSW-1 in GNS3 > Start

> **Wait 45-60 seconds** for OSPF adjacency + HSRP preempt + STP reconvergence.

**Verify restoration:**
```
! On DSW-1:
show standby brief
show spanning-tree root
show ip ospf neighbor

! On CORE-1:
show ip ospf neighbor
show ip route ospf
```

DSW-1 should preempt back to Active for VLANs 10, 30, 50. ECMP dual next-hops should return on CORE-1.

---

## Scenario 2: Uplink Failure (EtherChannel Degradation)

**Target:** Po1 (ASW-1 to DSW-1), members Gi0/0 and Gi0/1 on ASW-1.

**What should happen:**
- Single member shutdown: Po1 stays up with reduced bandwidth. No STP reconvergence. Traffic continues.
- Full bundle shutdown: Po1 goes down. STP unblocks the alternate path through DSW-2 (ASW-1 had no direct EtherChannel to DSW-2 in the current topology, so STP should find the path via ASW-2's cross-links). If ASW-1 has no alternate uplink, traffic from PC1 is isolated.

> **Check the topology first:** ASW-1 only has Po1 to DSW-1. It does NOT have a direct link to DSW-2. When Po1 dies, ASW-1 is islanded unless there's a cross-link through another access switch. This is itself a valid finding to document.

### BEFORE Commands

**ASW-1:**
```
show etherchannel summary
show etherchannel 1 port-channel
show interfaces port-channel 1
show spanning-tree root
show spanning-tree vlan 10
```

**DSW-1:**
```
show etherchannel summary
show etherchannel 1 port-channel
```

**PC1:**
```
ping 10.1.20.10
trace 10.1.20.10
```

> **Screenshot checkpoint.**

### FAILURE STEP 1: Single Member Down

**ASW-1:**
```
configure terminal
interface GigabitEthernet0/0
shutdown
end
```

> **Wait 5 seconds.**

**ASW-1:**
```
show etherchannel summary
show etherchannel 1 port-channel
show spanning-tree vlan 10
```

**PC1:**
```
ping 10.1.20.10
```

**What to look for:**
- `show etherchannel summary`: Po1 still shows (SU) but only one member port (P), the other is (D) down
- STP: No topology change; root port and root bridge unchanged
- PC1 ping: Still succeeds (one member carries all traffic)

> **Screenshot checkpoint.**

### FAILURE STEP 2: Full Bundle Down

**ASW-1:**
```
configure terminal
interface GigabitEthernet0/1
shutdown
end
```

> **Wait 10-15 seconds** for STP reconvergence.

**ASW-1:**
```
show etherchannel summary
show spanning-tree vlan 10
show spanning-tree root
```

**PC1:**
```
ping 10.1.20.10
ping 10.1.50.10
```

**What to look for:**
- `show etherchannel summary`: Po1 down (SD) or no bundled members
- If ASW-1 has no alternate path: PC1 pings fail (100% loss). This documents a real single point of failure in the topology, which is a valid finding.
- If ASW-1 has an alternate path via STP: root port moves to the new path

> **Screenshot checkpoint.**

### RESTORE

**ASW-1:**
```
configure terminal
interface range GigabitEthernet0/0 - 1
no shutdown
end
```

> **Wait 10 seconds.**

```
show etherchannel summary
show spanning-tree vlan 10
```

Verify Po1 is back (SU) with both members (P).

**PC1:**
```
ping 10.1.20.10
```

---

## Scenario 3: Core Link Failure (OSPF Reconvergence)

**What breaks:** The link between CORE-1 Fa0/1 and DSW-1 Gi0/0 goes down. OSPF loses the adjacency to DSW-1. CORE-1's ECMP summary route drops to a single next-hop via DSW-2.

**What should happen:**
- OSPF: CORE-1 loses neighbor 2.2.2.2 (DSW-1). Summary route 10.1.0.0/16 via DSW-2 only.
- DSW-1: Loses its OSPF uplink to Area 0. DSW-1's ABR role breaks; its Area 1 routes can't reach the core. But HSRP and STP still function (L2 path through DSW-2's EtherChannels is unaffected).
- Traffic from CORE-1 to endpoints: All goes through DSW-2.
- Traffic between endpoints (cross-VLAN): Still works because DSW-1's SVIs and HSRP are still up; inter-VLAN routing at the distribution layer doesn't need OSPF.

### BEFORE Commands

**CORE-1:**
```
show ip ospf neighbor
show ip route ospf
show ip route 10.1.0.0 255.255.0.0
show interfaces FastEthernet0/1
```

**DSW-1:**
```
show ip ospf neighbor
show ip route ospf
show ip ospf interface brief
```

**DSW-2:**
```
show ip ospf neighbor
show ip route ospf
```

**PC1:**
```
trace 10.1.50.10
```

**CORE-1:**
```
ping 10.1.10.10
ping 10.1.50.10
```

> **Screenshot checkpoint.**

### INTRODUCE FAILURE

**CORE-1:**
```
configure terminal
interface FastEthernet0/1
shutdown
end
```

> **Wait 40-45 seconds** for OSPF dead interval to expire (default 40s on broadcast/point-to-point). Watch CORE-1 console for `%OSPF-5-ADJCHG: ... FULL to DOWN` message.

### AFTER Commands

**CORE-1:**
```
show ip ospf neighbor
show ip route ospf
show ip route 10.1.0.0 255.255.0.0
```

**DSW-1:**
```
show ip ospf neighbor
show ip ospf interface brief
```

**PC1:**
```
trace 10.1.50.10
ping 10.1.50.10
```

**CORE-1:**
```
ping 10.1.10.10
ping 10.1.50.10
```

**What to look for:**
- CORE-1 `show ip ospf neighbor`: Only 3.3.3.3 (DSW-2). 2.2.2.2 (DSW-1) gone.
- CORE-1 `show ip route ospf`: 10.1.0.0/16 via 10.1.0.5 ONLY (single path through DSW-2)
- DSW-1 `show ip ospf neighbor`: Empty (lost its only OSPF neighbor)
- PC1 cross-VLAN trace: Still works (inter-VLAN routing at distribution doesn't need OSPF)
- CORE-1 pings to endpoints: Still work, routed through DSW-2

> **Screenshot checkpoint.**

### RESTORE

**CORE-1:**
```
configure terminal
interface FastEthernet0/1
no shutdown
end
```

> **Wait 15-20 seconds** for OSPF hello/adjacency.

```
show ip ospf neighbor
show ip route ospf
```

Verify both neighbors back, ECMP restored.

---

## Post-Testing Checklist

After all three scenarios are complete:

- [ ] Export running configs from all 6 devices: `show running-config` > copy to `configs/<device>.cfg`
- [ ] Organize screenshots in `screenshots/` folder by scenario (e.g., `s1-before-dsw2-standby.png`, `s1-after-dsw2-standby.png`)
- [ ] Paste key output snippets into `failure-scenarios.md`
- [ ] Copy baseline show commands into `validation-outputs.md`
- [ ] Verify all devices are restored to normal state (ECMP, correct HSRP active/standby, all EtherChannels up)
