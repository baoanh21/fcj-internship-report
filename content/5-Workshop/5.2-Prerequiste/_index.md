---
title: "Prerequisites"
date: 2026-11-29
weight: 2
chapter: false
pre: " <b> 5.2. </b> "
---

## Before you begin

- An AWS account with Root MFA enabled and permission to create the workshop resources.
- AWS Region set to `ap-southeast-1` (Singapore).
- An AWS Budget alert configured before launching billable resources.
- Access to the ProShop v2 application source repository and its deployment instructions.
- A MongoDB Atlas project and cluster, plus permission to edit Network Access.
- A verified sender identity in Amazon SES. If the account is in the SES Sandbox, recipient addresses used for tests must also be verified.

## Keep credentials private

Use placeholders in this guide. Store the database URI, JWT secret, and other application secrets only in the EC2 environment file with restricted permissions. Do not commit `.env` files or paste secrets into screenshots. The EC2 instance uses an IAM role for AWS API access; do not configure access keys on the instance.


## Live AWS Budgets & Region Evidence

{{< asset-image src="images/proshop/aws-budgets.jpg" alt="AWS Zero-Spend Budget OK in ap-southeast-1" >}}
