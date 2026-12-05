# Multi-Site Healthcare Network Design (CSE421)

A Cisco Packet Tracer project that designs and configures a network for **SmartCity Healthcare**, connecting six healthcare units across a city. It covers VLSM subnetting, router configuration, dynamic and static routing, DHCP, DNS, a web server and email servers.

Course project for **CSE421 (Computer Networks)**, BRAC University. Team of 3.

## Table of Contents

- [Overview](#overview)
- [Topology](#topology)
- [Addressing Plan (VLSM)](#addressing-plan-vlsm)
- [Routing](#routing)
- [DHCP](#dhcp)
- [Servers and Services](#servers-and-services)
- [Repository Contents](#repository-contents)
- [How to Open the Project](#how-to-open-the-project)
- [Testing the Network](#testing-the-network)
- [Team and Contributions](#team-and-contributions)

## Overview

The network connects six units using a single `99.99.0.0` address block, divided with VLSM so each LAN gets a subnet sized to its host requirement.

| Unit | Code |
|------|------|
| Main Hospital | MH |
| Diagnostic Center | DC |
| Regional Institute | RI |
| Pharmacy Hub | PH |
| Emergency Response Unit | ERU |
| Rural Health Center | RHC |

> Replace the unit names above with the full names used in your project report if they differ.

Key features:

- VLSM addressing from LAN sizes of 300 hosts down to /30 point-to-point links
- Serial WAN links between MH, RI and ERU, and a Gigabit link from ERU to RHC
- A central switch linking the MH, DC, PH and RHC routers over a shared /29 transit network
- RIP version 2 with static routes supporting connectivity between units
- DHCP configured on routers (DC, ERU) and on dedicated DHCP servers (PH, RHC)
- DNS, web and email services hosted on servers inside the network

## Topology

The topology is in `CSE421_PROJECT_GROUP_2105.pkt`. Add a screenshot of it here:

```
![Network topology](images/topology.png)
```

Connections:

- **Transit network (`99.99.4.192/29`):** MH, DC, PH and RHC routers connect through a central switch.
- **MH to RI** and **MH to ERU:** serial WAN links.
- **ERU to RI:** serial WAN link.
- **ERU to RHC:** Gigabit WAN link.

## Addressing Plan (VLSM)

| Link / LAN | Hosts needed | Network | Prefix | Mask |
|------------|-------------|---------|--------|------|
| MH LAN | 300 | 99.99.0.0 | /23 | 255.255.254.0 |
| DC LAN | 150 | 99.99.2.0 | /24 | 255.255.255.0 |
| RI LAN | 120 | 99.99.3.0 | /25 | 255.255.255.128 |
| PH LAN | 100 | 99.99.3.128 | /25 | 255.255.255.128 |
| ERU LAN | 80 | 99.99.4.0 | /25 | 255.255.255.128 |
| RHC LAN | 60 | 99.99.4.128 | /26 | 255.255.255.192 |
| Central switch transit | 4 routers | 99.99.4.192 | /29 | 255.255.255.248 |
| MH to RI WAN | 2 | 99.99.4.200 | /30 | 255.255.255.252 |
| MH to ERU WAN | 2 | 99.99.4.204 | /30 | 255.255.255.252 |
| ERU to RI WAN | 2 | 99.99.4.208 | /30 | 255.255.255.252 |
| ERU to RHC WAN | 2 | 99.99.4.212 | /30 | 255.255.255.252 |

### Router Interfaces

| Router | Interface | IP Address | Description |
|--------|-----------|------------|-------------|
| MH_Router | Gi0/2 | 99.99.0.1/23 | MH LAN gateway |
| MH_Router | Gi0/1 | 99.99.4.193/29 | Transit to central switch |
| MH_Router | Se0/0/0 | 99.99.4.201/30 | WAN to RI |
| MH_Router | Se0/0/1 | 99.99.4.205/30 | WAN to ERU |
| DC_Router | Gi0/0 | 99.99.4.194/29 | Transit to central switch |
| DC_Router | Gi0/1 | 99.99.2.1/24 | DC LAN gateway |
| PH_Router | Gi0/0 | 99.99.4.195/29 | Transit to central switch |
| PH_Router | Gi0/1 | 99.99.3.129/25 | PH LAN gateway |
| RHC_Router | Gi0/0 | 99.99.4.196/29 | Transit to central switch |
| RHC_Router | Gi0/1 | 99.99.4.129/26 | RHC LAN gateway |
| RHC_Router | Gi0/2 | 99.99.4.214/30 | WAN to ERU |
| RI_Router | Gi0/0 | 99.99.3.1/25 | RI LAN gateway |
| RI_Router | Se0/0/0 | 99.99.4.202/30 | WAN to MH |
| RI_Router | Se0/0/1 | 99.99.4.210/30 | WAN to ERU |
| ERU_Router | Gi0/0 | 99.99.4.1/25 | ERU LAN gateway |
| ERU_Router | Gi0/1 | 99.99.4.213/30 | WAN to RHC |
| ERU_Router | Se0/0/0 | 99.99.4.206/30 | WAN to MH |
| ERU_Router | Se0/0/1 | 99.99.4.209/30 | WAN to RI |

## Routing

- **RIP version 2** with `no auto-summary` runs on all six routers, advertising each router's connected networks.
- **Static routes** are configured on selected routers to support connectivity between units (for example, from the MH and PH routers toward the DC LAN, and from ERU and RHC toward the MH LAN).

Full router commands are in [`docs/VLSM_IP_All_Commands.pdf`](docs/VLSM_IP_All_Commands.pdf).

## DHCP

| Unit | DHCP method | Pool |
|------|-------------|------|
| DC | Router (DC_Router) | `DC_POOL`, 99.99.2.0/24 |
| ERU | Router (ERU_Router) | `ERU_POOL`, 99.99.4.0/25 |
| PH | Dedicated server (PH_DHCP_Server) | `PH_POOL` |
| RHC | Dedicated server (RHC_DHCP_Server) | `RHC_POOL` |

MH and RI use statically assigned PC addresses. Excluded ranges on the router pools reserve the first addresses of each LAN for gateways and servers.

## Servers and Services

### Server Addressing

| Device | Unit | IP Address | Gateway | DNS |
|--------|------|------------|---------|-----|
| DNS_Server | MH | 99.99.0.2 | 99.99.0.1 | 99.99.0.2 |
| Web_Server | MH | 99.99.0.3 | 99.99.0.1 | 99.99.0.2 |
| MH_Email_Server | MH | 99.99.0.4 | 99.99.0.1 | 99.99.0.2 |
| RI_Email_Server | RI | 99.99.3.2 | 99.99.3.1 | 99.99.0.2 |
| DC_Email_Server | DC | 99.99.2.2 | 99.99.2.1 | 99.99.0.2 |
| ERU_Email_Server | ERU | 99.99.4.2 | 99.99.4.1 | 99.99.0.2 |
| PH_DHCP_Server | PH | 99.99.3.130 | 99.99.3.129 | 99.99.0.2 |
| PH_Email_Server | PH | 99.99.3.131 | 99.99.3.129 | 99.99.0.2 |
| RHC_DHCP_Server | RHC | 99.99.4.130 | 99.99.4.129 | 99.99.0.2 |
| RHC_Email_Server | RHC | 99.99.4.131 | 99.99.4.129 | 99.99.0.2 |

### DNS

The DNS server at `99.99.0.2` holds A records for the web server and each unit's mail server:

| Name | Type | Address |
|------|------|---------|
| www.smartcityhealth.local | A | 99.99.0.3 |
| mail.mh.com | A | 99.99.0.4 |
| mail.ri.com | A | 99.99.3.2 |
| mail.dc.com | A | 99.99.2.2 |
| mail.eru.com | A | 99.99.4.2 |
| mail.ph.com | A | 99.99.3.131 |
| mail.rhc.com | A | 99.99.4.131 |

### Web Server

The web server at `99.99.0.3` hosts a page at `www.smartcityhealth.local` titled **SmartCity Healthcare Network**.

### Email

Each unit has its own email server. Client accounts are configured with the unit's mail server for both incoming and outgoing mail, and users in different units can exchange mail. For example, a user `mh-user1@mh.com` at MH and a user `ri-user1@ri.com` at RI use `mail.mh.com` and `mail.ri.com` respectively.

## Repository Contents

```
.
├── CSE421_PROJECT_GROUP_2105.pkt       # Cisco Packet Tracer project file
├── docs/
│   ├── CSE421_Project_Report.pdf       # Project report
│   ├── VLSM_IP_All_Commands.pdf        # VLSM table, IP tables and router commands
│   └── Work_Distribution.pdf           # Team contributions
├── images/
│   └── topology.png                    # Topology screenshot
└── README.md
```

> Adjust file names and folders to match what you actually upload. Remove entries you do not include.

## How to Open the Project

1. Install **Cisco Packet Tracer** (a free Cisco Networking Academy account is required to download it).
2. Clone or download this repository.
3. Open `CSE421_PROJECT_GROUP_2105.pkt` in Packet Tracer.
4. Wait for the routers to finish starting up before testing.

## Testing the Network

Suggested checks from a PC in the simulation:

1. **Gateway:** `ping` the default gateway of the PC's own LAN.
2. **Inter-unit connectivity:** `ping` a PC or server in another unit, for example MH to RI, and DC to RHC.
3. **DHCP:** set a PC at DC, ERU, PH or RHC to DHCP and confirm it receives an address, gateway and DNS server.
4. **DNS and web:** open the Web Browser on a PC and visit `www.smartcityhealth.local`.
5. **Email:** in the Email application on an MH PC, send a message to an RI user and check that it arrives.
6. **Routing:** run `show ip route` and `show ip protocols` on a router to confirm the RIP and static routes.

## Team and Contributions

| Member | Contribution |
|--------|--------------|
| Ummahuny Ateka | Router configuration, testing, documentation |
| Synthia Akter Promi | VLSM subnetting table, router configuration, DHCP configuration |
| Sabrina Sultana | Topology setup, router configuration, DNS and web server setup, email server configuration |
