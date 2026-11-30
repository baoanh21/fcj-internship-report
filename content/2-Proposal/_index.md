---
title: "Proposal"
date: 2024-01-01
weight: 2
chapter: false
pre: " <b> 2. </b> "
---

# ProShop v2 — E-Commerce Platform on AWS
## Deploying a MERN Stack E-Commerce Platform Integrated with Amazon EC2, Amazon S3, and Amazon SES

---

### 1. Executive Summary

**ProShop v2** is a full-featured e-commerce platform built on the **MERN Stack** (MongoDB, Express.js, React 18 + Redux Toolkit, Node.js 18), providing end-to-end online retail capabilities: product catalog and search, customer reviews, shopping cart, PayPal checkout workflow, and an administrative dashboard for managing products, users, and orders.

This proposal outlines the migration of ProShop v2 from a local development environment (`localhost`) to **Amazon Web Services (AWS)** in the **Asia Pacific (Singapore) — `ap-southeast-1`** region. The architecture combines **Amazon EC2** to host the web application, **Amazon S3** to store and serve product images, **Amazon SES** to send automated order confirmation emails, and **AWS IAM** to enforce secure, credential-free access control. The entire solution is optimized to operate within the **AWS Free Tier** during the workshop/demo phase while maintaining low, predictable costs in production.

---

### 2. Problem Statement

#### What’s the Problem?
ProShop v2 currently runs exclusively on a local workstation (`localhost:3000` and `localhost:5000`), presenting three key limitations that prevent production readiness:
- **Lack of Public Application Hosting:** The application cannot be accessed over the Internet 24/7; all session states and runtime processes depend entirely on the developer's local machine.
- **Local Product Image Storage (`uploads/` via `multer.diskStorage`):** Media files are tightly coupled to the server's local disk, risking data loss during instance replacement or scaling while consuming EBS storage and compute bandwidth.
- **No Automated Transactional Notifications:** When customers place an order (`POST /api/orders`) or complete payment (`PUT /api/orders/:id/pay`), the system does not dispatch confirmation emails, diminishing user experience and transaction trust.

#### The Solution
The application is re-architected for AWS using three core cloud services:
- Deploy the full-stack web application (Express REST API + static React `frontend/build`) onto an Ubuntu LTS **Amazon EC2** instance using **Nginx** as a Reverse Proxy and **PM2** for process management.
- Replace local disk uploads in `backend/routes/uploadRoutes.js` with **Amazon S3** via AWS SDK v3 (`@aws-sdk/client-s3`), returning public HTTPS image URLs directly from S3.
- Integrate **Amazon SES** (`@aws-sdk/client-ses`) into `backend/controllers/orderController.js` to automatically send HTML order confirmation emails upon order creation/payment.
- Connect to **MongoDB Atlas** over encrypted TLS/SRV and attach an **IAM Role** directly to the EC2 instance to authenticate S3 and SES API calls securely.

#### Goals & Scope
- **In-Scope:** Integrating S3 (product image upload) and SES (order confirmation emails) into the backend codebase; provisioning the S3 Bucket, SES Identity, IAM Role, VPC Security Group, and Ubuntu EC2 instance with PM2 and Nginx; adapting JWT cookie settings for deployment and conducting end-to-end (E2E) testing.
- **Out-of-Scope:** Configuring Multi-AZ Auto Scaling / Application Load Balancer, deploying CloudFront CDN / AWS WAF, migrating the database from MongoDB Atlas to Amazon DocumentDB, and building an automated CI/CD pipeline.

#### Benefits and Return on Investment (ROI)
This architecture decouples stateless compute (EC2) from media storage (S3) and transactional messaging (SES), increasing image durability to `99.999999999%` (11 nines), automating order notifications, and enabling future scalability. During the first 12 months, the entire infrastructure fits within the **AWS Free Tier** at an estimated cost of **\$0.00/month** (and approximately **\$12.36/month** post-Free Tier), eliminating upfront physical server expenses.

---

### 3. Solution Architecture

The platform implements a cloud web architecture on **AWS Cloud (`ap-southeast-1`)** with clear separation across compute, static object storage, transactional email, and database tiers. Incoming traffic from shoppers and administrators routes through **Nginx Reverse Proxy** on **Amazon EC2** (deployed inside a **Public Subnet** of an **Amazon VPC**) to the **Node.js / Express** application managed by **PM2** in production mode (`NODE_ENV=production`, serving both the REST API and static `frontend/build` assets). When an Admin uploads a product image, the backend leverages its **IAM Role** and **AWS SDK v3** to upload the file directly to **Amazon S3** and returns the public URL to the browser; when a customer places an order, the backend persists the record in **MongoDB Atlas** and triggers **Amazon SES** to deliver an HTML confirmation email to the customer's inbox.

![ProShop v2 AWS Architecture](/images/2-Proposal/aws_proshop_architecture.jpg)

#### Detailed Business Flows (S3 Image Upload & SES Email Delivery)

```mermaid
sequenceDiagram
    actor User as Users / Admin
    participant EC2 as Amazon EC2 (Nginx + Express)
    participant S3 as Amazon S3 (Product Images)
    participant DB as MongoDB Atlas (proshop)
    participant SES as Amazon SES (Order Emails)

    Note over User,S3: Flow 1 - Admin Uploads Product Image to S3
    User->>EC2: 1. POST /api/upload (multipart/form-data)
    EC2->>S3: 2. PutObjectCommand (AWS SDK v3 + IAM Role)
    S3-->>EC2: Returns 200 OK
    EC2-->>User: 3. Returns Public S3 Image URL

    Note over User,SES: Flow 2 - Customer Places Order & Receives Confirmation Email
    User->>EC2: 1. POST /api/orders (order details)
    EC2->>DB: 2. Save Order Record (TLS / MongoDB SRV)
    DB-->>EC2: Returns createdOrder
    EC2->>SES: 3. SendEmailCommand (HTML Order Receipt)
    SES-->>User: Delivers Email to Customer Inbox
    EC2-->>User: 201 Created (order details)
```

#### AWS Services Used
- **Amazon EC2:** Ubuntu LTS virtual server (`t3.micro` / `t2.micro`) hosting the ProShop v2 application stack (Nginx + Node.js/Express + PM2 + React build).
- **Amazon S3:** Centralized object storage (`1 bucket`) for all product images, served directly via public HTTPS URLs in place of the local `uploads/` folder.
- **Amazon SES:** Transactional email service automatically delivering order and payment confirmation emails upon checkout.
- **AWS IAM:** An **IAM Role (Instance Profile)** attached directly to EC2 following the *Least Privilege* principle, granting `s3:PutObject` and `ses:SendEmail` permissions without hardcoded `Access Keys`.
- **Amazon VPC & Security Group:** Network isolation and stateful firewall rules restricting inbound access strictly to required ports (`80` HTTP, `443` HTTPS, and `22` SSH restricted to admin IP).
- **AWS Budgets & Amazon CloudWatch:** Basic EC2 resource monitoring and automated budget alerts to prevent unexpected charges.

#### Component Design
- **Presentation & Reverse Proxy Tier:** **Nginx** on EC2 handles incoming HTTP/HTTPS requests (ports `80`/`443`), enforces upload size limits (`client_max_body_size 10M`), and proxies traffic to Express at `127.0.0.1:5000`.
- **Application Tier (Backend & Frontend Build):** **Node.js 18 + Express.js** supervised by **PM2** (auto-restarting on failure), serving `/api/products`, `/api/users`, `/api/orders`, `/api/upload`, and the compiled React UI from `frontend/build`.
- **Static Object Storage Tier:** **Amazon S3 Bucket** configured with a *Bucket Policy* permitting public read access (`s3:GetObject`) for fast image delivery while restricting write permissions (`s3:PutObject`) exclusively to the EC2 IAM Role.
- **Transactional Email Tier:** `backend/utils/sendEmail.js` integrates `@aws-sdk/client-ses` to dispatch formatted HTML receipts (order ID, itemized products, shipping address, total amount), wrapped in `try/catch` blocks so email failures never block order creation.
- **Database Tier:** **MongoDB Atlas** (`proshop` database) stores users, products, reviews, and orders, allowing connections solely from the EC2 IP address over TLS/SRV.
- **Security & Identity Tier:** Authenticates users via **JWT HTTP-only Cookies** (configurable via `COOKIE_SECURE` for HTTP/HTTPS flexibility) combined with **IAM Role** authentication for all AWS SDK calls.

#### AWS Well-Architected Framework Alignment
- **Security:** Uses an EC2 IAM Role instead of static IAM User credentials; enforces public-read / private-write separation on S3; locks down Security Group ports.
- **Reliability:** Stores product media on S3 (`99.999999999%` durability), leverages PM2 for automatic process recovery, and isolates SES email errors from core checkout transactions.
- **Performance Efficiency:** Deploys in `ap-southeast-1` (Singapore) for low latency across Vietnam and offloads static image delivery directly to S3.
- **Cost Optimization:** Maximizes AWS Free Tier allocations (`t3.micro`, 5 GB S3, 3,000 SES emails/month) alongside MongoDB Atlas M0 free tier.

---

### 4. Technical Implementation

#### Implementation Phases
The project spans two tracks—**integrating AWS services into the application codebase** and **provisioning AWS cloud infrastructure**—across four phases:
1. **Architecture Design & AWS Resource Provisioning:** Create the S3 Bucket and Bucket Policy, verify the sender Email Identity in Amazon SES, configure the Least-Privilege IAM Policy/Role for EC2, and set up an AWS Budgets Alert.
2. **Backend Integration for S3 & SES:** Install `@aws-sdk/client-s3` and `@aws-sdk/client-ses`; refactor `backend/routes/uploadRoutes.js` from `multer.diskStorage` to `multer.memoryStorage()` + `PutObjectCommand`; implement `backend/utils/sendEmail.js` and hook it into `backend/controllers/orderController.js`; parameterize `COOKIE_SECURE` in `backend/utils/generateToken.js`.
3. **Amazon EC2 Provisioning & Deployment:** Launch an Ubuntu EC2 instance with the IAM Role attached, configure Security Group rules (`22`, `80`, `443`), whitelist the EC2 IP in MongoDB Atlas Network Access, install Node.js 18, Git, PM2, and Nginx, configure `.env`, build `frontend/build`, and launch with PM2 + Nginx Reverse Proxy.
4. **End-to-End (E2E) Testing & Verification:** Validate user authentication, Admin product image uploads to S3, customer checkout with SES confirmation emails, PM2/Nginx logs, and security posture.

#### Technical Requirements
- **ProShop v2 Application:** Node.js `v18.x`, Express 4, Mongoose 7, React 18 (Create React App static build), and Multer (in-memory storage, `jpg/jpeg/png/webp` validation, `5 MB` file size cap).
- **AWS SDK v3 Integration:** `@aws-sdk/client-s3` (uploading image buffers with proper `ContentType` headers) and `@aws-sdk/client-ses` (sending UTF-8 HTML emails).
- **EC2 Server Environment:** Ubuntu 22.04/24.04 LTS configured with a `2 GB Swap` file to prevent out-of-memory errors during React builds on `1 GB RAM` instances, PM2 (`pm2 startup` + `pm2 save`), and Nginx Reverse Proxy.

---

### 5. Timeline & Milestones

| Phase | Timeline | Key Activities | Milestone Deliverable |
| --- | --- | --- | --- |
| **Phase 1: AWS Setup** | Day 1 | Create S3 Bucket, verify SES Identity, configure Least-Privilege IAM Role, enable AWS Budgets. | S3, SES, and IAM infrastructure ready. |
| **Phase 2: Backend Integration** | Day 2 | Implement S3 (`uploadRoutes.js`) and SES (`sendEmail.js`, `orderController.js`) integrations, update `generateToken.js`, and test locally. | S3 uploads and SES emails verified locally. |
| **Phase 3: EC2 Deployment** | Day 3 | Provision Ubuntu EC2, configure Swap/Node/PM2/Nginx, whitelist IP on MongoDB Atlas, deploy `frontend/build` & backend. | ProShop v2 live via public EC2 IP/domain. |
| **Phase 4: E2E Testing** | Day 4 | Execute full test suite (auth, product + S3 image management, checkout + SES email), audit security & logs. | 100% E2E test cases passed. |
| **Phase 5: Documentation & Demo** | Day 5 | Finalize operational Runbook, presentation slides, and live Workshop walkthrough. | Complete documentation & live demo. |

---

### 6. Budget Estimation

Costs are estimated using **Asia Pacific (Singapore) — `ap-southeast-1`** pricing (verifiable via the [AWS Pricing Calculator](https://calculator.aws/)), assuming **24/7 operation (730 hours/month)** with ~5 GB of product images and 3,000 confirmation emails/month during the Free Tier period (scaling to 10 GB storage and 5,000 emails/month post-Free Tier).

#### Infrastructure Costs

| Service | Configuration / Estimated Usage | AWS Free Tier (First 12 Months) | Post-Free Tier (On-Demand / Month) |
| --- | --- | --- | --- |
| **Amazon EC2** | 1 × `t3.micro` (2 vCPU, 1 GB RAM, Linux, 730 hrs/month) | \$0.00 *(750 free hrs/month)* | ~\$9.64 *(\$0.0132/hr)* |
| **Amazon EBS** | 20 GB `gp3` volume attached to EC2 | \$0.00 *(30 GB free/month)* | ~\$1.92 *(\$0.096/GB)* |
| **Amazon S3 (Standard)** | 5 GB storage (10 GB post-Free Tier), 20,000 GET, 2,000 PUT | \$0.00 *(5 GB + 20k GET + 2k PUT free)* | ~\$0.30 |
| **Amazon SES** | 3,000 emails/month (5,000 emails post-Free Tier) | \$0.00 *(3,000 free emails/month)* | ~\$0.50 *(\$0.10 / 1,000 emails)* |
| **Data Transfer Out** | Outbound Internet traffic < 100 GB/month | \$0.00 *(100 GB free/month)* | \$0.00 |
| **IAM / VPC / Security Group** | Identity management & networking | \$0.00 | \$0.00 |
| **MongoDB Atlas** | M0 Shared Cluster (512 MB, perpetual free tier) | \$0.00 | \$0.00 |
| **Domain + SSL (Optional)** | `.com` domain (~\$12/yr) + Let's Encrypt SSL (\$0) | ~\$1.00 *(if domain purchased)* | ~\$1.00 |

#### Total Estimation
- **Within AWS Free Tier (First 12 Months):** **\$0.00/month** (**\$0.00/year**, or ~\$12/year if registering a custom domain).
- **Post-Free Tier (On-Demand):** **~\$12.36/month** (**~\$148.32/year** excluding optional domain).

---

### 7. Risk Assessment

#### Risk Matrix
- **Amazon SES restricted to Sandbox mode** (can only send to verified email addresses): **High** impact, **High** probability (default on new AWS accounts).
- **Authentication cookie failure (`secure: true`) when serving EC2 over plain HTTP:** **High** impact, **Medium** probability.
- **AWS credential exposure or misconfigured S3 Public Write permissions:** **Critical** impact, **Low** probability.
- **EC2 Out-of-Memory (OOM) crash during `npm run build` on a 1 GB RAM instance:** **Medium** impact, **Medium** probability.
- **Connection loss between EC2 and MongoDB Atlas due to IP change or missing whitelist:** **High** impact, **Medium** probability.
- **Exceeding Free Tier limits due to unmonitored resources or oversized uploads:** **Medium** impact, **Low** probability.

#### Mitigation Strategies
- **SES Sandbox:** Pre-verify sender and demo recipient email addresses in SES Identities, and document the *Request Production Access* procedure for production rollout.
- **Cookies & HTTPS:** Externalize `COOKIE_SECURE` as an environment variable in `generateToken.js`; attach a domain and free SSL certificate (Certbot) for HTTPS in production.
- **AWS & S3 Security:** Attach an **IAM Role** directly to EC2 (zero Access Keys stored in `.env`); restrict S3 Bucket Policy to public `s3:GetObject` only and block all external write actions.
- **EC2 Memory Management:** Provision a **2 GB Swap file** prior to building the frontend; cap upload sizes at `5 MB` in both Multer and Nginx.
- **MongoDB Atlas Connectivity:** Allocate an **Elastic IP** to the EC2 instance and whitelist that static IP in MongoDB Atlas *Network Access*.
- **Cost Controls:** Configure an **AWS Budgets Alert** at a \$1.00 threshold and wrap SES calls in `try/catch` blocks so email errors never disrupt order processing.

#### Contingency Plans
- If Amazon SES experiences an outage or an unverified recipient blocks delivery, orders still persist safely in MongoDB Atlas while PM2 logs the error for retry.
- If frontend compilation runs out of memory on EC2, build `frontend/build` locally and transfer the compiled bundle to EC2.
- Maintain versioned Nginx configuration files, `.env.example`, and setup scripts to rebuild a fresh EC2 instance within 15 minutes if recovery is required.

---

### 8. Expected Outcomes

#### Technical Improvements
Successfully migrates ProShop v2 from a local workstation setup to a live cloud-hosted e-commerce platform on AWS, offloading media assets to **Amazon S3**, automating order confirmation emails via **Amazon SES**, and enforcing **IAM Role** security on **Amazon EC2**.

#### Long-Term Value
Establishes a cloud-native foundation aligned with the **AWS Well-Architected Framework**, ready for future enhancements including **Amazon CloudFront** (global CDN caching for S3 images), **Application Load Balancer + Auto Scaling Group** (high availability), **AWS Secrets Manager**, and automated **CI/CD (GitHub Actions / AWS CodeDeploy)**.