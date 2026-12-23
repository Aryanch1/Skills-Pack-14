---
name: Voice Desktop Control Confirmation Planner
description: "Designs voice control for a desktop agent with spoken confirmation before destructive or sending actions. Trigger with /voice-desktop-control-confirmation-planner, or in plain words such as use Voice Desktop Control Confirmation Planner for this. Help trigger: /voice-desktop-control-confirmation-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Voice Desktop Control Confirmation Planner

Author: Aryanmouli Cherupalli

Theme: Computer Use and Desktop Agent Safety

Designs voice control for a desktop agent with spoken confirmation before destructive or sending actions.

## How to trigger this skill

**Command style**

- `/voice-desktop-control-confirmation-planner`
- `/voice-desktop-control-confirmation-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Voice Desktop Control Confirmation Planner for this"
- "Designs voice control for a desktop agent with spoken confirmation before destructive or sending actions."
- "Run /voice-desktop-control-confirmation-planner on my details"

**Help style** - hear what this skill does without running it:

- `/voice-desktop-control-confirmation-planner help`
- "What does /voice-desktop-control-confirmation-planner do?"
- "What does this skill do?"
- "Explain the Voice Desktop Control Confirmation Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. commands the user will speak
2. actions that delete, send, or pay
3. noise level and other speakers nearby

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Map short voice commands to single clear actions.
2. Require a spoken yes after the agent reads back delete, send, and pay actions.
3. Ignore commands not preceded by the wake phrase in shared rooms.
4. Give every voice action an on screen undo where one exists.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
VOICE DESKTOP CONTROL CONFIRMATION PLANNER RESULT
Command map: <...>
Read back rules: <...>
Wake phrase rules: <...>
Undo paths: <...>
```

## Honesty rules

- Voice is easy to mishear; a misheard send or delete must be impossible without confirmation.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: User dictates email replies and file cleanup by voice in a shared home office.

Output:

```
VOICE DESKTOP CONTROL CONFIRMATION PLANNER RESULT
Command map: Commands: draft reply, file this, delete duplicates, send it.
Read back rules: Delete and send require the agent to read back recipient or file count and hear yes.
Wake phrase rules: Wake phrase required because family members talk in the same room.
Undo paths: Sent mail undo window and trash instead of permanent delete for 30 days.
```
