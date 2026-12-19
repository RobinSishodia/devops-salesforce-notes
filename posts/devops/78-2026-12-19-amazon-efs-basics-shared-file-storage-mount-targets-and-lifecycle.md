---
title: "Amazon EFS Basics: Shared File Storage, Mount Targets and Lifecycle"
date: 2026-12-19T18:01:55+00:00
canonical_url: https://sishodiarobin.hashnode.dev/amazon-efs-basics-shared-file-storage-mount-targets-and-lifecycle
cover_image: https://cdn.hashnode.com/uploads/covers/6693dc4e158429a5c6ab492f/2930017b-7888-49d4-94e5-55900b473980.png
tags: ["AWS", "EFS", "storage", "Devops"]
brief: "EBS gives one instance a disk. That is fine until several servers need to read and write the same files, such as user uploads behind a load balancer…"
series: "DevOps & AWS"
serial: 78
---

> Originally published at [sishodiarobin.hashnode.dev](https://sishodiarobin.hashnode.dev/amazon-efs-basics-shared-file-storage-mount-targets-and-lifecycle). This is an automated backup; read and comment on the blog.

EBS gives one instance a disk. That is fine until several servers need to read and write the same files, such as user uploads behind a load balancer. Amazon Elastic File System (EFS) is a managed, shared file system that many instances can mount at the same time.

## What it does

EFS gives you a file system you mount over NFS, like a network drive. You do not set a size. It grows as you add files and shrinks as you remove them, and you pay for what you store. Instances in several Availability Zones can use it together.

## Key concepts

| Concept | What it is |
| --- | --- |
| File system | The shared storage itself |
| Mount target | A network entry point in one Availability Zone |
| NFS | The protocol instances use to mount it |
| Storage class | Standard for hot files, cheaper classes for cold files |
| Lifecycle policy | A rule that moves files to a cheaper class after a time |
| Access point | An application entry with its own path and permissions |

Each mount target has a security group. The security group must allow NFS traffic from your instances.

## Good to know

- EFS is for Linux instances over NFS. Check the current documentation for other client support.
- Create one mount target per Availability Zone you use, so instances reach it locally.
- Lifecycle rules save money for files that are rarely read. Check the documentation for the current storage classes and options.
- Data can be encrypted at rest and in transit. Decide at creation time, because encryption at rest cannot be added later.
- Check the pricing page for current costs and throughput modes.

## Hands-on: try it in your own account

1. Open the EFS console and choose Create file system.
2. Pick a VPC and accept the default mount targets.
3. Create a security group rule that allows NFS (port 2049) from your instance's security group.
4. Launch two small EC2 instances in the same VPC.
5. Install the NFS or EFS mount helper on both and mount the file system to a folder such as /mnt/shared.
6. Write a file on the first instance.
7. Read the same file on the second instance.
8. Clean up: unmount, terminate the instances, delete the file system and remove the security group rules.

## Common mistakes

- Forgetting the NFS rule in the security group, so the mount hangs.
- Using EFS when a single instance only needs EBS.
- Having no mount target in the Availability Zone the instance runs in.
- Keeping rarely used files in the Standard class with no lifecycle rule.
- Leaving the file system running after a test and paying for stored data.

## Key takeaways

- EFS is shared storage for many instances.
- It grows and shrinks on its own.
- Lifecycle rules move cold files to cheaper tiers.
- Lock down the mount with security groups, IAM and encryption.

Tomorrow I'll start a new AWS topic.

*Part of #120DaysOfAWS.*
