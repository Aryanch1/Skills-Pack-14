---
name: Agent Cost Per Merged Change Planner
description: "Measures agent cost per merged, accepted change instead of per token, so cheap runs that get rejected stop looking efficient. Trigger with /agent-cost-per-merged-change-planner, or in plain words such as use Agent Cost Per Merged Change Planner for this. Help trigger: /agent-cost-per-merged-change-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Agent Cost Per Merged Change Planner

Author: Aryanmouli Cherupalli

Theme: Agent Skills, Harnesses and Fleet Operations

Measures agent cost per merged, accepted change instead of per token, so cheap runs that get rejected stop looking efficient.

## How to trigger this skill

**Command style**

- `/agent-cost-per-merged-change-planner`
- `/agent-cost-per-merged-change-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Agent Cost Per Merged Change Planner for this"
- "Measures agent cost per merged, accepted change instead of per token, so cheap runs that get rejected stop looking efficient."
- "Run /agent-cost-per-merged-change-planner on my details"

**Help style** - hear what this skill does without running it:

- `/agent-cost-per-merged-change-planner help`
- "What does /agent-cost-per-merged-change-planner do?"
- "What does this skill do?"
- "Explain the Agent Cost Per Merged Change Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. agent spend per task or branch
2. merged versus rejected outcomes
3. review time spent per branch

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Count only merged changes as output; rejected work is cost with no output.
2. Add human review minutes to the true cost of each branch.
3. Compare models or harnesses on cost per merged change, same task mix.
4. Flag task types where agents cost more than doing it manually.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
AGENT COST PER MERGED CHANGE PLANNER RESULT
Cost per merged change: <...>
Review time load: <...>
Model comparison: <...>
Stop automating list: <...>
```

## Honesty rules

- Never report token cost alone as efficiency when half the work is thrown away.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Last month: 40 agent branches, 22 merged, spend 180 dollars, review averaged 25 minutes per branch.

Output:

```
AGENT COST PER MERGED CHANGE PLANNER RESULT
Cost per merged change: 180 dollars over 22 merged changes is about 8.18 dollars per merged change before review time.
Review time load: Review load is 1000 minutes across 40 branches, including 18 rejected ones.
Model comparison: Cheaper model merged 9 of 20, pricier merged 13 of 20; pricier wins per merged change.
Stop automating list: CSS polish tasks merged 1 of 6; do those manually or with tighter briefs.
```
