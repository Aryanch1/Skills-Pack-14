---
name: Local Computer Agent Offline Fallback Planner
description: "Plans what a local computer agent does when the network or cloud model drops: queue, degrade, or stop safely. Trigger with /local-computer-agent-offline-fallback-planner, or in plain words such as use Local Computer Agent Offline Fallback Planner for this. Help trigger: /local-computer-agent-offline-fallback-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Local Computer Agent Offline Fallback Planner

Author: Aryanmouli Cherupalli

Theme: Computer Use and Desktop Agent Safety

Plans what a local computer agent does when the network or cloud model drops: queue, degrade, or stop safely.

## How to trigger this skill

**Command style**

- `/local-computer-agent-offline-fallback-planner`
- `/local-computer-agent-offline-fallback-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Local Computer Agent Offline Fallback Planner for this"
- "Plans what a local computer agent does when the network or cloud model drops: queue, degrade, or stop safely."
- "Run /local-computer-agent-offline-fallback-planner on my details"

**Help style** - hear what this skill does without running it:

- `/local-computer-agent-offline-fallback-planner help`
- "What does /local-computer-agent-offline-fallback-planner do?"
- "What does this skill do?"
- "Explain the Local Computer Agent Offline Fallback Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. tasks the agent runs
2. which need cloud models
3. data that must sync later

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Classify tasks: fully local, cloud preferred, cloud required.
2. Queue cloud required work with clear pending labels instead of faking results.
3. Use the smaller local model only for tasks it has passed tests on.
4. Sync queued work in order and report conflicts on reconnect.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
LOCAL COMPUTER AGENT OFFLINE FALLBACK PLANNER RESULT
Task classes: <...>
Queue behavior: <...>
Local model limits: <...>
Reconnect sync: <...>
```

## Honesty rules

- Offline mode must never present a guessed result as a completed cloud task.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Home agent sorts files locally, summarizes email with a cloud model, and books services online.

Output:

```
LOCAL COMPUTER AGENT OFFLINE FALLBACK PLANNER RESULT
Task classes: File sorting local; email summary cloud preferred; booking cloud required.
Queue behavior: Bookings queue as pending with the requested time, never shown as confirmed.
Local model limits: Local model may label files but not summarize email after failing that test.
Reconnect sync: On reconnect, queued bookings submit in order and conflicts are reported first.
```
