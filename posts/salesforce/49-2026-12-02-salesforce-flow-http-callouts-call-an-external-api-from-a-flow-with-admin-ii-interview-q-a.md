---
title: "Salesforce Flow HTTP Callouts: Call an External API from a Flow, with Admin II Interview Q&A"
date: 2026-12-02T11:45:35+00:00
canonical_url: https://sishodiarobin.hashnode.dev/salesforce-flow-http-callouts-call-an-external-api-from-a-flow-with-admin-ii-interview-q-a
cover_image: https://cdn.hashnode.com/uploads/covers/6693dc4e158429a5c6ab492f/364236cb-be26-40b7-8973-5b368c3b82c2.png
tags: ["Salesforce", "Salesforce Flow", "Salesforce Admin", "trailblazer"]
brief: "Admins are often asked to connect Salesforce to another system without writing Apex. Flow can now call an external API for you, and Admin II interviews ask…"
series: "Salesforce"
serial: 49
---

> Originally published at [sishodiarobin.hashnode.dev](https://sishodiarobin.hashnode.dev/salesforce-flow-http-callouts-call-an-external-api-from-a-flow-with-admin-ii-interview-q-a). This is an automated backup; read and comment on the blog.

*Admins are often asked to connect Salesforce to another system without writing Apex. Flow can now call an external API for you, and Admin II interviews ask how you set it up safely.*

---

## Flow Callouts at a Glance

| Piece | What it does | Key point |
| --- | --- | --- |
| **Named Credential** | Stores the endpoint URL and how to sign in | Keeps secrets out of the flow |
| **External Credential** | Holds the authentication details | Linked to a Named Credential |
| **HTTP Callout** | A Flow action that sends a request to an API | Built from the Named Credential |
| **External Service** | Turns an API description (OpenAPI) into flow actions | Good when you have a schema |
| **Response** | The data that comes back | Map it to flow variables |

---

## Interview Q&A

### 1. Why would you call an external API from a flow?

To get or send data in another system as part of an automation, for example to check an address, create a ticket in a support tool, or look up an order, without writing Apex.

> **Tip:** Say "clicks, not code" and mention that complex cases may still need Apex.

### 2. What is a Named Credential?

A setup record that stores the **endpoint** of the external system and how Salesforce **authenticates** to it. The flow refers to it by name, so no URL or password is typed into the flow.

> **Tip:** Never hard-code keys or passwords in a flow.

### 3. What is the difference between an HTTP Callout action and an External Service?

An **HTTP Callout** action is set up by describing the request and response yourself. An **External Service** is created by importing an API description (OpenAPI), and it gives you ready-made actions for each operation.

> **Tip:** Have an OpenAPI file? Use External Service. Otherwise use an HTTP Callout.

### 4. Can you call an API from any flow at any time?

No. Callouts are not allowed in some places, and a record-triggered flow that runs before the save cannot make one. Check the current documentation for which flow types and paths allow callouts, and use an **asynchronous path** or a scheduled approach where needed.

> **Tip:** In an after-save flow, use the asynchronous path for callouts.

### 5. What happens when the API fails?

The flow action fails, so add a **fault path** that logs the error or tells the user. Also remember the callout has limits, such as a timeout.

> **Tip:** Every callout needs a fault path.

### 6. How do you test it safely?

Point the Named Credential at a **sandbox or test endpoint**, run a debug in Flow Builder, and check the response values before activating.

> **Tip:** Never test against a production system with real data first.

---

## Scenario Question

**"When an Account is created, a billing system must create a matching customer and the Account must store the returned customer ID. How do you build it?"**

1. Create an **External Credential and Named Credential** for the billing system, and give users access with a permission set
2. Create a **record-triggered flow** on Account, after save
3. Use the **asynchronous path** and add an **HTTP Callout** action that sends the Account name
4. Save the **customer ID** from the response into a variable
5. Add an **Update Records** element to store it, add a **fault path**, and test in a sandbox

---

## Hands-On: Try It in Your Own Org

1. Pick a free public test API that needs no key, and check its terms of use.
2. Go to **Setup > Named Credentials** and create a Named Credential for its base URL (an External Credential is needed for the setup, with no authentication if the API allows it).
3. Go to **Setup > Flows > New Flow** and create a **screen flow** with a text input.
4. Add an **HTTP Callout** action, choose your Named Credential, set the method to **GET**, and set a sample path.
5. Define a sample response so the flow can read the values, and save the action.
6. Show a value from the response on a final screen.
7. Run **Debug** and check the result.
8. Clean up: delete the flow and the credentials you created.

---

## Common Mistakes

- Typing a URL, key or password directly into a flow.
- Forgetting to give users access to the credential, so the callout fails for them.
- Adding a callout before the record is saved.
- Skipping a fault path for API errors and timeouts.
- Testing against a live production system.

---

## Quick Cheat Sheet

- **Named Credential** = where and how to connect
- **HTTP Callout** = flow action that calls an API
- **External Service** = actions built from an OpenAPI file
- **Async path** = where callouts belong in after-save flows
- **Fault path** = handles API failure
- **Sandbox first** = test safely

---

## Key Takeaways

- Flow can call external APIs without Apex.
- Keep endpoints and secrets in Named Credentials.
- Use asynchronous paths for callouts after save, and add fault paths.
- Check the current documentation for availability, limits and editions.

**Next up:** a new topic in the Admin II series.

*Part of #120DaysOfSalesforce. Which system would you connect to Salesforce first? Tell me below.*
