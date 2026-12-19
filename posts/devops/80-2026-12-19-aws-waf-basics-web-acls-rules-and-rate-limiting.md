---
title: "AWS WAF Basics: Web ACLs, Rules and Rate Limiting"
date: 2026-12-19T18:23:00+00:00
canonical_url: https://sishodiarobin.hashnode.dev/aws-waf-basics-web-acls-rules-and-rate-limiting
cover_image: https://cdn.hashnode.com/uploads/covers/6693dc4e158429a5c6ab492f/dcbb0bb1-0a48-472c-ae40-caea2c6f3b33.png
tags: ["AWS", "waf", "Security", "Devops"]
brief: "Some web requests should never reach your application: bots hammering a login page, known attack patterns, or one IP sending thousands of requests. AWS WAF…"
series: "DevOps & AWS"
serial: 80
---

> Originally published at [sishodiarobin.hashnode.dev](https://sishodiarobin.hashnode.dev/aws-waf-basics-web-acls-rules-and-rate-limiting). This is an automated backup; read and comment on the blog.

Some web requests should never reach your application: bots hammering a login page, known attack patterns, or one IP sending thousands of requests. AWS WAF is a web application firewall that checks each HTTP request against rules you choose and decides whether to allow it, block it or just count it.

## What it does

AWS WAF works at the web layer. It looks inside requests, at things like the path, headers, query string, body and source IP, and acts before the request reaches your app. You attach it to a resource such as CloudFront, an Application Load Balancer or API Gateway.

## Key concepts

| Concept | What it is |
| --- | --- |
| Web ACL | A set of rules attached to a resource |
| Rule | A condition plus an action |
| Action | Allow, block or count |
| Managed rule group | A ready-made set of rules kept up to date by AWS or a vendor |
| Rate-based rule | Blocks IPs that send too many requests in a time window |
| Logging | Request records sent to a destination such as S3 or CloudWatch Logs |

Rules are checked in priority order. If a request matches a rule that allows or blocks it, evaluation stops there. A web ACL also has a default action for requests that match nothing.

## Good to know

- Start with managed rule groups. They cover common attacks without you writing every rule. Check the current documentation for the list.
- Count mode records what a rule would have blocked without blocking it. Use it to test.
- A rate-based rule is a simple defence against floods and brute force on a login page.
- WAF is not a replacement for fixing application bugs. It is one layer.
- Pricing depends on the number of web ACLs, rules and requests. Check the pricing page.

## Hands-on: try it in your own account

1. Open the WAF console and choose Create web ACL.
2. Pick the resource type, for example a CloudFront distribution or an Application Load Balancer, and name the web ACL.
3. Add a managed rule group.
4. Set the managed rule action to Count for now.
5. Add a rate-based rule for a low limit, such as a test path, in count mode.
6. Set the default action to Allow and create the web ACL.
7. Send a few requests to your resource and open the sampled requests or logs to see what matched.
8. Clean up: remove the web ACL association, delete the web ACL and any log destination you created.

## Common mistakes

- Switching a new rule straight to Block and blocking real users.
- Forgetting to turn on logging, so you cannot see what was matched.
- Setting a rate limit so low that normal traffic trips it.
- Putting rules in the wrong priority order.
- Attaching the web ACL in the wrong Region for the resource.

## Key takeaways

- Start with managed rules.
- Test in count mode first.
- Add a rate-based rule for abuse.
- Log it and review the logs.

Tomorrow I'll start a new AWS topic.

*Part of #120DaysOfAWS.*
