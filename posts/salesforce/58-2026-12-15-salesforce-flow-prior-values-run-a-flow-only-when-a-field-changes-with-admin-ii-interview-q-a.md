---
title: "Salesforce Flow Prior Values: Run a Flow Only When a Field Changes, with Admin II Interview Q&A"
date: 2026-12-15T07:04:36+00:00
canonical_url: https://sishodiarobin.hashnode.dev/salesforce-flow-prior-values-run-a-flow-only-when-a-field-changes-with-admin-ii-interview-q-a
cover_image: https://cdn.hashnode.com/uploads/covers/6693dc4e158429a5c6ab492f/d1be1fc0-0812-4a05-97ab-77ccc3026891.png
tags: ["Salesforce", "Salesforce Flow", "Salesforce Admin", "trailblazer"]
brief: "A record-triggered flow can run on every save, or only when something specific changes. Running only when it matters saves limits and prevents repeat…"
series: "Salesforce"
serial: 58
---

> Originally published at [sishodiarobin.hashnode.dev](https://sishodiarobin.hashnode.dev/salesforce-flow-prior-values-run-a-flow-only-when-a-field-changes-with-admin-ii-interview-q-a). This is an automated backup; read and comment on the blog.

*A record-triggered flow can run on every save, or only when something specific changes. Running only when it matters saves limits and prevents repeat actions. Admin II interviews ask how you compare a field's new value with its old one.*

---

## Flow Prior Values at a Glance

| Piece | What it does | Key point |
| --- | --- | --- |
| **$Record** | The record as it is now, after the change | Use it for the new value |
| **$Record\_\_Prior** | The record as it was before the update | Use it for the old value |
| **Entry conditions** | Rules that decide if the flow runs at all | Check before any element runs |
| **Only when a record is updated to meet the conditions** | Runs once when the conditions become true | Stops repeat runs on later saves |
| **Formula condition** | A custom formula that must be true to run | Handy for comparing new and old |

---

## Interview Q&A

### 1. What is $Record\_\_Prior?

It is a global variable in an update-triggered flow that holds the record's **values before the change**. You compare it with **$Record**, which holds the new values.

> **Tip:** Prior is before, Record is after.

### 2. How do you run a flow only when a field changes?

Use **entry conditions** and add a formula that compares the field on **$Record** with the same field on **$Record\_\_Prior**. The flow starts only when the two are different.

> **Tip:** Compare new with old, not just new.

### 3. What does "only when a record is updated to meet the condition requirements" do?

It runs the flow **once, when the record starts to meet the conditions**, instead of on every later save while the conditions stay true. That helps stop the same action from repeating.

> **Tip:** Once when it becomes true.

### 4. Why not just check the new value in a Decision?

A decision inside the flow runs **after the flow has already started**, so it still uses a run. Entry conditions stop the flow **before** it starts, which saves work and limits.

> **Tip:** Filter at the door, not inside.

### 5. Can you use $Record\_\_Prior in a create-triggered flow?

No, because a new record has **no earlier version**. Check the current documentation for which triggers support prior values.

> **Tip:** No history on create.

### 6. What goes wrong with a status field and repeat emails?

If a flow sends an email whenever Status is "Closed", it sends again on every later save of a closed record. Use **a change check** so it runs only when the status **becomes** Closed.

> **Tip:** Becomes, not is.

---

## Scenario Question

**"A flow emails the owner whenever a case is Closed, but owners get several emails per case. How do you fix it?"**

1. Open the flow and look at its **entry conditions**
2. Notice the flow runs on **every save** of a closed case
3. Change it to run **only when a record is updated to meet the conditions**, or add a formula that checks **$Record\_\_Prior** for a different status
4. Save as a **new version** and test with a closed case saved twice
5. Confirm that only **one email** is sent, then activate

---

## Hands-On: Try It in Your Own Org

1. In a Developer Edition or sandbox org, create a **record-triggered flow** on **Case** that runs after save, for updates only.
2. Set the entry condition **Status equals Closed**.
3. Add a **Create Records** element that creates a **Task** with the subject `Case closed`.
4. Activate the flow, close a case, then edit and save the same case again, and count the tasks.
5. Open the flow, save a **new version**, and set it to run only when a record is updated to meet the conditions.
6. Activate it and repeat the test, and compare the number of tasks.
7. Optional: replace that setting with a formula that compares **$Record** with **$Record\_\_Prior**.
8. Clean up: deactivate the flow and delete the test tasks and case.

---

## Common Mistakes

- Running a flow on every save when it should run only on a change.
- Checking the new value only and forgetting the old one.
- Using a Decision inside the flow instead of entry conditions.
- Expecting prior values to exist on a newly created record.
- Not testing by saving the same record twice.

---

## Quick Cheat Sheet

- **$Record** = the new values
- **$Record\_\_Prior** = the old values
- **Entry conditions** = stop it early
- **Only when updated to meet** = once, not every save
- **Becomes** = not just is
- **Test twice** = save the record two times

---

## Key Takeaways

- Compare $Record with $Record\_\_Prior to react to a change.
- Use entry conditions so the flow does not start when it should not.
- Choose the run-once option to stop repeat actions.
- Always test by saving the same record more than once.

**Next up:** a new topic in the Admin II series.

*Part of #120DaysOfSalesforce. How do you stop a flow from running twice? Tell me below.*
