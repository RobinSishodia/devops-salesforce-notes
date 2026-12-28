---
title: "Salesforce Flow Delete Triggers: Run Logic When a Record Is Deleted, with Admin II Interview Q&A"
date: 2026-12-28T13:05:40+00:00
canonical_url: https://sishodiarobin.hashnode.dev/salesforce-flow-delete-triggers-run-logic-when-a-record-is-deleted-with-admin-ii-interview-q-a
cover_image: https://cdn.hashnode.com/uploads/covers/6693dc4e158429a5c6ab492f/867795f0-42eb-44d6-8d93-7a16779810cd.png
tags: ["Salesforce", "Salesforce Flow", "Salesforce Admin", "trailblazer"]
brief: "A record-triggered flow can start when a record is deleted. It runs before the delete happens, so you can still read the record and decide what should…"
series: "Salesforce"
serial: 74
---

> Originally published at [sishodiarobin.hashnode.dev](https://sishodiarobin.hashnode.dev/salesforce-flow-delete-triggers-run-logic-when-a-record-is-deleted-with-admin-ii-interview-q-a). This is an automated backup; read and comment on the blog.

A record-triggered flow can start when a record is deleted. It runs before the delete happens, so you can still read the record and decide what should happen next. This is a useful way to add a safety check, and it comes up in Admin II interviews.

## At a glance

| Part | What it is | Good to know |
| --- | --- | --- |
| Trigger | A record is deleted | Chosen when you start the flow |
| Timing | Before the record is deleted | The record still exists |
| $Record | The record being deleted | Read its values, do not edit it |
| Typical use | Checks, logging and clear errors | Keep the logic light |

## Interview Q&A

**1. Can a flow run when a record is deleted?**
Yes. A record-triggered flow can start when a record is deleted. You choose that option when you set up the trigger.
*Tip: say that you pick the delete trigger on the start element.*

**2. When does it run?**
It runs before the record is deleted, so the record's values can still be read. Check the current documentation for the exact behavior in your org.
*Tip: mention that the record still exists at that point.*

**3. What does $Record hold in a delete flow?**
It holds the record that is being deleted. You can read its values, but you do not edit it.
*Tip: read, do not edit.*

**4. What can I use it for?**
Checks, logging and clear error messages. Keep the logic light, because it runs as part of the delete.
*Tip: simple checks are the best fit.*

**5. Can I stop a delete?**
A custom error can block the delete and show a clear message to the user. Use it with care so that users understand what to fix.
*Tip: always write a message that says what to do next.*

**6. Is there anything I should verify?**
Yes. Delete behavior and limits can change, so check the current documentation.
*Tip: verify first, then build.*

## Scenario

Your team does not want accounts deleted while they still have open cases. A record-triggered flow on Account runs when an account is deleted. It gets the open cases for that account and checks the count. If there are any, it shows a custom error that says to close the cases first.

## Hands-On: try it in your own org

1. Go to Setup and open Flows.
2. Create a new Record-Triggered Flow on Account, and choose the option to run when a record is deleted.
3. Add a Get Records element for Case where the account matches $Record and the case is not closed.
4. Add a Decision that checks whether any cases were found.
5. On the matching path, add a Custom Error element with a clear message.
6. Save and activate the flow.
7. In a test account with an open case, try to delete the account and read the message. Then try with an account that has no open cases.
8. Clean up: deactivate and delete the test flow and the test records.

## Common mistakes

- Trying to edit the record that is being deleted.
- Showing an unclear error message.
- Putting heavy logic in a delete flow.
- Forgetting to test with records that should be allowed to delete.
- Not checking the current documentation for delete behavior and limits.

## Cheat sheet

- Trigger = a record is deleted
- Timing = before the delete
- $Record = the record being deleted
- Error = can block the delete
- Logic = keep it light
- Docs = check the current limits

## Key takeaways

- A record-triggered flow can run when a record is deleted.
- Read the record, and keep the logic light.
- A custom error can block the delete with a clear message.
- Check the current documentation for behavior and limits.

*Part of #120DaysOfSalesforce.*
