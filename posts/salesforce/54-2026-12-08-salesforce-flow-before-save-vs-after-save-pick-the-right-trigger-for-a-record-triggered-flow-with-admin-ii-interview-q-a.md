---
title: "Salesforce Flow Before-Save vs After-Save: Pick the Right Trigger for a Record-Triggered Flow, with Admin II Interview Q&A"
date: 2026-12-08T10:47:04+00:00
canonical_url: https://sishodiarobin.hashnode.dev/salesforce-flow-before-save-vs-after-save-pick-the-right-trigger-for-a-record-triggered-flow-with-admin-ii-interview-q-a
cover_image: https://cdn.hashnode.com/uploads/covers/6693dc4e158429a5c6ab492f/7102a8c5-a6ee-4862-8ec8-225df3a5dcf2.png
tags: ["Salesforce", "Salesforce Flow", "Salesforce Admin", "trailblazer"]
brief: "Record-triggered flows can run before a record is saved or after. The choice changes speed, what you can do, and how many limits you use. Admin II…"
series: "Salesforce"
serial: 54
---

> Originally published at [sishodiarobin.hashnode.dev](https://sishodiarobin.hashnode.dev/salesforce-flow-before-save-vs-after-save-pick-the-right-trigger-for-a-record-triggered-flow-with-admin-ii-interview-q-a). This is an automated backup; read and comment on the blog.

*Record-triggered flows can run before a record is saved or after. The choice changes speed, what you can do, and how many limits you use. Admin II interviews ask which one to pick, and why.*

---

## Before-Save and After-Save at a Glance

| Piece | What it does | Key point |
| --- | --- | --- |
| **Before-save flow** | Runs before the record is written to the database | Fast, can update the triggering record without extra DML |
| **After-save flow** | Runs after the record is saved | Can create or update related records and call actions |
| **Entry conditions** | Rules that decide if the flow runs at all | Keep them tight to avoid needless runs |
| **Run when** | Created, updated, or created or updated | Pick the one you need |
| **Only when changed** | Runs only if a field value actually changes | Helps prevent repeated runs |

---

## Interview Q&A

### 1. What is the difference between before-save and after-save flows?

A **before-save** flow runs before the record is saved, so it can change fields on the same record very quickly. An **after-save** flow runs once the record exists, so it can create or update other records, send emails and call actions.

> **Tip:** Same record means before, other records means after.

### 2. Why are before-save flows faster?

They update the triggering record **without a separate update**, so there is no extra DML for that change. That is why Salesforce recommends them for simple field updates on the same record.

> **Tip:** No extra update, less load.

### 3. When must you use an after-save flow?

When you need to **create or update related records**, send notifications, call Apex or subflows that need the record Id, or use the record after it has been committed.

> **Tip:** Need the Id? After-save.

### 4. What are entry conditions?

They are the criteria a record must meet for the flow to start. Use them to run the flow only when it is **really needed**, such as when a Status field changes to a certain value.

> **Tip:** Tight conditions, fewer runs.

### 5. How do you stop a flow from running again and again?

Use **Only when a record is updated to meet the condition requirements**, or compare the new value with the **prior value**, and avoid updating the same record in a way that triggers the flow again.

> **Tip:** Change once, run once.

### 6. How do you decide in an interview answer?

Say: "If I only change fields on the same record, I use **before-save**. If I touch other records or need actions, I use **after-save**." Then mention entry conditions and testing in a sandbox.

> **Tip:** Same record, before. Anything else, after.

---

## Scenario Question

**"When an Opportunity moves to Closed Won, set a Close Note on the same record and create a follow-up Task. How do you build it?"**

1. Build a **before-save** record-triggered flow on Opportunity with the entry condition Stage equals Closed Won, run when the Stage **changes** to that value
2. Use an **Assignment** to set the Close Note field on the same record
3. Build an **after-save** flow on the same object and condition to **create the Task**
4. Add a **fault path** to the after-save flow
5. Test in a sandbox with a single record and with a bulk load

---

## Hands-On: Try It in Your Own Org

1. In a Developer Edition or sandbox org, add a text field called `Practice Note` on Account.
2. Create a **record-triggered flow** on Account and choose **Fast Field Updates** (before-save).
3. Set the entry condition to **Rating equals Hot**, and run when a record is created or updated.
4. Add an **Assignment** that sets `Practice Note` to a short message.
5. Save and activate, then edit an Account and set Rating to Hot.
6. Check that `Practice Note` is filled in after saving.
7. Optional: create an **after-save** flow that creates a Task for the Account.
8. Clean up: deactivate and delete the flows and the practice field.

---

## Common Mistakes

- Using an after-save flow for a simple same-record update.
- Trying to create related records in a before-save flow.
- Skipping entry conditions, so the flow runs on every save.
- Updating the triggering record in an after-save flow without a guard, which can cause repeat runs.
- Not testing with bulk data.

---

## Quick Cheat Sheet

- **Before-save** = same record, fast
- **After-save** = other records and actions
- **Entry conditions** = decide if it runs
- **Only when changed** = avoid repeat runs
- **Need the Id** = after-save
- **Test in bulk** = always

---

## Key Takeaways

- Same-record field updates belong in before-save flows.
- Related records, emails and actions belong in after-save flows.
- Tight entry conditions save limits and avoid loops.
- Test with one record and with bulk data in a sandbox.

**Next up:** a new topic in the Admin II series.

*Part of #120DaysOfSalesforce. Which do you reach for first, before-save or after-save? Tell me below.*
