---
title: "Launch EC2 and connect with SSM"
date: 2026-11-29
weight: 6
chapter: false
pre: " <b> 5.6. </b> "
---

## Launch the instance

1. Launch an Ubuntu LTS EC2 instance with type `t3.micro` in the public subnet created earlier.
2. Select the web security group and attach `ProShop-EC2-Role`.
3. Allocate and associate an Elastic IP. Record it for the MongoDB Atlas Network Access rule.
4. Open **Systems Manager → Session Manager**, select the instance, and start a session. If the instance is not listed, check its IAM role, SSM Agent, and outbound HTTPS connectivity. Do not open SSH port 22 as a workaround.

The report describes one EC2 instance for the ProShop deployment. The multi-AZ ALB/Auto Scaling design is a future direction, not a step in this single-instance setup.


## Live EC2 & SSM Session Manager Evidence

{{< asset-image src="images/proshop/aws-ec2-running.jpg" alt="EC2 ProShop-v2-Server Running in ap-southeast-1" >}}

{{< asset-image src="images/proshop/aws-ssm-deploy.jpg" alt="Deploying ProShop v2 via AWS SSM Session Manager" >}}
