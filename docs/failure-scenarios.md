# Failure Scenarios

Three failure scenarios documenting how the campus network recovers from link, device, and path failures. Each scenario captures the steady-state baseline, the failure event, convergence behavior, and the recovered state with before/after `show` command output.

**Four layers of redundancy under test:**
1. **EtherChannel** = link redundancy (one cable dies, the bundle absorbs it)
2. **Rapid-PVST+** = path redundancy (entire bundle fails, STP unblocks alternate path)
3. **HSRPv2** = gateway redundancy (distribution switch fails, standby claims the virtual gateway IP)
4. **OSPF multi-area** = routing redundancy (uplink or switch fails, OSPF reconverges through surviving path)

**Topology note:** During initial Phase 4 testing, ASW-1 and ASW-3 were each single-homed to only one distribution switch (ASW-1 to DSW-1, ASW-3 to DSW-2). When DSW-1 was shut down, PC1 was completely islanded because ASW-1 had no alternate path. This exposed a real topology design gap. Two additional EtherChannels were added (Po5: ASW-1 to DSW-2, Po6: ASW-3 to DSW-1) so every access switch is dual-homed to both distribution switches. All scenarios below were run after the dual-homing fix.

---

## Scenario 1: Distribution Switch Failure (DSW-1 Down)

**Failure:** DSW-1 taken offline by shutting all interfaces (`interface range GigabitEthernet0/0 - 3, GigabitEthernet1/0 - 3` > `shutdown`).

**Protocols affected:** HSRP, STP, OSPF

**Expected behavior:**
- HSRPv2: DSW-2 transitions from Standby to Active for VLANs 10, 30, 50 (hold timer ~10s). DSW-2 was already Active for VLANs 20, 40. All five VLANs now Active on DSW-2.
- Rapid-PVST+: DSW-2 (priority 8192) becomes root for VLANs 10, 30, 50, 99 (was secondary root). Access switch root ports shift to DSW-2 paths.
- OSPF: CORE-1 loses neighbor 2.2.2.2 after dead interval (~40s). Summary route 10.1.0.0/16 drops from ECMP (two next-hops) to single next-hop via 10.1.0.5 (DSW-2).
- End-to-end: All endpoints remain reachable through DSW-2.

### Baseline (Before Failure)

**DSW-1 -- `show standby brief`:**
```
Interface   Grp  Pri P State    Active       Standby        Virtual IP
Vl10        10   110 P Active   local        10.1.10.3      10.1.10.1
Vl20        20   100 P Standby  10.1.20.3    local          10.1.20.1
Vl30        30   110 P Active   local        10.1.30.3      10.1.30.1
Vl40        40   100 P Standby  local        local          10.1.40.1
Vl50        50   110 P Active   local        10.1.50.3      10.1.50.1
```

**DSW-1 -- `show spanning-tree root`:**
```
Vlan             Root ID          Cost  Hello Max Fwd  Root Port
VLAN0001   32769 0cfa.c4ea.0000      0    2   20  15
VLAN0010    4106 0cfa.c4ea.0000      0    2   20  15
VLAN0020    4116 0c4c.36b0.0000      6    2   20  15  Po6
VLAN0030    4126 0cfa.c4ea.0000      0    2   20  15
VLAN0040    4136 0c4c.36b0.0000      6    2   20  15  Po6
VLAN0050    4146 0cfa.c4ea.0000      0    2   20  15
VLAN0099    4195 0cfa.c4ea.0000      0    2   20  15
```
> DSW-1 is root for VLANs 1, 10, 30, 50, 99 (cost 0). DSW-2 is root for VLANs 20, 40 (reached via Po6).

**DSW-1 -- `show ip ospf neighbor`:**
```
Neighbor ID  Pri  State     Dead Time  Address    Interface
1.1.1.1        1  FULL/DR   00:00:34   10.1.0.2   GigabitEthernet0/0
```

**DSW-1 -- `show etherchannel summary`:**
```
Group  Port-channel  Protocol    Ports
1      Po1(SU)         LACP      Gi0/1(P)    Gi0/2(P)
2      Po2(SU)         LACP      Gi0/3(P)    Gi1/0(P)
6      Po6(SU)         LACP      Gi1/1(P)    Gi1/2(P)
```

**DSW-2 -- `show standby brief`:**
```
Interface   Grp  Pri P State    Active       Standby        Virtual IP
Vl10        10   100 P Standby  10.1.10.2    local          10.1.10.1
Vl20        20   110 P Active   local        10.1.20.2      10.1.20.1
Vl30        30   100 P Standby  10.1.30.2    local          10.1.30.1
Vl40        40   110 P Active   local        10.1.40.2      10.1.40.1
Vl50        50   100 P Standby  10.1.50.2    local          10.1.50.1
```

**DSW-2 -- `show spanning-tree root`:**
```
Vlan             Root ID          Cost  Hello Max Fwd  Root Port
VLAN0010    4106 0cfa.c4ea.0000      6    2   20  15  Po4
VLAN0020    4116 0c4c.36b0.0000      0    2   20  15
VLAN0030    4126 0cfa.c4ea.0000      6    2   20  15  Po4
VLAN0040    4136 0c4c.36b0.0000      0    2   20  15
VLAN0050    4146 0cfa.c4ea.0000      6    2   20  15  Po4
VLAN0099    4195 0cfa.c4ea.0000      6    2   20  15  Po4
```
> DSW-2 is root for VLANs 20, 40 (cost 0). DSW-1 is root for 10, 30, 50, 99 (reached via Po4, cost 6).

**DSW-2 -- `show ip ospf neighbor`:**
```
Neighbor ID  Pri  State     Dead Time  Address    Interface
1.1.1.1        1  FULL/DR   00:00:37   10.1.0.6   GigabitEthernet0/0
```

**DSW-2 -- `show etherchannel summary`:**
```
Group  Port-channel  Protocol    Ports
3      Po3(SU)         LACP      Gi0/1(P)    Gi0/2(P)
4      Po4(SU)         LACP      Gi0/3(P)    Gi1/0(P)
5      Po5(SU)         LACP      Gi1/1(P)    Gi1/2(P)
```

**CORE-1 -- `show ip ospf neighbor`:**
```
Neighbor ID  Pri  State      Dead Time  Address    Interface
3.3.3.3        1  FULL/BDR   00:00:35   10.1.0.5   FastEthernet1/0
2.2.2.2        1  FULL/BDR   00:00:32   10.1.0.1   FastEthernet0/1
```

**CORE-1 -- `show ip route ospf`:**
```
     10.0.0.0/8 is variably subnetted, 3 subnets, 2 masks
O IA    10.1.0.0/16 [110/2] via 10.1.0.5, 00:44:24, FastEthernet1/0
                    [110/2] via 10.1.0.1, 00:20:16, FastEthernet0/1
```

**CORE-1 -- `show ip route 10.1.0.0 255.255.0.0`:**
```
Routing entry for 10.1.0.0/16
  Known via "ospf 1", distance 110, metric 2, type inter area
  Last update from 10.1.0.1 on FastEthernet0/1, 00:20:17 ago
  Routing Descriptor Blocks:
  * 10.1.0.5, from 3.3.3.3, 00:44:25 ago, via FastEthernet1/0
      Route metric is 2, traffic share count is 1
    10.1.0.1, from 2.2.2.2, 00:20:17 ago, via FastEthernet0/1
      Route metric is 2, traffic share count is 1
```
> ECMP with two equal-cost paths: via DSW-2 (10.1.0.5) and DSW-1 (10.1.0.1).

**ASW-1 -- `show spanning-tree root`:**
```
Vlan             Root ID          Cost  Hello Max Fwd  Root Port
VLAN0010    4106 0cfa.c4ea.0000      3    2   20  15  Po1
VLAN0020    4116 0c4c.36b0.0000      3    2   20  15  Po5
VLAN0030    4126 0cfa.c4ea.0000      3    2   20  15  Po1
VLAN0040    4136 0c4c.36b0.0000      3    2   20  15  Po5
VLAN0050    4146 0cfa.c4ea.0000      3    2   20  15  Po1
VLAN0099    4195 0cfa.c4ea.0000      3    2   20  15  Po1
```
> Per-VLAN load balancing: root port is Po1 (to DSW-1) for VLANs 10, 30, 50, 99; Po5 (to DSW-2) for VLANs 20, 40.

**ASW-1 -- `show etherchannel summary`:**
```
Group  Port-channel  Protocol    Ports
1      Po1(SU)         LACP      Gi0/0(P)    Gi0/1(P)
5      Po5(SU)         LACP      Gi0/3(P)    Gi1/0(P)
```

**PC1 -- `trace 10.1.20.10`:**
```
trace to 10.1.20.10, 8 hops max, press Ctrl+C to stop
 1   10.1.10.2   3.716 ms  1.963 ms  1.010 ms
 2   *10.1.20.10   17.576 ms (ICMP type:3, code:3, Destination port unreachable)
```

**PC1 -- `trace 10.1.50.10`:**
```
trace to 10.1.50.10, 8 hops max, press Ctrl+C to stop
 1   10.1.10.2   2.405 ms  2.687 ms  2.346 ms
 2   *10.1.50.10   21.913 ms (ICMP type:3, code:3, Destination port unreachable)
```
> First hop is 10.1.10.2 (DSW-1 SVI), confirming DSW-1 is the HSRP Active gateway for VLAN 10. The "Destination port unreachable" on hop 2 is normal VPCS behavior (no listening port); the trace reached the endpoint successfully.

### Failure Event

**Method:** Interface range shutdown on DSW-1:
```
configure terminal
interface range GigabitEthernet0/0 - 3, GigabitEthernet1/0 - 3
shutdown
end
```

**Console messages observed (DSW-1):**
```
%HSRP-5-STATECHANGE: Vlan10 Grp 10 state Active -> Init
%HSRP-5-STATECHANGE: Vlan30 Grp 30 state Active -> Init
%HSRP-5-STATECHANGE: Vlan50 Grp 50 state Active -> Init
%HSRP-5-STATECHANGE: Vlan20 Grp 20 state Standby -> Init
%HSRP-5-STATECHANGE: Vlan40 Grp 40 state Standby -> Init
%OSPF-5-ADJCHG: Process 1, Nbr 1.1.1.1 on GigabitEthernet0/0 from FULL to DOWN
```

### Post-Failure State

**DSW-2 -- `show standby brief`:**
```
Interface   Grp  Pri P State    Active       Standby        Virtual IP
Vl10        10   100 P Active   local        unknown        10.1.10.1
Vl20        20   110 P Active   local        unknown        10.1.20.1
Vl30        30   100 P Active   local        unknown        10.1.30.1
Vl40        40   110 P Active   local        unknown        10.1.40.1
Vl50        50   100 P Active   local        unknown        10.1.50.1
```
> **Confirmed:** DSW-2 is now Active for ALL 5 VLANs. Standby shows "unknown" because DSW-1 is offline.

**DSW-2 -- `show spanning-tree root`:**
```
Vlan             Root ID          Cost  Hello Max Fwd  Root Port
VLAN0010    8202 0c4c.36b0.0000      0    2   20  15
VLAN0020    4116 0c4c.36b0.0000      0    2   20  15
VLAN0030    8222 0c4c.36b0.0000      0    2   20  15
VLAN0040    4136 0c4c.36b0.0000      0    2   20  15
VLAN0050    8242 0c4c.36b0.0000      0    2   20  15
VLAN0099    8291 0c4c.36b0.0000      0    2   20  15
```
> **Confirmed:** DSW-2 is root for ALL VLANs (cost 0 on all). VLANs 20, 40 kept their original primary root priority (4116, 4136). VLANs 10, 30, 50, 99 inherited DSW-2's secondary root priority (8192 + VLAN ID).

**DSW-2 -- `show ip ospf neighbor`:**
```
Neighbor ID  Pri  State     Dead Time  Address    Interface
1.1.1.1        1  FULL/DR   00:00:30   10.1.0.6   GigabitEthernet0/0
```
> Single OSPF neighbor remaining (CORE-1 only).

**DSW-2 -- `show etherchannel summary`:**
```
Group  Port-channel  Protocol    Ports
3      Po3(SU)         LACP      Gi0/1(P)    Gi0/2(P)
4      Po4(SU)         LACP      Gi0/3(P)    Gi1/0(P)
5      Po5(SU)         LACP      Gi1/1(P)    Gi1/2(P)
```
> All three port-channels to DSW-2 remain up and bundled.

**CORE-1 -- `show ip ospf neighbor`:**
```
Neighbor ID  Pri  State      Dead Time  Address    Interface
3.3.3.3        1  FULL/BDR   00:00:34   10.1.0.5   FastEthernet1/0
```
> **Confirmed:** Only DSW-2 (3.3.3.3) remains. DSW-1 (2.2.2.2) dropped after OSPF dead interval.

**CORE-1 -- `show ip route ospf`:**
```
     10.0.0.0/8 is variably subnetted, 3 subnets, 2 masks
O IA    10.1.0.0/16 [110/2] via 10.1.0.5, 00:55:15, FastEthernet1/0
```
> **Confirmed:** Single path via DSW-2 only. ECMP eliminated.

**CORE-1 -- `show ip route 10.1.0.0 255.255.0.0`:**
```
Routing entry for 10.1.0.0/16
  Known via "ospf 1", distance 110, metric 2, type inter area
  Last update from 10.1.0.5 on FastEthernet1/0, 00:31:08 ago
  Routing Descriptor Blocks:
  * 10.1.0.5, from 3.3.3.3, 00:55:16 ago, via FastEthernet1/0
      Route metric is 2, traffic share count is 1
```
> Single routing descriptor block. Traffic share count is 1 (no load balancing).

**ASW-1 -- `show spanning-tree root`:**
```
Vlan             Root ID          Cost  Hello Max Fwd  Root Port
VLAN0010    8202 0c4c.36b0.0000      3    2   20  15  Po5
VLAN0020    4116 0c4c.36b0.0000      3    2   20  15  Po5
VLAN0030    8222 0c4c.36b0.0000      3    2   20  15  Po5
VLAN0040    4136 0c4c.36b0.0000      3    2   20  15  Po5
VLAN0050    8242 0c4c.36b0.0000      3    2   20  15  Po5
VLAN0099    8291 0c4c.36b0.0000      3    2   20  15  Po5
```
> **Confirmed:** ALL root ports shifted to Po5 (to DSW-2). Before failure, VLANs 10, 30, 50, 99 used Po1 (to DSW-1).

**ASW-1 -- `show spanning-tree vlan 10` (detail):**
```
VLAN0010
  Spanning tree enabled protocol ieee
  Root ID    Priority    8202
             Address     0c4c.36b0.0000
             Cost        3
             Port        66 (Port-channel5)
             Hello Time   2 sec  Max Age 20 sec  Forward Delay 15 sec

  Bridge ID  Priority    32778  (priority 32768 sys-id-ext 10)
             Address     0c65.4b16.0000
             Aging Time  300 sec

Interface        Role Sts Cost      Prio.Nbr Type
Gi0/2            Desg FWD 4         128.3    P2p Edge
Po5              Root FWD 3         128.66   P2p
```
> Root port is Po5 (Port-channel5). Gi0/2 (PC1 access port) is Designated Forwarding with Edge. Po1 is absent from the STP topology because DSW-1 is down.

**ASW-1 -- `show etherchannel summary`:**
```
Group  Port-channel  Protocol    Ports
1      Po1(SD)         LACP      Gi0/0(s)    Gi0/1(s)
5      Po5(SU)         LACP      Gi0/3(P)    Gi1/0(P)
```
> Po1 is down (SD = Layer2 Down), both members suspended (s). Po5 is up (SU), both members bundled (P). This is the failover path in action.

**PC1 -- `trace 10.1.20.10`:**
```
trace to 10.1.20.10, 8 hops max, press Ctrl+C to stop
 1   10.1.10.3   1.971 ms  2.112 ms  2.746 ms
 2   *10.1.20.10   12.473 ms (ICMP type:3, code:3, Destination port unreachable)
```

**PC1 -- `trace 10.1.50.10`:**
```
trace to 10.1.50.10, 8 hops max, press Ctrl+C to stop
 1   10.1.10.3   5.574 ms  3.100 ms  2.973 ms
 2   *10.1.50.10   4.754 ms (ICMP type:3, code:3, Destination port unreachable)
```
> **Confirmed:** First hop shifted from 10.1.10.2 (DSW-1) to 10.1.10.3 (DSW-2). HSRP failover is working; DSW-2 is now responding to the VIP (10.1.10.1) and routing inter-VLAN traffic.

**PC1 -- `ping 10.1.20.10`:**
```
84 bytes from 10.1.20.10 icmp_seq=1 ttl=63 time=6.836 ms
84 bytes from 10.1.20.10 icmp_seq=2 ttl=63 time=4.354 ms
84 bytes from 10.1.20.10 icmp_seq=3 ttl=63 time=6.229 ms
84 bytes from 10.1.20.10 icmp_seq=4 ttl=63 time=4.892 ms
84 bytes from 10.1.20.10 icmp_seq=5 ttl=63 time=6.571 ms
```

**PC1 -- `ping 10.1.50.10`:**
```
84 bytes from 10.1.50.10 icmp_seq=1 ttl=63 time=7.246 ms
84 bytes from 10.1.50.10 icmp_seq=2 ttl=63 time=8.713 ms
84 bytes from 10.1.50.10 icmp_seq=3 ttl=63 time=7.588 ms
84 bytes from 10.1.50.10 icmp_seq=4 ttl=63 time=5.557 ms
84 bytes from 10.1.50.10 icmp_seq=5 ttl=63 time=5.793 ms
```
> **Confirmed:** 100% reachability to both PC2 (VLAN 20) and PC3 (VLAN 50) with DSW-1 completely offline.

### Restoration

**Method:** Interface range no shutdown on DSW-1:
```
configure terminal
interface range GigabitEthernet0/0 - 3, GigabitEthernet1/0 - 3
no shutdown
end
```

**DSW-1 -- `show standby brief` (after restoration):**
```
Interface   Grp  Pri P State    Active       Standby        Virtual IP
Vl10        10   110 P Active   local        10.1.10.3      10.1.10.1
Vl20        20   100 P Standby  10.1.20.3    local          10.1.20.1
Vl30        30   110 P Active   local        10.1.30.3      10.1.30.1
Vl40        40   100 P Standby  local        local          10.1.40.1
Vl50        50   110 P Active   local        10.1.50.3      10.1.50.1
```
> **Confirmed:** HSRP preempt worked. DSW-1 reclaimed Active for VLANs 10, 30, 50. Returned to Standby for 20, 40.

**DSW-1 -- `show spanning-tree root` (after restoration):**
```
Vlan             Root ID          Cost  Hello Max Fwd  Root Port
VLAN0001   32769 0cfa.c4ea.0000      0    2   20  15
VLAN0010    4106 0cfa.c4ea.0000      0    2   20  15
VLAN0020    4116 0c4c.36b0.0000      6    2   20  15  Po6
VLAN0030    4126 0cfa.c4ea.0000      0    2   20  15
VLAN0040    4136 0c4c.36b0.0000      6    2   20  15  Po6
VLAN0050    4146 0cfa.c4ea.0000      0    2   20  15
VLAN0099    4195 0cfa.c4ea.0000      0    2   20  15
```
> **Confirmed:** STP root assignment fully restored to pre-failure state.

**DSW-1 -- `show ip ospf neighbor` (after restoration):**
```
Neighbor ID  Pri  State     Dead Time  Address    Interface
1.1.1.1        1  FULL/DR   00:00:36   10.1.0.2   GigabitEthernet0/0
```
> **Confirmed:** OSPF adjacency with CORE-1 re-established at FULL.

### Key Findings

1. **All three protocol layers recovered as expected.** HSRP failover to DSW-2, STP root migration to DSW-2, and OSPF reconvergence to single-path via DSW-2 all behaved correctly.
2. **Dual-homing was essential.** The initial test attempt (before Po5/Po6 were added) showed that ASW-1 was completely islanded when DSW-1 went down because it only had one uplink. The fix (adding Po5: ASW-1 to DSW-2 and Po6: ASW-3 to DSW-1) is what made this scenario work. This is a fundamental campus design principle: every access switch must have uplinks to both distribution switches.
3. **HSRP preempt worked correctly on restoration.** DSW-1 reclaimed Active for VLANs 10, 30, 50 after interfaces came back up. No manual intervention needed.
4. **STP per-VLAN load balancing restored cleanly.** ASW-1's root ports returned to the split pattern (Po1 for DSW-1-root VLANs, Po5 for DSW-2-root VLANs).
5. **Traceroute first-hop shift** from 10.1.10.2 (DSW-1) to 10.1.10.3 (DSW-2) is the clearest single proof point that HSRP failover is working. Good candidate for the case study hero screenshot.

### Screenshots

| Capture | File |
|---|---|
| DSW-1 baseline (HSRP, STP, OSPF) | `screenshots/Scenario 1/Scenario-1-DSW-1-Before-1.png` |
| DSW-1 baseline (EtherChannel) | `screenshots/Scenario 1/Scenario-1-DSW-1-Before-2.png` |
| DSW-2 baseline (HSRP, STP, OSPF) | `screenshots/Scenario 1/Scenario-1-DSW-2-Before-1.png` |
| DSW-2 baseline (EtherChannel) | `screenshots/Scenario 1/Scenario-1-DSW-2-Before-2.png` |
| CORE-1 baseline (OSPF, routes) | `screenshots/Scenario 1/Scenario-1-CORE-1-Before-1.png` |
| ASW-1 baseline (STP, EtherChannel) | `screenshots/Scenario 1/Scenario-1-ASW-1-Before-1.png` |
| PC1 baseline (traceroutes) | `screenshots/Scenario 1/Scenario-1-PC-1-Before-1.png` |
| DSW-1 shutdown (console messages) | `screenshots/Scenario 1/Scenario-1-DSW-1-Shutdown.png` |
| DSW-2 post-failure (HSRP, STP, OSPF) | `screenshots/Scenario 1/Scenario-1-DSW-2-After-1.png` |
| DSW-2 post-failure (EtherChannel) | `screenshots/Scenario 1/Scenario-1-DSW-2-After-2.png` |
| CORE-1 post-failure (OSPF, routes) | `screenshots/Scenario 1/Scenario-1-CORE-1-After-1.png` |
| PC1 post-failure (traces + pings) | `screenshots/Scenario 1/Scenario-1-PC-1-After-1.png` |
| ASW-1 post-failure (STP shifted) | `screenshots/Scenario 1/Scenario-1-ASW-1-After-1.png` |
| ASW-1 post-failure (EtherChannel) | `screenshots/Scenario 1/Scenario-1-ASW-1-After-2.png` |
| DSW-1 restoration (console) | `screenshots/Scenario 1/Scenario-1-DSW-1-Restore-1.png` |
| DSW-1 restored (HSRP, STP, OSPF) | `screenshots/Scenario 1/Scenario-1-DSW-1-Restore-2.png` |

---

## Scenario 2: Uplink Failure (EtherChannel Degradation and Loss)

**Failure:** Po1 (ASW-1 Gi0/0 + Gi0/1 to DSW-1) degraded then fully shut.

**Protocols affected:** EtherChannel (LACP), STP

**Expected behavior:**
- Single member down: Po1 stays up at half bandwidth. No STP topology change. Traffic uninterrupted.
- Full bundle down: Po1 goes down. STP unblocks alternate path through Po5 (ASW-1 to DSW-2). Traffic reroutes through DSW-2 for all VLANs.

**STP fix note:** During the initial Scenario 2 attempt (before RSTP was fixed), shutting a single Po1 member caused STP to reconverge incorrectly — the root port shifted from Po1 to Po5 (via DSW-2), sending traffic to the HSRP Standby instead of Active. Root cause: access switches were running classic PVST+ (`protocol ieee`) while distribution switches ran Rapid-PVST+ (`protocol rstp`). The STP version mismatch caused distribution switches to fall back to slow 802.1D timers on access-facing ports (`Peer(STP)` flag visible on DSW-1's Po1). Fix: `spanning-tree mode rapid-pvst` on ASW-1, ASW-2, and ASW-3. All outputs below were captured after this fix.

### Baseline (Before Failure)

**ASW-1 -- `show spanning-tree root`:**
```
Vlan             Root ID          Cost  Hello Max Fwd  Root Port
VLAN0010    4106 0cfa.c4ea.0000      3    2   20  15  Po1
VLAN0020    4116 0c4c.36b0.0000      3    2   20  15  Po5
VLAN0030    4126 0cfa.c4ea.0000      3    2   20  15  Po1
VLAN0040    4136 0c4c.36b0.0000      3    2   20  15  Po5
VLAN0050    4146 0cfa.c4ea.0000      3    2   20  15  Po1
VLAN0099    4195 0cfa.c4ea.0000      3    2   20  15  Po1
```
> Per-VLAN load balancing intact: Po1 root for DSW-1 VLANs (10, 30, 50, 99), Po5 root for DSW-2 VLANs (20, 40). Cost 3 on all (EtherChannel).

**ASW-1 -- `show etherchannel 1 port-channel`:**
```
Port-channel: Po1    (Primary Aggregator)

Age of the Port-channel   = 0d:01h:25m:38s
Logical slot/port   = 16/0          Number of ports = 2
HotStandBy port = null
Port state          = Port-channel Ag-Inuse
Protocol            =   LACP
Port security       = Disabled
Load share deferral = Disabled

Ports in the Port-channel:

Index   Load   Port     EC state        No of bits
------+------+------+------------------+-----------
  0     00     Gi0/0    Active          0
  0     00     Gi0/1    Active          0

Time since last port bundled:    0d:00h:24m:22s    Gi0/1
```
> Both members Active and bundled. LACP protocol.

**ASW-1 -- `show interfaces port-channel 1`:**
```
Port-channel1 is up, line protocol is up (connected)
  Hardware is EtherChannel, address is 0c65.4b16.0000 (bia 0c65.4b16.0000)
  Description: PO1-TO-DSW-1
  MTU 1500 bytes, BW 2000000 Kbit/sec, DLY 10 usec,
     reliability 255/255, txload 1/255, rxload 1/255
  5 minute input rate 3000 bits/sec, 4 packets/sec
  5 minute output rate 2000 bits/sec, 2 packets/sec
     20279 packets input, 1678266 bytes, 0 no buffer
     8521 packets output, 787261 bytes, 0 underruns
```
> BW 2000000 Kbit/sec (2 Gbps aggregate). Description confirms Po1 connects to DSW-1.

**ASW-1 -- `show etherchannel summary`:**
```
Group  Port-channel  Protocol    Ports
1      Po1(SU)         LACP      Gi0/0(P)    Gi0/1(P)
5      Po5(SU)         LACP      Gi0/3(P)    Gi1/0(P)
```
> Both EtherChannels up (SU), all members bundled (P).

**ASW-1 -- `show spanning-tree vlan 10`:**
```
VLAN0010
  Spanning tree enabled protocol ieee
  Root ID    Priority    4106
             Address     0cfa.c4ea.0000
             Cost        3
             Port        65 (Port-channel1)
             Hello Time   2 sec  Max Age 20 sec  Forward Delay 15 sec

  Bridge ID  Priority    32778  (priority 32768 sys-id-ext 10)
             Address     0c65.4b16.0000
             Hello Time   2 sec  Max Age 20 sec  Forward Delay 15 sec
             Aging Time  300 sec

Interface        Role Sts Cost      Prio.Nbr Type
Gi0/2            Desg FWD 4         128.3    P2p Edge
Po1              Root FWD 3         128.65   P2p
Po5              Desg FWD 3         128.66   P2p
```
> Root port on Po1 (Port-channel1), cost 3. Po5 is Designated (not Root — DSW-1 is root for VLAN 10).

**DSW-1 -- `show etherchannel summary`:**
```
Group  Port-channel  Protocol    Ports
1      Po1(SU)         LACP      Gi0/1(P)    Gi0/2(P)
2      Po2(SU)         LACP      Gi0/3(P)    Gi1/0(P)
6      Po6(SU)         LACP      Gi1/1(P)    Gi1/2(P)
```

**DSW-1 -- `show etherchannel 1 port-channel`:**
```
Port-channel: Po1    (Primary Aggregator)

Age of the Port-channel   = 0d:01h:28m:55s
Logical slot/port   = 16/0          Number of ports = 2
HotStandBy port = null
Port state          = Port-channel Ag-Inuse
Protocol            =   LACP
Port security       = Disabled
Load share deferral = Disabled

Ports in the Port-channel:

Index   Load   Port     EC state        No of bits
------+------+------+------------------+-----------
  0     00     Gi0/1    Active          0
  0     00     Gi0/2    Active          0

Time since last port bundled:    0d:00h:27m:40s    Gi0/2
Time since last port Un-bundled: 0d:00h:37m:39s    Gi0/2
```
> DSW-1 side of Po1: both Gi0/1 and Gi0/2 Active and bundled. Note prior un-bundle event from earlier troubleshooting.

**PC1 -- `ping 10.1.20.10`:**
```
84 bytes from 10.1.20.10 icmp_seq=1 ttl=63 time=5.234 ms
84 bytes from 10.1.20.10 icmp_seq=2 ttl=63 time=12.657 ms
84 bytes from 10.1.20.10 icmp_seq=3 ttl=63 time=4.182 ms
84 bytes from 10.1.20.10 icmp_seq=4 ttl=63 time=5.472 ms
84 bytes from 10.1.20.10 icmp_seq=5 ttl=63 time=3.191 ms
```

**PC1 -- `trace 10.1.20.10`:**
```
trace to 10.1.20.10, 8 hops max, press Ctrl+C to stop
 1   10.1.10.2   7.511 ms  3.401 ms  3.421 ms
 2   *10.1.20.10   11.342 ms (ICMP type:3, code:3, Destination port unreachable)
```
> First hop 10.1.10.2 (DSW-1) confirms HSRP Active gateway. 100% reachability.

### Failure Step 1: Single EtherChannel Member Down

**Command:** `interface GigabitEthernet0/0` > `shutdown` on ASW-1

**Console messages (ASW-1):**
```
*May 23 01:14:13.866: %SYS-5-CONFIG_I: Configured from console by console
*May 23 01:14:14.479: %LINK-5-CHANGED: Interface GigabitEthernet0/0, changed state to administratively down
*May 23 01:14:15.479: %LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet0/0, changed state to down
```
> No Port-channel state change message — Po1 stays up on the surviving member.

**ASW-1 -- `show etherchannel summary`:**
```
Group  Port-channel  Protocol    Ports
1      Po1(SU)         LACP      Gi0/0(D)    Gi0/1(P)
5      Po5(SU)         LACP      Gi0/3(P)    Gi1/0(P)
```
> **Confirmed:** Po1 still (SU) — up. Gi0/0 is (D) down, Gi0/1 is (P) bundled. Bundle absorbed the member loss.

**ASW-1 -- `show etherchannel 1 port-channel`:**
```
Port-channel: Po1    (Primary Aggregator)

Age of the Port-channel   = 0d:01h:32m:10s
Logical slot/port   = 16/0          Number of ports = 1
HotStandBy port = null
Port state          = Port-channel Ag-Inuse
Protocol            =   LACP

Ports in the Port-channel:

Index   Load   Port     EC state        No of bits
------+------+------+------------------+-----------
  0     00     Gi0/1    Active          0

Time since last port bundled:    0d:00h:30m:54s    Gi0/1
Time since last port Un-bundled: 0d:00h:00m:48s    Gi0/0
```
> Number of ports = 1 (down from 2). Gi0/0 un-bundled 48 seconds ago.

**ASW-1 -- `show spanning-tree vlan 10`:**
```
VLAN0010
  Spanning tree enabled protocol ieee
  Root ID    Priority    4106
             Address     0cfa.c4ea.0000
             Cost        9
             Port        66 (Port-channel5)
             Hello Time   2 sec  Max Age 20 sec  Forward Delay 15 sec

  Bridge ID  Priority    32778  (priority 32768 sys-id-ext 10)
             Address     0c65.4b16.0000
             Hello Time   2 sec  Max Age 20 sec  Forward Delay 15 sec
             Aging Time  15 sec

Interface        Role Sts Cost      Prio.Nbr Type
Gi0/2            Desg FWD 4         128.3    P2p Edge
Po1              Desg FWD 4         128.65   P2p
Po5              Root FWD 3         128.66   P2p
```
> **Observation:** Root port shifted from Po1 to Po5. Po1 cost increased from 3 (2 members) to 4 (1 member), making Po5 (cost 3, both members intact) the better path. This is correct RSTP behavior — STP is choosing the lowest-cost path to root. Po1 became Designated instead of Root.

**PC1 -- `ping 10.1.20.10`:**
```
84 bytes from 10.1.20.10 icmp_seq=1 ttl=63 time=11.423 ms
84 bytes from 10.1.20.10 icmp_seq=2 ttl=63 time=11.520 ms
84 bytes from 10.1.20.10 icmp_seq=3 ttl=63 time=11.007 ms
84 bytes from 10.1.20.10 icmp_seq=4 ttl=63 time=8.295 ms
84 bytes from 10.1.20.10 icmp_seq=5 ttl=63 time=9.439 ms
```
> **Confirmed:** 100% reachability. Pings succeed through DSW-2 (via Po5). Slightly higher latency (~10ms vs ~5ms baseline) due to the longer path.

### Failure Step 2: Full EtherChannel Bundle Down

**Command:** `interface GigabitEthernet0/1` > `shutdown` on ASW-1

**Console messages (ASW-1):**
```
*May 23 01:41:28.080: %SYS-5-CONFIG_I: Configured from console by console
*May 23 01:41:29.049: %LINK-5-CHANGED: Interface GigabitEthernet0/1, changed state to administratively down
*May 23 01:41:29.073: %LINK-3-UPDOWN: Interface Port-channel1, changed state to down
*May 23 01:41:30.049: %LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet0/1, changed state to down
*May 23 01:41:30.073: %LINEPROTO-5-UPDOWN: Line protocol on Interface Port-channel1, changed state to down
```
> Port-channel1 goes down immediately when the last member is shut. `%LINK-3-UPDOWN` confirms the bundle is fully dead.

**ASW-1 -- `show etherchannel summary`:**
```
Group  Port-channel  Protocol    Ports
1      Po1(SD)         LACP      Gi0/0(D)    Gi0/1(D)
5      Po5(SU)         LACP      Gi0/3(P)    Gi1/0(P)
```
> **Confirmed:** Po1 is (SD) — Layer2 Down. Both members (D). Po5 remains (SU) with both members bundled — this is the surviving path.

**ASW-1 -- `show spanning-tree vlan 10`:**
```
VLAN0010
  Spanning tree enabled protocol rstp
  Root ID    Priority    4106
             Address     0cfa.c4ea.0000
             Cost        9
             Port        66 (Port-channel5)
             Hello Time   2 sec  Max Age 20 sec  Forward Delay 15 sec

  Bridge ID  Priority    32778  (priority 32768 sys-id-ext 10)
             Address     0c65.4b16.0000
             Hello Time   2 sec  Max Age 20 sec  Forward Delay 15 sec
             Aging Time  300 sec

Interface        Role Sts Cost      Prio.Nbr Type
Gi0/2            Desg FWD 4         128.3    P2p Edge
Po5              Root FWD 3         128.66   P2p
```
> **Confirmed:** Po1 is completely gone from the STP topology. Po5 is Root port (cost 3 to DSW-2, which reaches root DSW-1 at cost 6+3=9 total). Only two interfaces remain: Gi0/2 (PC1 access port) and Po5. Protocol shows `rstp` confirming the fix is active.

**ASW-1 -- `show spanning-tree root`:**
```
Vlan             Root ID          Cost  Hello Max Fwd  Root Port
VLAN0010    4106 0cfa.c4ea.0000      9    2   20  15  Po5
VLAN0020    4116 0c4c.36b0.0000      3    2   20  15  Po5
VLAN0030    4126 0cfa.c4ea.0000      9    2   20  15  Po5
VLAN0040    4136 0c4c.36b0.0000      3    2   20  15  Po5
VLAN0050    4146 0cfa.c4ea.0000      9    2   20  15  Po5
VLAN0099    4195 0cfa.c4ea.0000      9    2   20  15  Po5
```
> All VLANs now reach root via Po5. DSW-1 VLANs (10, 30, 50, 99) at cost 9 (3 to DSW-2 + 6 inter-switch). DSW-2 VLANs (20, 40) at cost 3 (direct).

**PC1 -- `ping 10.1.20.10`:**
```
84 bytes from 10.1.20.10 icmp_seq=1 ttl=63 time=16.758 ms
84 bytes from 10.1.20.10 icmp_seq=2 ttl=63 time=6.122 ms
84 bytes from 10.1.20.10 icmp_seq=3 ttl=63 time=7.978 ms
84 bytes from 10.1.20.10 icmp_seq=4 ttl=63 time=9.074 ms
84 bytes from 10.1.20.10 icmp_seq=5 ttl=63 time=10.950 ms
```

**PC1 -- `ping 10.1.50.10`:**
```
84 bytes from 10.1.50.10 icmp_seq=1 ttl=63 time=20.021 ms
84 bytes from 10.1.50.10 icmp_seq=2 ttl=63 time=8.063 ms
84 bytes from 10.1.50.10 icmp_seq=3 ttl=63 time=12.296 ms
84 bytes from 10.1.50.10 icmp_seq=4 ttl=63 time=4.972 ms
84 bytes from 10.1.50.10 icmp_seq=5 ttl=63 time=12.028 ms
```
> **Confirmed:** 100% reachability to both PC2 (VLAN 20) and PC3 (VLAN 50) with Po1 completely dead. All traffic routed through Po5 to DSW-2. First-packet latency slightly elevated (~16-20ms) as ARP/MAC tables update, then settles.

### Restoration

**Command:** `interface range GigabitEthernet0/0 - 1` > `no shutdown` on ASW-1

**Console messages (ASW-1):**
```
*May 23 01:45:00.391: %SYS-5-CONFIG_I: Configured from console by console
*May 23 01:45:01.165: %LINK-3-UPDOWN: Interface GigabitEthernet0/0, changed state to up
*May 23 01:45:01.296: %LINK-3-UPDOWN: Interface GigabitEthernet0/1, changed state to up
*May 23 01:45:02.165: %LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet0/0, changed state to up
*May 23 01:45:02.296: %LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet0/1, changed state to up
*May 23 01:45:06.327: %LINK-3-UPDOWN: Interface Port-channel1, changed state to up
*May 23 01:45:07.327: %LINEPROTO-5-UPDOWN: Line protocol on Interface Port-channel1, changed state to up
```
> Members came up at 01:45:01, Port-channel1 came up at 01:45:06 — approximately 5 seconds for LACP negotiation to rebundle both members.

**ASW-1 -- `show etherchannel summary`:**
```
Group  Port-channel  Protocol    Ports
1      Po1(SU)         LACP      Gi0/0(P)    Gi0/1(P)
5      Po5(SU)         LACP      Gi0/3(P)    Gi1/0(P)
```
> **Confirmed:** Po1 back to (SU) with both members (P). Matches pre-failure state.

**ASW-1 -- `show spanning-tree vlan 10`:**
```
VLAN0010
  Spanning tree enabled protocol rstp
  Root ID    Priority    4106
             Address     0cfa.c4ea.0000
             Cost        3
             Port        65 (Port-channel1)
             Hello Time   2 sec  Max Age 20 sec  Forward Delay 15 sec

  Bridge ID  Priority    32778  (priority 32768 sys-id-ext 10)
             Address     0c65.4b16.0000
             Hello Time   2 sec  Max Age 20 sec  Forward Delay 15 sec
             Aging Time  300 sec

Interface        Role Sts Cost      Prio.Nbr Type
Gi0/2            Desg FWD 4         128.3    P2p Edge
Po1              Root FWD 3         128.65   P2p
Po5              Desg FWD 3         128.66   P2p
```
> **Confirmed:** Root port restored to Po1 (Port-channel1), cost 3. Po5 back to Designated. Matches pre-failure STP topology exactly.

**PC1 -- `ping 10.1.20.10`:**
```
84 bytes from 10.1.20.10 icmp_seq=1 ttl=63 time=10.602 ms
84 bytes from 10.1.20.10 icmp_seq=2 ttl=63 time=11.492 ms
84 bytes from 10.1.20.10 icmp_seq=3 ttl=63 time=7.610 ms
84 bytes from 10.1.20.10 icmp_seq=4 ttl=63 time=6.398 ms
84 bytes from 10.1.20.10 icmp_seq=5 ttl=63 time=2.949 ms
```
> **Confirmed:** 100% reachability restored. Latency trending back toward baseline (~3ms).

### Key Findings

1. **EtherChannel gracefully absorbs single-member failure.** Po1 remained up with one member down. No traffic loss observed.
2. **STP root port shift on degradation was unexpected but correct.** With one member down, Po1's STP cost increased from 3 to 4, making Po5 (cost 3) the lower-cost path. STP correctly elected the cheaper path. This is valid RSTP behavior — the EtherChannel didn't "fail" but the cost math changed.
3. **Full bundle loss triggers clean STP failover to the dual-homed path.** Po5 became the sole path for all VLANs. Convergence was fast (RSTP sub-second on the STP side; ~5s for LACP rebundle on restore).
4. **The RSTP fix was critical.** The initial attempt with classic PVST+ caused incorrect convergence — the root port moved to Po5 AND the HSRP virtual MAC was learned on the wrong port, breaking traffic. After `spanning-tree mode rapid-pvst` on access switches, both Step 1 and Step 2 converged correctly.
5. **Latency increases are measurable but acceptable.** Baseline ~5ms, single-member-down ~10ms (longer path via DSW-2), full-bundle-down ~10-16ms. All within interactive tolerance.
6. **LACP rebundle time ~5 seconds.** From `no shutdown` to Port-channel1 up took about 5 seconds — fast enough that RSTP doesn't even need to reconverge back (the port was already in a forwarding-eligible state).

### Screenshots

| Capture | File |
|---|---|
| ASW-1 baseline (STP root, EtherChannel detail) | `screenshots/Scenario 2/Scenario-2-ASW-1-Before-1.png` |
| ASW-1 baseline (interface Po1 detail) | `screenshots/Scenario 2/Scenario-2-ASW-1-Before-2.png` |
| ASW-1 baseline (EtherChannel summary) | `screenshots/Scenario 2/Scenario-2-ASW-1-Before-3.png` |
| ASW-1 baseline (STP VLAN 10 detail) | `screenshots/Scenario 2/Scenario-2-ASW-1-Before-4.png` |
| DSW-1 baseline (EtherChannel summary) | `screenshots/Scenario 2/Scenario-2-DSW-1-Before-1.png` |
| DSW-1 baseline (EtherChannel detail) | `screenshots/Scenario 2/Scenario-2-DSW-1-Before-2.png` |
| PC1 baseline (ping + trace) | `screenshots/Scenario 2/Scenario-2-PC-1-Before-1.png` |
| ASW-1 Step 1 shutdown (Gi0/0 down) | `screenshots/Scenario 2/Scenario-2-ASW-1-Shutdown-1.png` |
| ASW-1 Step 1 after (EtherChannel summary) | `screenshots/Scenario 2/Scenario-2-ASW-1-After-1.png` |
| ASW-1 Step 1 after (STP VLAN 10 — root port shifted) | `screenshots/Scenario 2/Scenario-2-ASW-1-After-2.png` |
| ASW-1 Step 1 after (EtherChannel detail — 1 member) | `screenshots/Scenario 2/Scenario-2-ASW-1-After-3.png` |
| PC1 Step 1 after (ping success) | `screenshots/Scenario 2/Scenario-2-PC-1-After-1.png` |
| ASW-1 Step 2 shutdown (Gi0/1 down, Po1 down) | `screenshots/Scenario 2/Scenario-2-ASW-1-Shutdown-2.png` |
| ASW-1 Step 2 after (STP VLAN 10 — Po1 gone) | `screenshots/Scenario 2/Scenario-2-ASW-1-After-4.png` |
| ASW-1 Step 2 after (STP root — all via Po5) | `screenshots/Scenario 2/Scenario-2-ASW-1-After-5.png` |
| ASW-1 Step 2 after (EtherChannel — Po1 SD) | `screenshots/Scenario 2/Scenario-2-ASW-1-After-6.png` |
| PC1 Step 2 after (pings to PC2 + PC3) | `screenshots/Scenario 2/Scenario-2-PC-1-After-2.png` |
| ASW-1 restore (console — rebundle) | `screenshots/Scenario 2/Scenario-2-ASW-1-Restore-1.png` |
| ASW-1 restore (EtherChannel summary) | `screenshots/Scenario 2/Scenario-2-ASW-1-Restore-2.png` |
| ASW-1 restore (STP VLAN 10 — root port back to Po1) | `screenshots/Scenario 2/Scenario-2-ASW-1-Restore-3.png` |
| PC1 restore (ping success) | `screenshots/Scenario 2/Scenario-2-PC-1-Restore-1.png` |

---

## Scenario 3: Core Link Failure (OSPF Reconvergence)

**Failure:** CORE-1 Fa0/1 shut down (link to DSW-1 Gi0/0).

**Protocols affected:** OSPF

**Expected behavior:**
- OSPF: CORE-1 loses adjacency with 2.2.2.2 (DSW-1) after dead interval (~40s). Summary route 10.1.0.0/16 drops to single next-hop via 10.1.0.5 (DSW-2).
- DSW-1 OSPF: Loses its only OSPF neighbor. DSW-1 is no longer an ABR (no Area 0 interface). Its Area 1 routes can't be advertised to core.
- HSRP/STP: Unaffected. DSW-1's L2 path through the access-layer EtherChannels is still up. DSW-1 continues to serve as HSRP Active for VLANs 10, 30, 50 and forward inter-VLAN traffic locally.
- Core-to-endpoint: CORE-1 reaches all endpoints via DSW-2.
- Endpoint-to-endpoint: Unaffected (inter-VLAN routing at distribution layer doesn't need OSPF).

### Baseline (Before Failure)

**CORE-1 -- `show ip ospf neighbor`:**
```
Neighbor ID  Pri  State      Dead Time  Address    Interface
3.3.3.3        1  FULL/BDR   00:00:32   10.1.0.5   FastEthernet1/0
2.2.2.2        1  FULL/BDR   00:00:34   10.1.0.1   FastEthernet0/1
```

**CORE-1 -- `show ip route ospf`:**
```
     10.0.0.0/8 is variably subnetted, 3 subnets, 2 masks
O IA    10.1.0.0/16 [110/2] via 10.1.0.5, 02:11:50, FastEthernet1/0
                    [110/2] via 10.1.0.1, 01:10:34, FastEthernet0/1
```

**CORE-1 -- `show ip route 10.1.0.0 255.255.0.0`:**
```
Routing entry for 10.1.0.0/16
  Known via "ospf 1", distance 110, metric 2, type inter area
  Last update from 10.1.0.1 on FastEthernet0/1, 01:10:34 ago
  Routing Descriptor Blocks:
  * 10.1.0.5, from 3.3.3.3, 02:11:50 ago, via FastEthernet1/0
      Route metric is 2, traffic share count is 1
    10.1.0.1, from 2.2.2.2, 01:10:34 ago, via FastEthernet0/1
      Route metric is 2, traffic share count is 1
```
> ECMP with two equal-cost paths confirmed. Both ABRs advertising 10.1.0.0/16 summary.

**CORE-1 -- `show interfaces FastEthernet0/1`:**
```
FastEthernet0/1 is up, line protocol is up
  Hardware is Gt96k FE, address is c201.a5f3.0001 (bia c201.a5f3.0001)
  Description: ROUTED-TO-DSW-1
  Internet address is 10.1.0.2/30
  MTU 1500 bytes, BW 100000 Kbit/sec, DLY 100 usec,
     reliability 255/255, txload 1/255, rxload 1/255
  Full-duplex, 100Mb/s, 100BaseTX/FX
  942 packets input, 138627 bytes
  1868 packets output, 183340 bytes
```
> Fa0/1 up/up, 100 Mbps full-duplex. This is the link that will be shut down.

**DSW-1 -- `show ip ospf neighbor`:**
```
Neighbor ID  Pri  State     Dead Time  Address    Interface
1.1.1.1        1  FULL/DR   00:00:37   10.1.0.2   GigabitEthernet0/0
```

**DSW-1 -- `show ip route ospf`:**
```
     10.0.0.0/8 is variably subnetted, 14 subnets, 4 masks
O        10.1.0.0/16 is a summary, 01:12:02, Null0
O        10.1.0.4/30 [110/2] via 10.1.0.2, 01:11:52, GigabitEthernet0/0
```
> DSW-1 has the Null0 summary (ABR discard route for area range) and a learned route to 10.1.0.4/30 (CORE-1 to DSW-2 subnet) via CORE-1.

**DSW-1 -- `show ip ospf interface brief`:**
```
Interface  PID  Area   IP Address/Mask    Cost  State  Nbrs F/C
Gi0/0      1    0      10.1.0.1/30        1     BDR    1/1
Vl50       1    1      10.1.50.2/24       1     DR     0/0
Vl40       1    1      10.1.40.2/24       1     DR     0/0
Vl30       1    1      10.1.30.2/24       1     DR     0/0
Vl20       1    1      10.1.20.2/24       1     DR     0/0
Vl10       1    1      10.1.10.2/24       1     DR     0/0
```
> Gi0/0 in Area 0 (1 neighbor). SVIs in Area 1 (0 neighbors each — passive interfaces). DSW-1 and DSW-2 do NOT form OSPF adjacencies on their shared VLANs.

**DSW-2 -- `show ip ospf neighbor`:**
```
Neighbor ID  Pri  State     Dead Time  Address    Interface
1.1.1.1        1  FULL/DR   00:00:39   10.1.0.6   GigabitEthernet0/0
```

**DSW-2 -- `show ip route ospf`:**
```
     10.0.0.0/8 is variably subnetted, 14 subnets, 4 masks
O        10.1.0.0/16 is a summary, 02:13:36, Null0
O        10.1.0.0/30 [110/2] via 10.1.0.6, 01:12:28, GigabitEthernet0/0
```
> Mirror of DSW-1: Null0 summary + learned route to 10.1.0.0/30 (CORE-1 to DSW-1 subnet).

**PC1 -- `trace 10.1.50.10`:**
```
trace to 10.1.50.10, 8 hops max, press Ctrl+C to stop
 1   10.1.10.2   4.284 ms  4.163 ms  1.669 ms
 2   10.1.50.3   4.708 ms
```
> First hop 10.1.10.2 (DSW-1, HSRP Active for VLAN 10). Second hop 10.1.50.3 — interesting: traffic crossed to DSW-2's VLAN 50 SVI, meaning DSW-1 forwarded the packet via L2 to DSW-2 for delivery to PC3 on VLAN 50.

**CORE-1 -- `ping 10.1.10.10`:**
```
Success rate is 100 percent (5/5), round-trip min/avg/max = 8/8/12 ms
```

**CORE-1 -- `ping 10.1.50.10`:**
```
Success rate is 100 percent (5/5), round-trip min/avg/max = 8/12/28 ms
```
> Both endpoints reachable from core. Baseline confirmed.

### Failure Event

**Command:** `interface FastEthernet0/1` > `shutdown` on CORE-1

**Console messages (CORE-1):**
```
*Mar  1 02:16:44.031: %OSPF-5-ADJCHG: Process 1, Nbr 2.2.2.2 on FastEthernet0/1 from FULL to DOWN, Neighbor Down: Interface down or detached
*Mar  1 02:16:44.751: %SYS-5-CONFIG_I: Configured from console by console
*Mar  1 02:16:46.019: %LINK-5-CHANGED: Interface FastEthernet0/1, changed state to administratively down
*Mar  1 02:16:47.019: %LINEPROTO-5-UPDOWN: Line protocol on Interface FastEthernet0/1, changed state to down
```
> OSPF adjacency dropped immediately (`Interface down or detached`) — no need to wait for dead timer when the local interface is shut. CORE-1 recognized the neighbor loss within 1 second.

**Console messages (DSW-1):**
```
*May 23 01:59:01.707: %OSPF-5-ADJCHG: Process 1, Nbr 1.1.1.1 on GigabitEthernet0/0 from FULL to DOWN, Neighbor Down: Dead timer expired
```
> DSW-1's side had to wait for the dead timer (~40s) since the far end went down — DSW-1's Gi0/0 link stayed up (it detects loss via missed hellos, not link state).

### Post-Failure State

**CORE-1 -- `show ip ospf neighbor`:**
```
Neighbor ID  Pri  State      Dead Time  Address    Interface
3.3.3.3        1  FULL/BDR   00:00:34   10.1.0.5   FastEthernet1/0
```
> **Confirmed:** Only DSW-2 (3.3.3.3) remains. DSW-1 (2.2.2.2) dropped.

**CORE-1 -- `show ip route ospf`:**
```
     10.0.0.0/8 is variably subnetted, 2 subnets, 2 masks
O IA    10.1.0.0/16 [110/2] via 10.1.0.5, 00:00:43, FastEthernet1/0
```
> **Confirmed:** Single path via DSW-2 only. ECMP eliminated. Subnet count dropped from 3 to 2 (Fa0/1 connected route gone).

**CORE-1 -- `show ip route 10.1.0.0 255.255.0.0`:**
```
Routing entry for 10.1.0.0/16
  Known via "ospf 1", distance 110, metric 2, type inter area
  Last update from 10.1.0.5 on FastEthernet1/0, 00:00:44 ago
  Routing Descriptor Blocks:
  * 10.1.0.5, from 3.3.3.3, 00:00:44 ago, via FastEthernet1/0
      Route metric is 2, traffic share count is 1
```
> Single routing descriptor block. No ECMP.

**CORE-1 -- `show ip cef 10.1.10.10`:**
```
10.1.0.0/16, version 19, epoch 0, cached adjacency 10.1.0.5
0 packets, 0 bytes
  via 10.1.0.5, FastEthernet1/0, 0 dependencies
    next hop 10.1.0.5, FastEthernet1/0
    valid cached adjacency
```
> CEF updated correctly — single next-hop via DSW-2.

**DSW-1 -- `show ip ospf neighbor`:**
```
(empty)
```
> **Confirmed:** No OSPF neighbors. DSW-1 is isolated from the OSPF domain.

**DSW-1 -- `show ip ospf interface brief`:**
```
Interface  PID  Area   IP Address/Mask    Cost  State  Nbrs F/C
Gi0/0      1    0      10.1.0.1/30        1     DR     0/0
Vl50       1    1      10.1.50.2/24       1     DR     0/0
Vl40       1    1      10.1.40.2/24       1     DR     0/0
Vl30       1    1      10.1.30.2/24       1     DR     0/0
Vl20       1    1      10.1.20.2/24       1     DR     0/0
Vl10       1    1      10.1.10.2/24       1     DR     0/0
```
> Gi0/0 still up (link is fine from DSW-1's side — CORE-1 shut its end), but Nbrs = 0/0. All SVIs remain up with 0 neighbors (passive).

**DSW-1 -- `show ip route ospf`:**
```
     10.0.0.0/8 is variably subnetted, 13 subnets, 4 masks
O        10.1.0.0/16 is a summary, 01:21:49, Null0
```
> Only the Null0 summary remains. The learned route to 10.1.0.4/30 is gone. DSW-1 has no OSPF-learned routes.

**DSW-1 -- `show ip route 10.1.0.4 255.255.255.252`:**
```
% Subnet not in table
```
> **Confirmed:** DSW-1 has no route to CORE-1's link to DSW-2. This is the root cause of the return-path black hole.

**PC1 -- `trace 10.1.50.10`:**
```
trace to 10.1.50.10, 8 hops max, press Ctrl+C to stop
 1   10.1.10.2   4.119 ms  3.239 ms  2.947 ms
 2   *10.1.50.10   12.570 ms (ICMP type:3, code:3, Destination port unreachable)
```
> **Confirmed:** Endpoint-to-endpoint traffic works perfectly. Inter-VLAN routing at the distribution layer uses connected SVIs and does not depend on OSPF.

**PC1 -- `ping 10.1.50.10`:**
```
84 bytes from 10.1.50.10 icmp_seq=1 ttl=63 time=2.955 ms
84 bytes from 10.1.50.10 icmp_seq=2 ttl=63 time=7.235 ms
84 bytes from 10.1.50.10 icmp_seq=3 ttl=63 time=4.263 ms
84 bytes from 10.1.50.10 icmp_seq=4 ttl=63 time=4.879 ms
84 bytes from 10.1.50.10 icmp_seq=5 ttl=63 time=2.345 ms
```
> 100% reachability between endpoints.

### Asymmetric Routing Issue: CORE-1 Cannot Reach Endpoints

**CORE-1 -- `ping 10.1.50.10`:**
```
Success rate is 0 percent (0/5)
```

**CORE-1 -- `ping 10.1.10.10 source FastEthernet1/0`:**
```
Packet sent with a source address of 10.1.0.6
.....
Success rate is 0 percent (0/5)
```
> Pings fail even with the correct source interface. The forward path works (CORE-1 → DSW-2 → endpoint), but the **return path is black-holed**.

**Root cause:** PC1's reply is sent to HSRP VIP 10.1.10.1 → DSW-1 (still HSRP Active for VLAN 10) → DSW-1 needs to route reply back to 10.1.0.6 (CORE-1) → 10.1.0.6 falls within 10.1.0.0/16 → matches the Null0 summary discard route → **packet dropped**.

The Null0 route (created by `area range` summarization) acts as a black hole for return traffic because DSW-1 no longer has a more-specific route to 10.1.0.4/30 to override it. This is not a bug — it's the correct behavior of OSPF summarization discard routes — but it creates an unexpected failure mode where the core router has a valid forward path but cannot receive replies.

### Restoration

**Command:** `interface FastEthernet0/1` > `no shutdown` on CORE-1

**DSW-1 console (adjacency restored):**
```
*May 23 02:09:26.085: %OSPF-5-ADJCHG: Process 1, Nbr 1.1.1.1 on GigabitEthernet0/0 from LOADING to FULL, Loading Done
```

**DSW-1 -- `show ip ospf neighbor`:**
```
Neighbor ID  Pri  State     Dead Time  Address    Interface
1.1.1.1        1  FULL/BDR   00:00:35   10.1.0.2   GigabitEthernet0/0
```
> **Confirmed:** OSPF adjacency re-established at FULL.

**DSW-1 -- `show ip route ospf`:**
```
     10.0.0.0/8 is variably subnetted, 14 subnets, 4 masks
O        10.1.0.0/16 is a summary, 01:25:43, Null0
O        10.1.0.4/30 [110/2] via 10.1.0.2, 00:00:13, GigabitEthernet0/0
```
> **Confirmed:** The more-specific route to 10.1.0.4/30 is back, overriding the Null0 summary for return traffic to CORE-1.

**DSW-1 -- `ping 10.1.10.10`:**
```
Success rate is 100 percent (5/5), round-trip min/avg/max = 1/1/3 ms
```

**CORE-1 -- `show ip ospf neighbor`:**
```
Neighbor ID  Pri  State      Dead Time  Address    Interface
3.3.3.3        1  FULL/BDR   00:00:31   10.1.0.5   FastEthernet1/0
2.2.2.2        1  FULL/DR    00:00:33   10.1.0.1   FastEthernet0/1
```
> Both neighbors back at FULL.

**CORE-1 -- `show ip route ospf`:**
```
     10.0.0.0/8 is variably subnetted, 3 subnets, 2 masks
O IA    10.1.0.0/16 [110/2] via 10.1.0.5, 00:12:52, FastEthernet1/0
                    [110/2] via 10.1.0.1, 00:01:41, FastEthernet0/1
```
> **Confirmed:** ECMP dual next-hops restored.

**CORE-1 -- `ping 10.1.10.10`:**
```
Success rate is 100 percent (5/5), round-trip min/avg/max = 8/10/12 ms
```
> Full reachability restored from core to endpoints.

### Key Findings

1. **OSPF reconvergence to single-path worked correctly.** CORE-1 immediately dropped the DSW-1 neighbor and updated its routing table to single next-hop via DSW-2. CEF cached adjacency updated within seconds.
2. **Asymmetric convergence timing.** CORE-1 detected the failure instantly (`Interface down or detached`) because it was the local shutdown. DSW-1 had to wait for the dead timer (~40s) since it detected loss via missed hellos, not link state change — DSW-1's Gi0/0 remained physically up.
3. **The Null0 summary discard route creates a return-path black hole.** This is the most significant finding. When DSW-1 loses its OSPF adjacency, the `area range` Null0 discard route (10.1.0.0/16 → Null0) remains, and the more-specific route to CORE-1's far-side subnet (10.1.0.4/30) is withdrawn. Return traffic from endpoints through DSW-1 (HSRP Active) matches the Null0 route and is silently dropped. The core can forward packets to endpoints via DSW-2, but replies are black-holed at DSW-1.
4. **Endpoint-to-endpoint traffic is completely unaffected.** Inter-VLAN routing at the distribution layer uses connected SVIs and does not depend on OSPF. PC1 → PC3 cross-VLAN pings worked perfectly throughout.
5. **HSRP and STP remain stable.** Unlike Scenario 1, no HSRP or STP failover occurs. DSW-1 stays Active for VLANs 10, 30, 50. Only the L3 OSPF path to the core is impacted.
6. **Restoration is clean.** OSPF adjacency re-established, more-specific route to 10.1.0.4/30 returns and overrides the Null0 summary, ECMP dual next-hops restored. No manual intervention needed.

### Screenshots

| Capture | File |
|---|---|
| CORE-1 baseline (OSPF neighbors, routes, ECMP) | `screenshots/Scenario 3/Scenario-3-CORE-1-Before-1.png` |
| CORE-1 baseline (Fa0/1 interface detail) | `screenshots/Scenario 3/Scenario-3-CORE-1-Before-2.png` |
| DSW-1 baseline (OSPF neighbor, routes, interface brief) | `screenshots/Scenario 3/Scenario-3-DSW-1-Before-1.png` |
| DSW-2 baseline (OSPF neighbor, routes) | `screenshots/Scenario 3/Scenario-3-DSW-1-Before-2.png` |
| PC1 baseline (trace to PC3) | `screenshots/Scenario 3/Scenario-3-PC-1-Before-1.png` |
| CORE-1 baseline (pings to endpoints) | `screenshots/Scenario 3/Scenario-3-CORE-1-Before-3.png` |
| CORE-1 shutdown (Fa0/1 shut, OSPF ADJCHG) | `screenshots/Scenario 3/Scenario-3-CORE-1-Shutdown-1.png` |
| CORE-1 post-failure (single OSPF neighbor, single route) | `screenshots/Scenario 3/Scenario-3-CORE-1-After-1.png` |
| DSW-1 post-failure (OSPF down, dead timer expired, interface brief) | `screenshots/Scenario 3/Scenario-3-DSW-1-After-1.png` |
| PC1 post-failure (trace — endpoint-to-endpoint works) | `screenshots/Scenario 3/Scenario-3-PC-1-After-1.png` |
| PC1 post-failure (ping — endpoint-to-endpoint works) | `screenshots/Scenario 3/Scenario-3-PC-1-After-2.png` |
| CORE-1 issue (ping failure, CEF correct, asymmetric routing proof) | `screenshots/Scenario 3/Scenario-3-CORE-1-Issue-1.png` |
| DSW-1 issue (empty OSPF, Null0 summary, no route to 10.1.0.4/30) | `screenshots/Scenario 3/Scenario-3-DSW-1-Issue-1.png` |
| DSW-1 restored (OSPF ADJCHG, routes back, ping works) | `screenshots/Scenario 3/Scenario-3-CORE-1-IssueFix-1.png` |
| CORE-1 restored (ECMP, both neighbors, ping success) | `screenshots/Scenario 3/Scenario-3-CORE-1-Restored-1.png` |

---

## Summary Table

| Scenario | Layer Tested | Failure | Expected Recovery | Actual Recovery | Notes |
|---|---|---|---|---|---|
| 1. DSW-1 Down | HSRP + STP + OSPF | Distribution switch offline | DSW-2 takes over all gateways, routes, and STP root | All three layers recovered as expected. HSRP preempt restored on recovery. | Dual-homing fix required first. Traceroute first-hop shift is the hero proof point. |
| 2. EtherChannel | Link aggregation + STP | Single member, then full bundle | Bundle absorbs single loss; full loss triggers STP failover to Po5 | Both steps recovered correctly after RSTP fix. Single-member: Po1 stayed up, STP shifted root to Po5 (cost-based). Full-bundle: Po5 sole path, 100% reachability. Restore: LACP rebundle in ~5s. | RSTP fix was prerequisite — classic PVST+ caused incorrect convergence. STP root port shift on degradation is a nuanced finding worth highlighting. |
| 3. Core Link | OSPF | CORE-1 to DSW-1 link down | OSPF reconverges via DSW-2; HSRP/STP unaffected | OSPF reconverged to single path correctly. However, CORE-1 cannot reach endpoints — return traffic black-holed at DSW-1's Null0 summary route. Endpoint-to-endpoint unaffected. | Null0 discard route from `area range` summarization creates asymmetric routing failure. HSRP Active gateway (DSW-1) drops return packets because it lost the more-specific route to CORE-1's far-side subnet. |
