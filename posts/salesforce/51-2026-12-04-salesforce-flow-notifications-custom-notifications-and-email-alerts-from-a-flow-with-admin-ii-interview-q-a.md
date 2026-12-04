---
title: "Salesforce Flow Notifications: Custom Notifications and Email Alerts from a Flow, with Admin II Interview Q&A"
date: 2026-12-04T09:05:23+00:00
canonical_url: https://sishodiarobin.hashnode.dev/salesforce-flow-notifications-custom-notifications-and-email-alerts-from-a-flow-with-admin-ii-interview-q-a
cover_image: https://cdn.hashnode.com/uploads/covers/6693dc4e158429a5c6ab492f/8a0cc1f8-ecfe-4e17-b89a-728af2ac48ac.png
tags: ["Salesforce", "Salesforce Flow", "Salesforce Admin", "trailblazer"]
brief: "A flow that does its job quietly is only half useful. People need to know when something needs them. Admin II interviews ask how a flow can tell users, and…"
series: "Salesforce"
serial: 51
---

> Originally published at [sishodiarobin.hashnode.dev](https://sishodiarobin.hashnode.dev/salesforce-flow-notifications-custom-notifications-and-email-alerts-from-a-flow-with-admin-ii-interview-q-a). This is an automated backup; read and comment on the blog.

*A flow that does its job quietly is only half useful. People need to know when something needs them. Admin II interviews ask how a flow can tell users, and which tool to pick.*

---

## Flow Notifications at a Glance

| Piece | What it does | Key point |
| --- | --- | --- |
| **Custom notification type** | A named kind of notification you create in Setup | Needed before a flow can send one |
| **Send Custom Notification action** | A Flow action that sends the notification to users, groups or queues | Shows in the bell and can open a record |
| **Send Email action** | A Flow action that sends an email | Good for people outside Salesforce too |
| **Email alert** | A saved email with a template and recipients | Can be called from a flow |
| **Recipients** | The people who get it | Use record fields, a collection or Ids |

---

## Interview Q&A

### 1. How can a flow tell a user that something needs their attention?

It can send a **custom notification**, send an **email**, or call an **email alert**. A custom notification appears in the Salesforce notification bell and can take the user straight to a record.

> **Tip:** Say "bell for in-app, email for outside".

### 2. What do you set up before a flow can send a custom notification?

Create a **custom notification type** in Setup, and choose where it is delivered, such as desktop and mobile. The flow then uses that type in the **Send Custom Notification** action.

> **Tip:** No notification type means no action to choose.

### 3. Who can receive a custom notification?

You give the action a **list of recipient Ids**, such as users, groups, queues or the record owner. Build the list with a variable or a collection, and check the current documentation for exactly which Ids are allowed.

> **Tip:** Store the recipient Id in a variable first.

### 4. When do you use an email alert instead of the Send Email action?

Use an **email alert** when you want a saved template with fixed recipients that others can reuse. Use **Send Email** when the subject, body or recipients change with the flow data.

> **Tip:** Reuse means email alert, dynamic means Send Email.

### 5. How do you make the message useful?

Put the **record name and the reason** in the title and body, and set the **target record** so the user can click straight to it. Keep it short.

> **Tip:** A notification without a link wastes the user's time.

### 6. How do you avoid annoying people?

Send only when something **changes or needs action**, send to the right person or queue, and avoid sending one message per record in a loop. Check the current limits for emails and notifications.

> **Tip:** Fewer, clearer messages get read.

---

## Scenario Question

**"When a Case is escalated, the Case owner's manager must be told straight away. How do you build it?"**

1. Create a **custom notification type** called `Case Escalated`
2. Create a **record-triggered flow** on Case when the Escalated field becomes true
3. Use **Get Records** or a related field to find the **owner's manager Id**
4. Add a **Send Custom Notification** action with a clear title, a short body, the manager as the recipient, and the Case as the target
5. Add a **fault path**, then test in a sandbox

---

## Hands-On: Try It in Your Own Org

1. Go to **Setup > Notification Builder > Custom Notifications** and create a type called `Practice Alert`.
2. Create a **screen flow** with a text input called `Message`.
3. Add a **Get Records** element that gets your own User record, or use the running user's Id.
4. Add a **Send Custom Notification** action that uses your `Practice Alert` type, the `Message` input as the body, and your user Id as the recipient.
5. Save, activate and run the flow.
6. Open the **notification bell** and check that the message arrived.
7. Optional: set a target record and click the notification.
8. Clean up: deactivate and delete the flow and the notification type.

---

## Common Mistakes

- Forgetting to create the notification type first.
- Sending to a user list that is empty, so nothing happens.
- Not setting a target record, so users cannot jump to the work.
- Sending one notification for every record inside a loop.
- Skipping a fault path, so a failed send is never noticed.

---

## Quick Cheat Sheet

- **Notification type** = set up in Setup first
- **Send Custom Notification** = bell and mobile alert
- **Send Email** = dynamic email from the flow
- **Email alert** = saved, reusable email
- **Target record** = where the click goes
- **Recipients** = Ids in a variable or collection

---

## Key Takeaways

- Flows can notify people with custom notifications and emails.
- Create the notification type before you build the flow.
- Add a clear title, a short body and a target record.
- Send fewer, clearer messages, and check the current documentation for limits.

**Next up:** a new topic in the Admin II series.

*Part of #120DaysOfSalesforce. How do you tell your users that a flow needs them? Tell me below.*
