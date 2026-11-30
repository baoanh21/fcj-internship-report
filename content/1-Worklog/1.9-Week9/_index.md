---
title: "Week 9 Worklog"
date: 2026-11-16
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

### Week 9 Objectives:

- Deploy the ProShop v2 codebase onto AWS EC2 (`ap-southeast-1`), run end-to-end integration tests with AWS services, and monitor operations via CloudWatch.
- Author the comprehensive **Operational Runbook** covering system administration and incident troubleshooting procedures.

### Tasks to be carried out this week:
| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Monday | - Collaborate on deploying ProShop v2 source code to AWS EC2 (`ap-southeast-1`) <br> - Verify environment variables (`.env`) and Nginx virtual host configuration | 11/16/2026 | 11/16/2026 | <https://cloudjourney.awsfcaj.com/> |
| Tuesday | - Execute integration testing across core flows: user registration, product image uploads to Amazon S3, and confirmation emails via Amazon SES | 11/17/2026 | 11/17/2026 | <https://cloudjourney.awsfcaj.com/> |
| Wednesday | - Monitor server metrics on **Amazon CloudWatch Metrics** <br> - Inspect PM2 and Nginx logs to resolve runtime or proxy issues | 11/18/2026 | 11/18/2026 | <https://docs.aws.amazon.com/> |
| Thursday | - Author the **Operational Runbook** for ProShop v2 (startup/shutdown procedures, health checks, backup, and recovery steps) | 11/19/2026 | 11/19/2026 | <https://cloudjourney.awsfcaj.com/> |
| Friday | - **[Onsite at AWS Office – Floor 26]** Work at the AWS office <br> - Review ProShop v2 deployment progress with the team, audit running resources, and optimize operational spend (FinOps) | 11/20/2026 | 11/20/2026 | <https://cloudjourney.awsfcaj.com/> |
| Saturday | - Consolidate integration test results <br> - Finalize the Operational Runbook for internal team sign-off | 11/21/2026 | 11/21/2026 | <https://cloudjourney.awsfcaj.com/> |

### Week 9 Achievements:

- Successfully deployed ProShop v2 onto an AWS EC2 production environment in `ap-southeast-1`.
- Verified end-to-end AWS integrations: uploading product images to S3 Buckets and sending transactional emails via Amazon SES.
- Monitored CPU, memory, and network metrics through Amazon CloudWatch and resolved Nginx reverse-proxy configuration edge cases.
- Completed a comprehensive **Operational Runbook** documenting PM2/Nginx management commands, incident troubleshooting playbooks, and periodic maintenance checklists.
- Conducted an onsite resource audit with the team at the AWS office to terminate unused test instances and minimize cloud spend.