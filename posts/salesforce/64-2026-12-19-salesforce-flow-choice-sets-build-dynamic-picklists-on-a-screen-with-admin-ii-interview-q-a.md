---
title: "Salesforce Flow Choice Sets: Build Dynamic Picklists on a Screen, with Admin II Interview Q&A"
date: 2026-12-19T18:00:25+00:00
canonical_url: https://sishodiarobin.hashnode.dev/salesforce-flow-choice-sets-build-dynamic-picklists-on-a-screen-with-admin-ii-interview-q-a
cover_image: https://cdn.hashnode.com/uploads/covers/6693dc4e158429a5c6ab492f/52018740-1556-42d0-83ef-768927f6af4c.png
tags: ["Salesforce", "Salesforce Flow", "Salesforce Admin", "trailblazer"]
brief: "A screen field is only as good as its options. Hard-coding a list of choices means you must edit the flow whenever the list changes. Choice sets solve…"
series: "Salesforce"
serial: 64
---

> Originally published at [sishodiarobin.hashnode.dev](https://sishodiarobin.hashnode.dev/salesforce-flow-choice-sets-build-dynamic-picklists-on-a-screen-with-admin-ii-interview-q-a). This is an automated backup; read and comment on the blog.

A screen field is only as good as its options. Hard-coding a list of choices means you must edit the flow whenever the list changes. Choice sets solve this. They build the options for a screen component from a picklist field, from records, or from a collection.

## At a glance

| Item | Detail |
| --- | --- |
| Resource | Choice set |
| Types | Picklist, Record, Collection, Manual |
| Used by | Screen components such as radio buttons and dropdowns |
| Stores | The value or record the user picked |
| Best for | Options that change over time |

## Interview Q&A

**1. What is a choice set?**
A reusable set of options for a screen component. You create it once and use it on any screen.
*Tip: reuse it.*

**2. What is a picklist choice set?**
It uses the values of a picklist field on an object, so the screen stays in sync when the field changes.
*Tip: stays in sync.*

**3. What is a record choice set?**
It builds options from the records that match a filter. You choose which field is shown and which is stored.
*Tip: filter and sort.*

**4. What is a collection choice set?**
It builds options from a collection that already exists in the flow, for example the output of an earlier Get Records.
*Tip: use a collection.*

**5. What does it return?**
The value or the record the user picked, held in a variable you can use later.
*Tip: store the pick.*

**6. What about dependent picklists?**
How they behave on screens depends on the setup, so check the current documentation before you rely on it.
*Tip: verify first.*

## Scenario

A rep needs to pick one open contract for an account.

1. Create a record choice set for contracts with an open status.
2. Add a radio buttons or dropdown component to a screen.
3. Point the component at the choice set so the contracts show as options.
4. Use the selected value in the next element.

## Hands-On: try it in your own org

1. Open Setup and go to Flows, then create a new Screen Flow.
2. Create a new resource of type Choice, and pick Record Choice Set.
3. Choose the Contract object and add a filter for the status you want.
4. Choose which field to show as the label and which to store as the value.
5. Add a Screen element with a Dropdown component.
6. Select your choice set as the source of the options.
7. Save, debug, and check which contract is stored in the variable after you pick.
8. Clean up: delete the test flow when you are done.

## Common mistakes

- Typing manual choices that a picklist choice set could supply.
- Forgetting to filter, so the list shows every record.
- Storing the label when you needed the ID.
- Not handling the case where the choice set returns nothing.

## Cheat sheet

- Picklist = field values
- Record = from a query
- Collection = from a list
- Manual = fixed
- Value = what is stored
- Label = what is shown

## Key takeaways

- Choices stay in sync.
- Filter record choices.
- Store the selection.
- Reuse the set.

*Part of #120DaysOfSalesforce.*
