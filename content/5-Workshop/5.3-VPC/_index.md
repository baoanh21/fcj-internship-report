---
title: "Network Configuration (Default VPC & Security Group)"
date: 2026-11-29
weight: 3
chapter: false
pre: " <b> 5.3. </b> "
---

## Using Default VPC and Security Group

To deploy cleanly within the **AWS Free Tier** in `ap-southeast-1`, ProShop v2 uses the **Default VPC (`172.31.0.0/16`)**, which already includes Public Subnets, an Internet Gateway, and a default route (`0.0.0.0/0 -> igw`).

Configure the **Security Group** attached to `ProShop-v2-Server` as follows:

1. **Inbound Rules:**
   - **HTTP (TCP `80`)** from `0.0.0.0/0` for public web access via Nginx Reverse Proxy.
   - **HTTPS (TCP `443`)** from `0.0.0.0/0` for future TLS/SSL enablement.
   - Avoid exposing SSH port `22` to the internet; manage the instance via **AWS Systems Manager Session Manager**.
2. **Outbound Rules:**
   - Allow outbound HTTPS (`443`) for AWS S3, SES, and SSM endpoints, plus MongoDB Atlas connectivity.

> **Production Note:** For multi-tier production scaling, provision a dedicated Custom VPC (e.g., `10.0.0.0/16`) placing an Application Load Balancer in Public Subnets and EC2 instances in Private Subnets.
