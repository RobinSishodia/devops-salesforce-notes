---
title: "Salesforce Flow Recursion: Stop a Flow from Triggering Itself, with Admin II Interview Q&A"
date: 2026-12-28T13:15:53+00:00
canonical_url: https://sishodiarobin.hashnode.dev/salesforce-flow-recursion-stop-a-flow-from-triggering-itself-with-admin-ii-interview-q-a
cover_image: https://cdn.hashnode.com/uploads/covers/6693dc4e158429a5c6ab492f/b55b2fa9-ece2-4e4d-aa8c-5b33b9420e41.png
tags: ["Salesforce", "Salesforce Flow", "Salesforce Admin", "trailblazer"]
brief: "A record-triggered flow that updates the record it is running on can start itself again. If nothing stops it, the flow keeps re-running. This post covers…"
series: "Salesforce"
serial: 75
---

> Originally published at [sishodiarobin.hashnode.dev](https://sishodiarobin.hashnode.dev/salesforce-flow-recursion-stop-a-flow-from-triggering-itself-with-admin-ii-interview-q-a). This is an automated backup; read and comment on the blog.

A record-triggered flow that updates the record it is running on can start itself again. If nothing stops it, the flow keeps re-running. This post covers why that happens, how to prevent it, and how to explain it in an Admin II interview.

## At a glance

| Item | What to remember |
| --- | --- |
| Problem | A flow updates a record, and that update runs the flow again |
| Most at risk | After-save flows that update the same object |
| Safer choice | Before-save flows, which change the record without a separate update |
| Main fix | A specific entry condition |
| Helpful tool | Prior values, to run only when a field changed |
| Always | Test with a debug run and check the current documentation |

## Interview Q&A

**1. What is recursion in a flow?**
A flow runs, updates a record, and that update starts the same flow again. The flow can repeat until something stops it.
*Tip: explain it as a flow starting itself.*

**2. Which flows are most at risk?**
After-save record-triggered flows that update the same object they run on. A before-save flow changes the record directly, so it is usually safer for same-record changes.
*Tip: mention before-save as the safer option.*

**3. How do you prevent it?**
Add entry conditions so the flow runs only when it is really needed. Be specific, for example only when a field has a certain value.
*Tip: a vague entry condition is the usual cause.*

**4. Can prior values help?**
Yes. Compare the current value with the prior value, so the flow runs only when a field actually changed.
*Tip: "run only when the field changes" is a strong answer.*

**5. What if it still repeats?**
As a last resort, use a marker field. The flow checks the marker before running, and you reset it with care.
*Tip: prefer entry conditions first.*

**6. Is there anything to check before relying on this?**
Recursion behavior and limits can change between releases, so check the current documentation and test in a sandbox.
*Tip: say you verify in the docs and in a debug run.*

## Scenario

An admin wants to set a flag on an account when its status changes. The first version runs after save, updates the account, and runs again. The fix: start the flow after save, add an entry condition so it runs only when the status changes, update the flag once, and test with a debug run.

## Hands-On: try it in your own org

1. Open Setup, then Flow, and create a new record-triggered flow on Account.
2. Choose "A record is created or updated" and run it after the record is saved.
3. Add an Update Records element that changes a text field on the same account.
4. Save and debug it with a test account. Watch whether the flow runs more than once.
5. Add an entry condition so it runs only when a field has a specific value.
6. Add a prior value check so it runs only when that field changes.
7. Debug again and confirm the flow now runs once.
8. Clean up: delete the test account and the test flow, or deactivate it.

## Common mistakes

- Updating the same record after save with no entry condition.
- Using a vague entry condition that is always true.
- Using an after-save update when a before-save change would do.
- Skipping a debug run before activating.
- Relying on a marker field when a simple entry condition would work.

## Cheat sheet

- **Risk** = a flow that triggers itself
- **Safer** = before save
- **Guard** = specific entry condition
- **Compare** = prior value
- **Marker** = last resort
- **Docs** = check current limits

## Key takeaways

- Updates can re-trigger flows.
- Use specific entry conditions.
- Prefer before save when you can.
- Test before you activate.

*Part of #120DaysOfSalesforce.*
