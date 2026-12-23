---
name: Phone Agent Remote Screen Consent Planner
description: "Sets consent rules for an agent that views or controls a phone screen remotely, per session and per app. Trigger with /phone-agent-remote-screen-consent-planner, or in plain words such as use Phone Agent Remote Screen Consent Planner for this. Help trigger: /phone-agent-remote-screen-consent-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Phone Agent Remote Screen Consent Planner

Author: Aryanmouli Cherupalli

Theme: Computer Use and Desktop Agent Safety

Sets consent rules for an agent that views or controls a phone screen remotely, per session and per app.

## How to trigger this skill

**Command style**

- `/phone-agent-remote-screen-consent-planner`
- `/phone-agent-remote-screen-consent-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Phone Agent Remote Screen Consent Planner for this"
- "Sets consent rules for an agent that views or controls a phone screen remotely, per session and per app."
- "Run /phone-agent-remote-screen-consent-planner on my details"

**Help style** - hear what this skill does without running it:

- `/phone-agent-remote-screen-consent-planner help`
- "What does /phone-agent-remote-screen-consent-planner do?"
- "What does this skill do?"
- "Explain the Phone Agent Remote Screen Consent Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. who may request a session
2. apps the agent may open
3. session length and recording

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Require fresh consent each session, never a standing yes.
2. Scope consent to named apps; banking and messages excluded by default.
3. Show a persistent on screen indicator while control is active.
4. End the session on lock screen, call, or timeout without resuming silently.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
PHONE AGENT REMOTE SCREEN CONSENT PLANNER RESULT
Consent flow: <...>
App scope: <...>
Visible indicator: <...>
Session endings: <...>
```

## Honesty rules

- Remote control consent given once is not consent forever; ask every session.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Support agent helps customers set up an app on their Android phones.

Output:

```
PHONE AGENT REMOTE SCREEN CONSENT PLANNER RESULT
Consent flow: Customer taps approve on a request naming the support agent and the app.
App scope: Only the setup app and settings are in scope; messages and banking blocked.
Visible indicator: Banner shows remote control active with a stop button throughout.
Session endings: Session ends at 15 minutes or on lock, and needs fresh consent to resume.
```
