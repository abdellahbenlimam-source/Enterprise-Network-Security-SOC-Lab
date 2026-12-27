# Enterprise Network Security & SOC Lab

**Abdellah BENLIMAM | 2026 | Educational simulation**

A two-site Cisco Packet Tracer lab demonstrating defense in depth, incident investigation and recovery. Four selected security scenarios were blocked.

![Topology](screenshots/network-topology.png)

![Dashboard](screenshots/dashboard-overview.png)

## Architecture

Headquarters uses a Cisco 1941 gateway, a 2960 core and two access switches. An ASA 5505 separates the gateway from the simulated external network. A separate serial path to the ISP carries the site-to-site IPsec VPN to the branch. The branch has its own switch and log server. The DMZ is a routed VLAN on the gateway, not a dedicated ASA interface.

## Addressing and services

Each listed VLAN uses 192.168.VLAN.0/24 with gateway .1. DHCP serves VLANs 10–60, excluding .1–.20. Internal DNS: 192.168.70.10; web: 192.168.80.20; monitoring: 192.168.70.30; branch logging: 192.168.100.10. Core and access switch management: 192.168.99.2–4. Branch switch: 192.168.100.2.

## Security architecture

Department ACLs restrict inter-VLAN access; guest access is limited to DNS, DHCP, gateway ICMP and DMZ web services. IT has broad access. SSH management is restricted to IT by ACL_SSH. Access ports use sticky MAC learning, maximum one address and shutdown on violation. ASA inside 10.0.0.1/30, gateway 10.0.0.2; outside 203.0.113.2/30, ISP .1. ASA policy permits selected external web and ICMP flows.

## VPN and IPS

IPsec VPN protects IT 192.168.40.0/24 to branch 192.168.100.0/24 using ESP AES-256 and SHA-HMAC; branch peer 198.51.100.30. Gateway serial 172.16.255.1 to ISP .2. IPS ENTERPRISE-IPS on gateway Gi0/1 inbound uses signature 2004 to alert and deny ICMP echo requests. VPN validation included QM_IDLE and encapsulation/decapsulation counters.

## Monitoring and response

Headquarters Syslog and NTP use 192.168.70.30. Branch Syslog uses 192.168.100.10 and branch NTP uses the local router master. These are independent site collectors and time sources. ASA logging was unsupported in the simulated CLI. Recovery for SOC-004: remove rogue device, reconnect authorized PC, shut/no shut Fa0/1 without clearing sticky MAC; operator confirmed recovery.

## Limitations and next steps

Four of four selected scenarios were prevented; this is not a general security effectiveness metric. Dashboard reads static JSON, not live telemetry. SSH denial cannot be attributed solely to the VTY ACL. Port-security evidence is the switch state/counter; Syslog shows link events, not a confirmed violation-specific message. Original PKT was preserved but not executed or decoded here. Review all embedded credentials and VPN keys before public release. Future work: live SIEM, unified time, additional negative and positive tests.

## VLAN plan

| VLAN | Role | Subnet |
|---|---|---|
| 10 | Administration | 192.168.10.0/24 |
| 20 | HR | 192.168.20.0/24 |
| 30 | Finance | 192.168.30.0/24 |
| 40 | IT | 192.168.40.0/24 |
| 50 | Management / Direction | 192.168.50.0/24 |
| 60 | Guest | 192.168.60.0/24 |
| 70 | Internal servers | 192.168.70.0/24 |
| 80 | DMZ | 192.168.80.0/24 |
| 99 | Device management | 192.168.99.0/24 |
| 100 | Branch LAN | 192.168.100.0/24 |

## Incident evidence

- **SOC-001 — External ICMP Request:** Four lost pings; signature 2004 alerts on SRV-MONITOR.
- **SOC-002 — Unauthorized VLAN Access:** Four unreachable replies; ACL_GUEST_IN deny counter 4.
- **SOC-003 — Unauthorized SSH Access:** Admin timeout; IT login succeeded. Exact blocking ACL not isolated.
- **SOC-004 — Rogue Device Connection:** Secure-shutdown, one violation; legitimate PC restored per operator confirmation.

See [screenshots](screenshots/security-tests/) and [technical report](documentation/Technical-Report.pdf).

## Run locally

Open the PKT in Cisco Packet Tracer. For the dashboard, run `python -m http.server 5500` inside `soc-dashboard`, then open http://localhost:5500. Internet is required for Chart.js.

## Publication safety

Do not publish the original PKT until its embedded credentials have been reviewed and replaced. Configuration notes are reconstructed, not full device exports.
