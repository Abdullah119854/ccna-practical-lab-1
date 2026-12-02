# CCNA Practical Lab 1

A hands-on Cisco Packet Tracer lab covering basic device setup, addressing, DHCP, and secure remote access.

![Topology](topology.png)

## Topology
- 1 router acting as DHCP server (R1) and 1 router acting as DHCP client (R2)
- 3 switches (SW1, SW2, SW3)
- 2 PCs and 1 server
- Networks: 192.168.100.0/24 and 200.200.200.0/24

## Tasks Completed
1. Hostnames and domain name (cln.com) on all devices
2. Manual clock configuration on R1
3. IP addressing on R1 interfaces, PC2, and the server
4. R1 as DHCP server for both networks, with default gateway, DNS, and TFTP options
5. CDP and LLDP enabled on R1, disabled on the interface facing 200.200.200.0/24
6. VLAN 1 management interfaces and default gateways on all switches
7. SSHv2 on all devices with a local user, SSH-only access, 60-second timeout, and 2 authentication retries
8. Console security on R1
9. Banner, exec-timeout, logging synchronous, and history size on R1
10. MOTD banners on SW1 and SW2

## Tools
Cisco Packet Tracer

## Credits
Lab created by Yasser Ramzy Auda.
