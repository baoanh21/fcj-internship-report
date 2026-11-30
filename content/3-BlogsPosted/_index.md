---
title: "Blogs Posted"
date: 2026-11-30
weight: 3
chapter: false
pre: " <b> 3. </b> "
---

This section lists and introduces the technical blogs our team posted to [AWS Study Group](https://www.facebook.com/groups/awsstudygroupfcj) based on our hands-on AWS implementation experiences.

### [Blog 1 - We Closed Port 22 and Still Connected to Our Server Smoothly](3.1-Blog1/)
- **Published Post:** [View on AWS Study Group (Facebook)](https://www.facebook.com/groups/660548818043427/?multi_permalinks=2352733262158299&hoisted_section_header_type=recently_seen&locale=vi_VN)
- **Summary:** This blog shares our team's transition from sharing `.pem` SSH keys and leaving inbound port `22` open to using **AWS Systems Manager Session Manager**. It covers how outbound SSM Agent connections improve security, configuring the `AmazonSSMManagedInstanceCore` IAM role, auditing sessions via CloudTrail and S3/CloudWatch Logs, and key caveats around SSH tunneling and private subnets.

### [Blog 2 - Order Confirmation Emails Worked on My Machine, But Went Silent for Customers](3.2-Blog2/)
- **Published Post:** [View on AWS Study Group (Facebook)](https://www.facebook.com/groups/660548818043427/?multi_permalinks=2353316268766665&hoisted_section_header_type=recently_seen&locale=vi_VN)
- **Summary:** This blog explores real-world lessons learned when integrating **Amazon SES** for transactional order confirmation emails. It explains the default SES Sandbox restrictions, steps to prepare for Production Access, tracking bounce and complaint events via Configuration Sets and Amazon SNS, and isolating email calls with `try/catch` blocks so checkout flows remain resilient.

### [Blog 3 - AWS Cost Optimization – How to Save Costs Effectively on AWS](3.3-Blog3/)
- **Published Post:** [View on AWS Study Group (Facebook)](https://www.facebook.com/groups/awsstudygroupfcj/posts/2352451235519835?locale=vi_VN)
- **Summary:** This blog provides a practical FinOps guide to identifying hidden cloud waste and optimizing AWS spending. It walks through cost visibility tools (**Cost Explorer**, **Budgets**, **Cost Anomaly Detection**), rightsizing with **Compute Optimizer** and **Cost Optimization Hub**, compute/storage/networking best practices, and automating off-hours EC2 schedules using **EventBridge Scheduler**, **Step Functions**, and **Lambda**.