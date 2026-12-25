---
title: "Amazon Kinesis Data Streams Basics: Streams, Shards and Partition Keys"
date: 2026-12-25T16:12:03+00:00
canonical_url: https://sishodiarobin.hashnode.dev/amazon-kinesis-data-streams-basics-streams-shards-and-partition-keys
cover_image: https://cdn.hashnode.com/uploads/covers/6693dc4e158429a5c6ab492f/30e53076-e878-480d-a3fc-eba73f4e4c7e.png
tags: ["AWS", "Kinesis", "Cloud", "Devops"]
brief: "Amazon Kinesis Data Streams collects data as it arrives, so your apps can read and process it right away instead of waiting for a batch. This post covers…"
series: "DevOps & AWS"
serial: 87
---

> Originally published at [sishodiarobin.hashnode.dev](https://sishodiarobin.hashnode.dev/amazon-kinesis-data-streams-basics-streams-shards-and-partition-keys). This is an automated backup; read and comment on the blog.

Amazon Kinesis Data Streams collects data as it arrives, so your apps can read and process it right away instead of waiting for a batch. This post covers the core ideas, a hands-on you can try, and the mistakes beginners make most often.

## What it does

Data Streams gives you a stream that holds records. Producers send records into the stream, and consumers read them out. A record can be a click on a website, a log line or a sensor reading. The stream keeps the records for a set time, so more than one consumer can read them.

You use it when data arrives all the time and you want to react to it quickly.

## Key concepts

| Concept | Meaning |
| --- | --- |
| Stream | A channel that holds records of streaming data. |
| Shard | A unit of capacity in a stream. More shards give more throughput. |
| Record | One piece of data sent to the stream, with a partition key. |
| Partition key | A value that decides which shard gets a record. |
| Producer | An app or agent that sends records to the stream. |
| Consumer | An app or service that reads records, such as Lambda. |
| Retention | How long records stay in the stream. |

## Good to know

- Records with the same partition key go to the same shard, and order is kept within a shard.
- A poor partition key can overload one shard, so spread keys evenly.
- Streams have capacity modes and limits, and pricing applies while a stream exists. Check the current documentation and pricing page.
- You can read a stream with Lambda or with your own application.
- Features, limits and options change over time, so verify them in the docs before you build.

## Hands-on: try it in your own account

Scenario: collect click events from a website.

1. Sign in to the AWS console and open Kinesis.
2. Choose Create data stream and give it a name.
3. Pick a capacity mode. A small, low-cost option is enough for a test.
4. Create the stream and wait until its status is Active.
5. Send a few test records, using the console or the AWS CLI, with a partition key such as a user ID.
6. Read the records back to confirm they arrived.
7. Optionally connect a Lambda function as a consumer.
8. Clean up: delete the test stream so it stops costing money.

## Common mistakes

- Forgetting to delete a test stream, which keeps costing money.
- Using a partition key that sends most records to one shard.
- Choosing more capacity than a small test needs.
- Assuming records stay forever, instead of checking the retention setting.
- Not checking current limits and pricing in the docs.

## Key takeaways

- Kinesis Data Streams collects and holds streaming data so apps can process it as it arrives.
- Producers send records, consumers read them, and shards provide the capacity.
- The partition key decides which shard gets a record, so choose it well.
- Retention controls how long records stay in the stream.
- Delete test streams and check the docs for current limits and pricing.

Tomorrow I'll start a new AWS topic.

*Part of #120DaysOfAWS.*
