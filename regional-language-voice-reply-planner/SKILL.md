---
name: Regional Language Voice Reply Planner
description: "Plans voice replies in the customer regional language for a small business, with text fallback and human escalation. Trigger with /regional-language-voice-reply-planner, or in plain words such as use Regional Language Voice Reply Planner for this. Help trigger: /regional-language-voice-reply-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Regional Language Voice Reply Planner

Author: Aryanmouli Cherupalli

Theme: Small Business WhatsApp and Plan First Automation

Plans voice replies in the customer regional language for a small business, with text fallback and human escalation.

## How to trigger this skill

**Command style**

- `/regional-language-voice-reply-planner`
- `/regional-language-voice-reply-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Regional Language Voice Reply Planner for this"
- "Plans voice replies in the customer regional language for a small business, with text fallback and human escalation."
- "Run /regional-language-voice-reply-planner on my details"

**Help style** - hear what this skill does without running it:

- `/regional-language-voice-reply-planner help`
- "What does /regional-language-voice-reply-planner do?"
- "What does this skill do?"
- "Explain the Regional Language Voice Reply Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. languages customers speak
2. common questions by voice note
3. staff language coverage

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Answer voice notes with voice plus a short text summary.
2. Keep replies in the customer language, not the business default.
3. Escalate complaints and money matters to a human speaker.
4. Test with real accents and background noise before launch.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
REGIONAL LANGUAGE VOICE REPLY PLANNER RESULT
Reply format: <...>
Language matching: <...>
Escalation topics: <...>
Accent testing: <...>
```

## Honesty rules

- Never fake fluency: if the system is unsure, say so and bring in a human.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Clinic patients send Hindi and Hinglish voice notes asking timings and fees.

Output:

```
REGIONAL LANGUAGE VOICE REPLY PLANNER RESULT
Reply format: Voice reply in the same language plus text with timings and fee.
Language matching: Hindi note gets Hindi reply; Hinglish gets Hinglish, not formal English.
Escalation topics: Complaints and billing disputes go to front desk staff directly.
Accent testing: Tested with 20 real voice notes including street noise before going live.
```
