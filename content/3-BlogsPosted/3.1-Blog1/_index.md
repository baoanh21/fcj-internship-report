---
title: "Blog 1"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---

# We Closed Port 22 and Still Connected to Our Server Smoothly

When our 5-member team first started working on our group project, we shared a single **Amazon EC2** instance. I created a key pair, downloaded the `.pem` file, and dropped it straight into our group chat. Sound familiar? Before long, one teammate left it sitting in their `Downloads` folder, another forwarded it around, and someone else lost it after switching laptops. Looking at our **Security Group** with inbound port `22` wide open (`0.0.0.0/0`) "just for easy demos" felt increasingly risky.

That was when I dove into **AWS Systems Manager Session Manager**. What I love most is how it **reverses the connection direction**: instead of opening an inbound door on the server and waiting for external requests, the EC2 instance initiates an outbound connection to AWS (the SSM Agent reaches out to Systems Manager endpoints over HTTPS port `443`), while we simply launch a session from the AWS Console or CLI. According to AWS documentation, this eliminates the need for open inbound ports, bastion hosts, and SSH key management. Our Security Group now has zero rules for port `22`, making our network posture much cleaner.

![Connecting to EC2 without opening Port 22](/images/3-Blog/blog1-session-manager.jpg)

### Key Takeaways from Hands-On Setup

- **Attach an IAM Role to EC2 (Don't Miss This):** For Session Manager to recognize an instance, it needs an **Instance Profile** attached with the **`AmazonSSMManagedInstanceCore`** policy. I missed this exact step on my first try—I launched the instance, kept clicking Session Manager, and wondered why it never showed up. Once I attached the role and gave the agent a moment to register, it appeared immediately. A small oversight that cost half an afternoon.
- **Granular Access Control per Teammate:** Session access is governed entirely by **IAM Policies**. When someone leaves the team or rotates off the project, we simply revoke their IAM permissions without having to rotate `.pem` keys or redistribute credentials to the remaining four members.
- **Auditing & Session Logging:** **AWS CloudTrail** automatically logs *who* started a session and *when*. If you also want a complete record of executed commands and terminal outputs, you can enable Session Logging to stream logs to **Amazon S3** or **Amazon CloudWatch Logs**.
- **Important Caveat for SSH Tunneling:** AWS documentation explicitly notes that command and output logging **does not work** for sessions tunneled via SSH (`ProxyCommand` using `AWS-StartSSHSession`) or Port Forwarding. While tunneling is handy for transferring files via `scp`, you lose detailed command-level logs—so avoid using it for sensitive tasks if port `22` was closed for compliance auditing.
- **Networking for Private Subnets:** If your EC2 instance resides in a **Private Subnet**, it still requires an outbound network path to SSM endpoints via a **NAT Gateway** or **VPC Endpoints** (our instance was in a Public Subnet, so outbound HTTPS worked out of the box).

I consider this one of the smallest yet highest-impact improvements anyone learning AWS can adopt. How does your team currently handle server access—are you still maintaining a bastion host, or have you fully switched to Session Manager?

### Quick Setup Guide

1. **Create an IAM Role for EC2:** Navigate to **IAM → Roles → Create role**, select **AWS service → EC2** as the trusted entity, and attach the **`AmazonSSMManagedInstanceCore`** policy.
2. **Attach the Role to EC2:** Select your target instance → **Actions → Security → Modify IAM role**, attach the newly created role, and wait 1–2 minutes for the SSM Agent to register.
3. **Close Inbound Port `22`:** Open the instance's **Security Group** and remove all inbound rules allowing port `22`.
4. **Start a Session & Enable Logging (Optional):** Go to **AWS Systems Manager → Session Manager → Start session** to open a browser-based shell, and configure **Preferences** to send session logs to S3 or CloudWatch Logs.

### References

- [AWS Systems Manager Session Manager](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager.html)
- [Session Manager Logging](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager-logging.html)
- [Enable SSH Connections Through Session Manager](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager-getting-started-enable-ssh-connections.html)

`#AWS` `#SystemsManager` `#EC2` `#CloudSecurity` `#DevOps`