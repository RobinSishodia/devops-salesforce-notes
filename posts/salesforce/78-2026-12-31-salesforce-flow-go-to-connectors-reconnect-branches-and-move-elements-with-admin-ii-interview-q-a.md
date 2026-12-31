---
title: "Salesforce Flow Go To Connectors: Reconnect Branches and Move Elements with Admin II Interview Q&A"
date: 2026-12-31T18:09:18+00:00
canonical_url: https://sishodiarobin.hashnode.dev/salesforce-flow-go-to-connectors-reconnect-branches-and-move-elements-with-admin-ii-interview-q-a
cover_image: https://cdn.hashnode.com/uploads/covers/6693dc4e158429a5c6ab492f/9d7ff788-373d-4785-aa85-6c9e474c9fec.png
tags: ["Salesforce", "Salesforce Flow", "trailblazer", "Salesforce Admin"]
brief: "A Flow usually runs top to bottom, but sometimes a branch needs to jump to an element that is somewhere else on the canvas. That is what a Go To connector…"
series: "Salesforce"
serial: 78
---

> Originally published at [sishodiarobin.hashnode.dev](https://sishodiarobin.hashnode.dev/salesforce-flow-go-to-connectors-reconnect-branches-and-move-elements-with-admin-ii-interview-q-a). This is an automated backup; read and comment on the blog.

A Flow usually runs top to bottom, but sometimes a branch needs to jump to an element that is somewhere else on the canvas. That is what a Go To connector is for. In this post I cover how it works, the risk of endless loops, and how to cut and paste elements to tidy a flow.

## At a glance

| Topic | What to remember |
| --- | --- |
| Go To connector | Connects an element to any other element on the canvas, even an earlier one |
| Adding one | On a connector, click Add Element, then Connect to element, then pick the target |
| Main risk | A loop that never ends exceeds limits and causes an error |
| Better for repeats | Use the Loop element for anything more than a short, simple loop |
| Moving elements | Hover, click Actions, Cut Element, then Paste at the new spot |

## Interview Q&A

**1. What is a Go To connector?**
It is a connector that links an element to any other element on the canvas, even a previous one. It creates a nonlinear path and hides the line to avoid clutter. Its name matches the destination element.
*Tip: say "nonlinear path" in your answer.*

**2. How do you add one?**
On the connector, click Add Element, click Connect to element, then click Select Element on the target.
*Tip: you can click the connection text to highlight the destination, or the number of connections to highlight the origin.*

**3. Why would you use one?**
To reconnect a branch that does not merge with the other paths, or to send the flow to an element elsewhere without drawing long lines across the canvas.
*Tip: it keeps the canvas tidy.*

**4. What is the risk?**
Flow Builder will not stop you from creating an infinite loop. That exceeds Salesforce limits and causes an error. Even a finite loop can hit limits.
*Tip: short, simple loops are sometimes fine, but test them thoroughly in a sandbox.*

**5. When should you use a Loop element instead?**
For anything more complex than a short, simple loop. The Loop element is built for repeating work over a collection.
*Tip: prefer Loop for repeats.*

**6. How do you move an element?**
Hover over it, click Actions, then Cut Element. Hover over Add Element where it should go and click Paste. The same menu also has Copy Element, Delete Element and Add Fault Path.
*Tip: Auto-Layout is the fastest and cleanest way to keep things neat.*

## Scenario

A decision splits your flow into three paths. Two of them end up at the same final element, but the third was left hanging with nothing after it. Instead of rebuilding that part, you add a Go To connector from the open branch to the final element, so all three paths finish in the same place.

## Hands-On: try it in your own org

1. In a Developer Edition or sandbox org, open Setup and go to Flows, then click New Flow.
2. Choose Screen Flow and build a small flow with a Decision that has two outcomes.
3. Add an Assignment element on each outcome path.
4. Leave one path without a next element, so it is an open branch.
5. On the open path, click Add Element, then click Connect to element.
6. Click Select Element on the Assignment element you want to reuse.
7. Click the connection text to see the destination highlight, then run a Debug to test both paths.
8. Clean up: delete the test flow when you are done.

## Common mistakes

- Creating a loop with Go To connectors that never ends.
- Using Go To connectors for repeats when a Loop element would be clearer.
- Skipping testing in a sandbox before using a loop in production.
- Dragging elements around by hand when Auto-Layout would tidy the canvas.

## Cheat sheet

| Action | How |
| --- | --- |
| Add | Add Element on the connector |
| Pick target | Connect to element |
| Target | Any element on the canvas |
| Name | Matches the destination element |
| Repeat work | Use the Loop element |
| Test | In a sandbox |

## Key takeaways

- Go To connectors reconnect branches cleanly.
- Avoid endless loops, they cause limit errors.
- Use the Loop element for repeats.
- Test in a sandbox and check the current documentation for details.

*Part of #120DaysOfSalesforce.*
