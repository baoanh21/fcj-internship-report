---
title: "Week 5 Worklog"
date: 2026-10-19
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

### Week 5 Objectives:

- Understand managed AWS database services across relational (Amazon RDS, Aurora) and non-relational (Amazon DynamoDB, MongoDB Atlas) architectures.
- Practice deploying databases inside Private Subnets, configuring automated backups, and executing Point-in-Time Recovery.

### Tasks to be carried out this week:
| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Monday | - Study an overview of AWS managed database services: Amazon RDS, Amazon Aurora, and Amazon DynamoDB | 10/19/2026 | 10/19/2026 | <https://cloudjourney.awsfcaj.com/> |
| Tuesday | - Learn High Availability architecture (Multi-AZ Deployment) and read scaling (Read Replicas) on Amazon RDS | 10/20/2026 | 10/20/2026 | <https://cloudjourney.awsfcaj.com/> |
| Wednesday | - **Practice:** <br>&emsp; + Launch a relational database inside a Private Subnet <br>&emsp; + Configure Security Groups to allow secure connections exclusively from EC2 application servers | 10/21/2026 | 10/21/2026 | <https://cloudjourney.awsfcaj.com/> |
| Thursday | - Study NoSQL databases (Amazon DynamoDB and MongoDB Atlas on AWS infrastructure) <br> - Learn primary key modeling: Partition Key and Sort Key | 10/22/2026 | 10/22/2026 | <https://cloudjourney.awsfcaj.com/> |
| Friday | - **[Onsite at AWS Office – Floor 26]** Work at the AWS office <br> - **Practice:** Configure Automated Backups and perform Point-in-Time Recovery (PITR) on Amazon RDS | 10/23/2026 | 10/23/2026 | <https://cloudjourney.awsfcaj.com/> |
| Saturday | - Evaluate trade-offs between relational (SQL) and NoSQL databases for e-commerce workloads <br> - Summarize Week 5 logs | 10/24/2026 | 10/24/2026 | <https://cloudjourney.awsfcaj.com/> |

### Week 5 Achievements:

- Understood architectural differences between relational databases (RDS/Aurora) and NoSQL stores (DynamoDB/MongoDB Atlas) along with their ideal use cases.
- Mastered Multi-AZ Deployment (automated failover for high availability) and Read Replicas (offloading read-heavy traffic).
- Successfully deployed an isolated database inside a Private Subnet with strict access control via Security Group referencing.
- Practiced configuring automated backups and restoring database state to an exact timestamp using Point-in-Time Recovery (PITR).
- Evaluated document-oriented NoSQL storage (MongoDB Atlas) for flexible e-commerce product catalogs and order schemas.