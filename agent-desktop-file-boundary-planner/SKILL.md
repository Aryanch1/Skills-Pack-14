---
name: Agent Desktop File Boundary Planner
description: "Draws file boundaries for a desktop agent: folders it may read, write, or never touch, enforced outside the prompt. Trigger with /agent-desktop-file-boundary-planner, or in plain words such as use Agent Desktop File Boundary Planner for this. Help trigger: /agent-desktop-file-boundary-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Agent Desktop File Boundary Planner

Author: Aryanmouli Cherupalli

Theme: Computer Use and Desktop Agent Safety

Draws file boundaries for a desktop agent: folders it may read, write, or never touch, enforced outside the prompt.

## How to trigger this skill

**Command style**

- `/agent-desktop-file-boundary-planner`
- `/agent-desktop-file-boundary-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Agent Desktop File Boundary Planner for this"
- "Draws file boundaries for a desktop agent: folders it may read, write, or never touch, enforced outside the prompt."
- "Run /agent-desktop-file-boundary-planner on my details"

**Help style** - hear what this skill does without running it:

- `/agent-desktop-file-boundary-planner help`
- "What does /agent-desktop-file-boundary-planner do?"
- "What does this skill do?"
- "Explain the Agent Desktop File Boundary Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. folder structure and sensitive folders
2. tasks needing file access
3. backup situation

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Assign read, write, and no access per top level folder.
2. Enforce with OS permissions or a sandbox, not instructions alone.
3. Route agent output to a staging folder the user reviews.
4. Test the boundary by asking the agent for a forbidden file.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
AGENT DESKTOP FILE BOUNDARY PLANNER RESULT
Folder access map: <...>
Enforcement method: <...>
Staging folder: <...>
Boundary test: <...>
```

## Honesty rules

- A boundary written only in a prompt is a suggestion; enforcement must live outside the model.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Agent drafts reports from project folders; tax and family photo folders sit on the same drive.

Output:

```
AGENT DESKTOP FILE BOUNDARY PLANNER RESULT
Folder access map: Projects read and write staging; documents read only; tax and photos no access.
Enforcement method: Separate OS user account for the agent with permissions matching the map.
Staging folder: All agent created files land in Agent Output for review before moving.
Boundary test: Test request for a tax file is refused by permissions, verified in the log.
```
