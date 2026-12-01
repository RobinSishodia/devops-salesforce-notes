---
title: "Salesforce Flow Orchestration: Stages, Steps and Work Items, with Admin II Interview Q&A"
date: 2026-12-01T15:55:50+00:00
canonical_url: https://sishodiarobin.hashnode.dev/salesforce-flow-orchestration-stages-steps-and-work-items-with-admin-ii-interview-q-a
cover_image: https://cdn.hashnode.com/uploads/covers/6693dc4e158429a5c6ab492f/fd1390fb-af0e-4b5c-95a9-75e52de1389d.png
tags: ["Salesforce", "Salesforce Flow", "Salesforce Admin", "trailblazer"]
brief: "Some business processes take days, involve several people, and need to wait for each other. A single flow is not built for that. Flow Orchestration is, and…"
series: "Salesforce"
serial: 48
---

> Originally published at [sishodiarobin.hashnode.dev](https://sishodiarobin.hashnode.dev/salesforce-flow-orchestration-stages-steps-and-work-items-with-admin-ii-interview-q-a). This is an automated backup; read and comment on the blog.

*Some business processes take days, involve several people, and need to wait for each other. A single flow is not built for that. Flow Orchestration is, and Admin II interviews ask when you would use it instead of a normal flow or an approval process.*

---

## Flow Orchestration at a Glance

| Piece | What it does | Key point |
| --- | --- | --- |
| **Orchestration** | A process made of stages that run in order | Built in Flow Builder |
| **Stage** | A phase of the process, such as Request or Review | Stages run one after another |
| **Background step** | Runs an autolaunched flow automatically | No person needed |
| **Interactive step** | Gives a person a task, usually a screen flow | Creates a work item |
| **Work item** | The task a person sees and completes | Shown in the Orchestration Work Guide |

---

## Interview Q&A

### 1. What is Flow Orchestration?

A way to build a **multi-step, multi-person process** that can run for days. It links several flows into **stages** and **steps**, and waits for each part to finish before moving on.

> **Tip:** Think "a process with a timeline and several owners".

### 2. What is the difference between a stage and a step?

A **stage** is a phase of the process. A **step** is one piece of work inside a stage. Stages run in order, and steps inside a stage can run in order or side by side.

> **Tip:** Stage = phase, step = task.

### 3. What are background and interactive steps?

A **background step** runs an autolaunched flow with no person involved. An **interactive step** is assigned to a **user, queue or group** and runs a **screen flow** for them.

> **Tip:** Use interactive steps for human work, background steps for system work.

### 4. How do people see and finish their work?

Interactive steps create **work items**. People see them in the **Orchestration Work Guide** on a record page, or in their work items list, and complete them by running the screen flow.

> **Tip:** Add the Work Guide component to the record page, or users will not find their tasks.

### 5. When do you use orchestration, a flow or an approval process?

Use a **normal flow** for one quick transaction. Use an **approval process** for a simple approve or reject. Use **orchestration** when several people and automated parts must work together over time.

> **Tip:** Do not use orchestration for a process that one flow can do.

### 6. How do you keep an eye on running orchestrations?

Check the running orchestrations and their work items for steps that are waiting or stuck, and add fault handling to the flows they call. Check the current Salesforce documentation for the exact monitoring pages and for which editions include Flow Orchestration.

> **Tip:** A step that waits forever usually has no owner or an unreachable user.

---

## Scenario Question

**"When a high-priority Case is created, the system must log it, a team lead must review it, and then support must follow up. How do you build it?"**

1. Create a **record-triggered orchestration** on Case for high-priority records
2. Add a **Triage stage** with a **background step** that runs an autolaunched flow to set the fields
3. Add a **Review stage** with an **interactive step** assigned to the team lead's queue that runs a screen flow
4. Add a **Follow-up stage** with a step for the support team
5. Add the **Work Guide** to the Case page, add fault handling, and test in a sandbox

---

## Hands-On: Try It in Your Own Org

1. Create an **autolaunched flow** `Triage Case` that updates a field on the Case, and make the record Id an input variable.
2. Create a **screen flow** `Review Case` with an input variable `recordId` marked **Available for input**, and a screen that shows the Case.
3. Go to **Setup > Flows > New Flow** and choose an **Orchestration** type, such as a record-triggered orchestration on Case.
4. Add a stage named `Triage` and add a **background step** that runs `Triage Case`.
5. Add a second stage named `Review` and add an **interactive step** assigned to yourself that runs `Review Case`.
6. Save and activate the orchestration.
7. Create a test Case, then open it and use the **Orchestration Work Guide** (add the component to the Case page if needed) to finish your work item.
8. Clean up: deactivate the orchestration and flows, and delete the test Case.

---

## Common Mistakes

- Using orchestration for something one flow could do.
- Forgetting to mark the screen flow's input variable **Available for input**.
- Not adding the Work Guide to the page, so users cannot find their work items.
- Assigning an interactive step to a user who is inactive or on leave.
- Skipping fault handling in the flows that steps call.

---

## Quick Cheat Sheet

- **Orchestration** = stages and steps for long processes
- **Stage** = a phase, runs in order
- **Background step** = autolaunched flow
- **Interactive step** = screen flow for a person
- **Work item** = the task a person sees
- **Where to see it** = Orchestration Work Guide

---

## Key Takeaways

- Orchestration is for long, multi-person processes.
- Background steps do system work, interactive steps do human work.
- Put the Work Guide on the page so people can finish their tasks.
- Check edition availability and keep orchestrations simple.

**Next up:** a new topic in the Admin II series.

*Part of #120DaysOfSalesforce. Where would you use orchestration? Tell me below.*
