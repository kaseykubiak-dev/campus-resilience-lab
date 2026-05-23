# Campus Resilience Lab

A three-tier Cisco campus network lab demonstrating STP/RSTP resilience, HSRP first-hop redundancy, OSPF multi-area routing, and EtherChannel. Built in GNS3, documented as a portfolio case study, and aligned with CCNP ENCOR study topics.

## Topology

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

**6 QEMU nodes** (1 core, 2 distribution, 3 access) + **3 VPCS hosts** (endpoint simulation)

## Protocols

| Protocol | Flavor | ENCOR Alignment |
|---|---|---|
| STP | Rapid-PVST+ | Default on modern Cisco; heaviest ENCOR weight |
| FHRP | HSRPv2 | Cisco-proprietary; ENCOR priority over VRRP |
| Routing | OSPF multi-area | Core topic; Area 0 backbone + Area 1 distribution |
| Link aggregation | LACP EtherChannel | Industry standard; ENCOR-relevant |

## VLAN Plan

| VLAN | Name | Subnet | HSRP VIP |
|---|---|---|---|
| 10 | Data | 10.1.10.0/24 | 10.1.10.1 |
| 20 | Voice | 10.1.20.0/24 | 10.1.20.1 |
| 30 | Management | 10.1.30.0/24 | 10.1.30.1 |
| 40 | Guest | 10.1.40.0/24 | 10.1.40.1 |
| 50 | Server | 10.1.50.0/24 | 10.1.50.1 |
| 99 | Native | -- | -- |

HSRP active assignment: DSW-1 active for VLANs 10, 30, 50; DSW-2 active for VLANs 20, 40. STP root aligned with HSRP active per VLAN to prevent suboptimal forwarding.

## Failure Scenarios

Three documented failure scenarios with before/after `show` command output:

1. **Distribution switch failure** -- HSRP failover, STP reconvergence, OSPF neighbor loss
2. **Uplink failure** -- EtherChannel member loss (absorbed), then full bundle loss (STP failover)
3. **Core link failure** -- OSPF reconvergence, traffic reroute through alternate distribution uplink

See [`docs/failure-scenarios.md`](docs/failure-scenarios.md) for full documentation with outputs and screenshots.

## Repository Structure

```
campus-resilience-lab/
├── README.md
├── configs/          # Running configs per device
│   ├── core-1.cfg
│   ├── dsw-1.cfg
│   ├── dsw-2.cfg
│   ├── asw-1.cfg
│   ├── asw-2.cfg
│   └── asw-3.cfg
├── diagrams/         # Topology SVG
│   └── topology.svg
├── docs/
│   ├── design-doc.md
│   ├── failure-scenarios.md
│   └── validation-outputs.md
└── screenshots/      # Before/after terminal captures
```

## GNS3 Images

| Node | Image | Type |
|---|---|---|
| CORE-1 | Cisco IOSv | QEMU (L3 router) |
| DSW-1, DSW-2 | `vios_l2-adventerprisek9-m.SSA.high_iron_20180619` | QEMU (L2 switch) |
| ASW-1, ASW-2, ASW-3 | `vios_l2-adventerprisek9-m.SSA.high_iron_20180619` | QEMU (L2 switch) |
| PC1, PC2, PC3 | VPCS | Built-in |

No license file required for QEMU images.

## Case Study

Live at [kaseykubiak.com/portfolio/campus-resilience-lab](https://kaseykubiak.com/portfolio/campus-resilience-lab) (pending Phase 5).

## Author

**Kasey Kubiak** -- [kaseykubiak.com](https://kaseykubiak.com) | [LinkedIn](https://www.linkedin.com/in/kasey-kubiak/) | [GitHub](https://github.com/kaseykubiak-dev)
