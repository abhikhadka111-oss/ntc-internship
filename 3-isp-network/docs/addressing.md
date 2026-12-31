# Addressing plan

## Autonomous systems

| AS | Network |
|---|---|
| 65000 | The simulated ISP |
| 65101 | Upstream provider A |
| 65102 | Upstream provider B |
| 65200 | Internet exchange (NPIX) |

## Loopbacks

| Router | Interface | IP Address |
|------------|---------------|----------------|
| BORDER-R1  | Loopback0     | 10.255.0.1/32  |
| BORDER-R2  | Loopback0     | 10.255.0.2/32  |
| CORE-KTM   | Loopback0     | 10.255.0.11/32 |
| CORE-BHR   | Loopback0     | 10.255.0.12/32 |
| CORE-PKR   | Loopback0     | 10.255.0.13/32 |
| CORE-BTL   | Loopback0     | 10.255.0.14/32 |
| CORE-NPG   | Loopback0     | 10.255.0.15/32 |
| PE-KTM     | Loopback0     | 10.255.0.21/32 |
| PE-PKR     | Loopback0     | 10.255.0.22/32 |
| BNG-PKR    | Loopback0     | 10.255.0.31/32 |
| BNG-PKR    | Loopback1     | 203.0.113.1/32 |
| UP-A-R1    | Loopback0     | 192.0.2.1/32   |
| UP-B-R1    | Loopback0     | 192.0.2.2/32   |
| NPIX-R1    | Loopback0     | 192.0.2.3/32   |

## Point-to-point links

| S.N. | Connection          | Subnet      | Device 1 IP | Device 2 IP |
|----------|-------------------------|-----------------|-----------------|-----------------|
| 1        | CORE-KTM – CORE-BHR     | 10.0.0.0/30     | 10.0.0.1        | 10.0.0.2        |
| 2        | CORE-BHR – CORE-PKR     | 10.0.0.4/30     | 10.0.0.5        | 10.0.0.6        |
| 3        | CORE-PKR – CORE-BTL     | 10.0.0.8/30     | 10.0.0.9        | 10.0.0.10       |
| 4        | CORE-BTL – CORE-NPG     | 10.0.0.12/30    | 10.0.0.13       | 10.0.0.14       |
| 5        | CORE-NPG – CORE-KTM     | 10.0.0.16/30    | 10.0.0.17       | 10.0.0.18       |
| 6        | BORDER-R1 – CORE-KTM    | 10.0.1.0/30     | 10.0.1.1        | 10.0.1.2        |
| 7        | BORDER-R2 – CORE-PKR    | 10.0.1.4/30     | 10.0.1.5        | 10.0.1.6        |
| 8        | CORE-KTM – PE-KTM       | 10.0.2.0/30     | 10.0.2.1        | 10.0.2.2        |
| 9        | CORE-PKR – PE-PKR       | 10.0.2.4/30     | 10.0.2.5        | 10.0.2.6        |
| 10       | CORE-PKR – BNG-PKR      | 10.0.2.8/30     | 10.0.2.9        | 10.0.2.10       |
| 11       | CORE-KTM – FGT-DMZ      | 10.0.3.0/30     | 10.0.3.1        | 10.0.3.2        |
| 12       | UP-A-R1 – BORDER-R1     | 198.51.100.0/30 | 198.51.100.1    | 198.51.100.2    |
| 13       | UP-B-R1 – BORDER-R2     | 198.51.100.4/30 | 198.51.100.5    | 198.51.100.6    |
| 14       | NPIX-R1 – BORDER-R1     | 198.51.100.8/30 | 198.51.100.9    | 198.51.100.10   |
| 15       | PE-KTM – CE-KTM         | 10.0.4.0/30     | 10.0.4.1        | 10.0.4.2        |
| 16       | PE-PKR – CE-PKR         | 10.0.4.4/30     | 10.0.4.5        | 10.0.4.6        |
| 17       | CE-KTM – CE-PKR (L2VPN) | 10.0.5.0/30     | 10.0.5.1        | 10.0.5.2        |

## Customer and service ranges

| Purpose               | Network Address | Assigned IP / Details |
|---------------------------|---------------------|---------------------------|
| Server Network            | 172.16.10.0/24      | FGT-DMZ: 172.16.10.1      |
| Windows Server            | 172.16.10.0/24      | SRV-WIN: 172.16.10.10     |
| Customer LAN – Kathmandu  | 192.168.10.0/24     | CE-KTM                    |
| Customer LAN – Pokhara    | 192.168.20.0/24     | CE-PKR                    |
| Broadband Subscriber Pool | 100.64.0.0/16       | BNG-PKR: 100.64.0.1       |
| Public NAT Address        | 203.0.113.0/24      | BNG-PKR: 203.0.113.1      |
