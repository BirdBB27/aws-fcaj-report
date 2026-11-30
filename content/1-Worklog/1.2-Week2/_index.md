---
title: "Week 2 Worklog"
date: 2026-09-28
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

### Week 2 Objectives:

* Gain an in-depth understanding of Amazon VPC architecture and how to isolate Public and Private Subnets for data systems.
* Practice configuring Route Tables, NAT Gateways, Security Groups, Network ACLs, VPC Peering, and secure instance access using AWS Systems Manager Session Manager.

### Tasks to be carried out this week:
| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | Study Amazon VPC architecture: CIDR blocks, Public/Private Subnets, Route Tables, Internet Gateway (IGW), and NAT Gateway | 09/28/2026 | 09/28/2026 | <https://000003.awsfcaj.com/> |
| 3 | **Practice:** Design and provision a custom Multi-AZ VPC, configure Security Groups / Network ACLs, and monitor traffic using VPC Flow Logs | 09/29/2026 | 09/29/2026 | <https://000092.awsfcaj.com/>, <https://000074.awsfcaj.com/> |
| 5 | Explore multi-network connectivity using VPC Peering, centralized routing with AWS Transit Gateway, and hybrid DNS with Amazon Route 53 | 10/01/2026 | 10/01/2026 | <https://000019.awsfcaj.com/>, <https://000020.awsfcaj.com/>, <https://000010.awsfcaj.com/> |
| 6 | **Practice:** Manage and connect to EC2 instances in Private Subnets securely via AWS Systems Manager Session Manager without opening port 22 | 10/02/2026 | 10/02/2026 | <https://000031.awsfcaj.com/>, <https://000058.awsfcaj.com/> |

### Week 2 Achievements:

* Designed and deployed an enterprise-ready Multi-AZ VPC network topology separating public-facing tiers from private data tiers.
* Mastered traffic filtering using Security Groups and Network ACLs, along with network auditing via VPC Flow Logs.
* Configured cross-VPC communication using VPC Peering and AWS Transit Gateway.
* Accessed private EC2 instances securely using AWS Systems Manager Session Manager without exposing SSH ports or relying on Bastion Hosts.
