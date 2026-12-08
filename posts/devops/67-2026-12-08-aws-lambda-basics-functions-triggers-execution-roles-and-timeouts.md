---
title: "AWS Lambda Basics: Functions, Triggers, Execution Roles and Timeouts"
date: 2026-12-08T10:12:01+00:00
canonical_url: https://sishodiarobin.hashnode.dev/aws-lambda-basics-functions-triggers-execution-roles-and-timeouts
cover_image: https://cdn.hashnode.com/uploads/covers/6693dc4e158429a5c6ab492f/764addc4-5fe0-414e-9546-f07121d5cea5.png
tags: ["AWS", "aws lambda", "serverless", "Devops"]
brief: "AWS Lambda runs your code without you managing servers. You upload a function, choose what should trigger it, and AWS runs it when the trigger fires. You…"
series: "DevOps & AWS"
serial: 67
---

> Originally published at [sishodiarobin.hashnode.dev](https://sishodiarobin.hashnode.dev/aws-lambda-basics-functions-triggers-execution-roles-and-timeouts). This is an automated backup; read and comment on the blog.

AWS Lambda runs your code without you managing servers. You upload a function, choose what should trigger it, and AWS runs it when the trigger fires. You pay for the time the code runs, not for idle servers.

## What it does

- Runs a **function** in response to an event, such as a file upload or a message.
- Scales up and down automatically as events arrive.
- Supports several languages, such as Python and Node.js.
- Removes the work of patching and running servers.

## Key concepts

| Piece | What it is |
| --- | --- |
| **Function** | Your code plus its settings, such as memory and timeout |
| **Trigger** | The event source that starts the function, such as S3, SQS or EventBridge |
| **Handler** | The entry point in your code that Lambda calls |
| **Execution role** | The IAM role that decides what the function can access |
| **Timeout** | The longest a single run may last before it is stopped |
| **Memory** | The memory you set, which also affects the CPU the function gets |
| **Logs** | Output sent to CloudWatch Logs for each run |

## Good to know

- Give the **execution role** only the permissions the function needs.
- Set a sensible **timeout**, and remember that there is a maximum limit.
- Lambda suits **short, event-driven** work, not long-running servers.
- The first run after a quiet period can be slower, which is called a **cold start**.
- Use **environment variables** for settings, and keep secrets in a secrets service, not in code.
- A failing trigger from a queue can retry, so make the code **safe to repeat**.
- Check the current limits, runtimes and pricing in the documentation.

## Hands-on: try it in your own account

1. Open **AWS Lambda > Create function** and choose **Author from scratch**.
2. Name it `practice-function`, pick a current **Python** runtime, and keep the default new execution role.
3. In the code editor, make the handler return a short message, then choose **Deploy**.
4. Create a **test event** with simple JSON and choose **Test**.
5. Open the **Monitor** tab and then **View CloudWatch logs** to see the output of your run.
6. Optional: add an **EventBridge schedule** trigger that runs the function every hour.
7. Change the **timeout** to a few seconds and test again to see how settings work.
8. Clean up: delete the function, its trigger and the log group.

## Common mistakes

- Giving the execution role broad permissions such as full access.
- Leaving the timeout too short, or too long for the job.
- Putting secrets directly in the code or environment variables.
- Writing code that is not safe to run twice.
- Forgetting to delete the practice function, trigger and log group.

## Key takeaways

- Lambda runs your code on events, with no servers to manage.
- Use a least-privilege execution role and a sensible timeout.
- Make functions safe to repeat, and watch the logs.
- Delete the practice resources when you are done.

Tomorrow I'll start a new AWS topic.

*Part of #120DaysOfAWS.*
