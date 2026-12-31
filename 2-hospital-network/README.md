# Hospital Network Simulation

A simulated hospital network built in Cisco Packet Tracer. Each department has its own subnet, public-facing servers sit in a DMZ behind a Cisco ASA firewall, and guest Wi-Fi is kept away from the internal servers.

I designed and built this on my own during my network internship at Nepal Telecom in September 2026, and presented it to the supervising engineer. It is a lab simulation, not a real hospital's network.

**Skills:** VLANs, subnetting, Cisco ASA, DMZ design, NAT/PAT, ACLs, DHCP relay, troubleshooting

## Topology

![Hospital network in Packet Tracer (some link lights are orange because the file had just been opened)](images/topology.png)

*Hospital network in Packet Tracer (some link lights are orange because the file had just been opened)*

A Layer 3 core switch connects the department switches, the internal servers and the guest network. Traffic to the Internet goes through R2, the ASA firewall and R1 to the ISP. The Web, Email and DNS servers are in a separate DMZ connected to the ASA.

## Addressing

| Segment | Gateway |
|---|---|
| Administration | 192.168.0.1 |
| Doctors | 192.168.0.33 |
| Nursing | 192.168.0.65 |
| Laboratory | 192.168.0.97 |
| Pharmacy | 192.168.0.129 |
| Medical | 192.168.0.161 |
| Internal servers | 192.168.0.193 |
| Guest | 192.168.0.225 |

The internal network 192.168.0.0/24 is divided into smaller subnets. The DMZ is 172.16.0.0/28, with Web at 172.16.0.2, Email at 172.16.0.3 and DNS at 172.16.0.4.

## Firewall design

| Access list | Interface | Purpose |
|---|---|---|
| `OUTSIDE-IN` | outside | Allows web traffic to the published address and blocks everything else |
| `GUEST-ISOLATION` | inside | Allows guests DNS and outside destinations, and blocks the internal and DMZ networks |
| `DMZ-RETURN` | dmz | Allows ping, DNS, web and SMTP from the DMZ servers to the internal network |

Internal users share the ASA's outside address through PAT. The web server has a static NAT entry.

![ASA: NAT, routes and access lists](images/asa-nat-and-acl.png)

*ASA: NAT, routes and access lists*

## Fault found and fixed: guests could reach an internal server

I tested this part again in December 2026, and the guest laptop could still ping an internal server at 192.168.0.194.

**Cause:** the `GUEST-BLOCK` access list was already on the core switch, but it was not applied to the guest VLAN interface. This traffic is routed by the core switch and never reaches the ASA, so the firewall rule could not stop it.

**Fix:**

```
interface vlan 900
 ip access-group GUEST-BLOCK in
```

**Retest:** the same ping got no replies, and the matching rule counted 4 hits.

| Before | After |
|---|---|
| ![Guest ping gets replies](images/guest-ping-before.png) | ![Guest ping is blocked](images/guest-ping-after.png) |

![Core switch: the fix, and the access list counters before and after the retest](images/guest-block-fix.png)

*Core switch: the fix, and the access list counters before and after the retest*

## Other tests

| Test | Result |
|---|---|
| Administration PC pings the Doctors gateway | Four replies out of four |
| Administration PC opens the web server in the DMZ | Page loads |

![Internal PC opening the hospital web page in the DMZ](images/dmz-web-page.png)

*Internal PC opening the hospital web page in the DMZ*

## What I learned

An access list does nothing until it is applied to an interface. It also has to sit on the device that the traffic really passes through.

## Files

- [`configs/`](configs): the running configuration of each device, with credentials replaced by placeholders
- [Presentation (PDF)](docs/hospital-network-presentation.pdf): shows the first version, before the addressing was redesigned

## Author

Abhi Khadka, [github.com/abhikhadka111-oss](https://github.com/abhikhadka111-oss)
