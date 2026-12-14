# Multi-Department DHCP Server Configuration using Cisco Packet Tracer


📌 Project Overview

This project simulates a dual-department enterprise network (IT Department and HR Department) using Cisco Packet Tracer. A centralized DHCP Server located in the IT Department dynamically assigns IPv4 addresses to client workstations across both networks.
Because routers block broadcast traffic (such as DHCP Discover messages) between separate networks by default, an ip helper-address (DHCP Relay Agent) is configured on the router interface serving the HR Department to forward DHCP requests to the centralized server.

# 🖼️ Network Topology
![Network Topology](Network%20Topology.png)

 ## 🛠️ Network Architecture & Devices

• 1x Router: Interconnects the IT (192.168.10.0/24) and HR (192.168.20.0/24) department networks, acts as the default gateway for both subnets, and serves as a DHCP relay agent.
• 2x Switches:
	• Switch 1 (IT Department): Connects 3 IT PCs and the Centralized DHCP Server.
	• Switch 2 (HR Department): Connects 4 HR PCs on a separate network segment.
• 1x Server: Configured with a Static IP inside the IT Department and running the DHCP Service with two separate IP address pools.
• 7x End Devices (PCs): Configured to obtain IP addresses automatically via DHCP.

🌐 IP Addressing & Department Subnet Plan


Department / Device	Router Interface / Role	IP Address / Subnet	Default Gateway
Router (IT Gateway)
	Gig0/0 (Switch 1)	192.168.10.1 /24	N/A
Router (HR Gateway)
	Gig0/1 (Switch 2)	192.168.20.1 /24	N/A
Centralized DHCP Server
	Static IP (IT Dept)	192.168.10.2 /24	192.168.10.1
IT Department (3 PCs)
	DHCP Clients	192.168.10.10 - 192.168.10.254	192.168.10.1
HR Department (4 PCs)
	DHCP Clients (Relayed)	192.168.20.10 - 192.168.20.254	192.168.20.1

(Note: Verify your DHCP Server's exact static IP—if you set it to something other than 192.168.10.2, update that number in the table and ip helper-address command below.)

⚙️ Key Configurations


1. Router Interface & DHCP Relay (ip helper-address) Configuration

The ip helper-address command is configured on the HR Department router interface (Gig0/1) so that broadcast DHCP requests from the 4 HR PCs are converted into unicast packets and forwarded to the DHCP Server in the IT Department.
cisco
enable
configure terminal

! Configure Interface for IT Department (DHCP Server & 3 PCs)
interface GigabitEthernet0/0
 description IT_Department_LAN
 ip address 192.168.10.1 255.255.255.0
 ip helper-address 192.168.10.2
 no shutdown
 exit

! Configure Interface for HR Department (4 PCs) with DHCP Relay
interface GigabitEthernet0/1
 description HR_Department_LAN
 ip address 192.168.20.1 255.255.255.0
 ip helper-address 192.168.10.2
 no shutdown
 exit

end
write memory
Use code with caution.

2. Centralized DHCP Server Configuration

• Static IP Settings: Assigned 192.168.10.2 with subnet mask 255.255.255.0 and default gateway 192.168.10.1.
• DHCP Pools Created:
	• IT_Pool: Default Gateway 192.168.10.1, Start IP 192.168.10.10, Subnet Mask 255.255.255.0.
	• HR_Pool: Default Gateway 192.168.20.1, Start IP 192.168.20.10, Subnet Mask 255.255.255.0.

✅ Verification & Testing

1. Dynamic IP Assignment: Verified that all 3 PCs in the IT Department automatically received IPs from the 192.168.10.0/24 pool and all 4 PCs in the HR Department received IPs from the 192.168.20.0/24 pool.
2. Cross-Department Connectivity: Tested end-to-end communication between IT PCs and HR PCs across the router using the ping command.

🚀 How to Run This Project

1. Download multi-department-dhcp-network.pkt from this repository.
2. Open it using Cisco Packet Tracer (Version 8.x or higher recommended).
3. Click on any PC → Desktop → IP Configuration to view its assigned DHCP address, or open Command Prompt to run ping tests between departments.
