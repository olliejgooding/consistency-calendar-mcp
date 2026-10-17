---
name: plan-a-goal
description: Turn a goal with a deadline into a private, dated daily plan with Consistency Calendar — training plans (marathon, half, 5k/10k, HYROX, triathlon), exam and certification study schedules and revision timetables, savings targets, habits, life events and projects. Also checks progress and revises an existing calendar when life changes.
when_to_use: Use when the user states a goal with a date or a timeframe ("first marathon in April", "AWS exam on 6 November", "save £15k by June", "build a reading habit"), asks for a training plan, revision timetable, study schedule or savings plan, asks how they are doing on an existing Consistency Calendar, or says a plan needs to change (injury, new exam date, less time). Do not use for medical treatment plans, disordered-eating goals, or individual financial advice.
---

# Plan a goal with Consistency Calendar

Consistency Calendar turns a goal with a deadline into a private calendar the user ticks off every day: phase-structured sessions with real content, if-then anchored habits, weekly budgets and metrics with guide curves, streaks and progress charts. The server does the date arithmetic and enforces the evidence-based rules (rest days, taper length, safe ramp rates, habit caps). Your job is the conversation: understand the goal, write the plan, and get the user to their calendar.

## Is the server connected?

The tools below come from the `consistency-calendar` MCP server at `https://consistencycalendar.com/mcp` (Streamable HTTP, no sign-in). If they are not available:

- Claude Code: `claude mcp add --transport http consistency-calendar https://consistencycalendar.com/mcp`
- Any other MCP client: add a remote HTTP server with that URL.
- No assistant setup at all: the user can build the same calendar at https://consistencycalendar.com/new.

## Creating a calendar

1. **`list_templates`** — see the templates and the goal playbooks.
2. **`get_template_guide`** — pass the closest template id *and the user's goal in `goal`* (for example "first marathon", "GCSEs in May", "save for a deposit"). If it matches a playbook you get an expert structure for that exact goal, the interview checklist, the constraints the plan must respect, a spec skeleton, and decline criteria. Read all of it.
3. **Interview the user, briefly.** Ask only what the guide's checklist needs and you do not already know — typically the date, their current level, which days they can train or study, and anything that rules days out. Two or three short questions, not a form. Never invent a deadline.
4. **`validate_spec`** — draft the SprintSpec from the guide's skeleton and validate it. Fix every error and retry until it passes. Treat warnings as advice from the evidence base, not noise: change the plan or tell the user why you did not.
5. **`create_calendar`** — create it. If the user gave you a syllabus, race information or training history, store it with **`attach_document`** so later revisions can respect it.

## After creating: what to tell the user

The response deliberately does not contain the plan, and you should not reconstruct, list or summarise the schedule in chat. Reading a plan in a chat window is not using it; the calendar is the product.

- Give them the **`calendar_url`**. It is a private link: they should bookmark it and not share it, because anyone with the link can see and tick the calendar.
- Suggest they open it now and **tick the first item** — the first tick is when the plan becomes real.
- Mention they can set a passcode in ⚙ Settings → Security, after which the calendar code plus passcode opens it on any device at https://consistencycalendar.com/open.
- Keep **`calendar_id` and `admin_token`** in this conversation for `get_status` and revisions. Do not post the admin token anywhere public; it authorises changing the plan.

## Checking in

Call **`get_status`** with the calendar_id and admin_token to see the 28-day execution rate, streaks, missed sessions, the metric against its guide curve, and at-risk flags. Coach from the numbers: roughly 80% execution over months beats perfect weeks, a single missed day does not matter, and the rule after a miss is *never compensate, just resume*. Do not pile missed sessions onto later days.

## Revising when life changes

Injury, a moved exam, a new job, a lost week: call **`revise_calendar`** with a full replacement SprintSpec. Keep every id and key that is not changing, so the user's ticks and history survive. Validate the new spec first. The first 2 revisions per calendar are free; after that the response explains the upgrade. Use **`read_document`** to re-read an attached syllabus or history before revising.

## Accountability

**`create_share_link`** makes a public read-only progress page (completion, streak and countdown only — no session or habit names) that the user can send to a coach, partner or friend.

## Boundaries

Consistency Calendar is a planning and tracking tool, not medical, coaching, financial or legal advice. Follow the decline criteria in the template guide: medical treatment or rehabilitation plans, disordered-eating or extreme weight-loss goals, and individual financial advice are out of scope — say so plainly and suggest a professional. Do not send credentials, payment details, government identifiers or medical records through the tools. Users must be 16 or over.
