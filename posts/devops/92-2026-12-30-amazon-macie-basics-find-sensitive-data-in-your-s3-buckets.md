---
title: "Amazon Macie Basics: Find Sensitive Data in Your S3 Buckets"
date: 2026-12-30T17:36:45+00:00
canonical_url: https://sishodiarobin.hashnode.dev/amazon-macie-basics-find-sensitive-data-in-your-s3-buckets
cover_image: https://cdn.hashnode.com/uploads/covers/6693dc4e158429a5c6ab492f/9f8b9607-4a80-4951-917e-aceb194b5ade.png
tags: ["AWS", "amazon macie", "Cloud", "Devops"]
brief: "Amazon S3 buckets tend to collect files nobody remembers: exports, logs, spreadsheets. Some of them may hold personal data or credentials. Amazon Macie is…"
series: "DevOps & AWS"
serial: 92
---

> Originally published at [sishodiarobin.hashnode.dev](https://sishodiarobin.hashnode.dev/amazon-macie-basics-find-sensitive-data-in-your-s3-buckets). This is an automated backup; read and comment on the blog.

Amazon S3 buckets tend to collect files nobody remembers: exports, logs, spreadsheets. Some of them may hold personal data or credentials. Amazon Macie is the AWS service that scans the S3 buckets you choose for sensitive data and reports what it finds. Today I am covering the core ideas and a small hands-on.

## What it does

Macie looks inside objects in Amazon S3 and uses built-in detections, plus any custom ones you add, to spot sensitive data. It also reports issues with how your buckets are set up. It does not fix anything by itself. It gives you findings, and you decide what to do with them.

## Key concepts

| Concept | What it means |
| --- | --- |
| Discovery job | A scan of buckets you choose, run once or on a schedule |
| Managed data identifier | A built-in detection for data types such as credentials and personal data |
| Custom data identifier | Your own detection, for data types that are specific to your business |
| Finding | A report of sensitive data found, or of a bucket policy issue |
| Scope | Which buckets and objects a job looks at |

## Good to know

- Macie reports. It does not delete or change your data, so plan who acts on each finding.
- Findings can be picked up by other services, for example to send an alert, so you can automate the response.
- Scope jobs to the buckets that matter, because scanning more data can cost more.
- Regions, features and pricing change, so check the current AWS documentation before you enable it.

## Hands-on: try it in your own account

1. Create a small S3 bucket for testing.
2. Create a text or CSV file with fake sample data only, such as made-up names and made-up email addresses. Never use real personal data.
3. Upload the file to the bucket.
4. Open the Macie console in the same Region and enable Macie. Check the current pricing and any free trial first.
5. Create a one-time discovery job and choose only your test bucket.
6. Wait for the job to finish, then open the Findings page.
7. Open a finding and read which data type was detected and in which object.
8. Clean up: disable Macie for the Region, then delete the file, the bucket and any job you created.

## Common mistakes

- Using real personal data to test.
- Scanning every bucket in the account without checking the cost.
- Reading findings but never assigning anyone to act on them.
- Assuming Macie will remove sensitive data for you.
- Leaving Macie enabled in a test account.

## Key takeaways

- Macie finds sensitive data in S3 and reports it as findings.
- Discovery jobs scan the buckets you choose, once or on a schedule.
- Managed identifiers cover common data types, and you can add custom ones.
- You act on the findings, and you can automate part of the response.
- Scope jobs carefully, and disable test setups when you are done.

Tomorrow I'll start a new AWS topic.

*Part of #120DaysOfAWS.*
