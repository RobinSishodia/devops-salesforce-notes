---
title: "Salesforce Flow Screen Navigation: Control Back, Next, Finish and Pause, with Admin II Interview Q&A"
date: 2026-12-25T16:10:40+00:00
canonical_url: https://sishodiarobin.hashnode.dev/salesforce-flow-screen-navigation-control-back-next-finish-and-pause-with-admin-ii-interview-q-a
cover_image: https://cdn.hashnode.com/uploads/covers/6693dc4e158429a5c6ab492f/6ad05303-1c60-4caa-9c86-5ca66bf3ac89.png
tags: ["Salesforce", "Salesforce Flow", "Salesforce Admin", "trailblazer"]
brief: "Screen flows have navigation buttons, and you control which ones users see. Next, Previous, Finish and Pause decide how people move through your screens…"
series: "Salesforce"
serial: 72
---

> Originally published at [sishodiarobin.hashnode.dev](https://sishodiarobin.hashnode.dev/salesforce-flow-screen-navigation-control-back-next-finish-and-pause-with-admin-ii-interview-q-a). This is an automated backup; read and comment on the blog.

Screen flows have navigation buttons, and you control which ones users see. Next, Previous, Finish and Pause decide how people move through your screens. Getting them right makes a flow feel clear and forgiving, and it is a common topic in Admin II interviews.

## At a glance

| Button | What it does | Good to know |
| --- | --- | --- |
| Next | Moves the user to the next screen | Runs the screen's validation first |
| Previous | Takes the user back to the last screen | Can be hidden on a screen |
| Finish | Ends the flow | Shown on the last screen |
| Pause | Saves progress so the user can resume later | Needs setup, check the docs |

## Interview Q&A

**1. What are navigation buttons in a screen flow?**
They are the buttons at the bottom of a screen that move users through the flow. You set them on each screen.
*Tip: say that navigation is configured per screen.*

**2. What does the Previous button do?**
It takes the user back to the screen they just left. You can hide it when going back should not be allowed.
*Tip: hide it if going back could cause duplicate or inconsistent data.*

**3. What does the Finish button do?**
It ends the flow. It appears on the last screen, where there is no next screen to go to.
*Tip: Finish ends the flow, so make sure everything is saved before it.*

**4. What does the Pause button do?**
It saves the user's progress so they can come back and resume the flow later. It needs setup in your org, so check the current documentation for the steps.
*Tip: mention that Pause is useful for long flows.*

**5. Can I change the button labels?**
Yes, the navigation labels can be customized on a screen. The exact options can change, so check the current documentation.
*Tip: clear labels help users, for example Save and Continue.*

**6. Is there anything I should verify before using these options?**
Yes. Navigation options and settings can change between releases, so check the documentation for your org.
*Tip: verify first, then build.*

## Scenario

A flow collects a few answers across three screens. Users sometimes make a typo and want to fix it. You keep the Previous button on the later screens so they can go back, change the answer and continue, instead of starting over.

## Hands-On: try it in your own org

1. Go to Setup and open Flows.
2. Create a new Screen Flow, or open a test flow you already have.
3. Add two Screen elements, each with one text input.
4. Open the second screen and find its navigation settings.
5. Keep the Previous button, or hide it, and compare the result.
6. Customize one button label if the option is available in your org.
7. Save the flow, activate it and run it. Click Next, then Previous, then Finish.
8. Clean up: deactivate and delete the test flow when you are done.

## Common mistakes

- Hiding Previous when users really need to fix answers.
- Leaving Previous on when going back would repeat a data change.
- Using unclear button labels.
- Assuming Pause works without any setup.
- Not testing the flow from the first screen to Finish.

## Cheat sheet

- Next = go forward
- Previous = go back
- Finish = end the flow
- Pause = resume later
- Labels = can be changed
- Docs = check the current options

## Key takeaways

- Navigation buttons guide users through a screen flow.
- Keep Previous when users may need to fix an answer.
- Pause helps with long flows, but it needs setup.
- Check the current documentation for the available options.

*Part of #120DaysOfSalesforce.*
