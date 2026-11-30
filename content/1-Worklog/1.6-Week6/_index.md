---
title: "Week 6 Worklog"
date: 2026-10-26
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

### Week 6 Objectives:

- Master load balancing (Elastic Load Balancing), auto-scaling (EC2 Auto Scaling), and system observability/auditing (Amazon CloudWatch, AWS CloudTrail).
- Consolidate core AWS infrastructure knowledge and finalize the team project topic direction.

### Tasks to be carried out this week:
| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Monday | - Study Elastic Load Balancing: Application Load Balancer (ALB), Network Load Balancer (NLB), and Health Check mechanisms | 10/26/2026 | 10/26/2026 | <https://cloudjourney.awsfcaj.com/> |
| Tuesday | - Research Amazon EC2 Auto Scaling: Launch Templates, Auto Scaling Groups, and Scaling Policies | 10/27/2026 | 10/27/2026 | <https://cloudjourney.awsfcaj.com/> |
| Wednesday | - **Practice:** <br>&emsp; + Configure an ALB to distribute incoming traffic across multiple EC2 instances in different Availability Zones <br>&emsp; + Test automated Health Check failover | 10/28/2026 | 10/28/2026 | <https://cloudjourney.awsfcaj.com/> |
| Thursday | - Study system monitoring with Amazon CloudWatch (Metrics, Logs, Alarms, Dashboards) and API auditing with AWS CloudTrail | 10/29/2026 | 10/29/2026 | <https://cloudjourney.awsfcaj.com/> |
| Friday | - **[Onsite at AWS Office – Floor 26]** Work at the AWS office <br> - **Practice:** Create a CloudWatch Alarm sending notifications via Amazon SNS <br> - Meet with team members to align on the capstone project direction | 10/30/2026 | 10/30/2026 | <https://cloudjourney.awsfcaj.com/> |
| Saturday | - Consolidate all core infrastructure knowledge (VPC, EC2, S3, RDS, ELB, Auto Scaling, CloudWatch) ahead of project implementation | 10/31/2026 | 10/31/2026 | <https://cloudjourney.awsfcaj.com/> |

### Week 6 Achievements:

- Differentiated between Application Load Balancer (Layer 7) and Network Load Balancer (Layer 4) in distributed architectures.
- Successfully configured an ALB with Target Groups to distribute traffic across multiple Availability Zones and reroute traffic around unhealthy instances.
- Understood how to configure Launch Templates and Auto Scaling Policies to dynamically scale compute capacity based on CPU/network utilization.
- Set up CloudWatch Alarms integrated with Amazon SNS to trigger real-time alerts when metrics breach defined thresholds.
- Completed the 6-week foundational training phase and aligned with the team to deploy the **ProShop v2** e-commerce platform on AWS.