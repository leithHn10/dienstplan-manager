# Dienstplan Manager

**A shift-planning tool that adapts to the store, not the store to the software.**

![One sick call. The whole plan falls.](cover.jpg)

**1-minute demo video** (English voice, German subtitles):

https://github.com/user-attachments/assets/ec5d0a4b-2755-4f50-b69a-eac688c53008

## The problem

I saw this at my student job in retail: two stores, one shared team, and a shift plan made by hand every month. Standard software had been tried, but it didn't fit.

Every store works differently. Teams mix trainees, working students, mini-jobbers and part-time staff, each with their own hours and days off. When one person calls in sick, the manager has to solve the puzzle again: Who was working? Who is free? Who still has hours left?

## The solution

The manager sets up the store and the team once. The tool then drafts the whole month, and the manager checks, changes and approves it.

| | |
|---|---|
| ![Store settings: opening hours, staff per shift, closing days and rules](store-rules.jpg) | ![Weekly hours of one employee, below the maximum of 20 hours](hours-limit.jpg) |
| **Your store, your rules.** Opening hours, staff per shift, closing days and planning rules. | **Never above the maximum.** The automatic plan respects each person's weekly limit and days off. |
| ![Overview of who works on which Sunday](sunday-rotation.jpg) | ![Plan with a highlighted open shift](open-shifts.jpg) |
| **Sundays rotate.** Weekend work is shared across the team. | **Open shifts are visible.** If someone is missing, the tool says so. |
| ![Four steps: mark unavailable, new plan, check, approve](sick-day-steps.jpg) | ![Monthly calendar with all shifts](calendar.jpg) |
| **Someone is sick?** Mark them as unavailable, generate a new plan, check it and approve it. | **Into Google Calendar.** Approved shifts go to the calendar the team already uses. |

## How a plan is created

For every day, store and shift, the planning engine works in three steps:

1. **Filter:** remove everyone who can't work, for example because of vacation, a day off or the weekly maximum.
2. **Rank:** sort the others by fairness, for example fewest hours so far and Sunday rotation.
3. **Assign:** fill the shift, or report it as open.

It uses fixed rules, not AI. The same data always gives the same plan, and every decision can be explained.

**Built with:** React · TypeScript · Hono · SQLite · Google Calendar API · 76 automated tests

## My role

I found the problem, worked out the rules and decided how the tool should work. I used AI tools to move faster, especially with the coding.

## Status

- ✅ Working version for two stores
- ⏳ Next step: one trial month, compared with the manual plan

**Planned**
- A sick button that replaces only the missing shifts
- Automatic hour limits for working students
- Monthly limits for mini-jobs

**Current limits:** the tool does not check every labour law rule, such as rest periods. The manager always makes the final decision.

## About this page

This is a project presentation. The source code is private. All names and data in the images and the video are invented.

Questions or a similar problem in your company? Write to me on [LinkedIn](https://www.linkedin.com/in/leithhannachi/).

© 2026 Leith Hannachi
