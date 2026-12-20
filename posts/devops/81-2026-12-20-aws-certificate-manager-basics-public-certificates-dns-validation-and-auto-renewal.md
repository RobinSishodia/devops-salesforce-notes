---
title: "AWS Certificate Manager Basics: Public Certificates, DNS Validation and Auto-Renewal"
date: 2026-12-20T13:51:01+00:00
canonical_url: https://sishodiarobin.hashnode.dev/aws-certificate-manager-basics-public-certificates-dns-validation-and-auto-renewal
cover_image: https://cdn.hashnode.com/uploads/covers/6693dc4e158429a5c6ab492f/a96fac06-8347-4020-a078-d84b53421891.png
tags: ["AWS", "ACM", "Security", "Devops"]
brief: "Every public website needs a TLS certificate to serve HTTPS. Buying one, installing it and remembering to renew it is a classic source of outages. AWS…"
series: "DevOps & AWS"
serial: 81
---

> Originally published at [sishodiarobin.hashnode.dev](https://sishodiarobin.hashnode.dev/aws-certificate-manager-basics-public-certificates-dns-validation-and-auto-renewal). This is an automated backup; read and comment on the blog.

Every public website needs a TLS certificate to serve HTTPS. Buying one, installing it and remembering to renew it is a classic source of outages. AWS Certificate Manager (ACM) takes most of that work off your hands: it requests, stores and renews certificates for you.

## What it does

ACM lets you request a public TLS certificate for your domain names, prove you own them, and attach the certificate to supported AWS services. Public certificates issued by ACM are free to request. When the certificate is validated by DNS and the validation record stays in place, ACM renews it automatically before it expires.

## Key concepts

| Term | Meaning |
| --- | --- |
| Public certificate | A certificate trusted by browsers, issued for domain names you own |
| DNS validation | You add a CNAME record that ACM gives you, to prove ownership. This is the recommended method |
| Email validation | ACM emails approvers for the domain. Works, but does not renew as smoothly |
| Auto-renewal | ACM renews public certificates on its own as long as validation still works |
| Wildcard name | A name like `*.example.com` that covers all subdomains one level down |
| Region | A certificate lives in one Region and can only be used in that Region |

## Good to know

- ACM certificates work with services such as Application Load Balancer, CloudFront and API Gateway. Check the current documentation for the full list of integrated services.
- For CloudFront, the certificate must be requested in the us-east-1 (N. Virginia) Region.
- For a load balancer, request the certificate in the same Region as the load balancer.
- With ACM public certificates you do not get the private key, so you cannot copy the certificate onto your own servers. Use it with the integrated AWS services.
- If Route 53 hosts your domain, the console can add the validation record for you with one click.

## Hands-on: try it in your own account

You need a domain you control. Route 53 makes this easiest.

1. Open the ACM console and pick the Region where your load balancer lives.
2. Choose **Request a certificate** and select **Request a public certificate**.
3. Enter your domain name, for example `www.example.com`. Add `*.example.com` if you want a wildcard.
4. Choose **DNS validation**.
5. Open the certificate and choose **Create records in Route 53** (or add the CNAME at your DNS provider).
6. Wait until the status changes from Pending validation to **Issued**.
7. On your Application Load Balancer, add an HTTPS listener on port 443 and pick the ACM certificate. Add a rule on port 80 that redirects to HTTPS.
8. Clean up: delete the listener, then delete the certificate if you no longer need it, and remove the validation record.

## Common mistakes

- Deleting the validation CNAME record, which stops auto-renewal.
- Requesting the certificate in the wrong Region, so it does not show up for your load balancer or CloudFront.
- Choosing email validation when DNS validation is available.
- Forgetting that a certificate in use by a service cannot be deleted until it is detached.
- Expecting to export a public ACM certificate to install on an EC2 instance.

## Key takeaways

- ACM requests, stores and renews public TLS certificates for you.
- Prefer DNS validation and leave the validation record in place.
- Match the Region to the service, and use us-east-1 for CloudFront.
- Use it with integrated services such as ALB, CloudFront and API Gateway.

Tomorrow I'll start a new AWS topic.

*Part of #120DaysOfAWS.*
