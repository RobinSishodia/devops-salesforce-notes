---
title: "Salesforce Flow Post to Chatter: Share Updates from a Flow, with Admin II Interview Q&A"
date: 2026-12-26T19:35:21+00:00
canonical_url: https://sishodiarobin.hashnode.dev/salesforce-flow-post-to-chatter-share-updates-from-a-flow-with-admin-ii-interview-q-a
cover_image: https://cdn.hashnode.com/uploads/covers/6693dc4e158429a5c6ab492f/18af2aad-8466-4929-90c4-1b9699d261f6.png
tags: ["Salesforce", "Salesforce Flow", "Salesforce Admin", "trailblazer"]
brief: "A flow can post to Chatter for you. That means people hear about important changes without anyone writing the message by hand. The Post to Chatter action…"
series: "Salesforce"
serial: 73
---

> Originally published at [sishodiarobin.hashnode.dev](https://sishodiarobin.hashnode.dev/salesforce-flow-post-to-chatter-share-updates-from-a-flow-with-admin-ii-interview-q-a). This is an automated backup; read and comment on the blog.

A flow can post to Chatter for you. That means people hear about important changes without anyone writing the message by hand. The Post to Chatter action is a core flow action, so you do not need code. It is a handy admin skill and a fair interview topic.

## At a glance

| Part | What it is | Good to know |
| --- | --- | --- |
| Action | Post to Chatter | A core action, no code needed |
| Message | The text to post | Can include values from the flow |
| Target | Where the post goes | A user, a group or a record feed |
| Chatter | The feature behind it | Must be enabled in your org |

## Interview Q&A

**1. What does the Post to Chatter action do?**
It posts a message to Chatter from inside a flow, so you can notify people automatically.
*Tip: say that it needs no code.*

**2. Where can the post go?**
To a user, to a group or to a record feed. You choose the target when you set up the action.
*Tip: pick the target that reaches the right people.*

**3. What do I need to provide?**
The message and the target to post it to. Check the current documentation for any other inputs.
*Tip: message plus target is the core of it.*

**4. Can I use values from the flow in the message?**
Yes. You can build the message with variables and formulas, for example the case number or the record name.
*Tip: dynamic text makes the post useful.*

**5. Does Chatter have to be turned on?**
Yes, Chatter needs to be enabled in your org for the post to work.
*Tip: check the setup before you build.*

**6. Is there anything I should verify?**
Yes. Available options and limits can change, so check the current documentation.
*Tip: verify first, then build.*

## Scenario

When a case is escalated, the support team should know right away. A record-triggered flow runs when the case changes. It uses Post to Chatter to send a message to the support group, with the case number built from a variable.

## Hands-On: try it in your own org

1. Go to Setup and confirm Chatter is enabled in your org.
2. Create a new Record-Triggered Flow on a test object, or use an existing test flow.
3. Add an action element and search for Post to Chatter.
4. Write a short message, and add a variable such as the record name.
5. Set the target, for example a test group or a record feed.
6. Save the flow, activate it and change a test record.
7. Open Chatter and confirm the post appears.
8. Clean up: deactivate and delete the test flow, and remove the test post.

## Common mistakes

- Forgetting to enable Chatter.
- Posting to the wrong target.
- Writing a message with no useful details.
- Posting too often, which creates noise for users.
- Not checking the current documentation for options and limits.

## Cheat sheet

- Action = Post to Chatter
- Message = the text
- Target = where it goes
- Variables = live values in the text
- Chatter = must be enabled
- Docs = check the current limits

## Key takeaways

- Post to Chatter notifies people from a flow without code.
- Choose the right target and write a useful message.
- Use variables to make the text specific.
- Check the current documentation for options and limits.

*Part of #120DaysOfSalesforce.*
