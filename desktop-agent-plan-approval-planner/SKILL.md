---
name: Desktop Agent Plan Approval Planner
description: "Sets plan first approval for a desktop agent: it shows each step before acting, and the user approves, edits, or stops the plan. Trigger with /desktop-agent-plan-approval-planner, or in plain words such as use Desktop Agent Plan Approval Planner for this. Help trigger: /desktop-agent-plan-approval-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Desktop Agent Plan Approval Planner

Author: Aryanmouli Cherupalli

Theme: Computer Use and Desktop Agent Safety

Sets plan first approval for a desktop agent: it shows each step before acting, and the user approves, edits, or stops the plan.

## How to trigger this skill

**Command style**

- `/desktop-agent-plan-approval-planner`
- `/desktop-agent-plan-approval-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Desktop Agent Plan Approval Planner for this"
- "Sets plan first approval for a desktop agent: it shows each step before acting, and the user approves, edits, or stops the plan."
- "Run /desktop-agent-plan-approval-planner on my details"

**Help style** - hear what this skill does without running it:

- `/desktop-agent-plan-approval-planner help`
- "What does /desktop-agent-plan-approval-planner do?"
- "What does this skill do?"
- "Explain the Desktop Agent Plan Approval Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. desktop tasks the agent will do
2. apps and files it may touch
3. actions that always need approval

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Split the plan into read steps, write steps, and send steps.
2. Auto approve read steps only; write and send wait for a tap.
3. Show exact file names and recipients in the plan, never vague summaries.
4. Save approved plans as routines only after two clean runs.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
DESKTOP AGENT PLAN APPROVAL PLANNER RESULT
Plan layout: <...>
Approval tiers: <...>
Exact detail rules: <...>
Routine promotion: <...>
```

## Honesty rules

- A plan the user cannot understand in ten seconds is not an approval, it is a rubber stamp.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Agent will extract invoice PDFs from email into a spreadsheet and email totals to accounting.

Output:

```
DESKTOP AGENT PLAN APPROVAL PLANNER RESULT
Plan layout: Plan lists: read 12 invoice emails, extract totals, write sheet rows, send summary email.
Approval tiers: Reading auto approved; sheet write and email send each wait for approval.
Exact detail rules: Plan names each invoice sender, amount, and the accounting recipient before acting.
Routine promotion: After two clean weekly runs, the read and extract steps may become a scheduled routine.
```
