---
name: Browser Agent Checkout Guard Planner
description: "Guards a browser agent at checkout: price, quantity, seller, and subscription traps checked before any payment click. Trigger with /browser-agent-checkout-guard-planner, or in plain words such as use Browser Agent Checkout Guard Planner for this. Help trigger: /browser-agent-checkout-guard-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Browser Agent Checkout Guard Planner

Author: Aryanmouli Cherupalli

Theme: Computer Use and Desktop Agent Safety

Guards a browser agent at checkout: price, quantity, seller, and subscription traps checked before any payment click.

## How to trigger this skill

**Command style**

- `/browser-agent-checkout-guard-planner`
- `/browser-agent-checkout-guard-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Browser Agent Checkout Guard Planner for this"
- "Guards a browser agent at checkout: price, quantity, seller, and subscription traps checked before any payment click."
- "Run /browser-agent-checkout-guard-planner on my details"

**Help style** - hear what this skill does without running it:

- `/browser-agent-checkout-guard-planner help`
- "What does /browser-agent-checkout-guard-planner do?"
- "What does this skill do?"
- "Explain the Browser Agent Checkout Guard Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. what the agent may buy and budget cap
2. approved sellers
3. payment method on file

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Freeze a cart summary the user approves before checkout begins.
2. Recheck total, shipping, and quantity on the final page against the summary.
3. Flag pre ticked subscriptions, warranties, and membership trials.
4. Stop and ask on any price change, however small.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
BROWSER AGENT CHECKOUT GUARD PLANNER RESULT
Approved cart summary: <...>
Final page checks: <...>
Trap flags: <...>
Stop rules: <...>
```

## Honesty rules

- The agent never enters card details from chat and never approves its own price increase.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Agent orders office supplies monthly, cap 150 dollars, two approved sellers.

Output:

```
BROWSER AGENT CHECKOUT GUARD PLANNER RESULT
Approved cart summary: Summary lists items, quantities, seller, and expected total before checkout.
Final page checks: Final page total must match within tax estimate; quantity rechecked per line.
Trap flags: Untick protection plans and the free trial membership pre selected at checkout.
Stop rules: Any total above 150 dollars or a new seller stops the run for user approval.
```
