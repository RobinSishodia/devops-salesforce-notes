---
title: "Amazon API Gateway Basics: Routes, Integrations and Stages"
date: 2026-12-08T10:49:44+00:00
canonical_url: https://sishodiarobin.hashnode.dev/amazon-api-gateway-basics-routes-integrations-and-stages
cover_image: https://cdn.hashnode.com/uploads/covers/6693dc4e158429a5c6ab492f/de75388d-e4d0-48b1-ae79-6168c9e72619.png
tags: ["AWS", "API Gateway", "serverless", "Devops"]
brief: "Amazon API Gateway is a managed service that gives your application a public front door for APIs. Clients send HTTP requests to it, and it passes them to a…"
series: "DevOps & AWS"
serial: 68
---

> Originally published at [sishodiarobin.hashnode.dev](https://sishodiarobin.hashnode.dev/amazon-api-gateway-basics-routes-integrations-and-stages). This is an automated backup; read and comment on the blog.

Amazon API Gateway is a managed service that gives your application a public front door for APIs. Clients send HTTP requests to it, and it passes them to a backend such as an AWS Lambda function. You do not run or patch any API servers.

## What it does

- Creates **HTTP endpoints** that clients can call.
- Routes each request to a **backend**, such as Lambda or another HTTP service.
- Can handle **authorization**, throttling and request checks for you.
- Scales with your traffic and is fully managed.

## Key concepts

| Piece | What it is |
| --- | --- |
| **API** | The set of routes and settings that make up your front door |
| **Route or resource** | A path and method, such as GET /orders |
| **Integration** | The backend that handles the request, such as a Lambda function |
| **Stage** | A named version of your API that is deployed, such as dev or prod |
| **Authorizer** | A way to check who is calling, such as IAM or a token check |
| **Throttling** | Limits that protect your backend from too many requests |
| **API types** | HTTP APIs and REST APIs, with different features and costs |

## Good to know

- **HTTP APIs** are simpler and cheaper, and **REST APIs** have more features. Pick based on what you need.
- A change is not live until you **deploy** it to a **stage**.
- Give the integration permission to call the backend, for example Lambda permission for API Gateway.
- Add **authorization** so your API is not open to everyone.
- Use **throttling** to protect the backend.
- Turn on **access logs** so you can see who called what.
- Check the current limits, features and pricing in the documentation.

## Hands-on: try it in your own account

1. Open **AWS Lambda** and create a function called `practice-function` that returns a short message.
2. Open **API Gateway > Create API** and choose **HTTP API**.
3. Add an **integration** to your Lambda function and create the route `GET /hello`.
4. Keep the default stage and let it **auto-deploy**.
5. Copy the **invoke URL**, add `/hello`, and open it in your browser to see the message.
6. Open **Monitoring** or the logs to see the request.
7. Optional: change the route to require an **authorizer** and test again.
8. Clean up: delete the API, the Lambda function and its log group.

## Common mistakes

- Leaving an API open with no authorization.
- Forgetting to deploy a change to the stage.
- Missing the permission that lets API Gateway call Lambda.
- Not setting throttling, so one client can flood the backend.
- Forgetting to delete the practice API, function and log group.

## Key takeaways

- API Gateway is a managed front door that routes requests to a backend.
- Routes, integrations and stages are the three pieces to learn first.
- Add authorization, throttling and logs from the start.
- Delete the practice resources when you are done.

Tomorrow I'll start a new AWS topic.

*Part of #120DaysOfAWS.*
