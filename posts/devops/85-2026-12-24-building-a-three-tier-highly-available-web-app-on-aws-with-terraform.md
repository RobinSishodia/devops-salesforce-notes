---
title: "Building a Three-Tier Highly Available Web App on AWS with Terraform"
date: 2026-12-24T13:25:06+00:00
canonical_url: https://sishodiarobin.hashnode.dev/building-a-three-tier-highly-available-web-app-on-aws-with-terraform
cover_image: https://cdn.hashnode.com/uploads/covers/6693dc4e158429a5c6ab492f/05f37db9-a9f5-4be4-89cc-a3836786e987.png
tags: ["AWS", "Terraform", "Devops", "Beginner Developers"]
brief: "I built a three-tier web application on AWS, from an empty account to a running stack, entirely with Terraform, because it covers what cloud and DevOps…"
series: "DevOps & AWS"
serial: 85
---

> Originally published at [sishodiarobin.hashnode.dev](https://sishodiarobin.hashnode.dev/building-a-three-tier-highly-available-web-app-on-aws-with-terraform). This is an automated backup; read and comment on the blog.

## Why I built it

I built a three-tier web application on AWS, from an empty account to a running stack, entirely with Terraform, because it covers what cloud and DevOps interviews keep asking about: networking, load balancing, auto scaling, a managed database and least-privilege access. The code is public: [three-tier-aws-terraform on GitHub](https://github.com/RobinSishodia/three-tier-aws-terraform).

The stack is a VPC with six subnets across two Availability Zones, an Application Load Balancer, an Auto Scaling group of private EC2 web servers and a private RDS MySQL database. I built it in six phases and committed to Git after each one.

## The architecture

![](https://cdn.hashnode.com/uploads/covers/6693dc4e158429a5c6ab492f/eae46ef7-d9fc-443b-97cf-8616a0cfef4d.png)

Each tier lives in its own pair of subnets, and each security group accepts traffic only from the tier above it: the internet reaches the load balancer on port 80, the load balancer reaches the web servers, and only the web servers reach the database on port 3306. The web servers have no public IP address and get outbound access through the NAT Gateway. The database subnets have no route to the internet at all.

## How I built it, phase by phase

Each phase added one layer, and I ran `terraform plan` before every `apply` to read what would change.

| Phase | What I built | Terraform files |
| --- | --- | --- |
| 1 | VPC with 2 public, 2 app and 2 data subnets across two AZs | `vpc.tf` |
| 2 | Internet Gateway, one NAT Gateway, three route tables, three chained security groups | `network.tf`, `security_groups.tf` |
| 3 | Launch template, Auto Scaling group (2 to 4 t3.micro servers on Amazon Linux 2023), Application Load Balancer with health checks | `compute.tf`, `alb.tf` |
| 4 | RDS MySQL 8.0 in the data subnets, password generated and stored by AWS Secrets Manager | `database.tf` |
| 5 | IAM role for Session Manager, CPU target-tracking scaling policy, CloudWatch alarms with SNS email alerts, CloudTrail logging to S3 | `iam.tf`, `monitoring.tf`, `audit.tf` |
| 6 | README with an architecture diagram, pushed to GitHub | `README.md` |

After phase 3, the load balancer address served a page that showed a different instance ID and Availability Zone on each refresh, with both targets healthy in the target group. That was my proof that traffic really spreads across two AZs.

![](https://cdn.hashnode.com/uploads/covers/6693dc4e158429a5c6ab492f/a5084e47-f338-4e23-8171-627871caac97.png)
![](https://cdn.hashnode.com/uploads/covers/6693dc4e158429a5c6ab492f/45a69871-9c1e-4a9b-b854-1e776837905b.png)
![](https://cdn.hashnode.com/uploads/covers/6693dc4e158429a5c6ab492f/dc2aafe1-d845-4269-adbc-274581111688.png)
![](https://cdn.hashnode.com/uploads/covers/6693dc4e158429a5c6ab492f/fb293dd0-e425-488d-b061-341f940df026.png)

## What went wrong, and what I learned

- **Files in the wrong folder.** I skipped creating the project directory, so my first Terraform files landed in my home folder. `terraform plan` still worked, which is why it was easy to miss. I moved everything into the project folder before the first `apply`, so the state file would not end up in the wrong place.
- **The plan is the check.** Before the final rebuild I ran `plan` expecting my new IAM, alarm and CloudTrail resources. It showed 29 resources and none of them, because I had not created those files yet. After I added them, it showed 41, one more than I had counted by hand. I stopped trusting my own arithmetic and started reading the plan.
- **A stale console is not proof.** After `terraform destroy`, the EC2 page still showed two running servers. It was an old page. A refresh showed nothing running, and a CLI query is a more reliable check than any open browser tab.
- **Secrets stay out of code.** I let RDS generate the master password and store it in Secrets Manager (`manage_master_user_password = true`), so no password exists in my Terraform files or Git history.

## Trade-offs, cost control and what comes next

The NAT Gateway, load balancer, EC2 servers and RDS all bill by the hour, so I ran `terraform destroy` at the end of every session and rebuilt with `terraform apply` the next time. That is the practical payoff of infrastructure as code: the whole 41-resource stack came back from the same files, and the database was the slowest part to create.

I also made deliberate shortcuts, and I documented them in the README:

- **One NAT Gateway** instead of one per AZ, to save cost. Production would use two so that one AZ failing does not cut off the other's outbound traffic.
- **HTTP only.** A production version needs an ACM certificate and an HTTPS listener that redirects port 80.
- **Learning settings on RDS** (no final snapshot, no deletion protection) so that destroy runs cleanly, and Multi-AZ switched off while testing through a variable.
- **Local Terraform state.** The next step is remote state in S3 with locking.

Next I plan to add remote state, HTTPS, and a GitHub Actions workflow that runs `terraform plan` on every pull request.

## Links

- Code and README: [github.com/RobinSishodia/three-tier-aws-terraform](https://github.com/RobinSishodia/three-tier-aws-terraform)
- LinkedIn: [linkedin.com/in/robinsishodia](https://www.linkedin.com/in/robinsishodia)

If you are learning Terraform or AWS networking, I would be glad to hear which part you would build differently.
