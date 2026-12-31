# Bank Network Simulation

A simulated bank network with a head office and two branches, built in Cisco Packet Tracer. Departments are separated by VLANs, sites are joined with OSPF, access lists protect the finance and server networks, and an IPsec VPN protects traffic between the head office and Branch 1.

This was a two-person team project during my network internship at Nepal Telecom in September 2026. It is a lab simulation, not a real bank's network and not a Nepal Telecom network.

> The original September file was lost, so I rebuilt the network in December 2026. The configurations and screenshots here come from the rebuild.

**Skills:** VLANs, 802.1Q trunks, inter-VLAN routing, VLSM, OSPF, extended ACLs, IPsec VPN, SSH

## Topology

![Layout drawing with ports and addresses](images/topology.png)

*Layout drawing with ports and addresses*

| Role | Device | Model |
|---|---|---|
| Head office router | HQ_R1 | 2911 |
| Head office Layer 3 core switch | HQ_CORE | 3560-24PS |
| Head office access switch | HQ_SW | 2960-24TT |
| Branch routers | BR1_R1, BR2_R2 | 2911 |
| Branch switches | BR1SW, BR2SW2 | 2960-24TT |

## Addressing plan (VLSM)

| Site | VLAN | Network | Gateway | Usable hosts |
|---|---|---|---|---|
| Head office | 10 Customer Service | 192.168.10.0/26 | 192.168.10.1 | 62 |
| Head office | 20 Finance | 192.168.10.64/27 | 192.168.10.65 | 30 |
| Head office | 30 IT | 192.168.10.96/28 | 192.168.10.97 | 14 |
| Head office | 40 Servers | 192.168.10.112/28 | 192.168.10.113 | 14 |
| Branch 1 | 10 Customer Service | 192.168.20.0/27 | 192.168.20.1 | 30 |
| Branch 1 | 20 Finance | 192.168.20.32/28 | 192.168.20.33 | 14 |
| Branch 1 | 30 IT | 192.168.20.48/29 | 192.168.20.49 | 6 |
| Branch 2 | 10 Customer Service | 192.168.30.0/27 | 192.168.30.1 | 30 |
| Branch 2 | 20 Finance | 192.168.30.32/28 | 192.168.30.33 | 14 |
| Branch 2 | 30 IT | 192.168.30.48/29 | 192.168.30.49 | 6 |

Router links use 10.0.0.0/30 (HQ to Branch 1), 10.0.0.4/30 (HQ to Branch 2) and 10.0.0.8/30 (HQ_R1 to HQ_CORE).

## How it works

- **Routing between VLANs:** the Layer 3 switch does it at the head office. Each branch uses router-on-a-stick.
- **Routing between sites:** single-area OSPF (area 0).
- **Access control:** the `CS-IN` list lets Customer Service reach the server for web and DNS only, and blocks it from every finance network.
- **VPN:** an IPsec tunnel between HQ_R1 and BR1_R1 protects traffic between 192.168.10.0/24 and 192.168.20.0/24.
- **Management:** SSH version 2 only. Telnet is not allowed.

## Test results

| Test | Result |
|---|---|
| OSPF neighbours of HQ_R1 | Three neighbours, all FULL |
| OSPF routes on HQ_R1 | Every VLAN network at all three sites learned |
| Customer Service PC pings Finance at the head office | Blocked, as designed |
| Branch 1 Finance pings head office Finance through the VPN | Four replies out of four, once the tunnel was up |
| IPsec counters on HQ_R1 after the pings | 6 packets encrypted, 7 decrypted, tunnel ACTIVE |
| Ping to the Branch 2 Customer Service PC | Four replies out of four |

![HQ_R1: OSPF routes and neighbours](images/ospf-routes-and-neighbours.png)

*HQ_R1: OSPF routes and neighbours*

![HQ_CORE: VLAN gateways and the CS-IN access list](images/gateways-and-acl.png)

*HQ_CORE: VLAN gateways and the CS-IN access list*

![Customer Service PC: ping to Finance is blocked](images/finance-ping-blocked.png)

*Customer Service PC: ping to Finance is blocked*

![HQ_R1: packets encrypted and decrypted by the VPN](images/vpn-ipsec-sa.png)

*HQ_R1: packets encrypted and decrypted by the VPN*

More screenshots are in [`images/`](images): VLANs, trunk, crypto map, VPN pings, Branch 2 ping and SSH.

## Configurations

The [`configs/`](configs) folder has one file per device. Passwords and the VPN key are replaced with placeholders such as `<ENABLE_SECRET>`. The VPN needs the `securityk9` licence enabled on HQ_R1 and BR1_R1 first.

## What I would improve

- The VPN covers Branch 1 only. Branch 2 needs its own tunnel.
- The lab uses Diffie-Hellman group 5 and a 1024-bit RSA key. A real network should use stronger values.

## Author

Abhi Khadka, [github.com/abhikhadka111-oss](https://github.com/abhikhadka111-oss)
