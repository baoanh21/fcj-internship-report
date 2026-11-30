---
title: "Week 8 Worklog"
date: 2026-11-09
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

### Week 8 Objectives:

- Design the ProShop v2 deployment architecture diagram using standard AWS Architecture Icons.
- Research Amazon SES integration, least-privilege security via AWS IAM Roles, and production Node.js process management with PM2 and Nginx.

### Tasks to be carried out this week:
| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Monday | - Design the ProShop v2 AWS deployment architecture diagram in **Draw.io** using official AWS Architecture Icons | 11/09/2026 | 11/09/2026 | <https://cloudjourney.awsfcaj.com/> |
| Tuesday | - Study transactional email service **Amazon SES** (Simple Email Service), email/domain identity verification, and Sandbox rules | 11/10/2026 | 11/10/2026 | <https://docs.aws.amazon.com/> |
| Wednesday | - Collaborate on configuring least-privilege **IAM Roles** and **Policies** granting EC2 secure access to Amazon S3 and Amazon SES | 11/11/2026 | 11/11/2026 | <https://docs.aws.amazon.com/> |
| Thursday | - Study production Node.js deployment workflows on EC2 using **PM2** process manager and **Nginx** as a Reverse Proxy | 11/12/2026 | 11/12/2026 | <https://docs.aws.amazon.com/> |
| Friday | - Audit secure connectivity and permissions across EC2, Amazon S3, Amazon SES, and the MongoDB Atlas cluster | 11/13/2026 | 11/13/2026 | <https://cloudjourney.awsfcaj.com/> |
| Saturday | - Update system architecture design documentation <br> - Standardize environment configuration guidelines for the team | 11/14/2026 | 11/14/2026 | <https://cloudjourney.awsfcaj.com/> |

### Week 8 Achievements:

- Completed the ProShop v2 system architecture diagram in Draw.io illustrating end-to-end traffic from clients through Nginx to EC2 services, S3 media storage, SES email delivery, and MongoDB Atlas.
- Mastered Amazon SES verification and API integration workflows for automated transactional emails.
- Eliminated hardcoded IAM credentials in source code by attaching an **IAM Role** directly to the EC2 instance.
- Understood how **Nginx Reverse Proxy** forwards HTTP/HTTPS traffic to internal Node.js ports and how **PM2** keeps processes alive with automatic restarts.
- Delivered standardized architecture documentation and environment setup templates for the entire team.