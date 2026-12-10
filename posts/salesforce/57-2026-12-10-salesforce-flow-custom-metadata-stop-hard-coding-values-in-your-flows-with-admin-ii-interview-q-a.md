---
title: "Salesforce Flow Custom Metadata: Stop Hard-Coding Values in Your Flows, with Admin II Interview Q&A"
date: 2026-12-10T10:42:47+00:00
canonical_url: https://sishodiarobin.hashnode.dev/salesforce-flow-custom-metadata-stop-hard-coding-values-in-your-flows-with-admin-ii-interview-q-a
cover_image: https://cdn.hashnode.com/uploads/covers/6693dc4e158429a5c6ab492f/c5a3dc32-2231-417f-ad74-43d720f31ff4.png
tags: ["Salesforce", "Salesforce Flow", "Salesforce Admin", "trailblazer"]
brief: "Hard-coded values in a flow are a trap. When a threshold, a rate or an email address changes, someone has to open the flow and edit it. Custom metadata…"
series: "Salesforce"
serial: 57
---

> Originally published at [sishodiarobin.hashnode.dev](https://sishodiarobin.hashnode.dev/salesforce-flow-custom-metadata-stop-hard-coding-values-in-your-flows-with-admin-ii-interview-q-a). This is an automated backup; read and comment on the blog.

*Hard-coded values in a flow are a trap. When a threshold, a rate or an email address changes, someone has to open the flow and edit it. Custom metadata types let you keep those values outside the flow. Admin II interviews ask how and why.*

---

## Custom Metadata in Flow at a Glance

| Piece | What it does | Key point |
| --- | --- | --- |
| **Custom metadata type** | A custom object-like type for app configuration | Its records are metadata, not normal data |
| **Custom metadata record** | One row of configuration, such as a limit or a rate | Can be deployed between orgs |
| **Get Records** | Reads the records into the flow | Use it instead of a hard-coded value |
| **Custom label** | A text value you can reuse and translate | Good for messages and short text |
| **Deployment** | Moves types and records between orgs | Part of a change set or metadata tool |

---

## Interview Q&A

### 1. What is a custom metadata type?

It is a type you define in Setup to hold **configuration**, such as thresholds, rates or mappings. Each row is a **record**, and the type works much like a custom object with its own fields.

> **Tip:** Config in a type, not in the flow.

### 2. Why not hard-code values in a flow?

A hard-coded value means **editing and re-testing the flow** every time it changes. With custom metadata, an admin changes one record and the flow picks it up.

> **Tip:** Change the data, not the flow.

### 3. How does a flow read custom metadata?

Use a **Get Records** element and choose the custom metadata type as the object. Then use the returned field in a decision, a formula or an assignment.

> **Tip:** Get Records, then use the value.

### 4. How is custom metadata different from a custom object?

Its records are **metadata**, so they can be **deployed** with a change set or metadata tool, which keeps sandbox and production in step. A normal custom object holds data that does not travel that way.

> **Tip:** Metadata moves with your deployment.

### 5. Can a flow create or change custom metadata records?

Not with the standard record elements. Treat the records as **settings** that an admin edits in Setup or deploys. Check the current documentation for what flows can and cannot do with them.

> **Tip:** Flows read it, admins change it.

### 6. When would you use a custom label instead?

For **text** such as a message, a title or a short phrase that you reuse or translate. Use custom metadata for **structured settings** with several fields.

> **Tip:** Labels for words, metadata for rules.

---

## Scenario Question

**"A flow gives a discount when an order is over a set amount, and the business changes that amount every quarter. How do you avoid editing the flow each time?"**

1. Create a **custom metadata type** called something like Discount Rule
2. Add a **number field** for the threshold and a field for the percentage
3. Create one **record** with today's values
4. In the flow, use **Get Records** on that type and read the values
5. Use them in the **decision** and **formula**, then test, and deploy the type and record together

---

## Hands-On: Try It in Your Own Org

1. In a Developer Edition or sandbox org, go to **Setup > Custom Metadata Types** and click **New**.
2. Name it `Discount Rule` and add a **Number** field called `Threshold`.
3. Click **Manage Records** and create a record with a threshold of 1000.
4. Build a **screen flow** with a number input and a **Get Records** element on `Discount Rule`.
5. Add a **Decision** that compares the input with the `Threshold` value, and show a message for each outcome.
6. Run the flow, then change the record to 500 and run it again, without touching the flow.
7. Optional: add the type and the record to an **outbound change set**.
8. Clean up: deactivate and delete the flow, then delete the custom metadata type.

---

## Common Mistakes

- Hard-coding values that change often.
- Putting settings in a custom object and forgetting they do not deploy like metadata.
- Forgetting to deploy the records along with the type.
- Using custom metadata for data that users create every day.
- Not checking the current documentation for what flows can do with it.

---

## Quick Cheat Sheet

- **Type** = a set of settings
- **Record** = one row of config
- **Get Records** = read it in a flow
- **Metadata** = deploys with a change set
- **Label** = reusable text
- **Hard-coded** = avoid it

---

## Key Takeaways

- Keep changing values out of the flow by storing them in custom metadata.
- Read them with Get Records, and change them in Setup without editing the flow.
- Records are metadata, so deploy them with the type.
- Use custom labels for text and custom metadata for structured settings.

**Next up:** a new topic in the Admin II series.

*Part of #120DaysOfSalesforce. What values do you keep out of your flows? Tell me below.*
