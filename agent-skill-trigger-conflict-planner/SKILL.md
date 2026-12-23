---
name: Agent Skill Trigger Conflict Planner
description: "Finds overlapping triggers between installed skills so the right skill runs instead of a near duplicate stealing the request. Trigger with /agent-skill-trigger-conflict-planner, or in plain words such as use Agent Skill Trigger Conflict Planner for this. Help trigger: /agent-skill-trigger-conflict-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Agent Skill Trigger Conflict Planner

Author: Aryanmouli Cherupalli

Theme: Agent Skills, Harnesses and Fleet Operations

Finds overlapping triggers between installed skills so the right skill runs instead of a near duplicate stealing the request.

## How to trigger this skill

**Command style**

- `/agent-skill-trigger-conflict-planner`
- `/agent-skill-trigger-conflict-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Agent Skill Trigger Conflict Planner for this"
- "Finds overlapping triggers between installed skills so the right skill runs instead of a near duplicate stealing the request."
- "Run /agent-skill-trigger-conflict-planner on my details"

**Help style** - hear what this skill does without running it:

- `/agent-skill-trigger-conflict-planner help`
- "What does /agent-skill-trigger-conflict-planner do?"
- "What does this skill do?"
- "Explain the Agent Skill Trigger Conflict Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. list of installed skills and their triggers
2. requests that routed to the wrong skill
3. skills the user wants to keep

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Group skills whose plain words triggers describe the same job.
2. For each group, name the one distinguishing input or output.
3. Rewrite triggers to include that distinction instead of deleting skills.
4. Test with ten sample requests and record routing before and after.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
AGENT SKILL TRIGGER CONFLICT PLANNER RESULT
Conflict groups: <...>
Distinguishing lines: <...>
Trigger rewrites: <...>
Routing test: <...>
```

## Honesty rules

- Do not delete a user skill to fix routing; sharpen triggers first and ask before removal.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Three writing skills all trigger on write a post; one is for LinkedIn, one for newsletters, one for product pages.

Output:

```
AGENT SKILL TRIGGER CONFLICT PLANNER RESULT
Conflict groups: All three collide on generic write a post requests.
Distinguishing lines: LinkedIn skill owns career posts, newsletter owns subscriber emails, product skill owns sales pages.
Trigger rewrites: Each trigger now names its destination; generic requests ask which destination.
Routing test: Ten sample requests: routing correct 6 of 10 before, 10 of 10 after rewrites.
```
