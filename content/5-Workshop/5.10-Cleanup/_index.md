---
title: "Resource Cleanup"
date: 2026-11-29
weight: 10
chapter: false
pre: " <b> 5.10. </b> "
---

After finishing E2E verification, recording the demo video, and completing grading, **clean up all AWS resources in the order below** to avoid post-Free Tier charges.

> **Important:** Do not run cleanup while instructors or mentors are still evaluating the live URL `http://56.10.69.119`.

---

### Step 1: Terminate EC2 (`ProShop-v2-Server`) & Verify EBS Volumes

1. Open **AWS Console → EC2 → Instances** in **`ap-southeast-1`**.
2. Select **`ProShop-v2-Server`**, click **Instance state → Terminate (delete) instance**, and confirm.
3. Wait until the state changes to **`Terminated`**.
4. Open **Elastic Block Store → Volumes** and confirm the `20 GiB gp3` volume was deleted automatically (delete any leftover `Available` volumes manually).

{{< asset-image src="images/proshop/cleanup-ec2.jpg" alt="Confirm terminating EC2 ProShop-v2-Server in AWS Console" >}}

---

### Step 2: Release Elastic IPs (if any) & Remove Custom Security Group

1. Open **EC2 → Network & Security → Elastic IPs**: if an Elastic IP was allocated, choose **Actions → Disassociate Elastic IP address**, then **Actions → Release Elastic IP addresses** *(unattached Elastic IPs incur hourly charges)*.
2. Open **EC2 → Network & Security → Security Groups**: delete the custom ProShop Security Group (leave the `default` Security Group intact).

---

### Step 3: Empty and Delete S3 Bucket (`proshop-v2-images`)

1. Open **Amazon S3 → Buckets** and select **`proshop-v2-images`**.
2. Click **Empty**, type `permanently delete`, and confirm.
3. Return to the bucket list, select **`proshop-v2-images`**, click **Delete**, enter `proshop-v2-images`, and confirm.

{{< asset-image src="images/proshop/cleanup-s3.jpg" alt="Emptying S3 Bucket proshop-v2-images before deletion" >}}

---

### Step 4: Delete IAM Role (`ProShop-EC2-Role`)

1. Open **IAM → Roles**, search for **`ProShop-EC2-Role`**, click **Delete**, and confirm by typing the role name.

{{< asset-image src="images/proshop/cleanup-iam.jpg" alt="Confirm deleting IAM Role ProShop-EC2-Role" >}}

---

### Step 5: Remove Amazon SES Identity (Optional)

1. Open **Amazon SES → Identities** (`ap-southeast-1`), select your verified email, and click **Delete** if no longer needed.

{{< asset-image src="images/proshop/cleanup-ses.jpg" alt="Confirm deleting Amazon SES Identity" >}}

---

### Step 6: Remove EC2 IP from MongoDB Atlas

1. Open **MongoDB Atlas → Network Access** and delete the EC2 IP entry (`56.10.69.119/32`).
2. Optionally **Pause** or **Terminate** the cluster under **Database → Clusters** if no longer needed.

{{< asset-image src="images/proshop/cleanup-atlas.png" alt="Deleting EC2 IP 56.10.69.119/32 from MongoDB Atlas IP Access List" >}}

---

### Step 7: Verify AWS Billing & AWS Budgets

1. Check **Billing and Cost Management → Bills** and **Budgets (`My Zero-Spend Budget`)** after 24 hours to confirm zero running resources and a **\$0.00** balance.

{{< asset-image src="images/proshop/cleanup-budgets.jpg" alt="Verifying AWS Zero-Spend Budget remains at $0.00" >}}
