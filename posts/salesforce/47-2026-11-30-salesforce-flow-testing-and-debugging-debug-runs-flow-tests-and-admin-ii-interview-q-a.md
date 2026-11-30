---
title: "Salesforce Flow Testing and Debugging: Debug Runs, Flow Tests and Admin II Interview Q&A"
date: 2026-11-30T15:08:09+00:00
canonical_url: https://sishodiarobin.hashnode.dev/salesforce-flow-testing-and-debugging-debug-runs-flow-tests-and-admin-ii-interview-q-a
cover_image: https://cdn.hashnode.com/uploads/covers/6693dc4e158429a5c6ab492f/514403f8-2bbf-4ef6-8282-301012c2e17f.png
tags: ["Salesforce", "Salesforce Flow", "Salesforce Admin", "trailblazer"]
brief: "A flow that works in your head can still fail on real data. Debug runs and Flow Tests let you check a flow before users see it, and Admin II interviews ask…"
series: "Salesforce"
serial: 47
---

> Originally published at [sishodiarobin.hashnode.dev](https://sishodiarobin.hashnode.dev/salesforce-flow-testing-and-debugging-debug-runs-flow-tests-and-admin-ii-interview-q-a). This is an automated backup; read and comment on the blog.

*A flow that works in your head can still fail on real data. Debug runs and Flow Tests let you check a flow before users see it, and Admin II interviews ask how you would prove a flow works.*

---

## Flow Testing at a Glance

| Piece | What it does | Key point |
| --- | --- | --- |
| **Debug** | Runs the flow in Flow Builder with test input | Shows each element and variable value |
| **Rollback mode** | Debug without saving changes | Turn it on for flows that write data |
| **Flow Test** | A saved test for a record-triggered flow | Can be run again after every change |
| **Assertion** | A check on the result of a test | The test fails if it is not true |
| **Error email** | Tells you when a flow fails | Check it after you go live |

---

## Interview Q&A

### 1. How do you test a flow before activating it?

Use **Debug** in Flow Builder. You pick a record or enter input values, run the flow, and see the path it took and the values of its variables.

> **Tip:** Debug first, then activate.

### 2. What is rollback mode?

A debug option that runs the flow but **does not save** the data changes it makes. It lets you try a flow that creates, updates or deletes records without leaving test data behind.

> **Tip:** Keep it on when you debug in a real org.

### 3. What is a Flow Test?

A **saved test** for a record-triggered flow. You set the record values to start with, and add **assertions** about what should be true after the flow runs.

> **Tip:** Think of it as a unit test you can run again and again.

### 4. Why use Flow Tests when Debug exists?

Debug is a manual check. A **Flow Test is repeatable**, so after you change the flow you can run it again and see if anything broke.

> **Tip:** Re-run the tests after every edit.

### 5. How do you find out when a live flow fails?

Check the **flow error email**, **Paused and Failed Flow Interviews** in Setup, and **debug logs** for the user.

> **Tip:** Add a fault path so errors are handled and not silent.

### 6. Where should you test?

In a **sandbox** first. Flow Tests are metadata, so they can be deployed with the flow. Check the current Salesforce documentation for what each test type supports.

> **Tip:** Never use production as your test lab.

---

## Scenario Question

**"A record-triggered flow sets the Rating on new Accounts, but some Accounts get the wrong value. How do you find the problem?"**

1. Open the flow in **Flow Builder** and click **Debug**
2. Pick an affected record and turn on **rollback mode**
3. Follow the path and check the **Decision** and the values it used
4. Fix the condition and debug again
5. Add a **Flow Test** with assertions so the bug cannot come back silently

---

## Hands-On: Try It in Your Own Org

1. Go to **Setup > Flows > New Flow** and pick **Record-Triggered Flow**.
2. Choose **Account**, trigger on **A record is created**, and use **Fast Field Updates** (before-save).
3. Add a condition: **Industry** equals **Technology**.
4. Add an **Assignment** (or Update Records for the triggering record) that sets **Rating** to `Hot`.
5. Click **Debug**, enter an Account with Industry = Technology, keep **rollback mode** on, and run it. Check the path and the result.
6. Save the flow, then choose **Test** and create a new test with Industry = Technology and an assertion that Rating equals `Hot`.
7. Run the test and check that it passes. Change the assertion to a wrong value and see it fail.
8. Clean up: delete the test, and deactivate or delete the flow.

---

## Common Mistakes

- Activating a flow without ever running Debug.
- Debugging a flow that writes data without rollback mode.
- Testing only the happy path and never a record that should be skipped.
- Skipping a fault path, so failures only show up in error emails.
- Testing in production instead of a sandbox.

---

## Quick Cheat Sheet

- **Debug** = run in Flow Builder and watch the path
- **Rollback mode** = do not save the changes
- **Flow Test** = saved test for a record-triggered flow
- **Assertion** = what must be true afterwards
- **After go-live** = error emails and failed interviews
- **Where** = sandbox first

---

## Key Takeaways

- Debug before you activate, with rollback mode on.
- Flow Tests make checks repeatable.
- Test the paths that should not run, not just the ones that should.
- Check error emails and failed interviews after go-live.

**Next up:** a new topic in the Admin II series.

*Part of #120DaysOfSalesforce. How do you test your flows? Tell me below.*
