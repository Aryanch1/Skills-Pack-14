---
name: Mcp Gateway Access Review Planner
description: "Reviews which agents may reach which tools through an MCP gateway, with logging and revocation per agent. Trigger with /mcp-gateway-access-review-planner, or in plain words such as use Mcp Gateway Access Review Planner for this. Help trigger: /mcp-gateway-access-review-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Mcp Gateway Access Review Planner

Author: Aryanmouli Cherupalli

Theme: Agent Skills, Harnesses and Fleet Operations

Reviews which agents may reach which tools through an MCP gateway, with logging and revocation per agent.

## How to trigger this skill

**Command style**

- `/mcp-gateway-access-review-planner`
- `/mcp-gateway-access-review-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Mcp Gateway Access Review Planner for this"
- "Reviews which agents may reach which tools through an MCP gateway, with logging and revocation per agent."
- "Run /mcp-gateway-access-review-planner on my details"

**Help style** - hear what this skill does without running it:

- `/mcp-gateway-access-review-planner help`
- "What does /mcp-gateway-access-review-planner do?"
- "What does this skill do?"
- "Explain the Mcp Gateway Access Review Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. agents connected to the gateway
2. tools each agent can call today
3. data sensitivity per tool

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Map every agent to its tools and mark write or send powers.
2. Remove tools an agent has not used in 30 days unless justified.
3. Require per agent credentials so one leak does not open every tool.
4. Set log review: who called what, and alerts on first time tool use.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
MCP GATEWAY ACCESS REVIEW PLANNER RESULT
Access map: <...>
Removals: <...>
Credential rules: <...>
Logging and alerts: <...>
```

## Honesty rules

- Gateway convenience is not a reason to give every agent every tool.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Support agent, sales agent, and coding agent all share one gateway token and can reach CRM, email, and repo tools.

Output:

```
MCP GATEWAY ACCESS REVIEW PLANNER RESULT
Access map: Support reaches CRM read and email draft; sales reaches CRM write; coding reaches repo only.
Removals: Coding agent loses CRM and email; support loses repo; sales loses repo write.
Credential rules: One credential per agent, rotated monthly, revocable without touching the others.
Logging and alerts: Alert on any first time tool call and weekly review of write actions.
```
