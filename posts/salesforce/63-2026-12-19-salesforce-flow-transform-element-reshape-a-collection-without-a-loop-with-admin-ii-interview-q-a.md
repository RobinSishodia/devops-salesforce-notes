---
title: "Salesforce Flow Transform Element: Reshape a Collection Without a Loop, with Admin II Interview Q&A"
date: 2026-12-19T17:48:15+00:00
canonical_url: https://sishodiarobin.hashnode.dev/salesforce-flow-transform-element-reshape-a-collection-without-a-loop-with-admin-ii-interview-q-a
cover_image: https://cdn.hashnode.com/uploads/covers/6693dc4e158429a5c6ab492f/a907aeb4-182e-4208-b636-a094c567b228.png
tags: ["Salesforce", "Salesforce Flow", "Salesforce Admin", "trailblazer"]
brief: "A common flow job is to take a list of records and turn it into a list of a different kind. The usual answer is a Loop, an Assignment and a new collection…"
series: "Salesforce"
serial: 63
---

> Originally published at [sishodiarobin.hashnode.dev](https://sishodiarobin.hashnode.dev/salesforce-flow-transform-element-reshape-a-collection-without-a-loop-with-admin-ii-interview-q-a). This is an automated backup; read and comment on the blog.

A common flow job is to take a list of records and turn it into a list of a different kind. The usual answer is a Loop, an Assignment and a new collection variable. The Transform element does the same job in one element, by mapping fields from a source collection to a target collection.

## At a glance

| Item | Detail |
| --- | --- |
| Element | Transform |
| Input | A source collection |
| Output | A new collection of the target shape |
| Replaces | Loop + Assignment + collection variable |
| Best for | Reshaping data in bulk |

## Interview Q&A

**1. What is the Transform element?**
An element that maps one collection into a new shape. You pick a source, pick a target and match the fields.
*Tip: map, do not loop.*

**2. When would you use it?**
When you need records of another type built from a list, for example tasks built from cases.
*Tip: reshape in bulk.*

**3. Why not a Loop?**
A Loop with an Assignment needs several elements to do the same job. Transform needs one, so the flow is shorter and easier to read.
*Tip: fewer elements.*

**4. What is mapping?**
You match each source field to a target field on the element, or set a fixed value.
*Tip: match each field.*

**5. What is the output?**
A new collection. You can create, update or pass it on to another element.
*Tip: use it next.*

**6. Is there anything to check?**
Where Transform works depends on the flow type and release, so check the current documentation before you rely on it.
*Tip: verify first.*

## Scenario

Support wants a follow-up task for every closed case.

1. Get the closed cases.
2. Add a Transform element with the cases as the source.
3. Map the case fields to the task fields.
4. Create the tasks from the output collection.

## Hands-On: try it in your own org

1. Open Setup and go to Flows, then create a new Record-Triggered or Autolaunched Flow.
2. Add a Get Records element for Cases with Status equal to Closed.
3. Add a Transform element.
4. Choose the case collection as the source.
5. Choose Task as the target object.
6. Map Subject, WhatId and the due date to the matching case values.
7. Add a Create Records element that uses the Transform output, then save and debug with a test case.
8. Clean up: delete the test tasks and the test flow when you are done.

## Common mistakes

- Using a Loop when one Transform would do.
- Leaving a required target field unmapped.
- Forgetting that a Get Records may return nothing, so skip the rest if the collection is empty.
- Assuming it works in every flow type. Check the current documentation.

## Cheat sheet

- Source = input list
- Target = new shape
- Map = field to field
- Output = new list
- Loop = the old way
- Docs = check support

## Key takeaways

- Map instead of loop.
- The output is a collection.
- Fewer elements win.
- Check availability.

*Part of #120DaysOfSalesforce.*
