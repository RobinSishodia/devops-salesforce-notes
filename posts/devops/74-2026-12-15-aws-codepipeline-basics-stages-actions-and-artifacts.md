---
title: "AWS CodePipeline Basics: Stages, Actions and Artifacts"
date: 2026-12-15T07:29:28+00:00
canonical_url: https://sishodiarobin.hashnode.dev/aws-codepipeline-basics-stages-actions-and-artifacts
cover_image: https://cdn.hashnode.com/uploads/covers/6693dc4e158429a5c6ab492f/a9cdd523-a2dd-45a3-8290-fb0ff1e14a58.png
tags: ["AWS", "CodePipeline", "CICD", "Devops"]
brief: "AWS CodePipeline is a continuous delivery service. It connects the steps of getting code to production, such as pulling the source, building it, testing it…"
series: "DevOps & AWS"
serial: 74
---

> Originally published at [sishodiarobin.hashnode.dev](https://sishodiarobin.hashnode.dev/aws-codepipeline-basics-stages-actions-and-artifacts). This is an automated backup; read and comment on the blog.

AWS CodePipeline is a continuous delivery service. It connects the steps of getting code to production, such as pulling the source, building it, testing it and deploying it, and runs them in order every time something changes.

## What it does

- Models your release process as a **pipeline** of stages.
- Starts automatically when the source changes.
- Passes the output of one step to the next as an **artifact**.
- Works with CodeBuild, CodeDeploy, CloudFormation, ECS, S3 and more.

## Key concepts

| Piece | What it is |
| --- | --- |
| **Pipeline** | The whole release workflow |
| **Stage** | A group of actions, such as Source, Build or Deploy |
| **Action** | One task inside a stage, such as running a build |
| **Artifact** | The files passed from one action to the next, stored in S3 |
| **Transition** | The link between stages that can be enabled or disabled |
| **Approval action** | A pause until a person approves the release |
| **Service role** | The IAM role CodePipeline uses to do its work |

## Good to know

- A typical pipeline has **Source, Build and Deploy** stages.
- The source can be a repository such as GitHub, CodeCommit or an S3 bucket.
- Artifacts are kept in an **S3 bucket** that the pipeline uses.
- Add a **manual approval** before production when a person should check first.
- CodePipeline orchestrates the steps, while services such as **CodeBuild** do the actual work.
- Give the service role only the permissions it needs.
- Check the current pipeline types, limits and pricing in the documentation.

## Hands-on: try it in your own account

1. Open **CodePipeline > Create pipeline** and name it `practice-pipeline`.
2. Choose a simple source, such as an S3 bucket or a repository you own.
3. Add a **Build** stage with CodeBuild, or skip it for a first try.
4. Add a **Deploy** stage that copies files to an S3 bucket.
5. Create the pipeline and watch the first run go through each stage.
6. Change a file in the source and watch the pipeline start again.
7. Optional: add a **manual approval** action before the Deploy stage.
8. Clean up: delete the pipeline, the artifact bucket contents and the practice resources.

## Common mistakes

- Giving the service role broad permissions.
- Leaving old artifacts in S3 forever.
- Skipping an approval step before production.
- Forgetting that a failed action stops the stages after it.
- Not deleting the practice pipeline.

## Key takeaways

- A pipeline is stages, and stages are actions.
- Artifacts carry files from one step to the next.
- Add an approval before production if people need to check.
- Delete practice pipelines and artifacts when you are done.

Tomorrow I'll start a new AWS topic.

*Part of #120DaysOfAWS.*
