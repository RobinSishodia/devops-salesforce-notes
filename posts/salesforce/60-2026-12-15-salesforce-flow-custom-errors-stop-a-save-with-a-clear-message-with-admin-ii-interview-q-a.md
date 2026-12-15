---
title: "Salesforce Flow Custom Errors: Stop a Save with a Clear Message, with Admin II Interview Q&A"
date: 2026-12-15T07:28:00+00:00
canonical_url: https://sishodiarobin.hashnode.dev/salesforce-flow-custom-errors-stop-a-save-with-a-clear-message-with-admin-ii-interview-q-a
cover_image: https://cdn.hashnode.com/uploads/covers/6693dc4e158429a5c6ab492f/7ef74f39-b321-4047-b387-9902d08ee48e.png
tags: ["Salesforce", "Salesforce Flow", "Salesforce Admin", "trailblazer"]
brief: "A validation rule is not the only way to stop a bad save. In a record-triggered flow you can use the Custom Error element to block the save and show the…"
series: "Salesforce"
serial: 60
---

> Originally published at [sishodiarobin.hashnode.dev](https://sishodiarobin.hashnode.dev/salesforce-flow-custom-errors-stop-a-save-with-a-clear-message-with-admin-ii-interview-q-a). This is an automated backup; read and comment on the blog.

A validation rule is not the only way to stop a bad save. In a record-triggered flow you can use the **Custom Error** element to block the save and show the user a clear message. It is useful when the check needs logic that a validation rule cannot express.

## At a glance

| Piece | What it means |
| --- | --- |
| **Custom Error element** | A flow element that stops the save and shows a message |
| **Error message** | The text the user sees, which you write yourself |
| **Where it shows** | At the top of the page or next to a specific field |
| **Where it runs** | In record-triggered flows, so check the current documentation for the exact types |
| **Rollback** | The record is not saved when the error is shown |

## Interview Q&A

**1. What does the Custom Error element do?**
It stops the save and shows a message to the user. The record is not saved until the problem is fixed.

**2. How is it different from a validation rule?**
A validation rule is a single formula on one object. A flow can look up other records, use decisions and loops, and then raise an error only when the whole check fails.

**3. Can I show the message on a field?**
Yes. You can choose to show the message at the top of the page or against a field you pick. Field-level messages are easier for the user to act on.

**4. Which flow should I use it in?**
Use it in a record-triggered flow on the object where the save should be blocked. Before-save flows are quick for simple checks, and after-save flows can check related records. Confirm the supported cases in the current documentation.

**5. How do I keep the message useful?**
Say what is wrong and how to fix it, for example "Close all open tasks before closing this case."

**6. Should I still use validation rules?**
Yes, when a simple formula is enough. They are easier to read and maintain. Use the Custom Error element when you need lookups or several conditions.

**Tips**

- Put the Custom Error after a Decision so it only fires when needed.
- Give each error a unique, readable message.
- Test with a record that should pass and one that should fail.

## Scenario

A case should not be closed while it still has open tasks. A validation rule cannot count related tasks. A record-triggered flow looks up the open tasks, and a Decision checks whether any exist. If they do, the Custom Error element shows "Close all open tasks before closing this case" and stops the save.

## Hands-On: try it in your own org

1. Open a sandbox or Developer Edition org and go to **Setup > Flows > New Flow**.
2. Choose **Record-Triggered Flow** on **Case**, run when a record is updated, with the condition Status equals Closed.
3. Add **Get Records** to find open **Tasks** related to the case.
4. Add a **Decision** that checks whether the Get Records result is empty.
5. On the not-empty path, add a **Custom Error** element with a clear message.
6. Save, activate, and close a case that has an open task, then confirm the message appears and the save is blocked.
7. Complete the task and close the case again to confirm it now saves.
8. Clean up: deactivate the flow and delete the test records.

## Common mistakes

- Putting the Custom Error where it fires on every save.
- Writing a vague message such as "Error".
- Forgetting that users who bulk load data will see the error too.
- Using a flow when a simple validation rule would do.
- Not testing the passing case as well as the failing case.

## Cheat sheet

- **Custom Error** stops the save and shows a message.
- **Decision first**, error second.
- **Field or top** of the page for the message.
- **Clear text** says what to fix.
- **Test** both outcomes.

## Key takeaways

- Use Custom Error when a validation rule is not enough.
- Always guard it with a Decision.
- Write messages that tell the user how to fix the problem.
- Test both paths before activating.

*Part of #120DaysOfSalesforce.*
