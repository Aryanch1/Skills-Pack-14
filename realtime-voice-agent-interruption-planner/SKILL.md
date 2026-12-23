---
name: Realtime Voice Agent Interruption Planner
description: "Designs interruption handling for a realtime voice agent so users can cut in, correct, and redirect without restarting. Trigger with /realtime-voice-agent-interruption-planner, or in plain words such as use Realtime Voice Agent Interruption Planner for this. Help trigger: /realtime-voice-agent-interruption-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Realtime Voice Agent Interruption Planner

Author: Aryanmouli Cherupalli

Theme: Computer Use and Desktop Agent Safety

Designs interruption handling for a realtime voice agent so users can cut in, correct, and redirect without restarting.

## How to trigger this skill

**Command style**

- `/realtime-voice-agent-interruption-planner`
- `/realtime-voice-agent-interruption-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Realtime Voice Agent Interruption Planner for this"
- "Designs interruption handling for a realtime voice agent so users can cut in, correct, and redirect without restarting."
- "Run /realtime-voice-agent-interruption-planner on my details"

**Help style** - hear what this skill does without running it:

- `/realtime-voice-agent-interruption-planner help`
- "What does /realtime-voice-agent-interruption-planner do?"
- "What does this skill do?"
- "Explain the Realtime Voice Agent Interruption Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. voice agent job, such as support or booking
2. moments users usually interrupt
3. actions in progress when interrupted

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Let barge in stop speech within a breath, not at sentence end.
2. On correction, restate the changed detail and confirm before continuing.
3. Never finish a booking or payment that was interrupted mid confirmation.
4. Keep a short recap so the user hears what state the task is in.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
REALTIME VOICE AGENT INTERRUPTION PLANNER RESULT
Barge in behavior: <...>
Correction flow: <...>
Interrupted actions: <...>
Recap style: <...>
```

## Honesty rules

- An agent that talks over corrections trains users to shout; listening is a feature.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Voice agent books clinic appointments; callers often correct dates mid sentence.

Output:

```
REALTIME VOICE AGENT INTERRUPTION PLANNER RESULT
Barge in behavior: Speech stops as soon as the caller starts talking over it.
Correction flow: Corrected date is read back alone: Tuesday the 12th, not Monday, correct?
Interrupted actions: If interrupted during final confirmation, the booking is not placed until reconfirmed.
Recap style: Recap stays under two sentences: doctor, date, and what happens next.
```
