# Progressive IPv4 Subnetting: From `/24` to `/26`, `/28`, and `/30`

A hands-on Cisco Packet Tracer networking lab demonstrating Variable Length Subnet Masking (VLSM) and progressive IPv4 address allocation within a constrained `/24` enterprise block.

---

## Overview

In real-world networks, a single address block is rarely deployed as-is. Starting from an assigned **`10.10.0.0/24`** site block (carved out of a larger `10.10.0.0/16` enterprise network), this lab walks through progressively subdividing address space to fit different segment sizes without wasting IPs or overlapping outside the allocated `/24`:

```text
10.10.0.0/24
  └── four /26 networks
        └── 4th /26 → four /28 networks
              └── 4th /28 → four /30 networks

```

Subnets 1 and 2 are pre-cabled and addressed as live references. Static routing is used solely to prove end-to-end reachability across the addressing scheme.

* **Platform:** Cisco Packet Tracer
* **Difficulty:** Introductory
* **Source:** [CCNA Practice Labs — Week 2: Progressive IPv4 Subnetting](https://ccnapracticelabs.com/labs/progressive-ipv4-subnetting/overview)

---

## Key Configurations & Objectives

* **LAN Subnetting (`/26`):** Divide `10.10.0.0/24` into four `/26` subnets, identify usable host ranges and broadcast addresses, and complete cabling and addressing for **Subnet 3** (`R3` and `PC3-x`).
* **Server Subnetting (`/28`):** Re-subnet the fourth `/26` into four `/28` networks and configure addressing on the **ISR** Ethernet interface, **WEB1**, and **WEB2**.
* **Point-to-Point WAN Links (`/30`):** Re-subnet the fourth `/28` into four `/30` networks and configure three serial WAN links connecting `R1`–`R3` to the `ISR` (configured as **DCE** with clocking enabled).
* **Static Routing:** Configure static default routes on `R1`–`R3` and per-`/26` return routes on the `ISR` to enable full inter-subnet communication.

---

## Core Concepts Applied

* IPv4 network, usable host, and broadcast address calculation
* CIDR prefix lengths (`/24`, `/26`, `/28`, `/30`) and dotted-decimal subnet masks
* Block sizes and non-overlapping VLSM allocation
* Serial link setup and DCE clock rate configuration
* Default and static routing tables

---

## Verification

End-to-end functionality is validated through:

1. **ICMP (`ping`):** Confirming connectivity between host PCs, routers, and web servers across subnets.
2. **Routing Tables (`show ip route`):** Verifying active connected interfaces and static/default routes on `R1`–`R3` and `ISR`.
3. **Application Layer (HTTP):** Reaching `WEB1` and `WEB2` from client PCs across the routed topology.

---

## Repository Structure

```text
progressive-ipv4-subnetting/
|---progressive-ipv4-subnetting/
|    |---docs
|    |---packet tracer # Packet Tracer (.pkt) lab files
└── README.md

```

---

## Progress & Notes

* **Latest Milestone:** Configured serial `/30` WAN links for `R1`–`R3` and `ISR` (commit `c7c17b5`).
* Built as part of ongoing CCNA networking preparation and hands-on lab documentation.
---