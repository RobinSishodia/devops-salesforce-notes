---
title: "Amazon SNS Basics: Topics, Subscriptions and Fan-Out"
date: 2026-12-10T11:03:16+00:00
canonical_url: https://sishodiarobin.hashnode.dev/amazon-sns-basics-topics-subscriptions-and-fan-out
cover_image: https://cdn.hashnode.com/uploads/covers/6693dc4e158429a5c6ab492f/f0639ac5-cf62-426c-bfa0-2630cc18f084.png
tags: ["AWS", "sns", "serverless", "Devops"]
brief: "Amazon SNS, the Simple Notification Service, sends a message to many receivers at once. You publish a message to a topic, and every subscriber to that…"
series: "DevOps & AWS"
serial: 71
---

> Originally published at [sishodiarobin.hashnode.dev](https://sishodiarobin.hashnode.dev/amazon-sns-basics-topics-subscriptions-and-fan-out). This is an automated backup; read and comment on the blog.

Amazon SNS, the Simple Notification Service, sends a message to many receivers at once. You publish a message to a topic, and every subscriber to that topic gets a copy. It is a simple way to alert people, trigger other services, or fan out one event to several systems.

## What it does

- Lets a **publisher** send one message to a **topic**.
- Delivers a copy to every **subscriber** of that topic.
- Supports subscribers such as **email, SMS, HTTP endpoints, Lambda functions and SQS queues**.
- Is fully managed, so there are no servers to run.

## Key concepts

| Piece | What it is |
| --- | --- |
| **Topic** | A named channel that messages are published to |
| **Publisher** | Anything that sends a message to a topic |
| **Subscription** | A link between a topic and a receiver |
| **Subscriber** | The receiver, such as an email address, a Lambda function or a queue |
| **Fan-out** | One message delivered to many subscribers at once |
| **Message filtering** | A rule so a subscriber only gets the messages it needs |
| **Standard and FIFO** | Two topic types, one for high throughput and one for strict order |

## Good to know

- SNS **pushes** messages to subscribers, while SQS holds them until a consumer **pulls** them.
- A common pattern is **SNS to several SQS queues**, so each team processes the same event on its own.
- Email subscriptions must be **confirmed** by the person before they receive anything.
- Use **filter policies** so each subscriber only receives relevant messages.
- A **topic policy** controls who can publish and subscribe, so keep it least privilege.
- Add a **dead-letter queue** to a subscription to catch messages that could not be delivered.
- Check the current limits, features and pricing in the documentation.

## Hands-on: try it in your own account

1. Open **Amazon SNS > Topics > Create topic** and choose **Standard**.
2. Name it `practice-topic` and create it.
3. Choose **Create subscription**, set the protocol to **Email** and enter your own address.
4. Open the confirmation email and **confirm** the subscription.
5. Go back to the topic and choose **Publish message**, add a subject and a short message, then publish.
6. Check your inbox for the message.
7. Optional: create an **SQS queue**, subscribe it to the topic, publish again and look at the queue.
8. Clean up: delete the subscriptions, the topic and the queue.

## Common mistakes

- Forgetting that email subscribers must confirm first.
- Sending every message to every subscriber instead of using filters.
- Using a broad topic policy that lets anyone publish.
- Using SNS where messages must wait for a slow consumer, which is a job for a queue.
- Forgetting to delete the practice topic and subscriptions.

## Key takeaways

- SNS publishes one message to a topic, and every subscriber gets a copy.
- Fan-out to several queues or functions is its best-known use.
- Use filters and a least-privilege topic policy.
- Delete the practice resources when you are done.

Tomorrow I'll start a new AWS topic.

*Part of #120DaysOfAWS.*
