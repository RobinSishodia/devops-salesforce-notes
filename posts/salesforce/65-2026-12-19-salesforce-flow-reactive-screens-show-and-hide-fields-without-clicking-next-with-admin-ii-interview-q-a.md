---
title: "Salesforce Flow Reactive Screens: Show and Hide Fields Without Clicking Next, with Admin II Interview Q&A"
date: 2026-12-19T18:09:10+00:00
canonical_url: https://sishodiarobin.hashnode.dev/salesforce-flow-reactive-screens-show-and-hide-fields-without-clicking-next-with-admin-ii-interview-q-a
cover_image: https://cdn.hashnode.com/uploads/covers/6693dc4e158429a5c6ab492f/54f25047-29c8-4f08-8495-a45f96f3eb82.png
tags: ["Salesforce", "Salesforce Flow", "Salesforce Admin", "trailblazer"]
brief: "Screen flows used to need a new screen every time a choice changed what the user should see. That meant extra Next clicks and extra screens to build…"
series: "Salesforce"
serial: 65
---

> Originally published at [sishodiarobin.hashnode.dev](https://sishodiarobin.hashnode.dev/salesforce-flow-reactive-screens-show-and-hide-fields-without-clicking-next-with-admin-ii-interview-q-a). This is an automated backup; read and comment on the blog.

Screen flows used to need a new screen every time a choice changed what the user should see. That meant extra Next clicks and extra screens to build. Reactive screens let one screen respond to what the user has just entered, so fields can appear, disappear or update on the same screen.

## At a glance

| Item | Detail |
| --- | --- |
| Feature | Reactive screen components |
| Works on | A single screen in a screen flow |
| Reacts to | Values of other components on the screen |
| Typical use | Show or hide a field, or update a value |
| Benefit | Fewer screens and fewer clicks |

## Interview Q&A

**1. What is a reactive screen?**
A screen that responds to changes without moving on. When the user changes one input, other components can react.
*Tip: react live.*

**2. What can components react to?**
The values of other components on the same screen. They can show or hide, or update their own value.
*Tip: check supported ones.*

**3. How do you set it up?**
You reference another component's value in a condition, for example in the visibility rule of a field.
*Tip: reference it.*

**4. Why use it?**
It saves extra screens and Next clicks, and the flow is shorter to build and to use.
*Tip: fewer screens.*

**5. Are there catches?**
Not every component supports every reactive behaviour, so check the current documentation.
*Tip: verify first.*

**6. How do you test it?**
Change each input and watch the screen update. Test every combination, not just the happy path.
*Tip: click through.*

## Scenario

A support agent closes a case in a screen flow. A reason field should appear only when the status is Closed.

1. Add the status and reason fields to one screen.
2. Set the visibility of the reason field with a condition.
3. Reference the value of the status field in that condition.
4. Test every status value.

## Hands-On: try it in your own org

1. Open Setup and go to Flows, then create a new Screen Flow.
2. Add a Screen element with a Picklist or Dropdown component called Status, with a few choices.
3. Add a Text component called Reason.
4. Select the Reason component and open its visibility settings.
5. Add a condition: the Status component's value equals Closed.
6. Save and debug the flow.
7. Switch the status between values and confirm that the Reason field appears and disappears.
8. Clean up: delete the test flow when you are done.

## Common mistakes

- Building a second screen when a visibility rule would do.
- Referencing the wrong component in the condition.
- Forgetting that a hidden required field may still affect the flow. Test it.
- Assuming every component can react. Check the current documentation.

## Cheat sheet

- Reactive = live updates
- Visibility = show or hide
- Reference = another field's value
- One screen = fewer clicks
- Docs = supported components
- Test = every input

## Key takeaways

- One screen, fewer clicks.
- Reference other values.
- Check supported components.
- Test each path.

*Part of #120DaysOfSalesforce.*
