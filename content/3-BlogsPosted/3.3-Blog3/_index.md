---
title: "Blog 3"
date: 2024-01-01
weight: 3
chapter: false
pre: " <b> 3.3. </b> "
---

# AWS Cost Optimization – How to Save Costs Effectively on AWS

When using AWS, have you ever wondered why your monthly bill keeps climbing even when your application has very little user traffic? Often, the culprit is not traffic volume, but suboptimal resource management—such as leaving EC2 instances running 24/7, over-provisioning server sizes, or holding onto obsolete storage artifacts.

In this post, I want to share key takeaways from exploring **AWS Cost Optimization** and how to put these practices into action.

### 1. FinOps and Common Sources of Cloud Waste

**FinOps** is an operational framework for cloud financial management built around three iterative phases: **Inform** (visibility and allocation), **Optimize** (rightsizing and pricing models), and **Operate** (continuous governance and automation).

Common hidden drivers behind unexpected AWS bills include:
- **Amazon EC2** and **Amazon RDS** instances running 24/7 despite only being needed during working hours.
- Unattached ("orphaned") **EBS Volumes** left behind after terminating EC2 instances.
- Idle **NAT Gateways** and cross-network data transfer charges.
- **Elastic Load Balancers** still active without serving any backend targets.
- **EBS Snapshots** and **CloudWatch Logs** retained indefinitely without expiration policies.
- Over-provisioned instance types sized far beyond actual workload demand.

Crucially, many cloud resources continue accruing hourly or storage charges even when an application serves zero active users.

### 2. How Do You Know Where Your Money Is Going?

AWS provides three core visibility tools to track and analyze cloud spending:
- **AWS Cost Explorer:** Breaks down spending by service, Region, AWS Account, or project tags. Whenever a bill spikes unexpectedly, Cost Explorer helps pinpoint the exact service driving the increase.
- **AWS Budgets:** Lets you define custom spending thresholds and trigger alerts when actual or forecasted costs reach set milestones. For example, with a `$100/month` budget, you can configure notifications at `50%`, `80%`, and `100%`. Note that AWS Budgets **is not a hard spending cap**—setting a `$100` budget does not automatically stop AWS charges once reached unless paired with automated **AWS Budget Actions**.
- **AWS Cost Anomaly Detection:** Uses Machine Learning to flag unusual spending patterns—such as an environment that normally costs `$5/day` suddenly jumping to `$30/day` following an application deployment.

*Note:* All three tools rely on AWS Billing pipelines, meaning cost figures reflect periodic billing updates rather than instantaneous real-time metering.

### 3. Rightsizing Resources with Compute Optimizer and Cost Optimization Hub

Suppose an application runs on an EC2 instance with `8 vCPUs` and `32 GB RAM`, yet utilizes only a fraction of that capacity most of the time. Keeping that oversized footprint active generates unnecessary ongoing expense.

- **AWS Compute Optimizer:** Analyzes historical utilization metrics and recommends right-sized instance configurations—a process known as **Rightsizing**. Rather than looking solely at average CPU utilization, always evaluate **Memory, Network throughput, Disk I/O**, and peak load intervals before downsizing.
- **AWS Cost Optimization Hub:** Consolidates and prioritizes actionable savings opportunities across your AWS accounts, including:
  - Downsizing over-provisioned resources (Rightsizing).
  - Stopping idle instances.
  - Deleting unused volumes and resources.
  - Upgrading to newer, better price-performance **Instance Generations**.
  - Purchasing **Savings Plans** or **Reserved Instances**.

A standout capability of **Cost Optimization Hub** is **automatic savings deduplication**. For example, if downsizing an EC2 instance saves `$20/month` while terminating that same idle instance saves `$50/month`, the Hub avoids double-counting them as `$70/month`.

### 4. Practical AWS Cost-Saving Strategies

- **Compute:**
  - Use **On-Demand** instances for unpredictable or short-term workloads.
  - Commit to **Savings Plans** or **Reserved Instances** for steady-state, predictable workloads.
  - Leverage **Spot Instances** for fault-tolerant, interruptible batch jobs.
  - Schedule non-production (Dev/Test) instances to shut down outside business hours.
  - *Best Practice:* Always rightsize your instances and optimize usage patterns *before* locking into long-term commitments.
- **Storage:**
  - Configure **S3 Lifecycle** policies to transition aging objects to colder storage tiers or expire temporary files automatically.
  - Choose appropriate **S3 Storage Classes** carefully (a lower per-GB storage rate does not always yield a lower total bill once retrieval fees and minimum storage duration charges are factored in).
  - Audit and clean up unattached **EBS Volumes** and outdated **Snapshots**.
  - Set explicit **Retention Policies** on **CloudWatch Logs** log groups instead of keeping logs forever.
- **Networking & Cost Allocation Tags:**
  - Monitor **NAT Gateway** hourly and per-GB data processing charges.
  - Minimize unnecessary **Cross-AZ** and **Cross-Region** data transfers.
  - Offload static asset delivery with **Amazon CloudFront** to reduce origin bandwidth.
  - Use free **Gateway VPC Endpoints** for **Amazon S3** and **DynamoDB** so traffic stays within the AWS network instead of routing through a NAT Gateway.
  - Enforce **Cost Allocation Tags** (`Project`, `Owner`, `Environment`, `CostCenter`) to attribute spending accurately across teams and projects.

### 5. Automating Cost Optimization Workflows

Rather than logging into the AWS Console daily to manually shut down idle servers, you can automate resource schedules.

For example, if a **Development** environment is only used from `8:00 AM` to `6:00 PM`, Monday through Friday, leaving EC2 running continuously consumes `168 hours/week` compared to roughly `50 hours/week` of actual usage.

You can combine **Amazon EventBridge Scheduler** with **AWS Lambda** to start and stop EC2 instances automatically on a schedule, orchestrating multi-step checks with **AWS Step Functions** when needed. Keep in mind that **stopping an EC2 instance does not eliminate all associated costs**—attached **EBS volumes**, **Snapshots**, and unattached **Elastic IPs** continue incurring charges.

### 6. Architecture Diagram Breakdown

![AWS Cost Optimization Architecture](/images/3-Blog/blog3-cost-optimization.jpg)

In the architecture diagram above, the cost governance and optimization system is organized into four core functional layers operating in a continuous feedback loop:

1. **Cost Monitoring & Optimization (FinOps):** Centralizes visibility and savings discovery through **AWS Cost Explorer**, **AWS Budgets**, **AWS Cost Anomaly Detection**, **AWS Cost Optimization Hub**, and **AWS Compute Optimizer**.
2. **Automation Workflow:** **Amazon EventBridge Scheduler** triggers scheduled optimization runs, **AWS Step Functions** orchestrates decision workflows, and **AWS Lambda** executes approved actions, while **Amazon SNS** sends email or chat alerts to the operations team.
3. **AWS Resources (Examples):** Target infrastructure resources acted upon by the workflow, including **Amazon EC2** (Start/Stop/Rightsize), **Amazon RDS** (Start/Stop/Resize), **Amazon S3** (Lifecycle/Delete), **Elastic Load Balancing** (Cleanup), **Amazon EBS** (delete unused volumes), and **NAT Gateway** (review/remove).
4. **Governance & Observability:** **AWS IAM** enforces least-privilege execution roles for Lambda, **Amazon CloudWatch** tracks metrics and alarms, and **AWS CloudTrail** audits every configuration change. For **Production** environments, any resource modification or deletion requires an explicit review and approval gate to safeguard service availability.

### 7. Conclusion

Effective AWS cost optimization does not have to begin with sweeping architectural overhauls. Simply auditing active resources, right-sizing over-provisioned instances, and automating off-hours schedules can eliminate a substantial portion of unnecessary cloud spend.

Above all, the goal is **smart optimization**—reducing waste using real utilization data without compromising application performance, security, or reliability just to chase a lower bill.

### Quick Setup Guide

1. **Enable Cost Explorer & Allocation Tags:** Open **AWS Billing and Cost Management → Cost Explorer** to activate spending analytics, and enable key tags (`Project`, `Environment`, `Owner`) under **Cost allocation tags**.
2. **Configure Budget Alerts:** Navigate to **Budgets → Create budget → Cost budget**, set your monthly spending target, and configure email alerts at `50%`, `80%`, and `100%` via **Amazon SNS**.
3. **Activate Cost Optimization Hub & Compute Optimizer:** Opt in to **Cost Optimization Hub** and **Compute Optimizer** to begin collecting utilization metrics and rightsizing recommendations.
4. **Automate Off-Hours Dev/Test Schedules:** Pair **Amazon EventBridge Scheduler** with an **AWS Lambda** function (scoped via IAM to `ec2:StartInstances` and `ec2:StopInstances`) to stop non-production instances outside working hours.

### References

- [AWS Cost Optimization Hub](https://docs.aws.amazon.com/cost-management/latest/userguide/cost-optimization-hub.html)
- [AWS Cost Explorer](https://docs.aws.amazon.com/cost-management/latest/userguide/ce-what-is.html)
- [Managing Costs with AWS Budgets](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-managing-costs.html)
- [AWS Budget Actions](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-controls.html)
- [AWS Cost Anomaly Detection](https://docs.aws.amazon.com/cost-management/latest/userguide/manage-ad.html)
- [AWS Compute Optimizer](https://aws.amazon.com/compute-optimizer/)
- [AWS Savings Plans User Guide](https://docs.aws.amazon.com/savingsplans/latest/userguide/)
- [Cost Efficiency Metric in Cost Optimization Hub](https://docs.aws.amazon.com/cost-management/latest/userguide/coh-cost-efficiency.html)
- [AWS Pricing Calculator](https://calculator.aws/)
- [AWS Architecture Icons](https://aws.amazon.com/architecture/icons/)

`#AWS` `#FinOps` `#CostOptimization` `#AWSBilling` `#CloudFinancialManagement` `#CloudComputing` `#CloudArchitecture` `#WellArchitected`