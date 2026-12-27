# Configuration reference (not a running-config export)

## Addressing and services
Each listed VLAN uses 192.168.VLAN.0/24 with gateway .1. DHCP serves VLANs 10–60, excluding .1–.20. Internal DNS: 192.168.70.10; web: 192.168.80.20; monitoring: 192.168.70.30; branch logging: 192.168.100.10. Core and access switch management: 192.168.99.2–4. Branch switch: 192.168.100.2.

## Security architecture
Department ACLs restrict inter-VLAN access; guest access is limited to DNS, DHCP, gateway ICMP and DMZ web services. IT has broad access. SSH management is restricted to IT by ACL_SSH. Access ports use sticky MAC learning, maximum one address and shutdown on violation. ASA inside 10.0.0.1/30, gateway 10.0.0.2; outside 203.0.113.2/30, ISP .1. ASA policy permits selected external web and ICMP flows.

## VPN and IPS
IPsec VPN protects IT 192.168.40.0/24 to branch 192.168.100.0/24 using ESP AES-256 and SHA-HMAC; branch peer 198.51.100.30. Gateway serial 172.16.255.1 to ISP .2. IPS ENTERPRISE-IPS on gateway Gi0/1 inbound uses signature 2004 to alert and deny ICMP echo requests. VPN validation included QM_IDLE and encapsulation/decapsulation counters.

## Monitoring and response
Headquarters Syslog and NTP use 192.168.70.30. Branch Syslog uses 192.168.100.10 and branch NTP uses the local router master. These are independent site collectors and time sources. ASA logging was unsupported in the simulated CLI. Recovery for SOC-004: remove rogue device, reconnect authorized PC, shut/no shut Fa0/1 without clearing sticky MAC; operator confirmed recovery.

Verification: `show access-lists`, `show port-security interface fa0/1`, `show crypto isakmp sa`, `show crypto ipsec sa`, `show ip ips configuration`, `show logging`, `show ntp associations`. Export sanitized running configurations separately.
