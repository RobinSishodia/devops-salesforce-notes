---
title: "Amazon GuardDuty Basics: Findings, Data Sources and Responding to Threats"
date: 2026-12-19T18:10:42+00:00
canonical_url: https://sishodiarobin.hashnode.dev/amazon-guardduty-basics-findings-data-sources-and-responding-to-threats
cover_image: https://cdn.hashnode.com/uploads/covers/6693dc4e158429a5c6ab492f/873f469a-c006-4528-8212-c975fb5fb5d5.png
tags: ["AWS", "GuardDuty", "Security", "Devops"]
brief: "Nobody can read every log line in an AWS account. Amazon GuardDuty does that reading for you. It is a managed threat detection service that analyses…"
series: "DevOps & AWS"
serial: 79
---

> Originally published at [sishodiarobin.hashnode.dev](https://sishodiarobin.hashnode.dev/amazon-guardduty-basics-findings-data-sources-and-responding-to-threats). This is an automated backup; read and comment on the blog.

Nobody can read every log line in an AWS account. Amazon GuardDuty does that reading for you. It is a managed threat detection service that analyses activity in your account and raises a finding when something looks suspicious, such as API calls from an unusual place.

## What it does

GuardDuty looks at several streams of data, builds a picture of normal behaviour and compares new activity with known threat patterns. When it spots something, it creates a finding with a severity. There is nothing to install for its core data sources. You turn it on and it starts watching.

## Key concepts

| Concept | What it is |
| --- | --- |
| Detector | The switch that turns GuardDuty on in a Region |
| Finding | A possible threat, with a type, severity and details |
| Severity | A rating that helps you decide what to look at first |
| Data sources | Logs it reads, such as CloudTrail events, VPC flow logs and DNS logs |
| EventBridge | Where findings are sent so you can alert or automate |
| Delegated admin | One account that manages GuardDuty for an AWS Organization |

GuardDuty is turned on per Region. A finding is not proof of a breach. It is a signal that you should look.

## Good to know

- For the core data sources you do not install agents or change your logging. Some protection plans are optional extras, so check the current documentation.
- Findings can go to EventBridge, which can notify a person through SNS or start an automated response with Lambda.
- With AWS Organizations, a delegated admin can enable and view GuardDuty across member accounts.
- There is a free trial and usage-based pricing. Check the pricing page for current details.

## Hands-on: try it in your own account

1. Open the GuardDuty console in your chosen Region.
2. Choose Get started, then Enable GuardDuty.
3. Open the Findings page and look at the severity column.
4. Generate sample findings from the Settings page.
5. Open one sample finding and read its type, affected resource and details.
6. Create an EventBridge rule that matches GuardDuty findings.
7. Send the rule to an SNS topic with your email and generate samples again.
8. Clean up: delete the rule and topic, archive the sample findings and suspend or disable GuardDuty if you do not want to keep it.

## Common mistakes

- Enabling it in one Region only and forgetting the rest.
- Reading findings in the console but never routing them to a person.
- Treating every finding as an emergency, or ignoring the low ones for good.
- Running many accounts with no delegated admin, so each is managed alone.
- Not checking the cost after enabling optional protection plans.

## Key takeaways

- Turn it on everywhere.
- Triage by severity.
- Route findings so someone sees them.
- Use a central admin account for many accounts.

Tomorrow I'll start a new AWS topic.

*Part of #120DaysOfAWS.*
