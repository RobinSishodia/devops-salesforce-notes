---
title: "Amazon SES Basics: Verified Identities, the Sandbox and Sending Email"
date: 2026-12-26T19:36:52+00:00
canonical_url: https://sishodiarobin.hashnode.dev/amazon-ses-basics-verified-identities-the-sandbox-and-sending-email
cover_image: https://cdn.hashnode.com/uploads/covers/6693dc4e158429a5c6ab492f/d27ec979-626d-4136-831f-eed7b1fdaaae.png
tags: ["AWS", "amazon SES", "Cloud", "Devops"]
brief: "Amazon Simple Email Service, or SES, lets your applications send email without you running a mail server. You verify who you send from, then send through…"
series: "DevOps & AWS"
serial: 88
---

> Originally published at [sishodiarobin.hashnode.dev](https://sishodiarobin.hashnode.dev/amazon-ses-basics-verified-identities-the-sandbox-and-sending-email). This is an automated backup; read and comment on the blog.

Amazon Simple Email Service, or SES, lets your applications send email without you running a mail server. You verify who you send from, then send through SMTP or the API. This post covers the core ideas, a hands-on you can try, and the mistakes beginners make most often.

## What it does

SES is a service for sending email from your applications. Typical uses are sign-up confirmations, password resets, receipts and notifications. You do not manage mail servers. SES handles sending, and gives you signals about what happened to your messages.

## Key concepts

| Concept | Meaning |
| --- | --- |
| Verified identity | An email address or domain that you prove you own, and then send from. |
| Sandbox | A limited starting mode for new accounts, with restrictions such as sending only to verified addresses. |
| DKIM | A signature added to your email that helps receivers trust it and helps delivery. |
| SMTP interface | A standard way for apps to send email through SES. |
| SES API | A way to send email with the AWS SDK or CLI. |
| Bounce | An email that could not be delivered. |
| Complaint | A recipient marked your email as spam. |

## Good to know

- Verify an identity before you send from it.
- New accounts start in the sandbox, so you must request production access to send to anyone. Check the current documentation for the steps.
- Watch your bounces and complaints. Too many can hurt your sending reputation.
- Sending limits, supported regions and pricing change over time, so check the current documentation and pricing page.

## Hands-on: try it in your own account

Scenario: send a test email from your own address.

1. Sign in to the AWS console and open Amazon SES.
2. Choose a region that supports SES for you.
3. Create an identity and choose Email address.
4. Enter an address you own and create the identity.
5. Open the verification email in your inbox and click the link.
6. In the console, send a test email from the verified address to a verified address.
7. Check your inbox to confirm the message arrived.
8. Clean up: delete the test identity if you no longer need it.

## Common mistakes

- Trying to send from an address or domain that is not verified.
- Forgetting that a new account starts in the sandbox.
- Ignoring bounces and complaints.
- Not setting up DKIM for a domain.
- Not checking current limits, regions and pricing in the docs.

## Key takeaways

- SES sends email from your applications without a mail server.
- Verify your sender identity first.
- New accounts start in the sandbox with limits.
- DKIM helps delivery, and bounces and complaints need watching.
- Remove test identities and check the docs for current limits and pricing.

Tomorrow I'll start a new AWS topic.

*Part of #120DaysOfAWS.*
