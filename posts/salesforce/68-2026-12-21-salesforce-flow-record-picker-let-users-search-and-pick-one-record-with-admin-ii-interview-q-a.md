---
title: "Salesforce Flow Record Picker: Let Users Search and Pick One Record, with Admin II Interview Q&A"
date: 2026-12-21T16:16:22+00:00
canonical_url: https://sishodiarobin.hashnode.dev/salesforce-flow-record-picker-let-users-search-and-pick-one-record-with-admin-ii-interview-q-a
cover_image: https://cdn.hashnode.com/uploads/covers/6693dc4e158429a5c6ab492f/1d5352c7-4bf7-41fb-b8b4-abf108f08525.png
tags: ["Salesforce", "Salesforce Flow", "Salesforce Admin", "trailblazer"]
brief: "Long lists are slow to scroll. When a user has to choose one account, contact or case out of thousands, a plain picklist is the wrong tool. The Record…"
series: "Salesforce"
serial: 68
---

> Originally published at [sishodiarobin.hashnode.dev](https://sishodiarobin.hashnode.dev/salesforce-flow-record-picker-let-users-search-and-pick-one-record-with-admin-ii-interview-q-a). This is an automated backup; read and comment on the blog.

Long lists are slow to scroll. When a user has to choose one account, contact or case out of thousands, a plain picklist is the wrong tool. The Record Picker screen component lets the user search an object, pick a record, and hands that record to the rest of your flow.

## At a glance

| Topic | Quick answer |
| --- | --- |
| What it is | A screen component that searches an object and returns the chosen record |
| Best for | Large objects where scrolling a list is painful |
| Output | The selected record (and its ID) for the next element |
| Filters | You can narrow what users can find. Check the current documentation for the options |
| Alternative | A choice set, which suits short lists |

## Interview Q&A

**1. What is the Record Picker?**
It is a screen component that lets a user search for and pick a record from an object you choose. The flow then uses that record in later elements.
*Tip: say "search, then pick".*

**2. Why not just use a choice set?**
A choice set builds a list of options. With a big object that list gets long and slow. The Record Picker searches the object as the user types, so it scales better.
*Tip: choice set for short lists, picker for big data.*

**3. What do you configure?**
The object to search, a label, and whether a pick is required. Other options exist, so check the current documentation.
*Tip: pick the object first.*

**4. What does it return?**
The chosen record, which you can store and use in the next element, for example to create a related record.
*Tip: use the output, do not re-query if you do not need to.*

**5. Can you narrow the results?**
Yes. You can add filters so users only see records that make sense, such as open or active ones. Check the current documentation for what is supported.
*Tip: filter early to keep the search short.*

**6. Anything to double-check?**
Supported objects and options change between releases, so verify against the current documentation before you build.
*Tip: verify first.*

## Scenario

A sales rep wants to log a case for a customer. Instead of typing an account ID, they search for the account in a screen, pick it, and the flow creates a case linked to that account.

## Hands-On: try it in your own org

1. Setup, Flows, **New Flow**, then **Screen Flow**.
2. Add a **Screen** element.
3. Drag the **Record Picker** component onto the screen.
4. Give it an API name, set the object to Account, and set a label such as "Choose an account".
5. Make the pick required.
6. Add a **Create Records** element after the screen. Create a Case and set its Account ID from the picker's chosen record.
7. Save, activate and run the flow. Search for an account, pick it, and finish.
8. Clean up: delete the test case, and deactivate or delete the flow if you no longer need it.

## Common mistakes

- Using a choice set for a huge object and making the screen slow.
- Forgetting to make the pick required, then using an empty record later.
- Not filtering, so users can pick records they should not.
- Re-querying the record when the picker already returned it.
- Assuming options never change. Check the current documentation.

## Cheat sheet

- Picker = search box for one record
- Object = what to find
- Output = chosen record
- Filter = narrow the results
- Required = user must pick
- Docs = check current limits

## Key takeaways

- Let users search instead of scroll.
- Use the chosen record in the next element.
- Filter to keep the results sensible.
- Check the documentation for current options.

*Part of #120DaysOfSalesforce.*
