# NTC Internship Projects

Four network designs that I built and tested during my internship at Nepal Telecom, from August to November 2026. They start with a small bank network and end with a full ISP backbone.

All of these are lab simulations. None of them contains real Nepal Telecom configuration or data.

![ISP network topology](3-isp-network/images/topology.png)

## Projects

| Project | Tool | What it shows |
|---|---|---|
| [Bank network](1-bank-network) | Packet Tracer | VLANs, VLSM, OSPF, access lists and a site-to-site IPsec VPN. Two-person team project. |
| [Hospital network](2-hospital-network) | Packet Tracer | Cisco ASA firewall, DMZ, NAT, and a guest network fault that I found and fixed |
| [ISP network](3-isp-network) | GNS3 | MPLS backbone, BGP with route reflectors, L2VPN and L3VPN, PPPoE broadband, FortiGate firewalls |
| [Enterprise network](4-enterprise-network) | Packet Tracer | Headquarters and two branches, HSRP gateway redundancy, OSPF and DMZ web servers |

**Short on time?** Read the [ISP network](3-isp-network), which is the largest project, and the [hospital guest network fault](2-hospital-network#fault-found-and-fixed-guests-could-reach-an-internal-server).

## Skills used

- **Routing and switching:** OSPF, BGP, MPLS, static routing, VLANs, inter-VLAN routing, HSRP
- **Security:** Cisco ASA, FortiGate, access lists, DMZ design, IPsec VPN, SSH
- **Services:** DHCP, DNS, NAT/PAT, PPPoE, RADIUS

## About the files

- Each project folder has its own README with the topology, addressing, test results and screenshots.
- Text configurations have passwords and keys replaced with placeholders.
- Cisco, Fortinet and Windows images are licensed software and are not included.

## Author

Abhi Khadka, BSc (Hons) Computer Networking and IT Security student, Kathmandu

[GitHub](https://github.com/abhikhadka111-oss) | [LinkedIn](https://www.linkedin.com/in/abhi-khadka-0ab473339/) | [Portfolio](https://abhikhadka111-oss.github.io/Portfolio-Abhi-Khadka)
