---
title: "Amazon EBS Basics: Volumes, Snapshots and Encryption"
date: 2026-12-15T07:58:59+00:00
canonical_url: https://sishodiarobin.hashnode.dev/amazon-ebs-basics-volumes-snapshots-and-encryption
cover_image: https://cdn.hashnode.com/uploads/covers/6693dc4e158429a5c6ab492f/c6ec7049-bacc-4778-a2ba-850b1849c1c0.png
tags: ["AWS", "ebs", "ec2", "Devops"]
brief: "Amazon EBS, the Elastic Block Store, gives your EC2 instances persistent disks. The data on an EBS volume stays when the instance stops, and you can back…"
series: "DevOps & AWS"
serial: 75
---

> Originally published at [sishodiarobin.hashnode.dev](https://sishodiarobin.hashnode.dev/amazon-ebs-basics-volumes-snapshots-and-encryption). This is an automated backup; read and comment on the blog.

Amazon EBS, the Elastic Block Store, gives your EC2 instances persistent disks. The data on an EBS volume stays when the instance stops, and you can back it up with snapshots. If an EC2 instance is the computer, EBS is its hard drive.

## What it does

- Provides **block storage** that attaches to an EC2 instance.
- Keeps data when the instance is stopped.
- Lets you take **snapshots** as backups.
- Can encrypt data at rest with AWS KMS.

## Key concepts

| Piece | What it is |
| --- | --- |
| **Volume** | A virtual disk you attach to an instance |
| **Volume type** | The performance option, such as general purpose SSD or throughput optimized HDD |
| **Snapshot** | A point-in-time backup of a volume, stored in S3 by AWS |
| **Availability Zone** | A volume lives in one AZ and attaches to instances in the same AZ |
| **Encryption** | Protects the data on the volume and its snapshots using KMS |
| **Root volume** | The disk that holds the operating system |
| **Delete on termination** | A setting that decides whether the volume is removed with the instance |

## Good to know

- A volume is tied to one **Availability Zone**, so to move it you take a snapshot and create a new volume.
- **Snapshots are incremental**, so after the first one only changed data is stored.
- You can **encrypt** new volumes by default for the account in a Region.
- Check **Delete on termination**, because it decides whether the disk survives the instance.
- Unattached volumes still cost money, so delete the ones you no longer use.
- Pick the volume type that matches the workload, and check the current types and pricing in the documentation.
- Most volumes attach to one instance at a time, and some types support special multi-attach options, so check the documentation.

## Hands-on: try it in your own account

1. Open **EC2 > Elastic Block Store > Volumes > Create volume**.
2. Pick a small general purpose SSD volume in the same AZ as a practice instance, and turn on **Encryption**.
3. Attach the volume to the instance and note the device name.
4. Connect to the instance, then format and mount the new disk and write a test file.
5. Back in the console, choose **Create snapshot** from the volume.
6. Create a new volume from the snapshot and check that it is a separate disk.
7. Detach the volumes and confirm that the data is still on them.
8. Clean up: delete the volumes, the snapshots and the practice instance.

## Common mistakes

- Leaving unattached volumes running and paying for them.
- Forgetting to take a snapshot before a risky change.
- Choosing the wrong Availability Zone for the volume.
- Not turning on encryption for sensitive data.
- Assuming a snapshot of an unencrypted volume is encrypted.

## Key takeaways

- EBS is the persistent disk for EC2.
- Snapshots are your backups and are incremental.
- A volume lives in one Availability Zone.
- Turn on encryption and delete volumes you no longer need.

Tomorrow I'll start a new AWS topic.

*Part of #120DaysOfAWS.*
