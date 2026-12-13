# Network Segmentation and Security (Cisco Packet Tracer)

## Overview
This project simulates the network of a small company, **Stelar Services SARL** with a headquarters and a remote branch.

I have been hired as a network engineer and my misson is to separate users, internal servers and a public-facing web server into VLANs, route traffic between them,implement security without firewall due to financial issues of the compagny.

**Skills demonstrated:** VLANs, 802.1Q trunking, router-on-a-stick inter-VLAN routing, static routing, extended ACLs, SSH.

## Topology 

![Network topology](screenshots/1-topology.png.jpg)

| Zone | VLAN | Network | Purpose |
|---|---|---|---|
| Users | 10 | 192.168.10.0/24 | Employee workstations |
| Servers | 20 | 192.168.20.0/24 | Internal servers |
| DMZ | 30 | 192.168.30.0/24 | Public-facing web server |
| Management | 99 | 192.168.99.0/24 | Device administration |
| WAN link | n/a | 10.0.0.0/30 | HQ to branch |
| Branch LAN | n/a | 172.16.1.0/24 | Remote site |

## Addressing
Raw version: [configs/1-addressing-table.txt](configs/1-addressing-table.txt)

### Networks

| Zone | Network | Mask | Gateway | VLAN |
|---|---|---|---|---|
| User zone | 192.168.10.0/24 | 255.255.255.0 | 192.168.10.1 | 10 |
| Server zone | 192.168.20.0/24 | 255.255.255.0 | 192.168.20.1 | 20 |
| DMZ | 192.168.30.0/24 | 255.255.255.0 | 192.168.30.1 | 30 |
| Management | 192.168.99.0/24 | 255.255.255.0 | 192.168.99.1 | 99 |
| WAN link HQ-Branch | 10.0.0.0/30 | 255.255.255.252 | n/a | n/a |
| Branch LAN | 172.16.1.0/24 | 255.255.255.0 | 172.16.1.1 | n/a |

### Devices

| Device | Interface | IP address | Mask | Gateway |
|---|---|---|---|---|
| R1 | G0/0/0.10 | 192.168.10.1 | 255.255.255.0 | n/a |
| R1 | G0/0/0.20 | 192.168.20.1 | 255.255.255.0 | n/a |
| R1 | G0/0/0.30 | 192.168.30.1 | 255.255.255.0 | n/a |
| R1 | G0/0/0.99 | 192.168.99.1 | 255.255.255.0 | n/a |
| R1 | G0/0/1 | 10.0.0.1 | 255.255.255.252 | n/a |
| R2 | G0/0/0 | 10.0.0.2 | 255.255.255.252 | n/a |
| R2 | G0/0/1 | 172.16.1.1 | 255.255.255.0 | n/a |
| SW1 | VLAN 99 | 192.168.99.2 | 255.255.255.0 | 192.168.99.1 |
| SW2 | VLAN 1 | 172.16.1.2 | 255.255.255.0 | 172.16.1.1 |
| PC-A | NIC | 192.168.10.10 | 255.255.255.0 | 192.168.10.1 |
| PC-B | NIC | 192.168.10.11 | 255.255.255.0 | 192.168.10.1 |
| SRV-INTERNAL | NIC | 192.168.20.10 | 255.255.255.0 | 192.168.20.1 |
| SRV-WEB | NIC | 192.168.30.10 | 255.255.255.0 | 192.168.30.1 |
| PC-X | NIC | 172.16.1.10 | 255.255.255.0 | 172.16.1.1 |
| PC-Z | NIC | 172.16.1.11 | 255.255.255.0 | 172.16.1.1 |
| SRV-BRANCH | NIC | 172.16.1.20 | 255.255.255.0 | 172.16.1.1 |

## Security policy

| Source | Destination | Rule |
|---|---|---|
| Branch LAN | SRV-WEB (192.168.30.10) | HTTP allowed |
| Branch LAN | Servers VLAN 20 (192.168.20.0/24) | Blocked |
| Branch LAN | Everything else | Allowed |

The policy is enforced with an extended ACL applied inbound on R2 Gi0/0/1.

**Device hardening**
- SSH enabled on SW1, R1, R2 and SW2.
- Port security enabled on SW1 access ports (violation mode: [FILL IN]).

## Implementation
- [x] VLANs 10, 20, 30, 99 created on SW1
- [x] Access ports assigned to VLANs
- [x] 802.1Q trunk between SW1 and R1
- [x] Inter-VLAN routing (router-on-a-stick, 4 subinterfaces)
- [x] WAN link between R1 and R2, static routes
- [x] Extended ACL on R2
- [x] SSH on all devices
- [x] Port security on SW1

## Testing

### VLANs and trunk
![show vlan brief](screenshots/2-show-vlan-brief.png.jpg)
![show interfaces trunk](screenshots/3-show-interfaces-trunk.png.jpg)

### Inter-VLAN routing
Before routing, hosts in different VLANs cannot communicate. After configuring the subinterfaces, they can.

![Ping between VLANs, failed](screenshots/4-inter-vlan-ping-failed.png.jpg)
![Ping between VLANs, successful](screenshots/5-inter-vlan-ping-sucess.png.jpg)

### HQ to branch
![Ping to branch, failed](screenshots/6-branch-ping-failed.jpg)
![Ping to branch, successful](screenshots/7-branch-ping-sucess.png.jpg)

### ACL
The branch can reach the web server over HTTP but not the internal servers.

![Branch to web server, allowed](screenshots/8-branch-to-web-server-allowed.png.jpg)
![Branch to internal servers, blocked](screenshots/9-branch-to-internal-blocked.ng.jpg)

### SSH and port security
![SSH access to R1](screenshots/10-ssh-access-r1.png.jpg)
![show port-security](screenshots/11-show-port-security.png.jpg)
![Port security violation](screenshots/12-port-security-violation.png.jpg)

## What I learned
- A VLAN must exist in the switch database to be active on a trunk. Allowing VLAN 99 on the trunk was not enough until I created it.
- Inter-VLAN routing also needs a default gateway on every host. Without it, pings worked inside a VLAN but failed between VLANs.
- ACLs are read from top to bottom, and the order of the rules matters. I used the match counters to confirm that a rule was applied.
- Testing before and after each step made problems easier to find.

## Repository content

| Path | Description |
|---|---|
| `network-security.pkt` | Packet Tracer project file |
| `configs/1-addressing-table.txt` | Addressing plan |
| `configs/2-basic-config-r1.txt` | Basic configuration of R1 |
| `configs/3-basic-config-sw1.txt` | Basic configuration of SW1 |
| `configs/4-vlan-creation-commands.txt` | VLAN creation on SW1 |
| `configs/5-acces-list-control-r2.txt` | ACL on R2 |
| `configs/6-interfaces-vlan-attribution.txt` | Access port assignment |
| `configs/7-trunk-vlan-r1.txt` | Trunk and subinterfaces |
| `configs/8-ip-route-config.txt` | Static routes |
| `configs/9-violation-mode-commands.txt` | Port security |
| `screenshots/` | Test results and verification outputs |
