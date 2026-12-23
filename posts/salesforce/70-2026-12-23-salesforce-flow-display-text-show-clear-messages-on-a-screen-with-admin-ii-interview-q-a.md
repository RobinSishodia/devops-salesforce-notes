---
title: "Salesforce Flow Display Text: Show Clear Messages on a Screen, with Admin II Interview Q&A"
date: 2026-12-23T17:20:21+00:00
canonical_url: https://sishodiarobin.hashnode.dev/salesforce-flow-display-text-show-clear-messages-on-a-screen-with-admin-ii-interview-q-a
cover_image: https://cdn.hashnode.com/uploads/covers/6693dc4e158429a5c6ab492f/1d9fc328-a65f-4717-9d48-f4f82fcb5b71.png
tags: ["Salesforce", "Salesforce Flow", "Salesforce Admin", "trailblazer"]
brief: "Not every screen element collects input. Sometimes you just need to tell the user something: a short instruction, a warning before a risky step, or a…"
series: "Salesforce"
serial: 70
---

> Originally published at [sishodiarobin.hashnode.dev](https://sishodiarobin.hashnode.dev/salesforce-flow-display-text-show-clear-messages-on-a-screen-with-admin-ii-interview-q-a). This is an automated backup; read and comment on the blog.

Not every screen element collects input. Sometimes you just need to tell the user something: a short instruction, a warning before a risky step, or a confirmation at the end. The Display Text screen component does exactly that, and it can show live data from your flow.

## At a glance

| Topic | Quick answer |
| --- | --- |
| What it is | A screen component that shows text and collects no input |
| Formatting | Supports rich text, such as bold text and lists. Check the current documentation for what is supported |
| Dynamic content | You can insert variables and fields using merge syntax |
| Visibility | You can show or hide it with component visibility conditions |
| Best for | Instructions, warnings and confirmation messages |

## Interview Q&A

**1. What is the Display Text component?**
It is a screen component that shows read-only text to the user. It does not collect any input.
*Tip: say "read-only text".*

**2. Can you format the text?**
Yes. It supports rich text, so you can use things like bold text and lists. Check the current documentation for the exact formatting options.
*Tip: keep it simple and readable.*

**3. Can it show data from the flow?**
Yes. You can insert variables and record fields into the text using merge syntax, so the message can include things like a case number or an account name.
*Tip: use resources to make the text dynamic.*

**4. Can you show it only sometimes?**
Yes. You can set component visibility conditions so the text appears only when a condition is true. Check the current documentation for details.
*Tip: show the message on a condition.*

**5. When would you use it?**
For instructions at the top of a screen, warnings before a risky action, and confirmation messages at the end of a flow.
*Tip: guide the user, do not overwhelm them.*

**6. Anything to double-check?**
Supported formatting and options change between releases, so verify against the current documentation before you build.
*Tip: verify first.*

## Scenario

A rep is about to close a case. Before the final step, the flow shows a warning that includes the case number and tells the rep that closing the case will notify the customer. The warning appears only when the case is marked high priority.

## Hands-On: try it in your own org

1. Setup, Flows, **New Flow**, then **Screen Flow**.
2. Add a **Get Records** element to find a Case, and store it in a record variable.
3. Add a **Screen** element.
4. Drag the **Display Text** component onto the screen.
5. Write a short message, and insert the case number from your record variable using the merge field picker.
6. Add some simple formatting, such as bold text on the key sentence.
7. Optionally set a visibility condition so the text shows only for a certain priority.
8. Save, activate and run the flow. Then clean up: deactivate or delete the flow if you no longer need it.

## Common mistakes

- Writing long paragraphs that users will not read.
- Using Display Text when you need to collect a value, which needs an input component.
- Hard-typing values that should be merge fields.
- Forgetting visibility conditions, so a warning shows to everyone.
- Assuming formatting options never change. Check the current documentation.

## Cheat sheet

- Display Text = read-only message
- Rich text = formatting
- Merge field = insert flow data
- Visibility = show on a condition
- Use for = guidance and warnings
- Docs = check current options

## Key takeaways

- Guide users with short, clear text.
- Insert live data with merge fields.
- Show messages only when they are needed.
- Check the documentation for current options.

*Part of #120DaysOfSalesforce.*
