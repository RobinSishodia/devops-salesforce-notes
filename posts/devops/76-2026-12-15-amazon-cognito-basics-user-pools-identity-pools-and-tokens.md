---
title: "Amazon Cognito Basics: User Pools, Identity Pools and Tokens"
date: 2026-12-15T08:14:09+00:00
canonical_url: https://sishodiarobin.hashnode.dev/amazon-cognito-basics-user-pools-identity-pools-and-tokens
cover_image: https://cdn.hashnode.com/uploads/covers/6693dc4e158429a5c6ab492f/ff6582d3-34eb-4b2b-888f-7122f9b1f668.png
tags: ["AWS", "Cognito", "Security", "Devops"]
brief: "Almost every app needs sign-up and sign-in. Amazon Cognito handles that for you, so you do not have to build and secure your own user database. It can also…"
series: "DevOps & AWS"
serial: 76
---

> Originally published at [sishodiarobin.hashnode.dev](https://sishodiarobin.hashnode.dev/amazon-cognito-basics-user-pools-identity-pools-and-tokens). This is an automated backup; read and comment on the blog.

Almost every app needs sign-up and sign-in. Amazon Cognito handles that for you, so you do not have to build and secure your own user database. It can also give signed-in users temporary access to AWS resources.

## What it does

- Stores users and handles **sign-up, sign-in and password reset**.
- Supports **multi-factor authentication** and sign-in through social or enterprise providers.
- Issues **tokens** that your app and APIs can trust.
- Can exchange a sign-in for **temporary AWS credentials**.

## Key concepts

| Piece | What it is |
| --- | --- |
| **User pool** | A user directory that handles sign-up and sign-in and issues tokens |
| **Identity pool** | Gives users temporary AWS credentials through IAM roles |
| **App client** | The app's registration with a user pool |
| **ID token** | Carries information about who the user is |
| **Access token** | Used to call APIs on behalf of the user |
| **Refresh token** | Used to get new tokens without signing in again |
| **Hosted UI** | A ready-made sign-in page provided by Cognito |

## Good to know

- Use a **user pool** to answer "who is this user?" and an **identity pool** to answer "what AWS resources can they use?"
- Tokens are **JWTs**, and your API checks their signature and expiry before it trusts them.
- API Gateway can use a user pool as an **authorizer**, so only signed-in users reach your API.
- Turn on **MFA** for sensitive apps.
- Keep token lifetimes short and use refresh tokens to stay signed in.
- Identity pool roles should be least privilege, because every signed-in user can assume them.
- Check the current features, limits and pricing in the documentation.

## Hands-on: try it in your own account

1. Open **Amazon Cognito > User pools > Create user pool**.
2. Choose email as the sign-in option and keep the default password rules.
3. Create an **app client** for a web app without a client secret.
4. Set up the **Hosted UI** with a domain and a callback URL you control.
5. Open the hosted sign-in page, sign up with a test email and confirm the code.
6. Sign in and look at the tokens that come back, then decode the ID token to see its claims.
7. Optional: create an **identity pool** that trusts the user pool and note the role it uses.
8. Clean up: delete the identity pool, the user pool and the test user.

## Common mistakes

- Mixing up user pools and identity pools.
- Trusting a token without checking its signature and expiry.
- Giving the identity pool role broad permissions.
- Creating an app client with a secret for a browser app.
- Leaving test pools running.

## Key takeaways

- A user pool signs people in, and an identity pool gives them AWS access.
- Tokens prove who the user is, and your API must verify them.
- Use MFA and least-privilege roles.
- Delete practice pools when you are done.

Tomorrow I'll start a new AWS topic.

*Part of #120DaysOfAWS.*
