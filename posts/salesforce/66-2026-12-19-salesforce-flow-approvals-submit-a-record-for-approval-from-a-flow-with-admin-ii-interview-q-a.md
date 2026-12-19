---
title: "Salesforce Flow Approvals: Submit a Record for Approval from a Flow, with Admin II Interview Q&A"
date: 2026-12-19T18:21:15+00:00
canonical_url: https://sishodiarobin.hashnode.dev/salesforce-flow-approvals-submit-a-record-for-approval-from-a-flow-with-admin-ii-interview-q-a
cover_image: https://cdn.hashnode.com/uploads/covers/6693dc4e158429a5c6ab492f/b2431c77-c606-4298-9ae3-263710e7f5bd.png
tags: ["Salesforce", "Salesforce Flow", "Salesforce Admin", "trailblazer"]
brief: "Approvals and flows often belong together. A record is created or changed in a flow, and if it meets a rule, it needs a manager's sign-off. A flow does not…"
series: "Salesforce"
serial: 66
---

> Originally published at [sishodiarobin.hashnode.dev](https://sishodiarobin.hashnode.dev/salesforce-flow-approvals-submit-a-record-for-approval-from-a-flow-with-admin-ii-interview-q-a). This is an automated backup; read and comment on the blog.

Approvals and flows often belong together. A record is created or changed in a flow, and if it meets a rule, it needs a manager's sign-off. A flow does not do the approving itself. It starts an approval process by using the Submit for Approval action, and the process takes over from there.

## At a glance

| Item | Detail |
| --- | --- |
| Action | Submit for Approval |
| Needs | An approval process built for the object |
| Flow's job | Start the approval |
| Process's job | Decide who approves and what happens next |
| Best for | Records that need a sign-off, such as a discount |

## Interview Q&A

**1. Can a flow start an approval?**
Yes. Use the Submit for Approval action to send a record into an approval process.
*Tip: submit from a flow.*

**2. What does it need?**
An approval process that already exists for that object, with entry criteria that the record meets.
*Tip: build it first.*

**3. Who approves?**
The approval process defines the approvers, not the flow.
*Tip: set it in the process.*

**4. What if the criteria are not met?**
The submit fails, so handle that case with a fault path.
*Tip: use a fault path.*

**5. Flow Approvals or Orchestrator?**
Orchestrator suits multi-step work with several stages. For a simple sign-off, check the current documentation and pick the simpler tool.
*Tip: pick the simpler one.*

**6. How do you test it?**
Submit a record and check the approval history on it to see who is asked and what the status is.
*Tip: check the history.*

## Scenario

A sales rep creates a quote with a discount above a set amount, and a manager must approve it.

1. Build the approval process with entry criteria for the discount amount.
2. Add a Decision element to check the amount in the flow.
3. Add the Submit for Approval action when the amount is over the limit.
4. Check the approval history after a test run.

## Hands-On: try it in your own org

1. Open Setup and go to Approval Processes, then create a process for an object such as Opportunity.
2. Set entry criteria, for example Amount greater than a value you choose.
3. Choose an approver, such as yourself, for the test.
4. Activate the process.
5. Open Flow Builder and create a Record-Triggered Flow or Screen Flow on the same object.
6. Add a Decision, then the Submit for Approval action, passing the record ID.
7. Add a fault path, save, activate, then test with a record that meets the criteria and open its approval history.
8. Clean up: deactivate and delete the test flow and approval process, and remove the test records.

## Common mistakes

- Calling the action when no approval process exists for the object.
- Testing with a record that does not meet the entry criteria.
- Forgetting a fault path, so a failed submit is silent.
- Expecting the flow to choose the approver. The process does that.
- Submitting the same record twice while it is already pending.

## Cheat sheet

- Submit = the action
- Process = the rules
- Criteria = entry test
- Fault = handle failure
- History = see the steps
- Orchestrator = bigger jobs

## Key takeaways

- The process defines approvers.
- The flow only submits.
- Handle failed submits.
- Test with real records.

*Part of #120DaysOfSalesforce.*
