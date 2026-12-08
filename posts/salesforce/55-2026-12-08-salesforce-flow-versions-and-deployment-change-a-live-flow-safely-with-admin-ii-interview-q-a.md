---
title: "Salesforce Flow Versions and Deployment: Change a Live Flow Safely, with Admin II Interview Q&A"
date: 2026-12-08T11:34:54+00:00
canonical_url: https://sishodiarobin.hashnode.dev/salesforce-flow-versions-and-deployment-change-a-live-flow-safely-with-admin-ii-interview-q-a
cover_image: https://cdn.hashnode.com/uploads/covers/6693dc4e158429a5c6ab492f/4cc808b3-cbef-4d53-ac9f-5c2038d29f47.png
tags: ["Salesforce", "Salesforce Flow", "Salesforce Admin", "trailblazer"]
brief: "A flow is not finished when you click Save. It has versions, an active state and a path to production. Admin II interviews ask how you change a live flow…"
series: "Salesforce"
serial: 55
---

> Originally published at [sishodiarobin.hashnode.dev](https://sishodiarobin.hashnode.dev/salesforce-flow-versions-and-deployment-change-a-live-flow-safely-with-admin-ii-interview-q-a). This is an automated backup; read and comment on the blog.

*A flow is not finished when you click Save. It has versions, an active state and a path to production. Admin II interviews ask how you change a live flow safely and how you move it between orgs.*

---

## Flow Versions and Deployment at a Glance

| Piece | What it does | Key point |
| --- | --- | --- |
| **Version** | A saved copy of a flow at one point in time | Only one version is active |
| **Save As New Version** | Keeps the old version and adds a new one | Safe way to change a live flow |
| **Activate and deactivate** | Turns a version on or off | Activating a new version replaces the old one |
| **Sandbox testing** | Try changes away from production | Do it before you deploy |
| **Deployment** | Move a flow with change sets or metadata tools | Deploy the active version |

---

## Interview Q&A

### 1. What is a flow version?

Each time you save changes as a new version, Salesforce keeps the earlier one. **Only one version can be active** at a time, and the others stay as saved history.

> **Tip:** Many versions, one active.

### 2. How do you change a live flow safely?

Open the active flow and choose **Save As New Version**, make and test the change, then **activate** the new version. The old version stays available if you need to go back.

> **Tip:** Never edit what is running without a copy.

### 3. How do you roll back a bad change?

Open the **earlier version** and **activate** it. That replaces the problem version straight away, and you can then fix the new one calmly.

> **Tip:** Rolling back is one activation away.

### 4. What is the difference between Save and Save As?

**Save** updates the current version, which is fine for a draft. **Save As New Version** creates another version, and **Save As New Flow** creates a separate flow with its own name.

> **Tip:** New version for changes, new flow for a copy.

### 5. How do you move a flow to production?

Build and test in a **sandbox**, then deploy with a **change set** or a metadata tool. Check the current documentation for how the active status of a deployed flow is handled, and test in production after release.

> **Tip:** Sandbox first, then deploy, then check.

### 6. What do you do about old versions?

Keep a few recent ones for rollback, and **delete** old inactive versions you no longer need. Add a clear **description** to each version so others know what changed.

> **Tip:** Write what changed on every version.

---

## Scenario Question

**"A live flow has a bug that sends the wrong email. How do you fix it with the least risk?"**

1. **Deactivate** or **roll back** by activating the last good version, if the bug is causing harm
2. Open the flow in a **sandbox** and reproduce the problem
3. Use **Save As New Version**, fix the email logic and add a description
4. Test with sample records, then **deploy** with a change set
5. **Activate** the new version in production and check a real record

---

## Hands-On: Try It in Your Own Org

1. In a Developer Edition or sandbox org, create a simple **screen flow** with one screen and save it as `Practice Versions`.
2. Activate the flow and run it once.
3. Open the flow, change the screen text, and choose **Save As New Version**.
4. Add a **description** to the new version, then activate it.
5. Go to **Setup > Flows**, open the flow, and look at the **version list**.
6. Activate the older version again to practice a rollback.
7. Optional: add the flow to an **outbound change set** to see how deployment works.
8. Clean up: deactivate and delete the flow and all of its versions.

---

## Common Mistakes

- Editing the active version in a hurry without a new version.
- Leaving no description, so nobody knows what changed.
- Deploying without testing in a sandbox first.
- Keeping dozens of old versions that nobody needs.
- Forgetting to activate the new version after deployment.

---

## Quick Cheat Sheet

- **Version** = a saved copy
- **Active** = only one at a time
- **Save As New Version** = safe change
- **Rollback** = activate the older version
- **Sandbox first** = then deploy
- **Description** = say what changed

---

## Key Takeaways

- A flow can have many versions but only one is active.
- Change a live flow with Save As New Version, and roll back by activating an old one.
- Test in a sandbox, then deploy and check in production.
- Describe each version and clean up the ones you do not need.

**Next up:** a new topic in the Admin II series.

*Part of #120DaysOfSalesforce. How do you roll out changes to a live flow? Tell me below.*
