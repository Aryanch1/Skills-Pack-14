---
name: Shop Owner Daily Briefing Agent Planner
description: "Designs a daily briefing agent for a shop owner: sales, stock risks, pending payments, and one suggested action, in two minutes. Trigger with /shop-owner-daily-briefing-agent-planner, or in plain words such as use Shop Owner Daily Briefing Agent Planner for this. Help trigger: /shop-owner-daily-briefing-agent-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Shop Owner Daily Briefing Agent Planner

Author: Aryanmouli Cherupalli

Theme: Small Business WhatsApp and Plan First Automation

Designs a daily briefing agent for a shop owner: sales, stock risks, pending payments, and one suggested action, in two minutes.

## How to trigger this skill

**Command style**

- `/shop-owner-daily-briefing-agent-planner`
- `/shop-owner-daily-briefing-agent-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Shop Owner Daily Briefing Agent Planner for this"
- "Designs a daily briefing agent for a shop owner: sales, stock risks, pending payments, and one suggested action, in two minutes."
- "Run /shop-owner-daily-briefing-agent-planner on my details"

**Help style** - hear what this skill does without running it:

- `/shop-owner-daily-briefing-agent-planner help`
- "What does /shop-owner-daily-briefing-agent-planner do?"
- "What does this skill do?"
- "Explain the Shop Owner Daily Briefing Agent Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. data sources: sales, stock, payments
2. owner morning routine
3. decisions the briefing should support

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Lead with yesterday sales versus the same weekday last week.
2. Flag stock that runs out within three days at current pace.
3. List payments pending longest first with amounts.
4. End with one suggested action, not a dashboard dump.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
SHOP OWNER DAILY BRIEFING AGENT PLANNER RESULT
Sales lead: <...>
Stock risks: <...>
Pending payments: <...>
One action: <...>
```

## Honesty rules

- A briefing that needs ten minutes to read will be ignored by Friday.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Grocery shop owner checks phone at 7 AM before opening.

Output:

```
SHOP OWNER DAILY BRIEFING AGENT PLANNER RESULT
Sales lead: Yesterday sales up 6 percent versus last Tuesday, top item named.
Stock risks: Milk and bread stock cover two days at current pace; reorder today.
Pending payments: Three supplier payments pending, oldest 9 days, amounts listed.
One action: Suggested action: place the dairy order before 9 AM cutoff.
```
