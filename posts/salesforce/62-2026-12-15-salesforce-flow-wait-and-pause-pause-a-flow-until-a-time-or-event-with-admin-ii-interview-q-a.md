---
title: "Salesforce Flow Wait and Pause: Pause a Flow Until a Time or Event, with Admin II Interview Q&A"
date: 2026-12-15T08:11:57+00:00
canonical_url: https://sishodiarobin.hashnode.dev/salesforce-flow-wait-and-pause-pause-a-flow-until-a-time-or-event-with-admin-ii-interview-q-a
cover_image: https://cdn.hashnode.com/uploads/covers/6693dc4e158429a5c6ab492f/48157e47-f3d3-4983-974f-b230ee6058fa.png
tags: ["Salesforce", "Salesforce Flow", "Salesforce Admin", "trailblazer"]
brief: "Not every flow should do everything at once. Sometimes you need to wait three days before a reminder, or hold until a record reaches a certain state. Flow…"
series: "Salesforce"
serial: 62
---

> Originally published at [sishodiarobin.hashnode.dev](https://sishodiarobin.hashnode.dev/salesforce-flow-wait-and-pause-pause-a-flow-until-a-time-or-event-with-admin-ii-interview-q-a). This is an automated backup; read and comment on the blog.

Not every flow should do everything at once. Sometimes you need to wait three days before a reminder, or hold until a record reaches a certain state. Flow has elements that pause an interrupted or running flow until a time or an event, and knowing which one to choose is a common interview topic.

## At a glance

| Piece | What it means |
| --- | --- |
| **Wait element** | Pauses the flow until a condition, a date or an amount of time is met |
| **Wait for amount of time** | Resumes after a set period, such as three days |
| **Wait until date** | Resumes at a specific date or time |
| **Wait for conditions** | Resumes when an event happens, such as a platform event arriving |
| **Pause element** | Pauses a flow until a resume event or condition so it can continue later |
| **Scheduled path** | A record-triggered flow option that runs a path at a set time after the trigger |

Which of these are available depends on the flow type, so check the current documentation.

## Interview Q&A

**1. Why would a flow need to wait?**
Because some actions should happen later, such as sending a follow-up after three days or checking a status after a delay.

**2. What is the difference between waiting for a time and waiting for conditions?**
Waiting for time resumes on a clock, either after an amount of time or at a date. Waiting for conditions resumes when an event happens.

**3. How is a Wait different from a scheduled path?**
A scheduled path belongs to a record-triggered flow and runs a branch at a set time after the trigger. A Wait element pauses inside a flow that is already running. For simple delayed actions on a record, a scheduled path is often the simpler choice.

**4. What happens to a paused flow?**
Salesforce stores the paused interview and resumes it when the event or time arrives. You can see paused interviews in Setup and manage them there.

**5. Does the record change while the flow is waiting?**
It can. The record may be edited or even deleted during the wait, so look up the record again after resuming and check that it still matches.

**6. What should I watch for with limits?**
Paused interviews count against limits and need monitoring, so check the current limits in the documentation and avoid creating many long waits you do not need.

**Tips**

- Re-check the record after the wait ends.
- Use a scheduled path first for simple "do this later" cases.
- Name your wait outcomes so the flow is easy to read.

## Scenario

When a case is escalated, the owner should get a reminder if nothing has happened in two days. A record-triggered flow starts on escalation, waits two days, looks the case up again, and sends the reminder only if the case is still open and unchanged.

## Hands-On: try it in your own org

1. Open a sandbox or Developer Edition org and go to **Setup > Flows > New Flow**.
2. Choose a flow type that supports the Wait or scheduled path option, and check the documentation for the one you pick.
3. Add an element that fits your test, such as a **Wait for Amount of Time** set to a short period, or a scheduled path with a short delay.
4. After the wait, add **Get Records** to find the record again.
5. Add a **Decision** that checks the record is still in the state you expect.
6. Add a simple action, such as creating a task, on the path where it is.
7. Activate, trigger the flow with a test record, and watch the paused interview in Setup, then confirm the task is created after the wait.
8. Clean up: deactivate the flow, delete any paused interviews and the test records.

## Common mistakes

- Using a Wait when a scheduled path would be simpler.
- Assuming the record is unchanged after the wait.
- Creating very long waits without monitoring them.
- Forgetting that deactivating a flow does not clear paused interviews on its own.
- Not testing with a short wait first.

## Cheat sheet

- **Time wait** resumes on a clock.
- **Condition wait** resumes on an event.
- **Scheduled path** is the simple option for record-triggered flows.
- **Re-check** the record after resuming.
- **Test short** first.

## Key takeaways

- Choose the simplest delay that does the job.
- Always re-check data after a wait.
- Monitor paused interviews.
- Confirm availability for your flow type in the documentation.

*Part of #120DaysOfSalesforce.*
