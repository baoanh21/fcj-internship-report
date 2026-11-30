---
title: "Overview and architecture"
date: 2026-11-29
weight: 1
chapter: false
pre: " <b> 5.1. </b> "
---

## Goal

This guide covers the planned deployment of the ProShop v2 MERN application described in the report. The design separates the web entry point, application runtime, and data/integration services.

> **Current status:** AWS integration and live deployment are not yet complete. Treat the architecture and steps below as preparation until the resources are configured and verified.

{{< asset-image src="images/proshop/arch-diagram.png" alt="ProShop v2 AWS architecture" >}}

### Three-tier architecture

1. **Presentation and reverse proxy:** Nginx on an Ubuntu EC2 instance accepts web traffic on ports 80/443, serves the React production build, and forwards `/api/*` requests to Express on `127.0.0.1:5000`.
2. **Application:** Node.js 18 and Express run under PM2. The application uses an EC2 IAM role to call AWS services; it does not need static AWS access keys.
3. **Storage and integrations:** S3 stores product images, SES sends order email, and MongoDB Atlas stores application data over TLS/SRV. The report describes public `s3:GetObject` access for product images and restricts writes to the EC2 role.

The documented region is Asia Pacific (Singapore), `ap-southeast-1`. Administrators connect through Systems Manager Session Manager; inbound SSH port 22 is not required.

{{< asset-image src="images/proshop/erd-diagram.png" alt="ProShop v2 database ERD" >}}

The ERD shows the three main collections (`users`, `products`, `orders`) and embedded review, order-item, shipping-address, and payment-result documents.

> Application Load Balancer, Auto Scaling, CloudFront and Bedrock are future directions or workshop topics elsewhere; they are not part of the described single-EC2 ProShop deployment.
