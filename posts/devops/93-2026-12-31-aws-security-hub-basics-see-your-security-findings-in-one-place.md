---
title: "AWS Security Hub Basics: See Your Security Findings in One Place"
date: 2026-12-31T18:12:00+00:00
canonical_url: https://sishodiarobin.hashnode.dev/aws-security-hub-basics-see-your-security-findings-in-one-place
cover_image: https://cdn.hashnode.com/uploads/covers/6693dc4e158429a5c6ab492f/b1c5cc87-1e8e-42bf-aa4a-847f948b2015.png
tags: ["AWS", "aws security hub", "Cloud", "Devops"]
brief: "Security tools tend to scatter their results. One service tells you about a suspicious login, another about an exposed bucket, another about a vulnerable…"
series: "DevOps & AWS"
serial: 93
---

> Originally published at [sishodiarobin.hashnode.dev](https://sishodiarobin.hashnode.dev/aws-security-hub-basics-see-your-security-findings-in-one-place). This is an automated backup; read and comment on the blog.

Security tools tend to scatter their results. One service tells you about a suspicious login, another about an exposed bucket, another about a vulnerable instance. AWS Security Hub is built to collect those findings in one place. Names, features and pricing for this service have been changing, so check the current documentation before you rely on any detail below.

## What it does

Security Hub collects security findings from AWS services and partner products and shows them together. It also runs security standards, which are sets of controls that check your resources against best practices. Findings can be sent to Amazon EventBridge so you can automate a response.

## Key concepts

| Concept | What it means |
| --- | --- |
| Finding | A report of a possible security issue |
| Security standard | A set of controls that check your resources |
| Control | A single check inside a standard |
| ASFF | The AWS Security Finding Format, a common format for findings |
| Integrations | Services such as GuardDuty, Inspector and Macie can send findings |
| EventBridge | Lets you react to findings automatically |

## Good to know

- Turn on the services that feed Security Hub, otherwise there is little to see.
- Some checks rely on AWS Config, so check the current documentation for what must be enabled.
- Because every finding uses ASFF, you can filter and route them with the same fields.
- You can route findings by severity, for example sending only the serious ones to a notification.
- Features, names and pricing have been changing, so read the current documentation first.

## Hands-on: try it in your own account

1. Sign in to the AWS console and choose a Region you will use for testing.
2. Open Security Hub and read the current documentation for any prerequisites.
3. Enable Security Hub and review the standards it offers.
4. Pick a standard to start with, and read what its controls check.
5. Wait for the first results, then open the findings list.
6. Open one finding and look at its severity, the affected resource and the suggested fix.
7. Optional: look at how findings can be sent to EventBridge, but do not build the automation yet.
8. Clean up: disable the standards and Security Hub in your test setup, and check the billing page so you are not surprised by charges.

## Common mistakes

- Enabling it without turning on the services that feed it.
- Ignoring the cost and leaving a test setup running.
- Treating every finding as equally urgent instead of sorting by severity.
- Not checking the current documentation, since names and features change.

## Key takeaways

- Security Hub collects findings in one place.
- Services like GuardDuty, Inspector and Macie can feed it.
- Security standards check your resources with controls.
- EventBridge lets you automate responses.
- Disable test setups when you are done.

Tomorrow I'll start a new AWS topic.

*Part of #120DaysOfAWS.*
