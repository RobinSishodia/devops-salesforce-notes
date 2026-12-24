---
title: "Salesforce Flow Global Variables: Read User, Org and Record Context, with Admin II Interview Q&A"
date: 2026-12-24T15:39:51+00:00
canonical_url: https://sishodiarobin.hashnode.dev/salesforce-flow-global-variables-read-user-org-and-record-context-with-admin-ii-interview-q-a
cover_image: https://cdn.hashnode.com/uploads/covers/6693dc4e158429a5c6ab492f/cd553d37-d743-4c0d-a327-58ec29b62b2a.png
tags: ["Salesforce", "Salesforce Flow", "Salesforce Admin", "trailblazer"]
brief: "Flows come with built-in values that you do not have to create. These are global variables. They give you the record that triggered the flow, the user who…"
series: "Salesforce"
serial: 71
---

> Originally published at [sishodiarobin.hashnode.dev](https://sishodiarobin.hashnode.dev/salesforce-flow-global-variables-read-user-org-and-record-context-with-admin-ii-interview-q-a). This is an automated backup; read and comment on the blog.

Flows come with built-in values that you do not have to create. These are global variables. They give you the record that triggered the flow, the user who is running it, and details about the flow itself. Knowing them saves you from extra queries and makes flows easier to read.

## At a glance

| Topic | Quick answer |
| --- | --- |
| What they are | Built-in values you can use in a flow without creating them |
| `$Record` | In a record-triggered flow, the record that started the flow |
| `$User` | Details about the user running the flow |
| `$Flow` | Information about the flow, such as the fault message in a fault path |
| Changeable | No. Global variables are read-only |

## Interview Q&A

**1. What are global variables in Flow?**
They are built-in values that you can pick from the resource picker without creating anything. Examples include `$Record`, `$User` and `$Flow`.
*Tip: say "no setup needed".*

**2. What is `$Record`?**
In a record-triggered flow, `$Record` is the record that started the flow, so you can read its fields directly. Check the current documentation for how it behaves in different flow types.
*Tip: it is the trigger record.*

**3. What is `$User`?**
It holds information about the user who is running the flow, such as their ID. You can use it to assign work to that user or to decide what to show.
*Tip: it tells you who is running the flow.*

**4. What is `$Flow`?**
It holds information about the flow itself. A common use is reading the fault message in a fault path so you can log or show it.
*Tip: use it in fault paths.*

**5. Can you change a global variable?**
No. Global variables are read-only. If you need a value you can change, create your own variable.
*Tip: read only.*

**6. Anything to double-check?**
The available global variables and their fields change between releases, so verify against the current documentation before you build.
*Tip: verify first.*

## Scenario

A rep runs a screen flow to log a follow-up. The flow creates a task and should assign it to the person who ran the flow. Instead of querying for the user, the flow uses the user ID from `$User` as the task owner.

## Hands-On: try it in your own org

1. Setup, Flows, **New Flow**, then **Screen Flow**.
2. Add a **Create Records** element and choose to create a Task.
3. Set the **Subject** to a short text value, such as "Follow up".
4. For the **Owner ID** field, open the resource picker and look under the global variables for **$User**, then choose the user ID.
5. Save and activate the flow.
6. Run the flow, then open your Tasks and check that the new task is owned by you.
7. Optional: add a fault path and look for `$Flow` in the resource picker to read the fault message.
8. Clean up: delete the test task, and deactivate or delete the flow if you no longer need it.

## Common mistakes

- Trying to assign a value to a global variable, which is read-only.
- Querying the running user when `$User` already has what you need.
- Assuming `$Record` exists in every flow type. Check the current documentation.
- Hard-coding an ID instead of using the running user.
- Assuming the list of available values never changes.

## Cheat sheet

- Global = built in
- `$Record` = trigger record
- `$User` = current user
- `$Flow` = flow information
- Read-only = no edits
- Docs = check current fields

## Key takeaways

- Use built-in values instead of creating or querying them.
- Read the running user with `$User`.
- Use `$Flow` in fault paths.
- Check the documentation for current fields.

*Part of #120DaysOfSalesforce.*
