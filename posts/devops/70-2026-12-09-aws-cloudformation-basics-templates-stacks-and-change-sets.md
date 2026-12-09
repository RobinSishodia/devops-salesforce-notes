---
title: "AWS CloudFormation Basics: Templates, Stacks and Change Sets"
date: 2026-12-09T14:10:52+00:00
canonical_url: https://sishodiarobin.hashnode.dev/aws-cloudformation-basics-templates-stacks-and-change-sets
cover_image: https://cdn.hashnode.com/uploads/covers/6693dc4e158429a5c6ab492f/68062629-e8b6-41b2-b287-c13933c55950.png
tags: ["AWS", "cloudformation", "Infrastructure as code", "Devops"]
brief: "AWS CloudFormation lets you describe your AWS resources in a template file and then creates them for you. Instead of clicking through the console, you…"
series: "DevOps & AWS"
serial: 70
---

> Originally published at [sishodiarobin.hashnode.dev](https://sishodiarobin.hashnode.dev/aws-cloudformation-basics-templates-stacks-and-change-sets). This is an automated backup; read and comment on the blog.

AWS CloudFormation lets you describe your AWS resources in a template file and then creates them for you. Instead of clicking through the console, you write down what you want, and CloudFormation builds it the same way every time. It is a core tool for infrastructure as code on AWS.

## What it does

- Reads a **template** that lists the resources you want.
- Creates, updates and deletes them together as one unit called a **stack**.
- Keeps track of what it built, so changes and clean-up are predictable.
- Lets you repeat the same setup in another account or Region.

## Key concepts

| Piece | What it is |
| --- | --- |
| **Template** | A JSON or YAML file that describes your resources |
| **Stack** | The group of resources created from one template |
| **Parameters** | Values you pass in, so one template can be reused |
| **Outputs** | Values the stack returns, such as a bucket name |
| **Change set** | A preview of what an update will change |
| **Drift detection** | A check for resources changed outside CloudFormation |
| **Rollback** | Undoing a failed create or update automatically |

## Good to know

- Use **change sets** to see the effect of an update before you apply it.
- Keep templates in **version control**, such as Git, like any other code.
- Use **parameters** instead of hard-coding names and sizes.
- Changing resources by hand in the console causes **drift**, so make changes through the template.
- Deleting a stack deletes the resources it created, so check what it contains first.
- Some resources, such as a non-empty S3 bucket, can block a stack delete.
- Check the current documentation for supported resources, limits and features.

## Hands-on: try it in your own account

1. Create a file called `practice.yaml` with a single resource of type `AWS::S3::Bucket`. Leave the bucket name out so CloudFormation generates a unique one.
2. Open **AWS CloudFormation > Create stack** and choose **Upload a template file**.
3. Upload `practice.yaml` and name the stack `practice-stack`.
4. Keep the defaults, create the stack and watch the **Events** tab.
5. Open the **Resources** tab and find the bucket that was created.
6. Add a tag to the bucket in the template, then **create a change set** and review it before you execute it.
7. Optional: run **Detect drift** on the stack.
8. Clean up: delete the stack and check that the bucket is gone.

## Common mistakes

- Editing resources in the console and creating drift.
- Applying an update without looking at a change set.
- Hard-coding names, so the template cannot be reused.
- Deleting a stack without checking what it will remove.
- Forgetting to delete the practice stack after the exercise.

## Key takeaways

- CloudFormation turns a template into a stack of real resources.
- Parameters, outputs and change sets make templates reusable and safe.
- Make every change through the template, and keep it in Git.
- Delete practice stacks when you are done.

Tomorrow I'll start a new AWS topic.

*Part of #120DaysOfAWS.*
