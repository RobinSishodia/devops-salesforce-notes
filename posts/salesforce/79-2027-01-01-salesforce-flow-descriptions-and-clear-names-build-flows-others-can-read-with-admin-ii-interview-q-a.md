---
title: "Salesforce Flow Descriptions and Clear Names: Build Flows Others Can Read with Admin II Interview Q&A"
date: 2027-01-01T13:26:30+00:00
canonical_url: https://sishodiarobin.hashnode.dev/salesforce-flow-descriptions-and-clear-names-build-flows-others-can-read-with-admin-ii-interview-q-a
cover_image: https://cdn.hashnode.com/uploads/covers/6693dc4e158429a5c6ab492f/18abe200-f207-43a8-be91-1b886c61da36.png
tags: ["Salesforce", "Salesforce Flow", "trailblazer", "Salesforce Admin"]
brief: "A flow that works is good. A flow the next admin can understand is better. In this post I cover flow descriptions, clear names, and why you should avoid…"
series: "Salesforce"
serial: 79
---

> Originally published at [sishodiarobin.hashnode.dev](https://sishodiarobin.hashnode.dev/salesforce-flow-descriptions-and-clear-names-build-flows-others-can-read-with-admin-ii-interview-q-a). This is an automated backup; read and comment on the blog.

A flow that works is good. A flow the next admin can understand is better. In this post I cover flow descriptions, clear names, and why you should avoid hardcoded IDs. Exact screens and options can change between releases, so check the current documentation for details.

## At a glance

| Topic | What to remember |
| --- | --- |
| Flow description | Say what the flow does and why it exists |
| Element names | Use a label and API name that describe the action |
| Hardcoded ID | A record ID typed straight into a flow |
| Main risk | IDs can differ between orgs, so the flow may break after deployment |
| Alternative | Use Get Records to find the record, then use its ID |

## Interview Q&A

**1. Why add a description to a flow?**
It tells the next admin what the flow does and why it exists. Without it, people have to open every element to work it out.
*Tip: write the description when you create the flow, not months later.*

**2. What makes a good element name?**
A label and API name that say what the element does, for example a Get Records element that names the object it reads.
*Tip: be specific, avoid names like Get Records 1.*

**3. What is a hardcoded ID?**
A record ID typed directly into a flow, for example in a condition or an assignment.
*Tip: if you pasted an ID into a flow, stop and ask if there is a safer way.*

**4. Why is it risky?**
Record IDs can differ between orgs, such as a sandbox and production. A flow that works in one org may fail after deployment.
*Tip: always test in each org you deploy to.*

**5. What is the alternative?**
Use a Get Records element to find the record by a stable field such as its name, store the result, and use its ID from the flow.
*Tip: choose a field that does not change between orgs.*

**6. Where else can you explain your logic?**
Elements can have descriptions too, so you can explain tricky logic where it happens.
*Tip: short notes are enough.*

## Scenario

A flow works in your sandbox but fails in production. You open it and find a record ID typed into a condition. That ID exists in the sandbox but not in production. You replace it with a Get Records element that finds the record by name, store the result, and use its ID. You then test the flow in both orgs.

## Hands-On: try it in your own org

1. In a Developer Edition or sandbox org, open Setup and go to Flows, then click New Flow.
2. Choose a Screen Flow and add a Get Records element for any object.
3. Give the element a clear label that says what it reads, and check the API name.
4. Add an Assignment element and give it a clear label as well.
5. Save the flow and add a description that says what it does and why.
6. Open the element details and add a short description to one element.
7. Run a Debug and confirm the flow works.
8. Clean up: delete the test flow when you are done.

## Common mistakes

- Leaving the description empty.
- Keeping default names such as Get Records 1.
- Pasting record IDs into conditions or assignments.
- Testing only in one org before deploying.

## Cheat sheet

| Action | How |
| --- | --- |
| Describe | What the flow does and why |
| Name | Say the action |
| IDs | Avoid hardcoding |
| Find records | Use Get Records |
| Explain logic | Element descriptions |
| Test | In every org |

## Key takeaways

- Describe every flow so the next admin understands it.
- Name elements clearly.
- Avoid hardcoded IDs, they can differ between orgs.
- Use Get Records to find a record instead.
- Test in each org and check the current documentation for details.

*Part of #120DaysOfSalesforce.*
