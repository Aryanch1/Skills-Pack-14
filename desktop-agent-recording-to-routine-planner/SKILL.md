---
name: Desktop Agent Recording To Routine Planner
description: "Turns a screen recording of a repeated desktop task into a reviewed routine with variables, checks, and failure exits. Trigger with /desktop-agent-recording-to-routine-planner, or in plain words such as use Desktop Agent Recording To Routine Planner for this. Help trigger: /desktop-agent-recording-to-routine-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Desktop Agent Recording To Routine Planner

Author: Aryanmouli Cherupalli

Theme: Computer Use and Desktop Agent Safety

Turns a screen recording of a repeated desktop task into a reviewed routine with variables, checks, and failure exits.

## How to trigger this skill

**Command style**

- `/desktop-agent-recording-to-routine-planner`
- `/desktop-agent-recording-to-routine-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Desktop Agent Recording To Routine Planner for this"
- "Turns a screen recording of a repeated desktop task into a reviewed routine with variables, checks, and failure exits."
- "Run /desktop-agent-recording-to-routine-planner on my details"

**Help style** - hear what this skill does without running it:

- `/desktop-agent-recording-to-routine-planner help`
- "What does /desktop-agent-recording-to-routine-planner do?"
- "What does this skill do?"
- "Explain the Desktop Agent Recording To Routine Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. recording or step list of the task
2. parts that change each time
3. where the task can go wrong

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Extract steps and mark fixed versus variable parts like dates and names.
2. Add a check after each step that can silently fail, such as a save dialog.
3. Define exits: stop and report instead of improvising on unexpected screens.
4. Run the routine supervised twice before scheduling it.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
DESKTOP AGENT RECORDING TO ROUTINE PLANNER RESULT
Step map: <...>
Variable parts: <...>
Checks and exits: <...>
Supervised runs: <...>
```

## Honesty rules

- A recording shows the happy path only; the routine must say what happens off that path.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Weekly task: download sales report, rename with date, upload to shared drive, post summary in chat.

Output:

```
DESKTOP AGENT RECORDING TO ROUTINE PLANNER RESULT
Step map: Steps: open dashboard, export CSV, rename, upload, post summary.
Variable parts: Variables: date in file name and the three headline numbers in the summary.
Checks and exits: Check export finished before rename; exit if login screen appears instead of dashboard.
Supervised runs: Two supervised Monday runs pass before it becomes scheduled.
```
