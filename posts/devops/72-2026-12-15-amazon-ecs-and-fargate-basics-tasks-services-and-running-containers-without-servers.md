---
title: "Amazon ECS and Fargate Basics: Tasks, Services and Running Containers Without Servers"
date: 2026-12-15T07:07:52+00:00
canonical_url: https://sishodiarobin.hashnode.dev/amazon-ecs-and-fargate-basics-tasks-services-and-running-containers-without-servers
cover_image: https://cdn.hashnode.com/uploads/covers/6693dc4e158429a5c6ab492f/2671a680-bcab-4bd5-92a1-77cb6cbaa1c4.png
tags: ["AWS", "ECS", "containers", "Devops"]
brief: "Amazon ECS, the Elastic Container Service, runs your containers on AWS. You describe the container in a task definition, tell ECS how many copies to run…"
series: "DevOps & AWS"
serial: 72
---

> Originally published at [sishodiarobin.hashnode.dev](https://sishodiarobin.hashnode.dev/amazon-ecs-and-fargate-basics-tasks-services-and-running-containers-without-servers). This is an automated backup; read and comment on the blog.

Amazon ECS, the Elastic Container Service, runs your containers on AWS. You describe the container in a task definition, tell ECS how many copies to run, and it keeps them running. With AWS Fargate you do not manage any servers, because AWS provides the compute for each task.

## What it does

- Runs **Docker containers** without you building your own orchestration.
- Starts, stops and replaces containers to match the number you ask for.
- Works with **Fargate**, where AWS manages the servers, or with **EC2**, where you manage them.
- Connects to load balancers, logs and IAM roles.

## Key concepts

| Piece | What it is |
| --- | --- |
| **Cluster** | A logical group where your tasks and services run |
| **Task definition** | A blueprint that names the image, CPU, memory, ports and role |
| **Task** | One running copy of a task definition |
| **Service** | Keeps a set number of tasks running and replaces failed ones |
| **Fargate** | A launch type where AWS runs the compute for you |
| **Task role** | The IAM role the containers use to call other AWS services |
| **ECR** | Amazon Elastic Container Registry, where you store container images |

## Good to know

- A **task** runs once and stops, while a **service** keeps tasks running.
- The **task execution role** lets ECS pull the image and write logs, and the **task role** is for your own code, so keep both least privilege.
- Put a service behind an **Application Load Balancer** to spread traffic across tasks.
- Send container logs to **CloudWatch Logs** so you can see what happened.
- Fargate is simple to start with, and EC2 gives you more control over the instances.
- Store images in **ECR** and avoid using the latest tag in production.
- Check the current limits, features and pricing in the documentation.

## Hands-on: try it in your own account

1. Open **Amazon ECS > Clusters > Create cluster**, name it `practice-cluster` and keep the **Fargate** option.
2. Go to **Task definitions > Create new task definition** and choose **Fargate**.
3. Add one container that uses a public web server image, set the port, and keep the CPU and memory small.
4. Open the cluster and **Run new task** with that definition, in the default VPC and a public subnet.
5. Open the task, check that its status becomes **Running**, and look at the **Logs** tab.
6. Optional: create a **service** with one task and stop the task to watch ECS replace it.
7. Clean up: delete the service, stop any tasks, then delete the cluster and task definition.

## Common mistakes

- Giving the task role broad permissions.
- Leaving tasks running after the exercise.
- Forgetting to open the port in the **security group**.
- Using the latest image tag, so deployments are not repeatable.
- Mixing up the task execution role and the task role.

## Key takeaways

- A task definition describes the container, and a service keeps it running.
- Fargate removes the need to manage servers.
- Use least-privilege roles and send logs to CloudWatch.
- Delete the practice resources when you are done.

Tomorrow I'll start a new AWS topic.

*Part of #120DaysOfAWS.*
