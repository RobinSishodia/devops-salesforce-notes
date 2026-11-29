---
title: "Salesforce Platform Events: Publish Once and Let Many Flows React, with Admin II Interview Q&A"
date: 2026-11-29T05:47:04+00:00
canonical_url: https://sishodiarobin.hashnode.dev/salesforce-platform-events-publish-once-and-let-many-flows-react-with-admin-ii-interview-q-a
cover_image: https://cdn.hashnode.com/uploads/covers/6693dc4e158429a5c6ab492f/d93a3533-d0e7-494d-9d82-e887250d4987.png
tags: ["Salesforce", "Salesforce Flow", "Salesforce Admin", "trailblazer"]
brief: "Sometimes one part of your org should announce that something happened, and other parts should react on their own. Platform events do that, and Platform…"
series: "Salesforce"
serial: 46
---

> Originally published at [sishodiarobin.hashnode.dev](https://sishodiarobin.hashnode.dev/salesforce-platform-events-publish-once-and-let-many-flows-react-with-admin-ii-interview-q-a). This is an automated backup; read and comment on the blog.

*Sometimes one part of your org should announce that something happened, and other parts should react on their own. Platform events do that, and Platform Event-Triggered Flows let an admin subscribe without writing code. Admin II interviews ask about both.*

---

## Platform Events at a Glance

| Piece | What it does | Key point |
| --- | --- | --- |
| **Platform event** | A custom message that says "something happened" | The API name ends in `__e` |
| **Publisher** | Sends the event | A flow, Apex or an API call |
| **Subscriber** | Reacts to the event | A flow, Apex trigger or an outside system |
| **Platform Event-Triggered Flow** | A flow that starts when an event arrives | Runs asynchronously |
| **Publish behavior** | When the event is sent | Immediately, or after the transaction commits |

---

## Interview Q&A

### 1. What is a platform event?

A **custom event message** that you define in Setup. It carries a few fields, and any number of subscribers can react to it. It is not a normal record that you edit later.

> **Tip:** Think of it as a notice board, not a database table.

### 2. How do you publish an event?

With a **Create Records** element in a flow that creates the event, or with Apex or an API call from an outside system.

> **Tip:** In a flow, you publish by creating a record of the event type.

### 3. How do you subscribe to an event?

With a **Platform Event-Triggered Flow**, an Apex trigger, or an outside system that listens to the event channel.

> **Tip:** As an admin, the flow is your no-code way to subscribe.

### 4. Why not just update the record directly?

Events **decouple** the sender from the receivers. One event can start several flows or notify an outside system, and the publisher does not need to know who is listening.

> **Tip:** Use events when more than one thing should react, or when another system is involved.

### 5. When does the subscriber flow run, and as whom?

It runs in its **own transaction**, after the event is published, and by default as the **Automated Process** user, so set owners yourself.

> **Tip:** Do not assume the subscriber sees the same data context as the publisher.

### 6. How do you check what happened?

Platform events are not stored like normal records, so you cannot report on them. Use **debug logs**, the flow's **error emails** and **Paused and Failed Flow Interviews** in Setup.

> **Tip:** Add a fault path so failures are not silent.

---

## Scenario Question

**"When a high-priority Case is escalated, notify the on-call team and also log it for an outside system. How do you build it?"**

1. Create a platform event `Case Alert` with fields such as `Case Number` and `Message`
2. In a **record-triggered flow** on Case, add **Create Records** to publish a `Case Alert` event
3. Build a **Platform Event-Triggered Flow** that creates a Task for the on-call team
4. Let the outside system subscribe to the same event
5. Add fault paths and test in a sandbox

---

## Hands-On: Try It in Your Own Org

1. Go to **Setup > Platform Events > New Platform Event** and create `Case Alert` with the plural label `Case Alerts`.
2. Add a text field `Message`.
3. Go to **Setup > Flows > New Flow** and pick **Platform Event-Triggered Flow**. Choose `Case Alert` as the event.
4. Add **Create Records** for a Task with Subject = `Case alert received` and Description = `{!$Record.Message__c}`. Set the owner.
5. Add a fault path, then **Save** and **Activate**.
6. Create a **record-triggered flow** on Case (when a record is created) with **Create Records** that creates a `Case Alert` with Message = `New case: {!$Record.CaseNumber}`.
7. Create a test Case and check that a Task appears.
8. Clean up: deactivate both flows and delete the test data.

---

## Common Mistakes

- Treating a platform event like a normal record you can query or edit.
- Forgetting that the subscriber runs later, in its own transaction.
- Not setting an owner, because the flow runs as the Automated Process user.
- Using an event when a simple record update would do.
- Skipping fault paths and not noticing failed deliveries.

---

## Quick Cheat Sheet

- **Event** = a message that says something happened
- **Publish** = Create Records, Apex or API
- **Subscribe** = Platform Event-Triggered Flow, Apex or outside system
- **Runs** = asynchronously, own transaction
- **Runs as** = Automated Process by default
- **Check** = debug logs and failed interviews

---

## Key Takeaways

- Platform events send a message that many subscribers can react to.
- Admins can subscribe with a Platform Event-Triggered Flow.
- The subscriber runs later in its own transaction, so set owners and add fault paths.
- Limits apply to publishing and delivery, so check the current Platform Events Developer Guide.

**Next up:** a new topic in the Admin II series.

*Part of #120DaysOfSalesforce. Where would you use a platform event? Tell me below.*
