---
title: "Salesforce Flow Governor Limits: Bulkify Your Flows and Avoid Limit Errors, with Admin II Interview Q&A"
date: 2026-12-03T18:28:52+00:00
canonical_url: https://sishodiarobin.hashnode.dev/salesforce-flow-governor-limits-bulkify-your-flows-and-avoid-limit-errors-with-admin-ii-interview-q-a
cover_image: https://cdn.hashnode.com/uploads/covers/6693dc4e158429a5c6ab492f/d90d75d9-0f77-4c7d-8ff9-8d7902db78ff.png
tags: ["Salesforce", "Salesforce Flow", "Salesforce Admin", "trailblazer"]
brief: "Flows that work perfectly on one test record can fail when 200 records are saved at once. Admin II interviews love governor limits, and the answer is…"
series: "Salesforce"
serial: 50
---

> Originally published at [sishodiarobin.hashnode.dev](https://sishodiarobin.hashnode.dev/salesforce-flow-governor-limits-bulkify-your-flows-and-avoid-limit-errors-with-admin-ii-interview-q-a). This is an automated backup; read and comment on the blog.

*Flows that work perfectly on one test record can fail when 200 records are saved at once. Admin II interviews love governor limits, and the answer is almost always "bulkify".*

---

## Flow Limits at a Glance

| Idea | What it means | Key point |
| --- | --- | --- |
| **Governor limits** | Caps on what one transaction can do | They protect the shared platform |
| **Transaction** | One save and everything it triggers | Flows, triggers and rules share the limits |
| **Bulkification** | Handling many records in one go | Flow does much of it for you |
| **SOQL and DML** | Queries and saves | The two limits admins hit most |
| **Collections** | A group of records in a variable | Use them to save once at the end |

---

## Interview Q&A

### 1. What are governor limits?

Limits on how many queries, saves and other operations one **transaction** can use. Salesforce is multi-tenant, so the limits stop one process from using too many shared resources.

> **Tip:** Say "multi-tenant" and you sound like you understand why.

### 2. What are the two limits admins hit most often in flows?

The number of **queries (Get Records)** and the number of **saves (Create, Update, Delete)** in one transaction. Check the current documentation for the exact numbers.

> **Tip:** The usual cause is a Get or Update element inside a loop.

### 3. What does bulkification mean in a flow?

Writing the flow so it works well when **many records** are saved at once. Flow bulkifies much of its work automatically, but you can still break it with elements placed in the wrong spot.

> **Tip:** Think "once for all the records", not "once per record".

### 4. How do you avoid hitting limits inside a loop?

Do **not** put Get Records, Create, Update or Delete **inside** a loop. Inside the loop, only change values and **add records to a collection**. After the loop, do **one** Update Records on the collection.

> **Tip:** Loop to prepare, save once after the loop.

### 5. How do you reduce queries?

Get the records you need **once** before the loop and reuse them, filter the query so it returns only what you need, and avoid repeating the same query in several places.

> **Tip:** A filtered Get Records is cheaper than a loop of queries.

### 6. How do you find out which limit you hit?

Read the **error message or flow fault email**, run a **debug** with a bulk of test records, and look at the debug and logs. Then move the element out of the loop or reduce the work.

> **Tip:** Always test with many records, not just one.

---

## Scenario Question

**"A record-triggered flow works for one Opportunity but fails when a data load updates 200. How do you fix it?"**

1. Find the element that fails, which is often a **Get Records or Update Records inside a loop**
2. Move the **Get Records before the loop**
3. Inside the loop, **assign values and add the record to a collection**
4. After the loop, use **one Update Records** on the collection
5. Add a **fault path**, then test with **200 records** in a sandbox

---

## Hands-On: Try It in Your Own Org

1. Create a **Number custom field** on Contact called `Visit Count`.
2. Create a **record-triggered flow** on Account, after save, that runs when the Account is updated.
3. Add **Get Records** to get the Contacts of the Account, **before** any loop.
4. Add a **Loop** over the Contacts. Inside it, add an **Assignment** that sets `Visit Count` and adds the Contact to a collection variable.
5. After the loop, add **one Update Records** that uses the collection.
6. Save and activate it, then update an Account with several Contacts and check the result.
7. Use **Debug** to see how the flow runs.
8. Clean up: deactivate the flow and delete the field and test data.

---

## Common Mistakes

- Putting Get Records or Update Records inside a loop.
- Testing with only one record.
- Running the same query several times instead of once.
- Skipping a fault path, so a limit error stops the whole save.
- Forgetting that flows, triggers and rules share one transaction and one set of limits.

---

## Quick Cheat Sheet

- **Governor limits** = caps per transaction
- **Bulkify** = handle many records at once
- **In the loop** = assign and add to a collection
- **After the loop** = one save
- **Before the loop** = one query
- **Test** = with many records

---

## Key Takeaways

- Governor limits protect the shared platform, so every flow must respect them.
- Never put queries or saves inside a loop.
- Collect records, then save once after the loop.
- Test with many records, and check the current documentation for exact limits.

**Next up:** a new topic in the Admin II series.

*Part of #120DaysOfSalesforce. What is the biggest record count you have tested a flow with? Tell me below.*
