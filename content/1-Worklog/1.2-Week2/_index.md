---
title: "Week 2 Worklog"
date: 2026-09-28
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

### Week 2 Objectives:

- Understand Amazon VPC virtual network architecture, CIDR IP addressing planning, and Public/Private subnet segmentation.
- Master network routing mechanisms, network security controls (Security Groups, Network ACLs), and practice deploying Multi-AZ network infrastructure on AWS.

### Tasks to be carried out this week:
| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Monday | - Study Amazon VPC virtual network architecture <br> - Learn IP CIDR block planning <br> - Segment Public Subnets and Private Subnets | 09/28/2026 | 09/28/2026 | <https://cloudjourney.awsfcaj.com/> |
| Tuesday | - Learn network routing mechanisms via Route Tables <br> - Study the roles of Internet Gateway (IGW) and NAT Gateway for resources in Private Subnets | 09/29/2026 | 09/29/2026 | <https://cloudjourney.awsfcaj.com/> |
| Wednesday | - **[Onsite at AWS Office – Floor 26]** Work at the AWS office <br> - Conduct in-depth study on Multi-AZ network design <br> - Differentiate between Security Groups (Stateful) and Network ACLs (Stateless) | 09/30/2026 | 09/30/2026 | <https://cloudjourney.awsfcaj.com/> |
| Thursday | - **Practice:** <br>&emsp; + Deploy a Multi-AZ VPC infrastructure in the Singapore Region (`ap-southeast-1`) <br>&emsp; + Configure Route Tables, IGW, and NAT Gateway | 10/01/2026 | 10/01/2026 | <https://cloudjourney.awsfcaj.com/> |
| Friday | - **Practice:** <br>&emsp; + Configure VPC Peering connections between VPCs <br>&emsp; + Test internal traffic routing across Subnets | 10/02/2026 | 10/02/2026 | <https://cloudjourney.awsfcaj.com/> |
| Saturday | - Draw VPC network architecture diagrams using Draw.io <br> - Summarize Week 2 learning and hands-on lab outcomes | 10/03/2026 | 10/03/2026 | <https://cloudjourney.awsfcaj.com/> |

### Week 2 Achievements:

- Mastered Amazon VPC architecture and how to allocate CIDR IP blocks effectively across network tiers.
- Understood packet routing flows through Route Tables, Internet Gateways (for Public Subnets), and NAT Gateways (for outbound Internet access from Private Subnets).
- Distinguished between two network security layers: Security Groups (instance-level stateful filtering) and Network ACLs (subnet-level stateless filtering).
- Successfully deployed a Multi-AZ VPC infrastructure in `ap-southeast-1` and established private connectivity between two VPCs using VPC Peering.
- Completed clear VPC network architecture diagrams in Draw.io for technical documentation.