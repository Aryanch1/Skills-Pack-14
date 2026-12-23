---
name: Agent Memory Lesson Promotion Planner
description: "Decides which lessons from past agent runs deserve promotion into long term memory and which stay as one off notes. Trigger with /agent-memory-lesson-promotion-planner, or in plain words such as use Agent Memory Lesson Promotion Planner for this. Help trigger: /agent-memory-lesson-promotion-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Agent Memory Lesson Promotion Planner

Author: Aryanmouli Cherupalli

Theme: Agent Skills, Harnesses and Fleet Operations

Decides which lessons from past agent runs deserve promotion into long term memory and which stay as one off notes.

## How to trigger this skill

**Command style**

- `/agent-memory-lesson-promotion-planner`
- `/agent-memory-lesson-promotion-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Agent Memory Lesson Promotion Planner for this"
- "Decides which lessons from past agent runs deserve promotion into long term memory and which stay as one off notes."
- "Run /agent-memory-lesson-promotion-planner on my details"

**Help style** - hear what this skill does without running it:

- `/agent-memory-lesson-promotion-planner help`
- "What does /agent-memory-lesson-promotion-planner do?"
- "What does this skill do?"
- "Explain the Agent Memory Lesson Promotion Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. recent run outcomes, good and bad
2. current long term memory entries
3. rules that must never be learned away

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Separate verified outcomes from guesses the agent made mid run.
2. Promote only lessons seen twice or confirmed by the user.
3. Expire lessons tied to prices, dates, or one client after a set window.
4. Keep a visible list so the user can delete any promoted lesson.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
AGENT MEMORY LESSON PROMOTION PLANNER RESULT
Promote now: <...>
Hold as notes: <...>
Expiry rules: <...>
User review list: <...>
```

## Honesty rules

- A lesson learned from a failed run must say it came from failure, not pose as proven practice.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Agent learned a client prefers short emails, a supplier raised prices in March, and one refund shortcut failed.

Output:

```
AGENT MEMORY LESSON PROMOTION PLANNER RESULT
Promote now: Short email preference confirmed by the client twice; promote it.
Hold as notes: Refund shortcut stays as a failure note, never a procedure.
Expiry rules: Supplier price lesson expires in 60 days and must be rechecked before quoting.
User review list: Monthly list shows all promoted lessons with one tap delete each.
```
