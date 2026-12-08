---
title: "Salesforce Flow Collection Filter and Sort: Shape a List Without a Loop, with Admin II Interview Q&A"
date: 2026-12-08T10:10:10+00:00
canonical_url: https://sishodiarobin.hashnode.dev/salesforce-flow-collection-filter-and-sort-shape-a-list-without-a-loop-with-admin-ii-interview-q-a
cover_image: https://cdn.hashnode.com/uploads/covers/6693dc4e158429a5c6ab492f/483c9308-0605-427e-b8f9-60b9ff73febf.png
tags: ["Salesforce", "Salesforce Flow", "Salesforce Admin", "trailblazer"]
brief: "Not every collection needs a loop. Flow has elements that filter, sort and reshape a list for you, with less to build and less to break. Admin II…"
series: "Salesforce"
serial: 53
---

> Originally published at [sishodiarobin.hashnode.dev](https://sishodiarobin.hashnode.dev/salesforce-flow-collection-filter-and-sort-shape-a-list-without-a-loop-with-admin-ii-interview-q-a). This is an automated backup; read and comment on the blog.

*Not every collection needs a loop. Flow has elements that filter, sort and reshape a list for you, with less to build and less to break. Admin II interviews ask when to use them instead of a loop.*

---

## Collection Elements at a Glance

| Piece | What it does | Key point |
| --- | --- | --- |
| **Collection Filter** | Keeps only the records that match your conditions | Returns a new collection |
| **Collection Sort** | Orders a collection by one or more fields | Ascending or descending |
| **Transform** | Maps fields from one collection to another shape | Good for building new records |
| **Loop** | Goes through records one at a time | Use when each record needs its own logic |
| **Get Records** | Queries the database | Filter there first when you can |

---

## Interview Q&A

### 1. What does the Collection Filter element do?

It takes a collection and returns a **new collection** with only the records that meet your conditions. The original collection stays as it was.

> **Tip:** Filter in memory, no loop needed.

### 2. When do you use Collection Filter instead of a Get Records filter?

Use **Get Records** to filter what you pull from the database. Use **Collection Filter** when you already hold a collection and need different slices of it, so you avoid a second query.

> **Tip:** Query once, filter many times.

### 3. How does Collection Sort work?

You pick the collection and one or more **sort fields** with an order. The sorted result replaces the order of the collection, so later elements see it in that order.

> **Tip:** Sort before you pick the first or top record.

### 4. What is the Transform element for?

It **maps fields** from a source collection into a target collection, often of a different object. It is useful for building the records you will create or update, without a loop and assignments.

> **Tip:** Mapping many fields? Try Transform before a loop.

### 5. When do you still need a Loop?

When each record needs **its own logic**, such as a decision, a different calculation or a related lookup. If you only filter, sort or copy fields, the collection elements are simpler.

> **Tip:** Same rule for every record means no loop.

### 6. How do these help with limits?

They run **in memory**, so they do not add queries or DML. Combined with one Get Records and one Create or Update at the end, they keep a flow bulk safe. Check the current governor limits in the documentation.

> **Tip:** One query in, one save out.

---

## Scenario Question

**"A flow gets all open Cases for an Account. You need only the High priority ones, newest first, and a task created for each. How do you build it?"**

1. Use **Get Records** to get the open Cases for the Account
2. Add a **Collection Filter** where Priority equals High
3. Add a **Collection Sort** by Created Date, descending
4. Use **Transform** to map each Case into a new **Task** record
5. Add one **Create Records** with the new Task collection, plus a **fault path**, then test with many Cases

---

## Hands-On: Try It in Your Own Org

1. Create a few test Contacts with different **Mailing City** values in a Developer Edition or sandbox org.
2. Create a **screen flow** and add **Get Records** for Contacts, storing all matching records.
3. Add a **Collection Filter** that keeps Contacts where Mailing City equals one city.
4. Add a **Collection Sort** that sorts the filtered list by Last Name.
5. Add a screen that shows the **count** of records, using the collection's size in a formula resource.
6. Save, activate and run the flow, then change the filter value and run it again.
7. Optional: use **Transform** to map the Contacts into a new collection of Tasks.
8. Clean up: deactivate and delete the flow and the test Contacts.

---

## Common Mistakes

- Using a Loop with a Decision just to filter a list.
- Running a second Get Records instead of filtering the first result.
- Forgetting that Collection Filter returns a new collection, so the original is unchanged.
- Sorting after you have already picked the first record.
- Not checking for an empty collection before the next element.

---

## Quick Cheat Sheet

- **Collection Filter** = keep matching records
- **Collection Sort** = set the order
- **Transform** = map fields to a new shape
- **Loop** = only when each record differs
- **Query once** = filter many times
- **Empty check** = before using results

---

## Key Takeaways

- Filter, Sort and Transform replace many simple loops.
- Query once and filter in memory to save queries.
- Keep a Loop for logic that differs per record.
- Check for empty collections, and check the current limits in the documentation.

**Next up:** a new topic in the Admin II series.

*Part of #120DaysOfSalesforce. Do you still reach for a loop first? Tell me below.*
