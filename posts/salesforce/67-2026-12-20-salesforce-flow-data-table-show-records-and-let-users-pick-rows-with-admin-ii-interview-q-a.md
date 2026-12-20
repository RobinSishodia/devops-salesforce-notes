---
title: "Salesforce Flow Data Table: Show Records and Let Users Pick Rows, with Admin II Interview Q&A"
date: 2026-12-20T13:48:36+00:00
canonical_url: https://sishodiarobin.hashnode.dev/salesforce-flow-data-table-show-records-and-let-users-pick-rows-with-admin-ii-interview-q-a
cover_image: https://cdn.hashnode.com/uploads/covers/6693dc4e158429a5c6ab492f/1b276003-3941-47d8-89da-d9f863ed6a33.png
tags: ["Salesforce", "Salesforce Flow", "Salesforce Admin", "trailblazer"]
brief: "Users often need to see a list of records and choose some of them: open cases to close, contacts to email, products to add. Building that by hand with many…"
series: "Salesforce"
serial: 67
---

> Originally published at [sishodiarobin.hashnode.dev](https://sishodiarobin.hashnode.dev/salesforce-flow-data-table-show-records-and-let-users-pick-rows-with-admin-ii-interview-q-a). This is an automated backup; read and comment on the blog.

Users often need to see a list of records and choose some of them: open cases to close, contacts to email, products to add. Building that by hand with many fields is clumsy. The Data Table screen component shows a collection of records in a table and lets the user select rows. Your flow then receives the selected rows and can act on them.

## At a glance

| Item | Detail |
| --- | --- |
| Component | Data Table, on a screen |
| Input | A record collection |
| Selection | Single or multiple rows |
| Output | The selected rows, as a collection |
| Best for | Letting users choose records to act on |

## Interview Q&A

**1. What is the Data Table component?**
A screen component that shows records in a table. Users can read the rows and select some of them.
*Tip: show, then select.*

**2. What feeds it?**
A record collection, most often the output of a Get Records element placed before the screen.
*Tip: get first.*

**3. Can users pick rows?**
Yes. You choose whether the user can select a single row or several.
*Tip: set the mode.*

**4. What does it return?**
The selected rows, held in a collection you can use in later elements.
*Tip: use the output.*

**5. Which columns are shown?**
You choose which fields to display. Keep the list short so the table stays readable.
*Tip: keep it short.*

**6. Is there anything to check?**
Options, field type support and limits can change between releases, so check the current documentation.
*Tip: verify first.*

## Scenario

A support rep wants to close several open cases for an account in one go.

1. Add a Get Records element for the account's open cases.
2. Add a screen with a Data Table that uses the case collection.
3. Let the rep select multiple rows.
4. After the screen, update the selected cases to Closed.

## Hands-On: try it in your own org

1. Open Setup and go to Flows, then create a new Screen Flow.
2. Add a Get Records element for Cases with Status not equal to Closed, and store all records.
3. Add a Screen element and drag in the Data Table component.
4. Set the source to the case collection from Get Records.
5. Choose a few columns such as Case Number, Subject and Status, and allow multiple selection.
6. After the screen, add an Update Records element that uses the selected rows from the Data Table and sets Status to Closed.
7. Save and debug the flow, select two cases and confirm that they are updated.
8. Clean up: delete the test flow and restore or delete the test cases.

## Common mistakes

- Showing too many columns, so the table is hard to read.
- Forgetting to set the selection mode, so no rows can be picked.
- Using the full collection after the screen instead of the selected rows.
- Not handling the case where the user selects nothing.
- Loading a huge collection into a table. Filter the records first.

## Cheat sheet

- Table = list view
- Source = collection
- Selection = rows
- Output = picked rows
- Columns = fields
- Docs = check limits

## Key takeaways

- Show records in a table.
- Let users pick rows.
- Use the selected rows, not the whole list.
- Check current limits.

*Part of #120DaysOfSalesforce.*
