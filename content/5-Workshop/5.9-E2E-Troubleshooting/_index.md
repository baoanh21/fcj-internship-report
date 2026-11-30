---
title: "End-to-end tests and troubleshooting"
date: 2026-11-29
weight: 9
chapter: false
pre: " <b> 5.9. </b> "
---

## E2E checklist

Run these checks against the deployed URL and record actual results; do not treat the supplied localhost screenshots as proof of a live AWS deployment.

1. Sign in, refresh the page, and confirm the session remains active.
2. Browse a product, add it to the cart, and submit a test order.
3. In the admin UI, create or update a product and upload an image. Confirm the returned image URL points to the intended S3 bucket.
4. Check that the order was saved in MongoDB Atlas and verify the SES email at the test recipient.
5. Review PM2 and Nginx logs for errors.

{{< asset-image src="images/proshop/ui-home.png" alt="ProShop home page (local test)" >}}
{{< asset-image src="images/proshop/ui-product-detail.png" alt="Product detail and review form (local test)" >}}
{{< asset-image src="images/proshop/ui-cart.png" alt="Shopping cart (local test)" >}}
{{< asset-image src="images/proshop/ui-admin-products.png" alt="Admin product list (local test)" >}}

## Troubleshooting from the internship report

| Symptom | Likely cause | Resolution |
| --- | --- | --- |
| SES rejects mail to an external recipient | SES account is in Sandbox; recipients are not verified | Verify sender and test recipients in SES Identities. Handle send errors so an email failure does not undo order creation. |
| Login works, but refresh loses the session over HTTP | Cookie is configured with `secure: true` | Use `COOKIE_SECURE=false` for an HTTP demo; set `true` only after HTTPS is enabled. |
| EC2 hangs during `npm run build` | The `t3.micro` has 1 GB RAM | Create the documented 2 GB swap file before the React build. |
| EC2 backend cannot connect to Atlas | Elastic IP is missing from Atlas Network Access | Allowlist the correct Elastic IP as `/32`; verify the TLS/SRV URI. |
| Session Manager cannot connect | Instance role/profile or SSM Agent is not ready | Attach `ProShop-EC2-Role` with `AmazonSSMManagedInstanceCore`; confirm SSM Agent and outbound connectivity. |
| ALB target is unhealthy | Health check returns 404 or target security group blocks ALB traffic | Set a health-check path returning HTTP 200 and allow inbound only from the ALB security group. This applies to the ALB lab/future scaling design, not the single-instance ProShop setup. |


## Live End-to-End (E2E) Verification Evidence

All E2E flows were verified live on AWS EC2 (`http://56.10.69.119`): 30/30 product images served from Amazon S3, shopping cart & test payment persisted in MongoDB Atlas, and HTML order confirmation email delivered via Amazon SES:

{{< asset-image src="images/proshop/aws-live-storefront.jpg" alt="ProShop Cloud live storefront on AWS EC2" >}}
{{< asset-image src="images/proshop/aws-live-cart.png" alt="Live shopping cart on AWS EC2" >}}
{{< asset-image src="images/proshop/aws-live-order.png" alt="Live order detail and Test Pay on AWS EC2" >}}
{{< asset-image src="images/proshop/aws-ses-email-received.jpg" alt="Live HTML order confirmation email received from Amazon SES" >}}
