---
title: "Week 4 Worklog"
date: 2026-10-12
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

### Week 4 Objectives:

- Master core AWS storage services including Amazon EBS (Block Storage), Amazon EFS (File Storage), and Amazon S3 (Object Storage).
- Practice S3 data lifecycle management, EBS volume expansion, and high-performance static asset delivery via Amazon CloudFront.

### Tasks to be carried out this week:
| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Monday | - Study Amazon EBS block storage solutions <br> - Differentiate volume types (`gp3`, `io2`) and EBS Snapshot backup mechanisms | 10/12/2026 | 10/12/2026 | <https://cloudjourney.awsfcaj.com/> |
| Tuesday | - **Practice:** <br>&emsp; + Attach an additional EBS volume to an EC2 instance <br>&emsp; + Extend Linux file system partitions <br>&emsp; + Restore data from an EBS Snapshot | 10/13/2026 | 10/13/2026 | <https://cloudjourney.awsfcaj.com/> |
| Wednesday | - Study Amazon S3 object storage: Buckets, Objects, Versioning, Bucket Policies, and Block Public Access settings | 10/14/2026 | 10/14/2026 | <https://cloudjourney.awsfcaj.com/> |
| Thursday | - Learn S3 Storage Classes (Standard, Intelligent-Tiering, Glacier) <br> - Configure S3 Lifecycle Rules to automate storage class transitions and object expiration | 10/15/2026 | 10/15/2026 | <https://cloudjourney.awsfcaj.com/> |
| Friday | - **[Onsite at AWS Office – Floor 26]** Work at the AWS office <br> - **Practice:** Host static assets on Amazon S3 integrated with Amazon CloudFront CDN | 10/16/2026 | 10/16/2026 | <https://cloudjourney.awsfcaj.com/> |
| Saturday | - Compare technical specs, latency, and pricing across EBS, EFS, and S3 <br> - Summarize Week 4 knowledge | 10/17/2026 | 10/17/2026 | <https://cloudjourney.awsfcaj.com/> |

### Week 4 Achievements:

- Distinguished between EBS volume types (`gp3`, `io2`) and successfully attached volumes, extended Linux partitions without downtime, and restored volumes from Snapshots.
- Mastered Amazon S3 governance and security controls including Versioning, Bucket Policies, and Block Public Access.
- Learned how to optimize long-term storage costs using S3 Storage Classes and automated S3 Lifecycle Rules.
- Successfully integrated Amazon S3 with Amazon CloudFront to deliver static content securely with low latency.
- Established clear selection criteria comparing EBS, EFS, and S3 for different web application tiers.