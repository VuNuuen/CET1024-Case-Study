# CET1024 Networking and Security — Case Study

**Group Members:**
- Joseph Jassir Flores Maradiaga
- Vu Nhat Thanh Nguyen
- Xia Wang

Prof Evans Poitras  
Date: December 7, 2026

## Overview
Enterprise network design, configuration, testing, and documentation for a three-site organization (HQ, Branch 1, and Branch 2) with ISP connectivity, VLAN segmentation (Staff, Faculty, IT), inter-VLAN routing, OSPFv2 (Area 0), PAT on the HQ edge router, and SSH v2 management restricted to IT users via ACL 10.

## Repository Structure
- `configs-hq/` — Running configurations for `HQR`, `HQS1`, `HQS2`, and `HQS3`
- `configs-branch1/` — Running configurations for `B1R`, `B1S1`, `B1S2`, and `B1S3`
- `configs-branch2/` — Running configurations for `B2S1`, `B2S2`, and `B2S3`
- `configs-isp/` — Running configuration for `ISP`
- `docs/` — Final case study report (`CET1024 Case Study.pdf`) containing topology, IP/VLAN/OSPF/ACL design, device inventory, troubleshooting log, and testing verification
- `simulation/` — Completed Cisco Packet Tracer file (`Case Study Network Project.pkt`)
```[cite: 4, 24, 25, 26, 71, 72, 73, 74, 76, 77]
