---
title: "Amazon ECR Basics: Repositories, Image Tags and Lifecycle Policies"
date: 2026-12-15T07:20:45+00:00
canonical_url: https://sishodiarobin.hashnode.dev/amazon-ecr-basics-repositories-image-tags-and-lifecycle-policies
cover_image: https://cdn.hashnode.com/uploads/covers/6693dc4e158429a5c6ab492f/039609b8-f1fb-472f-8934-7fd01e31300f.png
tags: ["AWS", "ecr", "containers", "Devops"]
brief: "Amazon ECR, the Elastic Container Registry, is where you store your container images on AWS. ECS, EKS and other services pull images from it when they…"
series: "DevOps & AWS"
serial: 73
---

> Originally published at [sishodiarobin.hashnode.dev](https://sishodiarobin.hashnode.dev/amazon-ecr-basics-repositories-image-tags-and-lifecycle-policies). This is an automated backup; read and comment on the blog.

Amazon ECR, the Elastic Container Registry, is where you store your container images on AWS. ECS, EKS and other services pull images from it when they start containers. Think of it as a private shelf for your images, with access controlled by IAM.

## What it does

- Stores **Docker and OCI images** in private repositories.
- Lets IAM decide who can push and pull.
- Can scan images for known vulnerabilities.
- Can clean up old images automatically with lifecycle policies.

## Key concepts

| Piece | What it is |
| --- | --- |
| **Registry** | Your account's ECR space in a Region |
| **Repository** | A named place that holds the versions of one image |
| **Image tag** | A label such as v1 or 1.4.2 that points to an image |
| **Digest** | A unique ID of the exact image content |
| **Lifecycle policy** | Rules that expire old or untagged images |
| **Image scanning** | A check for known vulnerabilities in an image |
| **Authorization token** | A short-lived login used by Docker to push and pull |

## Good to know

- Repositories are **private** by default, and access is controlled with IAM and repository policies.
- A tag can be moved to a new image, while a **digest** never changes, so use digests or unique tags for repeatable deployments.
- **Tag immutability** stops anyone from overwriting a tag that already exists.
- Lifecycle policies keep storage tidy, for example by keeping only the last ten images.
- Images are stored in one Region, and you can set up replication if you need copies elsewhere.
- Pushing needs a login with a short-lived token from the AWS CLI.
- Check the current features, limits and pricing in the documentation.

## Hands-on: try it in your own account

1. Open **Amazon ECR > Repositories > Create repository**, name it `practice-app`, keep it **Private**.
2. Turn on **Tag immutability** and **Scan on push**, then create it.
3. Open the repository and choose **View push commands**.
4. On your computer, log in with the AWS CLI command it shows, then build, tag and push a small image.
5. Refresh the repository and check the tag, the digest and the scan result.
6. Open **Lifecycle policies**, add a rule that expires untagged images after a few days.
7. Try pushing the same tag again and see that immutability blocks it.
8. Clean up: delete the images and then the repository.

## Common mistakes

- Using the latest tag in production, so you cannot tell which version runs.
- Leaving old images forever and paying for the storage.
- Giving broad push permissions to too many users.
- Forgetting that the login token expires.
- Pushing to the wrong Region.

## Key takeaways

- ECR is the private home for your container images.
- Use unique tags or digests, and turn on tag immutability.
- Add a lifecycle policy to clean up old images.
- Delete practice repositories when you are done.

Tomorrow I'll start a new AWS topic.

*Part of #120DaysOfAWS.*
