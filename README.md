CCNA Networking Labs — Cisco Packet Tracer

Hands-on enterprise network topologies designed, configured, and verified in Cisco Packet Tracer.

Enterprise Logistics Network (Swift_Parcel_Logistics_Part2.pkt)

An end-to-end multi-site architecture connecting Nairobi HQ (10.0.0.0/20), three regional depots (10.0.16.0/20–10.0.48.0/20), a Cloud ERP/Tracking server (203.0.113.10), and cellular fleet trackers.

Part 1: Core Architecture & Routing

• Hierarchical IPv4 & VLANs: /20 per-site allocations subdivided into /23 and /24 VLANs for Staff, Handheld Scanners, Guests, Servers, and Printers.
• Inter-VLAN Routing & DHCP: Router-on-a-Stick subinterfaces (802.1Q) and router-based DHCP pools.
• OSPF & Automatic Failover: Tuned OSPF costs (cost 10 primary Fibre vs. cost 100 backup Serial/LTE) for automatic WAN failover.
• Wireless & Cellular: Dedicated depot Wi-Fi SSIDs for scanner tablets and a cellular tower (Central Office Server) link for fleet GPS tracking.

Part 2: Security, Translation & Telemetry

• Full Department Segmentation: Added IoT (VLAN 30), Voice (VLAN 40), DMZ (VLAN 50), IT Admin (VLAN 40), and Network Management (VLAN 60/99).
• PAT (NAT Overload): Configured dynamic port address translation on edge routers for local internet breakout to Cloud ERP while excluding internal site-to-site traffic.
• IPsec Site-to-Site VPN: Configured ISAKMP Phase 1 and IPsec Phase 2 (AES + SHA-1) tunnels encrypting HQ-to-Depot WAN traffic.
• Firewall ACLs & Monitoring: Enforced Extended ACLs for Guest/Scanner isolation and configured Syslog + SNMPv3 telemetry streaming to the HQ NMS server (10.0.2.10).

How to Run

1. Download Swift_Parcel_Logistics_Part2.pkt.
2. Open it in Cisco Packet Tracer 8.2 or newer.
