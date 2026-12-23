---
name: Small Business Plan First Automation Planner
description: "Applies plan first automation to a small business workflow: the agent shows its plan, a human approves, then it runs and reports. Trigger with /small-business-plan-first-automation-planner, or in plain words such as use Small Business Plan First Automation Planner for this. Help trigger: /small-business-plan-first-automation-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Small Business Plan First Automation Planner

Author: Aryanmouli Cherupalli

Theme: Small Business WhatsApp and Plan First Automation

Applies plan first automation to a small business workflow: the agent shows its plan, a human approves, then it runs and reports.

## How to trigger this skill

**Command style**

- `/small-business-plan-first-automation-planner`
- `/small-business-plan-first-automation-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Small Business Plan First Automation Planner for this"
- "Applies plan first automation to a small business workflow: the agent shows its plan, a human approves, then it runs and reports."
- "Run /small-business-plan-first-automation-planner on my details"

**Help style** - hear what this skill does without running it:

- `/small-business-plan-first-automation-planner help`
- "What does /small-business-plan-first-automation-planner do?"
- "What does this skill do?"
- "Explain the Small Business Plan First Automation Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. workflow to automate, such as invoicing
2. steps involving money or customers
3. who approves and how fast

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Write the plan in plain steps a non technical owner can judge.
2. Mark money and customer facing steps for approval every time.
3. Run approved plans and report done, skipped, and failed separately.
4. Review weekly which approvals can safely become automatic.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
SMALL BUSINESS PLAN FIRST AUTOMATION PLANNER RESULT
Plain plan format: <...>
Approval steps: <...>
Run report: <...>
Weekly review: <...>
```

## Honesty rules

- Automation that hides its plan will eventually send the wrong thing to a customer.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Shop owner automating weekly supplier orders and customer payment reminders.

Output:

```
SMALL BUSINESS PLAN FIRST AUTOMATION PLANNER RESULT
Plain plan format: Plan lists items, quantities, supplier, and total in plain lines.
Approval steps: Supplier order total and every payment reminder need owner approval.
Run report: Report separates orders placed, reminders sent, and two skipped for missing stock.
Weekly review: After four clean weeks, small reorders under a cap may auto approve.
```
