# Enterprise Network Simulation

A simulated company network with a headquarters and two branch offices, built in Cisco Packet Tracer. Headquarters uses core, distribution and access layers, with HSRP so users keep their gateway if one distribution switch fails.

This was my final internship project, which I built on my own during my network internship at Nepal Telecom in November 2026. It is a lab simulation, not a real company's network.

**Skills:** hierarchical design, VLSM, VLANs, HSRP, OSPF, static routing and redistribution, Cisco ASA, IPsec VPN, DMZ, DHCP, DNS

## Topology

![Headquarters (green), Branch A (yellow) and Branch B (blue)](images/topology.png)

*Headquarters (green), Branch A (yellow) and Branch B (blue)*

| Site | Design |
|---|---|
| Headquarters | Two core routers, two Layer 3 distribution switches, access switches, two ASA firewalls, two DMZ segments, internal servers and Wi-Fi |
| Branch A and Branch B | Edge router, ASA firewall, core router, distribution switch, access switch and local servers |

## Headquarters VLANs and HSRP

| VLAN | Subnet | Virtual gateway | HQ-DIST1 | HQ-DIST2 |
|---|---|---|---|---|
| 10 | 10.10.0.128/27 | 10.10.0.129 | 10.10.0.130 | 10.10.0.131 |
| 20 | 10.10.0.0/26 | 10.10.0.1 | 10.10.0.2 | 10.10.0.3 |
| 30 | 10.10.0.160/27 | 10.10.0.161 | 10.10.0.162 | 10.10.0.163 |
| 40 | 10.10.0.64/26 | 10.10.0.65 | 10.10.0.66 | 10.10.0.67 |
| 50 | 10.10.0.192/27 | 10.10.0.193 | 10.10.0.194 | 10.10.0.195 |
| 70 | 10.10.1.0/28 | 10.10.1.1 | 10.10.1.2 | 10.10.1.3 |
| 99 | 10.10.1.16/28 | 10.10.1.17 | 10.10.1.18 | 10.10.1.19 |

HQ-DIST1 is active for all seven groups (priority 110). HQ-DIST2 is standby (priority 100). Preemption is on.

## Branch VLANs

| VLAN | Branch A | Branch B |
|---|---|---|
| 10 | 10.20.10.0/28 | 10.30.10.0/28 |
| 20 | 10.20.20.0/27 | 10.30.20.0/27 |
| 50 (servers) | 10.20.50.0/28 | 10.30.50.0/28 |

## How it works

- **OSPF area 0** runs between the headquarters core and distribution devices.
- **Static routes** are used at the branches. Headquarters redistributes its static routes to the branches into OSPF.
- **DMZ:** each headquarters firewall has its own DMZ segment with a web server (10.10.0.224/28 and 10.10.0.240/28).
- **VPN:** IPsec is configured on the ASA firewalls to join headquarters with the branches. See the known limitation below.
- **Branch services:** each branch has its own DHCP and DNS server, and the distribution switch relays DHCP requests to it.

## Test results

| Test | Result |
|---|---|
| OSPF neighbours on HQ-CORE1 | Three neighbours, all FULL |
| HSRP on both distribution switches | One active and one standby in all seven groups |
| Headquarters PC pings its gateway | 4/4 replies |
| Branch A PC pings all three branch gateways | 4/4 replies each |
| Branch B PC pings all three branch gateways | 4/4 replies each |
| Headquarters PC opens the DMZ web server | Page loads |
| Email inside Branch A | Received, after a login fault was fixed |

![HQ-CORE1: OSPF neighbours](images/ospf-neighbours.png)

*HQ-CORE1: OSPF neighbours*

![Headquarters PC with an address from DHCP](images/dhcp-client.png)

*Headquarters PC with an address from DHCP*

![Headquarters PC opening the DMZ web server](images/dmz-web-page.png)

*Headquarters PC opening the DMZ web server*

![Branch A: DHCP pools](images/branch-a-dhcp-pools.png)

*Branch A: DHCP pools*

![Branch A: test email received](images/branch-a-email.png)

*Branch A: test email received*

## Known limitation

In a later test, two pings to the branch PCs (10.20.10.4 and 10.30.10.2) timed out. Traffic between sites still needs troubleshooting, so I list only the tests that passed above. A failover test of HSRP is also still to do.

## Files

- [`configs/`](configs): the running configuration of all 26 network devices, with credentials replaced by placeholders
- [Project report (PDF)](docs/enterprise-project-report.pdf)

## Author

Abhi Khadka, [github.com/abhikhadka111-oss](https://github.com/abhikhadka111-oss)
