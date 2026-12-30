---
title: "Salesforce Flow Custom Permissions: Branch a Flow by Who Is Running It with Admin II Interview Q&A"
date: 2026-12-30T17:33:57+00:00
canonical_url: https://sishodiarobin.hashnode.dev/salesforce-flow-custom-permissions-branch-a-flow-by-who-is-running-it-with-admin-ii-interview-q-a
cover_image: https://cdn.hashnode.com/uploads/covers/6693dc4e158429a5c6ab492f/be64aef4-0008-4028-8708-5dec74c1c35d.png
tags: ["Salesforce", "Salesforce Flow", "Salesforce Admin", "trailblazer"]
brief: "Sometimes one flow has to behave differently depending on who runs it. A project kickoff screen should go to onboarding leads only, and everyone else…"
series: "Salesforce"
serial: 77
---

> Originally published at [sishodiarobin.hashnode.dev](https://sishodiarobin.hashnode.dev/salesforce-flow-custom-permissions-branch-a-flow-by-who-is-running-it-with-admin-ii-interview-q-a). This is an automated backup; read and comment on the blog.

Sometimes one flow has to behave differently depending on who runs it. A project kickoff screen should go to onboarding leads only, and everyone else should get a short message. Custom permissions make this clean, because the flow checks a permission instead of a hardcoded user or profile name.

## At a glance

| Question | Short answer |
| --- | --- |
| What is it? | A permission you define yourself in Setup |
| How is it given out? | By assigning it to profiles or permission sets |
| How does a flow check it? | A Decision uses the Running User's Permission global variable |
| What does the check return? | TRUE only if the running user has the permission |
| Who takes the other path? | The default outcome |

## Interview Q&A

**1. What is a custom permission?**
A setting you create in Setup, with a label and an API name, and then assign to profiles or permission sets. Other tools can then check whether the running user has it.
*Tip: think of it as your own yes or no switch for a feature.*

**2. How does a flow check a custom permission?**
A Decision element uses the Running User's Permission global variable (it might be called $Permission in some elements). You pick the custom permission under it, set the operator to Equals, and set the value to the True global constant.
*Tip: use the True global constant, because plain "true" typed in can be read as text.*

**3. What does the global variable return?**
It returns TRUE only if the running user has the specified custom permission.
*Tip: any user without it, or without any assignment, takes the other path.*

**4. Where can a custom permission be assigned?**
It can be assigned to profiles and to permission sets.
*Tip: check which profiles and permission sets include it before you rely on it.*

**5. What happens for users who do not have the permission?**
The flow follows the default outcome of the Decision. Use it to show a clear message, for example telling people to contact an onboarding lead.
*Tip: never leave the default path empty, or users see nothing useful.*

**6. Where else can a custom permission be checked?**
Besides flows, validation rules and restriction rules can check it too, so one permission can control several features. Check the current documentation for the full list.
*Tip: name the permission after the capability, not the team.*

## Scenario

Pyroclastic wants a project kickoff screen shown only to onboarding leads. Everyone else should see a message that tells them to contact a lead.

1. **Create the permission.** In Setup, add a custom permission with the label Onboarding Lead.
2. **Assign it.** Add it to the profile or permission set that your leads use.
3. **Add a Decision.** Outcome "Yes" checks Running User's Permission > Onboarding\_Lead Equals True. The default outcome is "No".
4. **Test two users.** Run the flow as a lead and as a normal user, and confirm each sees the right screen.

## Hands-On: try it in your own org

1. In Setup, search for Custom Permissions in the Quick Find box and click New.
2. Set the Label to Onboarding Lead and make sure the Name is Onboarding\_Lead, then save.
3. Add the permission to a permission set, and assign that permission set to your test user.
4. Create a new screen flow.
5. Add a Decision element with the label Onboarding Lead?
6. In the first outcome, set the label to Yes, choose Running User's Permission > Onboarding\_Lead as the resource, set the operator to Equals, and the value to the True global constant.
7. Rename the default outcome to No, add a screen on each path, and save the flow.
8. Debug or run it as a user with the permission and one without. Then clean up by deleting the test flow, the permission set assignment and the custom permission.

## Common mistakes

- Typing "true" as text instead of using the True global constant.
- Forgetting to assign the permission, then wondering why every user takes the default path.
- Leaving the default outcome empty.
- Hardcoding profile or user names in the flow instead of checking a permission.
- Testing only as an admin, who may have access that normal users do not.

## Cheat sheet

- **Create:** Setup > Custom Permissions, with a label and API name.
- **Assign:** to profiles or permission sets.
- **Check:** Decision with Running User's Permission > your permission.
- **Operator and value:** Equals, and the True global constant.
- **Others:** the default outcome.

## Key takeaways

- A custom permission lets one flow branch by who is running it.
- The check returns TRUE only for users who have the permission.
- Always give the default path a clear message.
- Test with one user who has the permission and one who does not.
- Validation rules and restriction rules can check it too, so check the documentation for what fits your use case.

*Part of #120DaysOfSalesforce.*
