---
name: Live Shopping Question Queue Planner
description: "Runs the question queue during live shopping so buying questions get answered before chat scrolls past them. Trigger with /live-shopping-question-queue-planner, or in plain words such as use Live Shopping Question Queue Planner for this. Help trigger: /live-shopping-question-queue-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Live Shopping Question Queue Planner

Author: Aryanmouli Cherupalli

Theme: Shoppable Video and UGC Commerce

Runs the question queue during live shopping so buying questions get answered before chat scrolls past them.

## How to trigger this skill

**Command style**

- `/live-shopping-question-queue-planner`
- `/live-shopping-question-queue-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Live Shopping Question Queue Planner for this"
- "Runs the question queue during live shopping so buying questions get answered before chat scrolls past them."
- "Run /live-shopping-question-queue-planner on my details"

**Help style** - hear what this skill does without running it:

- `/live-shopping-question-queue-planner help`
- "What does /live-shopping-question-queue-planner do?"
- "What does this skill do?"
- "Explain the Live Shopping Question Queue Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. products in the live session
2. host and moderator roles
3. offer deadlines during the live

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Moderator tags questions: size, shipping, returns, price.
2. Host answers buying blockers between demos, not after the offer ends.
3. Repeat the answer once on camera for late joiners.
4. Park off topic chat politely with a pinned FAQ link.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
LIVE SHOPPING QUESTION QUEUE PLANNER RESULT
Queue tags: <...>
Answer timing: <...>
Repeat rule: <...>
Off topic handling: <...>
```

## Honesty rules

- Urgency must be real: never claim stock is almost gone unless the count is shown.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Live session selling three sneaker styles with a moderator and a one hour offer.

Output:

```
LIVE SHOPPING QUESTION QUEUE PLANNER RESULT
Queue tags: Tags: sizing, shipping time, returns, and discount code.
Answer timing: Sizing answers land before each style offer closes.
Repeat rule: Each answer repeated once with the size chart on screen.
Off topic handling: Off topic requests get the pinned FAQ and a promise of a Q and A after.
```
