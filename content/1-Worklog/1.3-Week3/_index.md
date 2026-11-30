---
title: "Week 3 Worklog"
date: 2026-10-05
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

### Week 3 Objectives:

- Master core concepts of Amazon EC2 virtual servers, Instance Type families, AMIs, and cost-optimization pricing models.
- Practice launching Linux EC2 instances, automating setup with User Data, connecting securely via SSH / AWS Systems Manager (Session Manager), and creating Custom AMIs.

### Tasks to be carried out this week:
| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Monday | - Study Amazon EC2 virtual server service <br> - Classify Instance Types (`t2`/`t3`, `m5`, `c5`, etc.) <br> - Learn about Amazon Machine Images (AMIs) and Key Pairs | 10/05/2026 | 10/05/2026 | <https://cloudjourney.awsfcaj.com/> |
| Tuesday | - **Practice:** <br>&emsp; + Launch a Linux EC2 instance <br>&emsp; + Connect remotely via SSH <br>&emsp; + Configure Security Groups to allow required service ports | 10/06/2026 | 10/06/2026 | <https://cloudjourney.awsfcaj.com/> |
| Wednesday | - Research EC2 pricing models: On-Demand, Reserved Instances, Spot Instances, and Savings Plans for operational cost optimization | 10/07/2026 | 10/07/2026 | <https://cloudjourney.awsfcaj.com/> |
| Thursday | - **Practice:** <br>&emsp; + Write User Data Bash scripts to automate web server installation (Nginx/Node.js) upon EC2 instance boot | 10/08/2026 | 10/08/2026 | <https://cloudjourney.awsfcaj.com/> |
| Friday | - **[Onsite at AWS Office – Floor 26]** Work at the AWS office <br> - **Practice:** Connect securely to instances via AWS Systems Manager (Session Manager) without opening SSH ports <br> - Troubleshoot and verify EC2 lab configurations | 10/09/2026 | 10/09/2026 | <https://cloudjourney.awsfcaj.com/> |
| Saturday | - **Practice:** Create a Custom AMI to package and back up server configurations <br> - Consolidate Week 3 study notes and lab logs | 10/10/2026 | 10/10/2026 | <https://cloudjourney.awsfcaj.com/> |

### Week 3 Achievements:

- Understood the characteristics of EC2 Instance Type families to match compute sizing with workload requirements.
- Successfully launched Linux EC2 instances and controlled inbound/outbound access via Key Pairs and Security Groups.
- Distinguished between EC2 purchasing options (On-Demand, Reserved, Spot, Savings Plans) for cloud cost optimization.
- Automated Nginx/Node.js environment provisioning at instance launch using EC2 User Data scripts.
- Configured AWS Systems Manager (Session Manager) with an IAM Role for secure shell access without exposing port 22, and created reusable Custom AMIs.