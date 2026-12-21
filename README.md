# pfsense-network-segmentation-lab
Virtualized network segmentation and firewall lab using pfSense, Ubuntu, and VMware

Virtualized Network Segmentation & Firewall Lab


Project Overview

This project demonstrates the design, deployment, and verification of a segmented virtual network using pfSense, Ubuntu Linux, and VMware Workstation. The goal of the lab is to isolate internal corporate workstations from an untrusted DMZ subnet while maintaining controlled outbound internet access and preventing lateral movement.

Network Architecture & Subnets

The environment uses isolated VMware LAN segments to separate network traffic at Layer 2 and enforce stateful packet filtering at Layer 3 through pfSense:

Interface	Network Role	VMware Segment	Subnet / CIDR	Gateway IP
WAN
	External / Internet	NAT	DHCP	Upstream NAT
LAN
	Corporate Workstation Network	lan-corp	10.10.10.0/24	10.10.10.1
OPT1
	Isolated DMZ / Untrusted Zone	lan-dmz	10.10.20.0/24	10.10.20.1

Network Architecture & SubnetsExport to Sheets

Security Controls Implemented

• Interface & Subnet Segmentation: Configured dedicated virtual interfaces (WAN, LAN, and OPT1) on pfSense to enforce strict routing boundaries between trusted and untrusted zones.
• Stateful Firewall Rules (Top-Down Evaluation):
	1. Block OPT1 → LAN: Placed at the top of the OPT1 rule set to prevent compromised DMZ hosts from pivoting into the corporate 10.10.10.0/24 network.
	2. Allow OPT1 → Any: Placed below the block rule to allow DMZ hosts outbound internet access for updates and external services without exposing internal assets.
• Administrative Hardening: Retained HTTPS encryption for the pfSense WebConfigurator management interface.

Implementation & Verification


1. pfSense Interface Configuration

Verified that WAN, LAN (10.10.10.1/24), and OPT1 (10.10.20.1/24) are active and properly mapped to their respective virtual adapters.

2. DMZ (OPT1) Firewall Segmentation Rules

Configured explicit block-before-allow ACL rules on the OPT1 interface to isolate internal LAN traffic.

3. Workstation Connectivity & Routing Verification

Configured static IPv4 networking (10.10.10.50/24) on the Ubuntu 24.04 workstation via NetworkManager and verified gateway routing and external DNS/ICMP connectivity through pfSense.

Key Troubleshooting & Lessons Learned

• Rule Ordering Matters: Firewall rules in pfSense are evaluated from top to bottom on a first-match basis. Placing the Block OPT1 -> LAN rule above the Allow OPT1 -> Any rule is critical; reversing them would allow DMZ traffic to reach internal workstations before hitting the block rule.
• Linux Network Management: Resolved initial DHCP lease delays on Ubuntu 24.04 by configuring a static IPv4 profile (10.10.10.50/24, gateway 10.10.10.1) via NetworkManager (nmcli/Settings) to establish immediate administrative access to the firewall.
