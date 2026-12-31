# ISP Network Simulation

A simulated Internet Service Provider network built in GNS3. It has a five-router MPLS backbone, BGP to two upstream providers and an internet exchange, Layer 2 and Layer 3 VPNs for business customers, and PPPoE broadband for home users.

I designed and built this on my own during my network internship at Nepal Telecom in October and November 2026. The design is based on the general architecture of ISPs in Nepal. It is a lab simulation and contains no real Nepal Telecom configuration or data.

**Skills:** OSPF, BGP, route reflectors, MPLS LDP, L3VPN, L2VPN, PPPoE, RADIUS, NAT, FortiGate, SSH hardening

## Topology

![ISP network in GNS3](images/topology.png)

*ISP network in GNS3*

| Part | Devices | Role |
|---|---|---|
| Backbone ring | CORE-KTM, CORE-BHR, CORE-PKR, CORE-BTL, CORE-NPG | OSPF and MPLS core |
| Border | BORDER-R1, BORDER-R2 | eBGP to the upstream providers and the exchange |
| Business edge | PE-KTM, PE-PKR | L3VPN and L2VPN services |
| Broadband | BNG-PKR | PPPoE, RADIUS client and NAT |
| Firewalls | FGT-EDGE-A, FGT-EDGE-B, FGT-DMZ | Network edge and server zone |
| Servers | SRV-WIN | DNS, RADIUS (NPS) and web |

The full plan is in [docs/addressing.md](docs/addressing.md).

## How it works

- **OSPF** runs in one area and carries the loopbacks and backbone links.
- **iBGP** uses CORE-KTM and CORE-PKR as route reflectors, so the other routers don't need a full mesh. CORE-BHR, CORE-BTL and CORE-NPG run no BGP and forward by MPLS label.
- **eBGP** connects AS 65000 to two upstream providers and the exchange. The `ISP-OUT` prefix list announces only the ISP's own prefix, 203.0.113.0/24, so the ISP never carries traffic between its providers.
- **Edge firewalls** are FortiGates in virtual wire mode. They inspect traffic without changing the routing design. The edge policies are open in this lab.
- **Business customers** get an L3VPN (VRF `CUST-A`) and a point-to-point L2VPN between Kathmandu and Pokhara.
- **Home users** connect with PPPoE, are checked by RADIUS, and share one public address through NAT.
- **Management** uses SSH version 2, with an access list that refuses connections from outside.

## Results

All 18 planned tests passed. The main ones:

| Area | Test | Result |
|---|---|---|
| OSPF | Ping every ISP router loopback from BNG-PKR | All replied |
| BGP | Sessions with both upstreams and the exchange | Established |
| BGP | Prefixes advertised to the exchange | Only 203.0.113.0/24 |
| MPLS | LDP sessions and labels | Operational |
| L3VPN | Kathmandu customer LAN to Pokhara customer LAN | 5/5 pings |
| L2VPN | Pseudowire between the two sites | Up, 5/5 pings |
| Server zone | BNG-PKR to the server through FGT-DMZ | 300/300 pings |
| Broadband | RADIUS login, PPPoE session and NAT | Working |
| Internet | Home user to 8.8.8.8 | 5/5 pings |
| Management | SSH from inside and from an upstream router | Allowed inside, refused outside |

### BGP

![BORDER-R1: BGP sessions with the reflectors, upstream A and the exchange](images/border-r1-bgp-summary.png)

*BORDER-R1: BGP sessions with the reflectors, upstream A and the exchange*

![BORDER-R1: only the ISP prefix is advertised to the exchange](images/npix-advertised-routes.png)

*BORDER-R1: only the ISP prefix is advertised to the exchange*

### MPLS and VPN services

![CORE-KTM: MPLS interfaces and LDP neighbours](images/core-ktm-mpls-ldp.png)

*CORE-KTM: MPLS interfaces and LDP neighbours*

![PE-KTM: customer routes in VRF CUST-A](images/pe-ktm-vrf-routes.png)

*PE-KTM: customer routes in VRF CUST-A*

![PE-PKR: L2VPN pseudowire is up](images/l2vpn-pseudowire.png)

*PE-PKR: L2VPN pseudowire is up*

### Broadband

![HOME-PC1: PPPoE session with an address from the subscriber pool](images/home-pc1-pppoe.png)

*HOME-PC1: PPPoE session with an address from the subscriber pool*

![BNG-PKR: a home user translated to the public address](images/bng-nat.png)

*BNG-PKR: a home user translated to the public address*

![HOME-PC1: ping to 8.8.8.8](images/home-internet-ping.png)

*HOME-PC1: ping to 8.8.8.8*

### Management security

![SSH from an upstream router is refused](images/ssh-external-refused.png)

*SSH from an upstream router is refused*

The other screenshots are in [`images/`](images).

## Notes

- Home PCs are Cisco routers acting as PPPoE clients, because the standard GNS3 PC doesn't support PPPoE login in this setup.
- Router, firewall and Windows images are licensed software and are not included.
- PAP is used for PPPoE login because the lab's RADIUS policy supports it. A real network should use a stronger method.

## Files

- [Project report (PDF)](docs/isp-project-report.pdf)
- [`gns3/isp-project.gns3`](gns3/isp-project.gns3): the GNS3 topology file. It holds the devices and links only. Device configurations are not included.

## Author

Abhi Khadka, [github.com/abhikhadka111-oss](https://github.com/abhikhadka111-oss)
