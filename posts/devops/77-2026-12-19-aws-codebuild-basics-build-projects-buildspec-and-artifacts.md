---
title: "AWS CodeBuild Basics: Build Projects, buildspec and Artifacts"
date: 2026-12-19T17:50:21+00:00
canonical_url: https://sishodiarobin.hashnode.dev/aws-codebuild-basics-build-projects-buildspec-and-artifacts
cover_image: https://cdn.hashnode.com/uploads/covers/6693dc4e158429a5c6ab492f/481adf53-bc3f-4f1b-b25c-3839ab286284.png
tags: ["AWS", "codebuild", "CICD", "Devops"]
brief: "Every pipeline needs a place to compile code and run tests. You could keep a build server running, patch it and pay for it while it sits idle. AWS…"
series: "DevOps & AWS"
serial: 77
---

> Originally published at [sishodiarobin.hashnode.dev](https://sishodiarobin.hashnode.dev/aws-codebuild-basics-build-projects-buildspec-and-artifacts). This is an automated backup; read and comment on the blog.

Every pipeline needs a place to compile code and run tests. You could keep a build server running, patch it and pay for it while it sits idle. AWS CodeBuild removes that job. It is a managed build service: you describe the build, it runs it in a fresh container and then goes away.

## What it does

CodeBuild takes your source code, runs the commands you list, and saves the result. It can compile, run unit tests, build a container image or package a deployment bundle. You pay for the build time you use. There is no server to look after.

## Key concepts

| Concept | What it is |
| --- | --- |
| Build project | The settings: source, environment, service role and output |
| Environment | The container image and compute size the build runs in |
| buildspec | A YAML file that lists the phases and commands |
| Artifacts | The build output, saved to S3 |
| Logs | Build output sent to CloudWatch Logs |
| Service role | The IAM role the build uses to reach other services |

A buildspec file is usually named buildspec.yml and sits at the root of the repository. It has phases such as install, pre\_build, build and post\_build, plus an artifacts section that says which files to keep.

## Good to know

- CodePipeline can call CodeBuild as the build step, so it fits naturally into a pipeline.
- Caching can speed up repeat builds. Check the current documentation for the cache types on offer.
- The source can come from CodeCommit, GitHub, S3 and others. Check the documentation for the current list.
- Pricing depends on the compute size and the build minutes. Check the pricing page before you plan a large workload.

## Hands-on: try it in your own account

1. Create a small repository with a file called app.py and a simple test.
2. Add a buildspec.yml at the root with an install phase and a build phase that runs your test.
3. Open the CodeBuild console and choose Create build project.
4. Pick your repository as the source.
5. Choose a managed image and let the console create a service role.
6. Turn on S3 artifacts if you want to keep the output, and leave CloudWatch logs on.
7. Choose Start build and watch the phases and the log.
8. Clean up: delete the build project, the service role, the S3 artifacts and the log group when you are done.

## Common mistakes

- Giving the service role far more access than the build needs.
- Hard-coding secrets in the buildspec instead of using Secrets Manager or Parameter Store.
- Forgetting to list the output files in the artifacts section, so nothing is saved.
- Leaving old artifacts and logs in place so the storage bill keeps growing.
- Reading only the last line of the log and missing the earlier phase that failed.

## Key takeaways

- There are no build servers to run.
- The buildspec is your build as code.
- Keep the service role least-privilege.
- Check both the logs and the artifacts.

Tomorrow I'll start a new AWS topic.

*Part of #120DaysOfAWS.*
