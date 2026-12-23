---
name: Computer Use Error Undo Planner
description: "Plans undo paths for computer use agent mistakes: wrong file moved, wrong message sent, wrong form submitted. Trigger with /computer-use-error-undo-planner, or in plain words such as use Computer Use Error Undo Planner for this. Help trigger: /computer-use-error-undo-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Computer Use Error Undo Planner

Author: Aryanmouli Cherupalli

Theme: Computer Use and Desktop Agent Safety

Plans undo paths for computer use agent mistakes: wrong file moved, wrong message sent, wrong form submitted.

## How to trigger this skill

**Command style**

- `/computer-use-error-undo-planner`
- `/computer-use-error-undo-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Computer Use Error Undo Planner for this"
- "Plans undo paths for computer use agent mistakes: wrong file moved, wrong message sent, wrong form submitted."
- "Run /computer-use-error-undo-planner on my details"

**Help style** - hear what this skill does without running it:

- `/computer-use-error-undo-planner help`
- "What does /computer-use-error-undo-planner do?"
- "What does this skill do?"
- "Explain the Computer Use Error Undo Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. actions the agent performs
2. which actions are reversible
3. time windows for undo

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Sort actions into undoable, compensable, and irreversible.
2. Prefer trash, drafts, and hold queues over permanent actions.
3. Keep an action log with before state for files and settings.
4. Write the user message for irreversible mistakes before they happen.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
COMPUTER USE ERROR UNDO PLANNER RESULT
Action classes: <...>
Safer defaults: <...>
Action log: <...>
Mistake message: <...>
```

## Honesty rules

- Never promise undo for actions like sent email to external people; offer correction instead.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Agent organizes files, drafts and sends email, and submits expense forms.

Output:

```
COMPUTER USE ERROR UNDO PLANNER RESULT
Action classes: File moves undoable, expense forms compensable by amendment, external email irreversible.
Safer defaults: Files go to a review folder first; email sits in a 5 minute hold queue.
Action log: Log records original path and name for every moved file.
Mistake message: Mistake message names what was sent, to whom, and the correction already drafted.
```
