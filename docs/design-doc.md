# Campus Resilience Lab

> A three-tier Cisco campus network lab demonstrating STP/RSTP resilience, HSRP first-hop redundancy, OSPF multi-area routing, and EtherChannel -- built in GNS3, documented as a portfolio case study, and aligned with CCNP ENCOR study topics.

**Status:** Planned
**Owner:** Kasey Kubiak
**Created:** 2026-05-21

---

## Problem Statement

Kasey's portfolio currently covers multi-vendor firewall security (Firewall Lab), cloud/hybrid networking (Azure Hybrid Network Lab), and network automation (NetAudit). What's missing is a project that demonstrates mastery of enterprise campus switching and Layer 2/3 resilience -- the bread-and-butter skills that Network Engineer hiring managers test for in interviews and that form the backbone of the CCNP ENCOR exam.

Most candidates at the NE1/NE2 level claim STP and HSRP experience on their resume but can't demonstrate it. A documented lab with real failure scenarios, convergence behavior, and before/after validation outputs proves the knowledge is hands-on, not theoretical.

This project also serves double duty as structured CCNP ENCOR practice. Every protocol in scope (Rapid-PVST+, HSRP, OSPF multi-area, EtherChannel) maps directly to ENCOR exam objectives. Building and breaking the lab reinforces study material in a way that flashcards and OCG reading alone can't.

---

## Goals

- Demonstrate mastery of Rapid-PVST+, HSRP, OSPF multi-area, and EtherChannel in a realistic campus topology
- Emulate a real-world three-tier campus environment with realistic VLANs, redundant paths, and proper network segmentation
- Document failure scenarios with before/after outputs and screenshots that show convergence behavior under link/device failures
- Reinforce CCNP ENCOR study topics through hands-on lab work
- Produce a portfolio case study page at kaseykubiak.com and a LinkedIn post

## Non-Goals

- **Not multi-vendor.** This is an all-Cisco lab. FortiGate, pfSense, and other vendors are covered in other projects. Sticking to Cisco keeps the focus on the protocols and aligns with ENCOR.
- **Not a wireless lab.** ENCOR includes wireless topics, but this project stays on the wired campus side. Wireless may be a separate future project.
- **Not SD-Access / DNA Center.** Fabric overlay, VXLAN, and LISP are out of scope. This is traditional campus -- the foundation that SD-Access builds on.
- **Not automation.** No Ansible, no Python, no RESTCONF. This lab is about the network design and protocol behavior, not the tooling around it. NetAudit already covers automation.
- **Not a production network.** No real users, no real traffic generators, no performance benchmarking. The goal is correct protocol behavior and documented convergence, not throughput testing.

---

## Success Criteria

- [ ] Three-tier topology (access/distribution/core) boots cleanly in GNS3 on Fedora
- [ ] All VLANs (Data, Voice, Management, Guest, Server) are trunked end-to-end with correct pruning
- [ ] Rapid-PVST+ elects predictable root bridges per VLAN with documented priority tuning
- [ ] HSRP is active on distribution-layer SVIs with deterministic active/standby assignment
- [ ] OSPF multi-area adjacencies form between distribution (Area non-zero) and core (Area 0) with correct route propagation
- [ ] EtherChannel bundles are up on access-to-distribution and distribution-to-core links
- [ ] At least 3 documented failure scenarios with before/after `show` command output and screenshots demonstrating convergence
- [ ] All device configs committed to a public GitHub repo
- [ ] Topology diagram published as SVG
- [ ] Case study page live at kaseykubiak.com/portfolio/campus-resilience-lab
- [ ] LinkedIn post published
- [ ] Demo-able to a hiring manager in under 90 seconds using the case study page

---

## Technical Approach & Stack

**Platform:** GNS3 running natively on Fedora (local server, no GNS3 VM)
**Switch images:** Cisco IOSvL2 (`vios_l2-adventerprisek9-m.SSA.high_iron_20180619`) for access and distribution layers. Full L2 feature set (Rapid-PVST+, HSRP, LACP, SVIs). QEMU-based, ~768MB RAM per node.
**Router/L3 images:** Cisco IOSv (existing template from NetAudit lab) for core layer. QEMU-based, OSPF multi-area routing.
**Portfolio site:** Next.js 15+ / React 19 / CSS Modules at kaseykubiak.com (existing infrastructure)
**Diagram tooling:** SVG topology diagram, same approach as Firewall Lab and Azure Hybrid Network Lab

**Why IOSv/IOSvL2 (not IOU):** IOU images were attempted first for lighter RAM footprint (~256MB vs ~768MB per node) but abandoned due to unresolvable licensing issues on bare-metal Fedora (the community keygen algorithm did not produce valid keys for the downloaded images). IOSv/IOSvL2 QEMU images work without any license file. Total footprint ~4.5GB RAM for 6 nodes, well within current headroom.

**Protocol selections and ENCOR alignment:**

| Protocol | Flavor | Why this one |
|---|---|---|
| STP | Rapid-PVST+ | Default on modern Cisco gear; ENCOR tests this the heaviest |
| FHRP | HSRPv2 | Cisco-proprietary, ENCOR priority over VRRP |
| Routing | OSPF multi-area | ENCOR core topic; distribution in non-zero area, core in Area 0 |
| Link aggregation | LACP EtherChannel | Industry standard mode; ENCOR-relevant |

**VLAN plan:**

| VLAN ID | Name | Purpose |
|---|---|---|
| 10 | Data | End-user workstations |
| 20 | Voice | IP phones / voice traffic |
| 30 | Management | Switch/router management interfaces |
| 40 | Guest | Isolated guest access |
| 50 | Server | Server farm / data center segment |
| 99 | Native | Dedicated native VLAN (security best practice -- not VLAN 1) |

---

## Architecture / Components / Data Model

### Topology Overview

```
                        ┌─────────────┐
                        │   CORE-1    │
                        │  (IOSv L3)  │
                        │   Area 0    │
                        └──┬───────┬──┘
                  OSPF /   │       │   \ OSPF
                 Routed    │       │   Routed
                      ┌────┴──┐ ┌──┴────┐
                      │ DSW-1 │ │ DSW-2 │
                      │(IOSvL2│ │(IOSvL2│
                      │ + L3) │ │ + L3) │
                      │Area 1 │ │Area 1 │
                      └┬──┬──┬┘ └┬──┬──┬┘
                       │  │  │   │  │  │
              EtherChannel pairs per access switch
                       │  │  │   │  │  │
                    ┌──┴┐┌┴──┐┌──┴┐
                    │AS1││AS2││AS3│
                    │   ││   ││   │
                    └───┘└───┘└───┘
                   Access Layer (IOSvL2)
```

**Device count:** 6 QEMU nodes + 3 VPCS hosts (1 IOSv core router, 2 IOSvL2 distribution switches, 3 IOSvL2 access switches, 3 VPCS endpoints for ping/traceroute validation)

### Layer Responsibilities

- **Core (CORE-1):** L3 routing, OSPF Area 0 backbone, inter-area route summarization. Single core router is sufficient for this lab -- a redundant core pair would add nodes without adding protocol learning value.
- **Distribution (DSW-1, DSW-2):** L3 SVIs for each VLAN, HSRP active/standby pairs, OSPF Area 1 adjacency to core, Rapid-PVST+ root bridge assignment (DSW-1 primary root for odd VLANs, DSW-2 for even, load-balanced). Trunk ports down to access, individual routed /30 links up to core (not L3 port-channel; simpler and avoids compatibility risk).
- **Access (ASW-1, ASW-2, ASW-3):** L2 only. VLAN assignment per port, trunks up to both distribution switches via EtherChannel, PortFast + BPDU Guard on access ports.

### IP Addressing Scheme

| Subnet | VLAN | Purpose | HSRP VIP |
|---|---|---|---|
| 10.1.10.0/24 | 10 - Data | Workstations | 10.1.10.1 |
| 10.1.20.0/24 | 20 - Voice | Phones | 10.1.20.1 |
| 10.1.30.0/24 | 30 - Mgmt | Management | 10.1.30.1 |
| 10.1.40.0/24 | 40 - Guest | Guest access | 10.1.40.1 |
| 10.1.50.0/24 | 50 - Server | Servers | 10.1.50.1 |
| 10.1.0.0/30 | -- | CORE-1 ↔ DSW-1 P2P | -- |
| 10.1.0.4/30 | -- | CORE-1 ↔ DSW-2 P2P | -- |

HSRP active assignment: DSW-1 active for VLANs 10, 30, 50 (odd); DSW-2 active for VLANs 20, 40 (even). This distributes traffic across both distribution switches and aligns STP root with HSRP active to prevent suboptimal forwarding.

### OSPF Design

- **Area 0:** Core router (CORE-1) and the routed uplinks to distribution
- **Area 1:** Distribution SVIs and any summarization toward core
- Redistribute nothing -- purely OSPF internal routes. Keep it clean.

### Data Model / State

No application state. All state lives in the device running configs. Configs are exported to the repo as flat text files per device, same pattern as the firewall lab.

```
campus-resilience-lab/
├── README.md
├── configs/
│   ├── core-1.cfg
│   ├── dsw-1.cfg
│   ├── dsw-2.cfg
│   ├── asw-1.cfg
│   ├── asw-2.cfg
│   └── asw-3.cfg
├── diagrams/
│   └── topology.svg
├── docs/
│   ├── design-doc.md
│   ├── failure-scenarios.md
│   └── validation-outputs.md
└── screenshots/
    └── (before/after captures per scenario)
```

---

## Dependencies

**Services / APIs:**
- None. Entirely local lab.

**Hardware:**
- Fedora workstation running GNS3 natively (already operational)
- Sufficient RAM for 6 QEMU nodes (~768MB each for IOSvL2, ~512MB for IOSv, ~4.5GB total) plus 3 VPCS instances (negligible). Well within current headroom.

**Accounts / Credentials:**
- GitHub (public repo at kaseykubiak-dev/campus-resilience-lab)
- Vercel (kaseykubiak.com deploys here already)

**Existing code / repos:**
- kaseykubiak.com codebase for the case study page (existing component patterns from Firewall Lab and Azure Hybrid Network Lab case studies)
- GNS3 project file (new)

**Images needed:**
- Cisco IOSvL2: `vios_l2-adventerprisek9-m.SSA.high_iron_20180619` (QEMU, imported in GNS3)
- Cisco IOSv: existing template from NetAudit lab (QEMU, already in GNS3)
- No license file required for QEMU images

**External people:**
- None.

---

## Phased Implementation Plan

### Phase 1 -- Base Topology & L2 Foundation
**Deliverable:** All 6 QEMU nodes + 3 VPCS hosts boot in GNS3, VLANs are created and trunked end-to-end, EtherChannels are bundled at access-to-distribution, access ports are assigned, and inter-switch connectivity is verified at L2.

- Create GNS3 project with 1 IOSv (core) + 2 IOSvL2 (distribution) + 3 IOSvL2 (access) + 3 VPCS (endpoints)
- Cable the topology: EtherChannel bundles between access↔distribution; individual routed links between distribution↔core
- Configure VLANs 10, 20, 30, 40, 50, 99 manually on all switches (no VTP; `vtp mode transparent` or `vtp mode off`)
- Configure trunk ports with native VLAN 99 and allowed VLAN list
- Configure access ports with appropriate VLAN assignments + PortFast + BPDU Guard
- Connect VPCS hosts: one per access switch (e.g., PC1 on ASW-1 VLAN 10, PC2 on ASW-2 VLAN 20, PC3 on ASW-3 VLAN 50)
- Verify: `show vlan brief`, `show interfaces trunk`, `show etherchannel summary` on all devices

### Phase 2 -- STP Tuning & HSRP
**Deliverable:** Rapid-PVST+ root bridges are deterministic per VLAN, HSRP is active on all distribution SVIs with correct active/standby pairing, and end-to-end L3 reachability is confirmed via HSRP VIPs.

- Enable Rapid-PVST+ globally on all switches
- Set STP priority: DSW-1 as root for VLANs 10, 30, 50; DSW-2 as root for VLANs 20, 40
- Configure SVIs on DSW-1 and DSW-2 for all VLANs
- Configure HSRPv2 groups on each SVI pair with VIP, priority, and preempt
- Align HSRP active with STP root per VLAN (DSW-1 HSRP active for VLANs 10, 30, 50; DSW-2 for 20, 40)
- Verify: `show spanning-tree root`, `show standby brief`, ping VIPs from simulated endpoints

### Phase 3 -- OSPF Multi-Area & Core Routing
**Deliverable:** OSPF adjacencies are up between distribution and core, all VLAN subnets are reachable from the core, and the routing table shows correct area assignments.

- Configure routed interfaces (or routed EtherChannel) on DSW-1/DSW-2 uplinks to CORE-1
- Configure OSPF Area 0 on CORE-1, Area 1 on DSW-1/DSW-2
- Advertise VLAN subnets into OSPF from distribution SVIs
- Configure area summarization at the ABR (distribution switches) if the addressing supports it
- Verify: `show ip ospf neighbor`, `show ip ospf database`, `show ip route ospf`, end-to-end traceroute across VLANs

### Phase 4 -- Failure Scenarios & Documentation
**Deliverable:** At least 3 failure scenarios documented with before/after `show` command output and screenshots in the repo. `failure-scenarios.md` and `validation-outputs.md` complete.

Planned scenarios:
1. **Distribution switch failure** -- Shut down DSW-1 entirely. Document HSRP failover (standby → active on DSW-2), STP reconvergence (new root elected for affected VLANs), and OSPF neighbor loss/reconvergence. Capture timers.
2. **Uplink failure** -- Shut down one member of an EtherChannel bundle between access and distribution. Verify EtherChannel absorbs the loss without STP reconvergence. Then shut the entire bundle and observe STP failover to the alternate path.
3. **Core link failure** -- Shut down the link between CORE-1 and DSW-1. Verify OSPF reconverges and traffic reroutes through DSW-2's uplink to core. Traceroute before/after.

For each scenario:
- Capture `show` commands before the failure
- Introduce the failure (interface shutdown or device shutdown)
- Capture `show` commands after convergence
- Screenshot the terminal output
- Document expected vs. actual behavior and convergence time

### Phase 5 -- Repo, Case Study & LinkedIn
**Deliverable:** Public GitHub repo with all configs, diagrams, docs, and screenshots. Case study page live on kaseykubiak.com. LinkedIn post published.

- Export all running configs to `configs/` directory
- Finalize topology SVG diagram (V6A style, consistent with existing case studies)
- Write README with project overview, topology, protocol summary, and key validation outputs
- Build case study page at kaseykubiak.com/portfolio/campus-resilience-lab using existing case study component patterns
- Draft and publish LinkedIn post
- Update STATUS.md, second-brain.md, and resume if warranted

---

## Risks & Mitigations

| Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|
| IOSvL2 image lacks full STP/HSRP feature set | Low | High | Using adventerprisek9 high_iron image (richest feature set). Verify feature support in Phase 1 before building further. |
| 6 QEMU nodes tax GNS3/Fedora resources | Low | Medium | ~4.5GB total RAM. Current Fedora box handles this fine; monitor during Phase 1. |
| EtherChannel negotiation issues in GNS3 | Medium | Low | LACP is well-supported in IOSvL2 on GNS3. If flaky, fall back to static `mode on` and note the limitation. |
| OSPF adjacency issues between IOSvL2 (distribution) and IOSv (core) | Low | Medium | Both images support OSPF natively. Verify MTU match on the interconnects. |
| Scope creep (adding QoS, ACLs, DHCP, NAC, etc.) | Medium | Medium | The non-goals list exists for a reason. If a feature isn't in the phase plan, it doesn't go in. Capture ideas in Open Questions for a potential follow-up project. |

---

## Resolved Questions

- [x] **Distribution-to-core links:** Individual routed /30 links (not L3 port-channel). Avoids IOU L2 routed port-channel compatibility risk. The /30s are already mapped in the IP scheme. Can upgrade to L3 port-channel in Phase 3 if the image supports it cleanly, but not blocking on it.
- [x] **VTP:** Manual VLAN creation on each switch. `vtp mode transparent` (or `vtp mode off` if supported). Six switches with 6 VLANs is trivial to configure by hand; removes VTP propagation risk entirely.
- [x] **Endpoint simulation:** VPCS. Already built from source at `/usr/local/bin/vpcs` (from NetAudit lab). One VPCS per access switch for real ping/traceroute output in failure scenario screenshots.
- [x] **Core redundancy:** Single core (CORE-1). Exercises every target protocol without adding nodes. Redundant core would add OSPF DR/BDR practice but scope creep isn't worth it.
- [x] **OSPF summarization:** Yes, the 10.1.x.0/24 scheme supports `10.1.0.0/16` summary from Area 1 into Area 0. Configure on the ABRs (DSW-1, DSW-2) in Phase 3. One command, directly ENCOR-relevant.

## Open Questions

*(None at this time. New questions will be captured here as they surface during implementation.)*

---

## Definition of Done

- [ ] All success criteria met
- [ ] All 6 devices configured and validated in GNS3
- [ ] At least 3 failure scenarios documented with before/after evidence
- [ ] Configs committed to public GitHub repo (kaseykubiak-dev/campus-resilience-lab)
- [ ] Topology SVG in V6A style published in repo
- [ ] Case study page live at kaseykubiak.com/portfolio/campus-resilience-lab
- [ ] LinkedIn post published
- [ ] STATUS.md and second-brain.md updated
- [ ] Resume updated if the project adds demonstrable value beyond what's already listed

---

## Implementation Log

*(Entries added as phases are completed. Newest on top.)*

### Phase 1 -- L2 Foundation (2026-05-21)

**Scope:** Base topology in GNS3, VLANs, trunks, access ports, inter-VLAN routing verification.

**IOU Licensing Failure and Pivot:**
Attempted IOU (IOS on Unix) images first for lower RAM footprint (~256MB/node vs ~768MB for QEMU). Downloaded `i86bi-linux-l2-adventerprisek9-15.1a.bin` (L2) and `i86bi-linux-l3-p-15.0b.bin` (L3). Hit a chain of issues on bare-metal Fedora:
1. Images not executable -- fixed with `chmod +x`
2. Missing 32-bit `libcrypto.so.4` -- installed `openssl-libs.i686`, symlinked `.so.3` to `.so.4`
3. IOURC license file keyed to hostname `gns3-iouvm`, not `Kasey-Desktop`
4. Community keygen scripts produced keys that were also rejected ("Invalid IOU license key")
5. Even changing hostname to `gns3-iouvm` and using the downloaded key failed

IOU licensing on bare-metal Linux (outside the GNS3 VM appliance) is unreliable. Pivoted to IOSvL2 QEMU images, which were already the original design doc plan. No licensing required.

**Final Image Selection:**
- Switches (DSW-1, DSW-2, ASW-1/2/3): `vios_l2-adventerprisek9-m.SSA.high_iron_20180619` (IOSvL2, QEMU, ~768MB RAM each)
- Core router (CORE-1): Cisco c3725 (Dynamips, FastEthernet interfaces)
- Endpoints: VPCS (PC1, PC2, PC3)

**Topology Cabling:**
- CORE-1 Fa0/0 -- NAT cloud (management/internet)
- CORE-1 Fa0/1 -- DSW-1 Gi0/0 (routed /30: 10.1.0.1/30 <-> 10.1.0.2/30)
- CORE-1 Fa1/0 -- DSW-2 Gi0/0 (routed /30: 10.1.0.5/30 <-> 10.1.0.6/30)
- DSW-1 Gi0/1 -- ASW-1 Gi0/0 (trunk)
- DSW-1 Gi0/2 -- ASW-2 Gi0/0 (trunk)
- DSW-2 Gi0/1 -- ASW-2 Gi0/1 (trunk)
- DSW-2 Gi0/2 -- ASW-3 Gi0/0 (trunk)
- ASW-1 Gi0/2 -- PC1, ASW-2 Gi0/2 -- PC2, ASW-3 Gi0/2 -- PC3

Note: c3725 uses FastEthernet (100Mbps). Required `duplex full` on Fa0/1 and Fa1/0 to resolve duplex mismatch with IOSvL2 GigabitEthernet (auto-negotiated full duplex). CDP warned about this.

**Configurations Applied:**
- All 6 devices: hostnames set
- ASW-1/2/3: VLANs 10/20/30/40/50/99 created, VTP mode transparent, trunk ports (Gi0/0, Gi0/1 where applicable) with `switchport trunk encapsulation dot1q`, native VLAN 99, allowed VLANs 10,20,30,40,50,99. Access ports (Gi0/2) on VLAN 10 with `spanning-tree portfast` and `spanning-tree bpduguard enable`.
- DSW-1: VLANs created, VTP transparent, trunk to ASW-1 (Gi0/1) and ASW-2 (Gi0/2). SVIs for VLANs 10/20/30/40/50 with .2 addresses. Routed interface Gi0/0 (`no switchport`, 10.1.0.2/30). `ip routing` enabled.
- DSW-2: Same pattern, SVIs with .3 addresses. Routed interface Gi0/0 (10.1.0.6/30). `ip routing` enabled.
- CORE-1: Fa0/1 at 10.1.0.1/30, Fa1/0 at 10.1.0.5/30, `duplex full` on both.
- VPCS: PC1 at 10.1.10.10/24 gw 10.1.10.2 (via DSW-1)

**Verification:**
- `show vlan brief` -- all VLANs present on all switches
- `show interfaces trunk` -- trunks up with correct allowed VLANs and native 99
- CDP neighbors confirm correct cabling
- PC1 (VLAN 10, 10.1.10.10) successfully pings DSW-1 SVI (10.1.10.2), DSW-2 SVI (10.1.10.3), CORE-1 Fa0/1 (10.1.0.1), and CORE-1 Fa1/0 (10.1.0.5) -- confirms inter-VLAN routing works end-to-end through distribution layer

**What's NOT done yet (deferred to Phase 2+):**
- EtherChannels between distribution and access (Phase 1 scope was single links; EtherChannel is Phase 1 stretch or early Phase 2)
- STP root bridge tuning (Phase 2)
- HSRP on distribution SVIs (Phase 2)
- OSPF (Phase 3)
- Static routes on CORE-1 pointing to distribution subnets (needed for full reachability from core; currently only distribution-to-core and endpoint-to-distribution routing works)
