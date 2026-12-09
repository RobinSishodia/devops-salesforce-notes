---
title: "Salesforce Flow Run Context: System Mode vs User Mode, with Admin II Interview Q&A"
date: 2026-12-09T14:09:02+00:00
canonical_url: https://sishodiarobin.hashnode.dev/salesforce-flow-run-context-system-mode-vs-user-mode-with-admin-ii-interview-q-a
cover_image: https://cdn.hashnode.com/uploads/covers/6693dc4e158429a5c6ab492f/6c92d497-3e11-4afd-ae77-519f18de3307.png
tags: ["Salesforce", "Salesforce Flow", "Salesforce Admin", "trailblazer"]
brief: "A flow does not always see the same data as the person who starts it. The run context decides which records, fields and permissions a flow respects. Admin…"
series: "Salesforce"
serial: 56
---

> Originally published at [sishodiarobin.hashnode.dev](https://sishodiarobin.hashnode.dev/salesforce-flow-run-context-system-mode-vs-user-mode-with-admin-ii-interview-q-a). This is an automated backup; read and comment on the blog.

*A flow does not always see the same data as the person who starts it. The run context decides which records, fields and permissions a flow respects. Admin II interviews ask how it works and which setting to pick.*

---

## Flow Run Context at a Glance

| Piece | What it does | Key point |
| --- | --- | --- |
| **User context** | The flow acts with the running user's access | Respects what that user can see |
| **System context** | The flow acts with wide access, outside the user's own | Used for automation that must always work |
| **With sharing** | System context, but sharing rules still apply | A middle option |
| **Without sharing** | System context that ignores sharing rules | Use with care |
| **Run Flows permission** | Lets a user start a screen flow | Needed for users who launch flows |

---

## Interview Q&A

### 1. What does run context mean for a flow?

It is the set of **permissions and sharing** a flow uses while it runs. Two flows with the same logic can show different records depending on how they run.

> **Tip:** Same flow, different access.

### 2. What is the difference between user context and system context?

In **user context** the flow follows what the person who started it can access. In **system context** the flow runs with broader access so automation can finish its work no matter who triggered it.

> **Tip:** User sees their own data, system sees more.

### 3. What are the "How to run the flow" options?

In the flow's settings you can choose a **default** behavior, **system context with sharing**, or **system context without sharing**. Check the current documentation for exactly how each option behaves for your flow type.

> **Tip:** Pick on purpose, do not leave it to chance.

### 4. When would you use system context without sharing?

When a flow must update records the user cannot normally reach, such as a **service flow** that writes to a log or a record owned by another team. Because it ignores sharing, limit what it can change.

> **Tip:** Wide access needs tight design.

### 5. Why can a flow work for you but fail for a colleague?

Their **access differs**. A flow that respects the user can return no records, or fail on a record the colleague cannot see, even though it ran fine for an admin.

> **Tip:** Test as a real user, not only as an admin.

### 6. Who can start a screen flow?

A user needs **access to the flow**, which is given through a profile or permission set, along with the **Run Flows** permission where required. Without it, the flow will not appear or will not launch.

> **Tip:** Give access with a permission set.

---

## Scenario Question

**"A screen flow works for you as admin, but sales users say it shows no records. How do you troubleshoot?"**

1. Log in as, or test with, a **sales user** to reproduce the problem
2. Check the flow's **run context** setting
3. Check the users' **sharing and object access** for the records the flow reads
4. Decide whether the flow should respect the user or run in system context
5. If you change it, **limit what the flow can do**, then test again as the sales user

---

## Hands-On: Try It in Your Own Org

1. In a Developer Edition or sandbox org, create a **screen flow** that uses **Get Records** to show a few Accounts.
2. Open the flow's settings and find **How to Run the Flow**.
3. Save and activate the flow, and add it to a **Lightning page** or **tab**.
4. Create a test user with limited access and a permission set for the flow.
5. Run the flow as yourself, then as the test user, and compare the results.
6. Change the run context and compare again.
7. Clean up: deactivate the flow, remove the test user's permission set and delete the test data.

---

## Common Mistakes

- Testing only as an admin and missing access problems.
- Using system context without sharing for a flow that does not need it.
- Giving users broad permissions just to make a flow work.
- Forgetting to give users access to the flow itself.
- Not checking the current documentation for how each setting behaves.

---

## Quick Cheat Sheet

- **User context** = the user's own access
- **System context** = wide access for automation
- **With sharing** = sharing rules still apply
- **Without sharing** = sharing rules ignored
- **Test as a user** = not only as admin
- **Permission set** = give flow access

---

## Key Takeaways

- Run context decides what a flow can see and change while it runs.
- Pick user or system context on purpose, and keep system access narrow.
- Test every flow as a real user, not only as an admin.
- Give users access to the flow through a permission set.

**Next up:** a new topic in the Admin II series.

*Part of #120DaysOfSalesforce. How do you decide which context a flow should run in? Tell me below.*
