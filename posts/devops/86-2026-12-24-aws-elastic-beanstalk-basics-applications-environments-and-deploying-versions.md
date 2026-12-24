---
title: "AWS Elastic Beanstalk Basics: Applications, Environments and Deploying Versions"
date: 2026-12-24T15:42:05+00:00
canonical_url: https://sishodiarobin.hashnode.dev/aws-elastic-beanstalk-basics-applications-environments-and-deploying-versions
cover_image: https://cdn.hashnode.com/uploads/covers/6693dc4e158429a5c6ab492f/532b761e-37d9-460c-9270-2a342e69ab88.png
tags: ["AWS", "elasticbeanstalk", "Cloud", "Devops"]
brief: "AWS Elastic Beanstalk lets you deploy and run a web application without setting up the servers yourself. You provide the application code and a few…"
series: "DevOps & AWS"
serial: 86
---

> Originally published at [sishodiarobin.hashnode.dev](https://sishodiarobin.hashnode.dev/aws-elastic-beanstalk-basics-applications-environments-and-deploying-versions). This is an automated backup; read and comment on the blog.

AWS Elastic Beanstalk lets you deploy and run a web application without setting up the servers yourself. You provide the application code and a few settings. Beanstalk creates the resources the app needs and keeps them running. This post covers the core ideas, a hands-on you can try, and the mistakes beginners make most often.

## What it does

Beanstalk deploys and runs your app for you. When you create an environment, it creates the resources the app needs, such as compute and, depending on the setup, a load balancer. You still own those resources. They run in your account, so you pay for them.

You focus on the code. Beanstalk handles the setup around it.

## Key concepts

| Concept | Meaning |
| --- | --- |
| Application | A logical container for your app. It holds versions and environments. |
| Application version | A specific, labeled upload of your code (for example a zip file). |
| Environment | A running copy of the app with its own resources and URL. |
| Platform | The runtime your app uses, such as Node.js, Python or Java. |
| Environment configuration | The settings for the environment, such as instance type and scaling. |

## Good to know

- Resources created by Beanstalk run in your account, so you pay for them. Beanstalk itself adds no separate charge, but check the pricing page for the current details.
- To update the app, upload a new application version and deploy it to an environment.
- Use one environment per stage, for example one for testing and one for production.
- Supported platforms and options change over time, so check the current documentation before you start.

## Hands-on: try it in your own account

Scenario: deploy a small web app with no server setup.

1. Sign in to the AWS console and open the Elastic Beanstalk service.
2. Choose Create application and give it a name.
3. Pick a supported platform, for example Node.js or Python.
4. Choose the sample application at first, or upload your own zip file with a small web app.
5. Review the configuration presets and choose a small, low-cost option.
6. Create the environment and wait until its health shows OK.
7. Open the environment URL and confirm the app responds.
8. Clean up: terminate the environment, then delete the application if you no longer need it.

## Common mistakes

- Forgetting to terminate a test environment, which keeps the resources running and costing money.
- Using one environment for both testing and production.
- Choosing larger resources than a small test needs.
- Assuming a platform version or option stays the same forever instead of checking the docs.
- Editing resources by hand outside Beanstalk, which can make the environment drift from its configuration.

## Key takeaways

- Beanstalk deploys and runs your app and creates the resources it needs.
- An application holds versions, and an environment is a running copy of the app.
- The resources run in your account, so you pay for them.
- Update by uploading a new application version and deploying it.
- Use one environment per stage and clean up test environments.

Tomorrow I'll start a new AWS topic.

*Part of #120DaysOfAWS.*
