---
title: "Configure S3 and SES"
date: 2026-11-29
weight: 5
chapter: false
pre: " <b> 5.5. </b> "
---

## S3 product-image bucket

1. Create one S3 bucket in `ap-southeast-1`; use a globally unique name such as `<ten-bucket>`.
2. The application design serves product images directly from S3. If using the documented public-read model, add a bucket policy that grants only `s3:GetObject`:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PublicReadProductImages",
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::<ten-bucket>/*"
    }
  ]
}
```

Public reads require the relevant S3 Block Public Access controls to permit this bucket policy. Do not disable account-wide protections without authorization, and never grant public `PutObject` or `DeleteObject`. If public access is prohibited, stop and use an approved private-delivery design instead.

3. If browser JavaScript needs cross-origin access, configure CORS with the exact application origin; do not use a wildcard origin unnecessarily. The backend uploads to S3 server-to-server, so browser upload CORS is not needed for that flow.

{{< asset-image src="images/proshop/code-uploadroutes.png" alt="S3 upload route implementation" >}}

## SES sender identity

1. In SES, create and verify the sender identity used by the application.
2. For test recipients, verify each recipient while the account remains in the SES Sandbox. Sandbox accounts cannot send to arbitrary external addresses.
3. Confirm the application handles SES errors without failing order creation.

{{< asset-image src="images/proshop/code-sendorderemail.png" alt="SES order-email implementation" >}}


## Live S3 & SES Evidence

{{< asset-image src="images/proshop/aws-s3-uploads.jpg" alt="Amazon S3 proshop-v2-images bucket receiving live uploads" >}}

{{< asset-image src="images/proshop/aws-ses-verified.png" alt="Amazon SES Identity Verified in ap-southeast-1" >}}
