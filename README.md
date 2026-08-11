# Standard-ACL-Configuration

This repository contains a Cisco Packet Tracer lab project demonstrating the configuration and implementation of a Standard Access Control List (Standard ACL) in a multi-router enterprise network environment.

## 📋 Project Overview & Components

| Category | Details / Components Used |
| :--- | :--- |
| Simulation Tool | Cisco Packet Tracer |
| Network Devices | • Routers (`Router0`, `Router1`, `Router2`)<br>• Switches (`2950-24` for LAN connectivity)<br>• End Devices (`PC0`, `PC1`, `PC2`, `PC3`, `PC4`, `PC5`) |
| IP Addressing | • Network 1: `192.168.10.0/24` (`PC0` : `192.168.10.10`, `PC1` : `192.168.10.11`)<br>• Network 2: `192.168.20.0/24` (`PC2` : `192.168.20.30`, `PC3` : `192.168.20.40`)<br>• Network 3: `192.168.30.0/24` (`PC4` : `192.168.30.10`, `PC5` : `192.168.30.20`) |
| **Protocols & Tech** | Standard ACL (`access-list 10`), Static/Dynamic Routing, ICMP (Ping) |

## ⚙️ How to Run & Test the Lab

1. Open the Project:
   * Download and open the `.pkt` file using Cisco Packet Tracer.
2. Verify Device Configurations:
   * Check interface IP configurations on the routers and PCs to ensure they match the design layout.
   * Ensure ACL rules (`access-list 10 deny host 192.168.10.10`) are correctly applied on the gateway router.
3. Test Connectivity (Ping):
   * Open `PC0` (`192.168.10.10`) Command Prompt.
   * Ping `PC1` (`192.168.10.11`) to verify local network communication.
   * Attempt to ping remote networks (`192.168.20.30` or `192.168.30.10`) to confirm the block is active (`Destination host unreachable`).
