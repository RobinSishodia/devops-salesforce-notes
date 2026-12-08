---
title: "AWS Step Functions Basics: States, Retries and Error Handling"
date: 2026-12-08T11:38:26+00:00
canonical_url: https://sishodiarobin.hashnode.dev/aws-step-functions-basics-states-retries-and-error-handling
cover_image: https://cdn.hashnode.com/uploads/covers/6693dc4e158429a5c6ab492f/db5f4018-6761-4427-80e6-38396f8d582e.png
tags: ["AWS", "step functions", "serverless", "Devops"]
brief: "AWS Step Functions lets you build a workflow out of steps, such as Lambda functions and other AWS services. It runs the steps in order, handles retries and…"
series: "DevOps & AWS"
serial: 69
---

> Originally published at [sishodiarobin.hashnode.dev](https://sishodiarobin.hashnode.dev/aws-step-functions-basics-states-retries-and-error-handling). This is an automated backup; read and comment on the blog.

AWS Step Functions lets you build a workflow out of steps, such as Lambda functions and other AWS services. It runs the steps in order, handles retries and errors, and shows you where each run is. It replaces long chains of code that call each other by hand.

## What it does

- Runs a **workflow** made of steps called **states**.
- Passes data from one state to the next.
- Handles **retries, errors and waiting** for you.
- Shows a visual history of every run, which makes debugging easier.

## Key concepts

| Piece | What it is |
| --- | --- |
| **State machine** | The workflow definition, written in Amazon States Language |
| **State** | One step in the workflow, such as a task, a choice or a wait |
| **Task state** | A step that does work, such as calling a Lambda function |
| **Choice state** | A step that branches based on the data |
| **Retry and Catch** | Rules for trying again or handling an error |
| **Execution** | One run of a state machine |
| **Standard and Express** | Two workflow types for long-running or high-volume work |

## Good to know

- Step Functions suits workflows with **several steps** and decisions, not a single function call.
- Use **Retry** for temporary errors and **Catch** to send failures to a clean-up step.
- The **execution role** decides what the workflow can call, so keep it least privilege.
- Pick **Standard** for long, auditable workflows, and **Express** for short, high-volume ones.
- Keep each state small and focused.
- The console shows each execution as a **graph**, so you can see where it failed.
- Check the current limits, features and pricing in the documentation.

## Hands-on: try it in your own account

1. Open **AWS Step Functions > Create state machine** and choose **Design your workflow visually**.
2. Choose a **Standard** type and start from the blank canvas.
3. Add a **Pass** state called `Start`, a **Wait** state of a few seconds, and a **Pass** state called `Finish`.
4. Connect them in that order and keep the default execution role.
5. Name it `practice-workflow`, create it, and choose **Start execution**.
6. Watch the **graph view** as each state turns green, and open the state details.
7. Optional: add a **Choice** state with two branches and run it with different input.
8. Clean up: delete the state machine and the role it created.

## Common mistakes

- Using Step Functions for a task that one function can do.
- Not adding Retry and Catch, so one failure ends the whole run.
- Giving the execution role broad permissions.
- Putting large amounts of data in every state instead of passing a reference.
- Forgetting to delete the practice state machine and its role.

## Key takeaways

- Step Functions runs multi-step workflows with built-in retries and error handling.
- States, tasks and choices are the pieces to learn first.
- Use a least-privilege role and add Retry and Catch.
- Delete the practice resources when you are done.

Tomorrow I'll start a new AWS topic.

*Part of #120DaysOfAWS.*
