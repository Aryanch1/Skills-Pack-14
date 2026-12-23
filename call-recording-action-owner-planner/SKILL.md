---
name: Call Recording Action Owner Planner
description: "Turns call recordings into action items with a named owner and date each, confirmed before they become tasks. Trigger with /call-recording-action-owner-planner, or in plain words such as use Call Recording Action Owner Planner for this. Help trigger: /call-recording-action-owner-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Call Recording Action Owner Planner

Author: Aryanmouli Cherupalli

Theme: Small Business WhatsApp and Plan First Automation

Turns call recordings into action items with a named owner and date each, confirmed before they become tasks.

## How to trigger this skill

**Command style**

- `/call-recording-action-owner-planner`
- `/call-recording-action-owner-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Call Recording Action Owner Planner for this"
- "Turns call recordings into action items with a named owner and date each, confirmed before they become tasks."
- "Run /call-recording-action-owner-planner on my details"

**Help style** - hear what this skill does without running it:

- `/call-recording-action-owner-planner help`
- "What does /call-recording-action-owner-planner do?"
- "What does this skill do?"
- "Explain the Call Recording Action Owner Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. call types recorded
2. team members who own actions
3. where tasks are tracked

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Extract decisions separately from discussion and suggestions.
2. Attach one owner and one date to every action item.
3. Send the list to owners for confirm or correct within a day.
4. Flag actions mentioned with no owner as decisions still open.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
CALL RECORDING ACTION OWNER PLANNER RESULT
Decisions list: <...>
Owner and date per action: <...>
Confirmation step: <...>
Open decisions: <...>
```

## Honesty rules

- A transcript summary is not a commitment until the owner confirms it.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Agency client calls weekly; actions often lost between recording and chat.

Output:

```
CALL RECORDING ACTION OWNER PLANNER RESULT
Decisions list: Decisions: launch date moved, budget approved for ads.
Owner and date per action: Five actions each with one owner and a date this week.
Confirmation step: Owners confirm or correct in the task tool within 24 hours.
Open decisions: Pricing change discussed but unowned, flagged as open decision.
```
