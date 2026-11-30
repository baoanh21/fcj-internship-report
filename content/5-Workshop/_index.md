---
title: "ProShop v2 Workshop"
date: 2026-11-29
weight: 5
chapter: false
pre: " <b> 5. </b> "
---

## Deploy ProShop v2 on AWS

This workshop documents the deployment path described in the internship report: a three-tier web application in `ap-southeast-1` using EC2, S3, SES, IAM and MongoDB Atlas. It is a runbook, not evidence that every AWS resource is currently running.

> **Cost and security:** AWS resources can incur charges. Use the workshop account, review AWS Budgets, avoid storing credentials in this repository, and complete the cleanup step when finished.

## Workshop steps

1. [Overview and architecture](5.1-Workshop-overview/)
2. [Prerequisites](5.2-Prerequisites/)
3. [Create the VPC and public subnet](5.3-VPC/)
4. [Create the EC2 IAM role](5.4-IAM-Role/)
5. [Configure S3 and SES](5.5-S3-SES/)
6. [Launch EC2 and connect with SSM](5.6-EC2-SSM/)
7. [Deploy the application](5.7-App-Deployment/)
8. [Connect MongoDB Atlas](5.8-MongoDB-Atlas/)
9. [Run end-to-end tests and troubleshoot](5.9-E2E-Troubleshooting/)
10. [Clean up resources](5.10-Cleanup/)
