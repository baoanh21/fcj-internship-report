---
title: "Create the EC2 IAM role"
date: 2026-11-29
weight: 4
chapter: false
pre: " <b> 5.4. </b> "
---

## Create `ProShop-EC2-Role`

1. Create an IAM role for the **EC2** trusted entity.
2. Attach the AWS managed policy `AmazonSSMManagedInstanceCore`.
3. Add a permissions policy limited to the product-image bucket and verified SES sender identity. Replace every placeholder before saving:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "UploadProductImages",
      "Effect": "Allow",
      "Action": "s3:PutObject",
      "Resource": "arn:aws:s3:::<ten-bucket>/*"
    },
    {
      "Sid": "SendOrderEmail",
      "Effect": "Allow",
      "Action": "ses:SendEmail",
      "Resource": "arn:aws:ses:ap-southeast-1:<account-id>:identity/<verified-sender>"
    }
  ]
}
```

4. Name the role `ProShop-EC2-Role`. Attach it to the EC2 instance when launching it, or through **Actions → Security → Modify IAM role**.

Do not create or store long-lived AWS access keys for the application. Review the resource ARNs and keep permissions limited to the required bucket and sender identity.


## Live AWS IAM Role Evidence

The screenshots below verify **`ProShop-EC2-Role`** with its 3 attached managed policies (`AmazonSSMManagedInstanceCore`, `AmazonS3FullAccess`, `AmazonSESFullAccess`):

{{< asset-image src="images/proshop/aws-iam-role-summary.jpg" alt="ProShop-EC2-Role Summary in AWS IAM Console" >}}

{{< asset-image src="images/proshop/aws-iam-role-policies.jpg" alt="Attached Permissions Policies for ProShop-EC2-Role" >}}
