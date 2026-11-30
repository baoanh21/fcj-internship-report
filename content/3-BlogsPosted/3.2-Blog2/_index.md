---
title: "Blog 2"
date: 2024-01-01
weight: 2
chapter: false
pre: " <b> 3.2. </b> "
---

# Order Confirmation Emails Worked on My Machine, But Went Silent for Customers

It was a slightly embarrassing moment. I finished writing the order receipt email function for our shop, tested it with my own email address, and the formatted invoice landed in my inbox immediately. Proud of the result, I showed it off to the team. A teammate then placed a test order using their own email—and waited forever with nothing arriving. Backend logs showed zero errors, and the code looked completely fine. After scratching my head for a while, it finally clicked: every new AWS account starts with **Amazon SES** locked in **Sandbox mode**.

What does **Sandbox mode** mean? According to AWS documentation, you can only send emails to pre-verified email addresses or domains (**Verified Identities**) and the **Mailbox Simulator**, capped at **200 emails per 24 hours**. My email worked because I had already verified it earlier, whereas my teammate's address wasn't verified yet. For our demo, we worked around this by pre-verifying our test recipient addresses under **SES Identities**, while sending to real customers requires submitting a **Production Access** request.

![Order Emails with SES: Working Locally vs. Reaching Customers](/images/3-Blog/blog2-ses-sandbox.jpg)

### Key Takeaways from Hands-On Setup

- **Prepare Before Requesting Production Access:** AWS blog guidelines recommend testing your **Bounce**, **Complaint**, and **Unsubscribe** handling workflows before applying for Production Access. When filling out the form, clearly describe your email type (transactional vs. marketing), how you collect recipient addresses, and how you suppress invalid addresses rather than writing a generic *"please move us out of sandbox"* note. SES closely guards sender reputation—high bounce or spam complaint rates can quickly degrade account standing.
- **Track Bounce Events via Configuration Sets & SNS:** SES publishes delivery events through **Amazon SNS** in two ways: attaching notifications directly to a Verified Identity, or creating a **Configuration Set** with an **Event Destination** pointing to an **SNS Topic**. The Configuration Set approach is much cleaner because it groups events across specific email workflows.
- **Three Subtle Pitfalls When Wiring SES + SNS:**
  1. You must explicitly pass `ConfigurationSetName` in your `SendEmailCommand` API call—otherwise SES will not emit any events.
  2. The **SNS Topic** must reside in the exact same **AWS Region** as your SES instance.
  3. You must grant `sns:Publish` permission to `ses.amazonaws.com` in the SNS Topic's **Access Policy** (note that SNS notifications incur standard, albeit minimal, SNS pricing).
- **Automating Downstream Actions from SNS:** A single SNS Topic can fan out to two useful workflows: emailing an alert to the engineering team when bounce rates spike, and invoking a backend **HTTPS Endpoint** (such as `/ses-events`) to flag invalid addresses in the database so the app stops emailing them.
- **Isolate Email Calls with `try/catch`:** In our checkout pipeline, the SES call is wrapped in its own dedicated `try/catch` block. Even if SES throws an error or hits Sandbox limits, the order is still persisted in the database and the customer completes checkout normally—nobody wants to lose a sale over a failed email notification.

If you are building transactional email notifications, always test with an **unverified** recipient address before declaring *"it's done"*—I learned that lesson the hard way in front of my entire team.

How does your team handle bounced emails—do you automatically flag them in your database via webhooks, or periodically inspect them in the console?

### Quick Setup Guide

1. **Verify Sender/Recipient Identities (Sandbox):** Open **Amazon SES → Identities → Create identity** to verify your sender address and test recipient emails (or submit a *Request production access* ticket for live traffic).
2. **Create an SNS Topic:** Navigate to **Amazon SNS → Topics → Create topic** (Standard type, in the same Region as SES) and ensure its Access Policy allows `ses.amazonaws.com` to call `SNS:Publish`.
3. **Configure a Configuration Set:** Go to **Amazon SES → Configuration sets → Create set**, then add an **Event destination** forwarding `Hard bounces` and `Complaints` to your SNS Topic.
4. **Pass `ConfigurationSetName` & Wrap in `try/catch`:** Include `ConfigurationSetName: "<your-config-set>"` in your AWS SDK v3 `SendEmailCommand` payload, and isolate the call inside a standalone `try/catch` block so checkout transactions never fail due to email errors.

### References

- [Configure Amazon SNS Notifications for Amazon SES](https://docs.aws.amazon.com/ses/latest/dg/configure-sns-notifications.html)
- [How to Move from Sandbox to Production Using Amazon SES](https://aws.amazon.com/blogs/messaging-and-targeting/how-large-senders-can-move-from-sandbox-to-production-using-amazon-ses)
- [Set Up Notifications for Bounces and Complaints in Amazon SES](https://aws.amazon.com/blogs/messaging-and-targeting/amazon-ses-set-up-notifications-for-bounces-and-complaints)

`#AWS` `#AmazonSES` `#SNS` `#BackendDev` `#CloudComputing`