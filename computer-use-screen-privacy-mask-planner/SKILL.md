---
name: Computer Use Screen Privacy Mask Planner
description: "Masks private screen areas before a computer use agent sees or records the screen, such as passwords, chats, and bank balances. Trigger with /computer-use-screen-privacy-mask-planner, or in plain words such as use Computer Use Screen Privacy Mask Planner for this. Help trigger: /computer-use-screen-privacy-mask-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Computer Use Screen Privacy Mask Planner

Author: Aryanmouli Cherupalli

Theme: Computer Use and Desktop Agent Safety

Masks private screen areas before a computer use agent sees or records the screen, such as passwords, chats, and bank balances.

## How to trigger this skill

**Command style**

- `/computer-use-screen-privacy-mask-planner`
- `/computer-use-screen-privacy-mask-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Computer Use Screen Privacy Mask Planner for this"
- "Masks private screen areas before a computer use agent sees or records the screen, such as passwords, chats, and bank balances."
- "Run /computer-use-screen-privacy-mask-planner on my details"

**Help style** - hear what this skill does without running it:

- `/computer-use-screen-privacy-mask-planner help`
- "What does /computer-use-screen-privacy-mask-planner do?"
- "What does this skill do?"
- "Explain the Computer Use Screen Privacy Mask Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. apps the agent will view
2. private content likely on screen
3. whether recordings are kept

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. List screen zones to mask: password fields, message previews, balances.
2. Prefer app level exclusion over pixel masking when available.
3. Pause the agent when a masked app comes to the front.
4. Set recording retention and who can replay sessions.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
COMPUTER USE SCREEN PRIVACY MASK PLANNER RESULT
Mask list: <...>
Exclusion method: <...>
Pause triggers: <...>
Recording rules: <...>
```

## Honesty rules

- Masking after recording is too late; private content must never enter the recording.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Agent books travel in a browser while chat apps and a banking tab sit open.

Output:

```
COMPUTER USE SCREEN PRIVACY MASK PLANNER RESULT
Mask list: Mask chat previews, banking tab, and any password field before the session starts.
Exclusion method: Exclude chat and banking apps entirely; agent sees only the browser window.
Pause triggers: Agent pauses and asks if a chat window opens over the browser.
Recording rules: Recordings kept 7 days, replay only by the account owner.
```
