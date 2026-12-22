---
title: "AWS X-Ray Basics: Traces, Segments and the Service Map"
date: 2026-12-22T14:16:16+00:00
canonical_url: https://sishodiarobin.hashnode.dev/aws-x-ray-basics-traces-segments-and-the-service-map
cover_image: https://cdn.hashnode.com/uploads/covers/6693dc4e158429a5c6ab492f/83a8a580-ecbf-402a-b14f-0da9253d060f.png
tags: ["AWS", "xray", "observability", "Devops"]
brief: "When an API call is slow, which service is to blame? In a system made of several services, logs from each one rarely tell the whole story. AWS X-Ray traces…"
series: "DevOps & AWS"
serial: 83
---

> Originally published at [sishodiarobin.hashnode.dev](https://sishodiarobin.hashnode.dev/aws-x-ray-basics-traces-segments-and-the-service-map). This is an automated backup; read and comment on the blog.

When an API call is slow, which service is to blame? In a system made of several services, logs from each one rarely tell the whole story. AWS X-Ray traces a request as it moves through your application and shows you where the time goes and where errors happen.

## What it does

X-Ray collects data about the requests your application serves. It stitches the pieces together into a trace, shows the work done by each service, and draws a service map of how your services connect, with latency and error information. You instrument your application, or enable tracing on supported AWS services, and X-Ray does the rest.

## Key concepts

| Term | Meaning |
| --- | --- |
| Trace | The full journey of one request through your application |
| Segment | The work done by one service for that request, with timing and errors |
| Subsegment | A finer piece of a segment, such as a call to a database or another service |
| Service map | A graph of your services showing connections, latency and errors |
| Sampling | A rule that decides which requests are traced, so you do not trace everything |
| Instrumentation | Adding the X-Ray SDK or an agent to your app so it sends trace data |

## Good to know

- Tracing every request can be costly and noisy, so X-Ray uses sampling. Check the current documentation for the default sampling behavior and pricing.
- Some AWS services can send trace data when you turn on tracing, for example AWS Lambda has an active tracing setting. Check the current documentation for the list of supported services.
- Your application needs permission to send trace data, so IAM permissions matter.
- Newer tooling may overlap with X-Ray for tracing, so check the current documentation for recommended options.

## Hands-on: try it in your own account

A small Lambda function is the easiest way to see a trace.

1. Create a simple Lambda function that returns a short response. Use a runtime you know.
2. Open the function's configuration and turn on **Active tracing**. Lambda may add the permissions it needs, or you may need to allow it. Check the console message.
3. Invoke the function a few times, using the Test button.
4. Open the X-Ray or CloudWatch trace view in the console and find the recent traces.
5. Open one trace and look at the segments and how long each one took.
6. Open the service map and look at how your function appears.
7. Optional: have the function call another AWS service and see it appear as a subsegment or node.
8. Clean up: turn off active tracing, then delete the function and its log group if you no longer need them.

## Common mistakes

- Forgetting to instrument the app or enable tracing, then wondering why there is no data.
- Missing IAM permissions, so trace data is never sent.
- Tracing every request in a busy system instead of using sampling.
- Looking only at averages and missing slow outliers in individual traces.
- Leaving tracing on in test setups after you are done.

## Key takeaways

- X-Ray traces a request end to end across services.
- A trace is made of segments, and the service map shows how services connect.
- Sample requests instead of tracing everything.
- Instrument your app or enable tracing first, and check IAM permissions.

Tomorrow I'll start a new AWS topic.

*Part of #120DaysOfAWS.*
