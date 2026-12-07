# Campus Switching Network Design

An educational Cisco Packet Tracer project for a secure, high-availability enterprise campus network. The accompanying design document describes a hierarchical three-tier topology, VLAN segmentation, redundant gateways, and Layer 2 security controls.

## At a glance

| Item | Details |
|---|---|
| Simulation | [`30-9-2026.pkt`](./30-9-2026.pkt) |
| Technical documentation | [Campus Network Documentation (PDF)](./Campus_Network_Documentation.pdf) |
| Design presentation | [Secure Enterprise Network Blueprint (PPTX)](./Secure_Enterprise_Network_Blueprint.pptx) |
| Addressing scope described in the report | `192.168.0.0/16`, divided into `/24` VLAN subnets |

## Architecture described in the report

The report describes a Cisco hierarchical design with two multilayer core switches, six distribution switches, and nine access switches. The core provides inter-VLAN routing, DHCP, and HSRP gateway redundancy. Distribution switches use transparent VTP mode; access switches connect end devices and apply edge security controls.

## VLAN and addressing plan

The table below summarizes the plan in the supplied technical document. HSRP addresses are virtual gateway addresses.

| VLAN | Purpose | Subnet | HSRP gateway | Active core in report |
|---:|---|---|---|---|
| 10 | Management | `192.168.10.0/24` | `192.168.10.1` | Core-SW1 |
| 20 | Administration | `192.168.20.0/24` | `192.168.20.1` | Core-SW1 |
| 30 | Faculty | `192.168.30.0/24` | `192.168.30.1` | Core-SW1 |
| 40 | Students | `192.168.40.0/24` | `192.168.40.1` | Core-SW2 |
| 50 | Laboratories | `192.168.50.0/24` | `192.168.50.1` | Core-SW2 |
| 70 | Voice | `192.168.70.0/24` | `192.168.70.1` | Core-SW1 |
| 80 | Campus Wi-Fi | `192.168.80.0/24` | `192.168.80.1` | Core-SW2 |
| 90 | Guest network | `192.168.90.0/24` | `192.168.90.1` | Core-SW2 |
| 99 | Native VLAN for trunks | — | — | — |
| 100 | Isolated pool for unused ports | — | — | — |

## Availability and access-layer controls

The report describes these design controls:

- HSRP across the core switches, with the active gateway assigned per VLAN.
- LACP EtherChannel between the core switches using GigabitEthernet 0/1–0/2.
- Port security with sticky MAC learning, PortFast, and BPDU Guard on edge ports.
- DHCP snooping on user VLANs, with uplinks treated as trusted interfaces.
- Unused access ports placed in VLAN 100 and administratively shut down.

The PDF includes the detailed physical port mapping and configuration notes.

## Open and review the project

1. Download or clone the repository.
2. Open `30-9-2026.pkt` in Cisco Packet Tracer.
3. Use the PDF to review the addressing plan, port map, security controls, and verification checklist.
4. Use the presentation for the project overview.

## Verification

The technical document lists checks for EtherChannel, trunks, HSRP, DHCP bindings, DHCP snooping, and port security, along with expected results. The repository contains the simulation and reference documents but no captured CLI output, so rerun the checks in Packet Tracer when independently validating the saved topology.

No license file is currently included. Add a license if you want to state explicit reuse terms.