---
title: "Salesforce Flow and Apex Actions: Call Code from a Flow When Flow Is Not Enough, with Admin II Interview Q&A"
date: 2026-12-05T18:09:17+00:00
canonical_url: https://sishodiarobin.hashnode.dev/salesforce-flow-and-apex-actions-call-code-from-a-flow-when-flow-is-not-enough-with-admin-ii-interview-q-a
cover_image: https://cdn.hashnode.com/uploads/covers/6693dc4e158429a5c6ab492f/6335013f-76ed-4d44-8f33-a308b4710ae1.png
tags: ["Salesforce", "Salesforce Flow", "Salesforce Admin", "trailblazer"]
brief: "Flow can do a lot, but sometimes the logic is too complex or needs code. An admin does not have to write that code, but should know how a flow can call it…"
series: "Salesforce"
serial: 52
---

> Originally published at [sishodiarobin.hashnode.dev](https://sishodiarobin.hashnode.dev/salesforce-flow-and-apex-actions-call-code-from-a-flow-when-flow-is-not-enough-with-admin-ii-interview-q-a). This is an automated backup; read and comment on the blog.

*Flow can do a lot, but sometimes the logic is too complex or needs code. An admin does not have to write that code, but should know how a flow can call it. Admin II interviews ask what an Apex action is and when to use it.*

---

## Flow and Apex Actions at a Glance

| Piece | What it does | Key point |
| --- | --- | --- |
| **Invocable method** | An Apex method marked so that a flow can call it | Written by a developer |
| **Apex action** | The flow element that calls the invocable method | Appears in the Action list |
| **Inputs and outputs** | Values passed into the code and results passed back | Match the method's variables |
| **Bulkification** | The method receives a list, one item per flow interview | Do not assume a single record |
| **Fault path** | What the flow does if the code throws an error | Always add one |

---

## Interview Q&A

### 1. What is an Apex action in a flow?

It is a flow element that calls an **invocable Apex method**. The flow passes values in, the code runs, and results can come back into flow variables.

> **Tip:** Say "the flow calls the code, the code does the hard part".

### 2. When would you use Apex instead of building it all in Flow?

Use Apex when the logic is too complex for flow elements, needs a feature that Flow does not offer, or must be reused by code and flows alike. Try Flow first, because it is easier to maintain.

> **Tip:** Declarative first, code when you must.

### 3. What makes an Apex method available to a flow?

The method is marked with the **InvocableMethod** annotation, so it shows up as an action. Variables the flow can pass are marked with **InvocableVariable**. An admin usually asks a developer to provide this.

> **Tip:** No annotation means no action in the list.

### 4. Why does bulk behaviour matter?

Flows can run for many records at once, so an invocable method receives a **list of inputs** and should return a list of results. Code that assumes one record can hit governor limits or fail.

> **Tip:** Think "list in, list out".

### 5. How do you handle errors from Apex?

Add a **fault path** from the Apex action, store the error message in a variable, and decide what to do, such as notify an admin or show a message. Test with bad data in a sandbox.

> **Tip:** Code can fail, so plan the fault path.

### 6. Who maintains it afterwards?

Treat the flow and the Apex as **one feature**. Document which flow calls which method, keep tests with the code, and deploy both together, because a flow that points at a missing method will not work.

> **Tip:** Deploy the flow and the code as a pair.

---

## Scenario Question

**"A flow must calculate a complex discount that Flow formulas cannot handle. How do you do it?"**

1. Ask a developer for an **invocable Apex method** that takes the order details and returns the discount
2. In the **record-triggered flow**, add an **Apex action** and pick that method
3. Map the **order values** to the inputs and store the result in a variable
4. Use the result to **update the record**
5. Add a **fault path**, then test in a sandbox with a small and a large batch

---

## Hands-On: Try It in Your Own Org

1. Go to **Setup > Developer Console** in a Developer Edition or sandbox org.
2. Create an Apex class with a method marked **InvocableMethod** that accepts a list of text values and returns a list of text values.
3. Make the method return each text value with `Hello` added at the front, then save.
4. Create a **screen flow** with a text input called `Name`.
5. Add an **Apex action**, choose your method, and pass `Name` as the input.
6. Add a screen that shows the returned text, then save, activate and run the flow.
7. Try an empty value and see how the result changes.
8. Clean up: deactivate and delete the flow and the practice class.

---

## Common Mistakes

- Reaching for Apex when a flow element would do.
- Writing a method that handles only one record at a time.
- Not adding a fault path to the Apex action.
- Changing a method signature without checking the flows that use it.
- Deploying the flow without the Apex class.

---

## Quick Cheat Sheet

- **Invocable method** = Apex a flow can call
- **Apex action** = the flow element for it
- **List in, list out** = bulk safe
- **Fault path** = handles code errors
- **Flow first** = code only when needed
- **Deploy together** = flow and class

---

## Key Takeaways

- A flow can call Apex through an invocable method.
- Use Flow first, and code only when you need it.
- Methods must handle lists, not just one record.
- Add a fault path and deploy the flow and the class together.

**Next up:** a new topic in the Admin II series.

*Part of #120DaysOfSalesforce. When do you reach for Apex from a flow? Tell me below.*
