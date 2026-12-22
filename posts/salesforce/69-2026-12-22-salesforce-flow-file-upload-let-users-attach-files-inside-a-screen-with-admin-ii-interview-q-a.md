---
title: "Salesforce Flow File Upload: Let Users Attach Files Inside a Screen, with Admin II Interview Q&A"
date: 2026-12-22T14:09:58+00:00
canonical_url: https://sishodiarobin.hashnode.dev/salesforce-flow-file-upload-let-users-attach-files-inside-a-screen-with-admin-ii-interview-q-a
cover_image: https://cdn.hashnode.com/uploads/covers/6693dc4e158429a5c6ab492f/4530ed51-1b29-4487-a62b-62d35da669d2.png
tags: ["Salesforce", "Salesforce Flow", "Salesforce Admin", "trailblazer"]
brief: "Users often need to add a document while they work through a flow: a signed form, a photo, a receipt. The File Upload screen component lets them do that…"
series: "Salesforce"
serial: 69
---

> Originally published at [sishodiarobin.hashnode.dev](https://sishodiarobin.hashnode.dev/salesforce-flow-file-upload-let-users-attach-files-inside-a-screen-with-admin-ii-interview-q-a). This is an automated backup; read and comment on the blog.

Users often need to add a document while they work through a flow: a signed form, a photo, a receipt. The File Upload screen component lets them do that right on the screen, and links the uploaded files to a record you choose.

## At a glance

| Topic | Quick answer |
| --- | --- |
| What it is | A screen component that lets users upload files in a flow |
| Where files go | Saved in Salesforce and linked to a record you specify |
| File types | You can limit the accepted types. Check the current documentation for the options |
| Multiple files | You can allow more than one file. Check the current documentation for limits |
| Output | Details of the uploaded files, such as their IDs, for later elements |

## Interview Q&A

**1. What is the File Upload component?**
It is a screen component that lets a user upload one or more files while running a screen flow.
*Tip: say "upload in the screen".*

**2. Where do the uploaded files go?**
They are saved in Salesforce, and you can link them to a record by giving the component a record ID.
*Tip: set the record ID, or the file has nowhere to attach.*

**3. Can you limit which file types are allowed?**
Yes. You can set the accepted file types on the component. Check the current documentation for the exact options.
*Tip: limit types to what you really need.*

**4. Can users upload more than one file?**
You can allow multiple files. Limits can change, so check the current documentation.
*Tip: check the current limit.*

**5. What does the component return?**
Information about the uploaded files, such as their IDs, which later elements in the flow can use.
*Tip: use the output instead of querying again.*

**6. Anything to double-check?**
File size limits and available options change between releases, so verify against the current documentation.
*Tip: verify first.*

## Scenario

A sales rep closes a case and needs to attach the customer's signed form. Instead of leaving the flow to find the Files related list, the rep uploads the form on the final screen and it is linked to the case automatically.

## Hands-On: try it in your own org

1. Setup, Flows, **New Flow**, then **Screen Flow**.
2. Add a **Get Records** element to find a Case, or create a record variable that holds a Case ID.
3. Add a **Screen** element.
4. Drag the **File Upload** component onto the screen and give it an API name and a label.
5. Set the **Record ID** to the Case ID so the file links to that case.
6. Optionally set the accepted file types and allow multiple files.
7. Save, activate and run the flow. Upload a small test file and finish the flow.
8. Clean up: open the case, delete the test file, and deactivate or delete the flow if you no longer need it.

## Common mistakes

- Forgetting to set the record ID, so the file is not linked to anything useful.
- Not limiting file types and accepting anything.
- Assuming size and count limits never change. Check the current documentation.
- Not telling users what file you expect on the screen.
- Testing with real customer documents instead of a small test file.

## Cheat sheet

- Upload = file part of a screen
- Record ID = what the file links to
- Types = allowed file types
- Multiple = allow many files
- Output = uploaded file details
- Docs = check current limits

## Key takeaways

- Let users upload files without leaving the flow.
- Link the files to a record with the record ID.
- Limit the accepted file types.
- Check the documentation for current limits.

*Part of #120DaysOfSalesforce.*
