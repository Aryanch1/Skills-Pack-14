---
name: Whatsapp Appointment Reminder Cadence Planner
description: "Sets a WhatsApp appointment reminder cadence that cuts no shows without nagging: confirm, remind, and easy reschedule. Trigger with /whatsapp-appointment-reminder-cadence-planner, or in plain words such as use Whatsapp Appointment Reminder Cadence Planner for this. Help trigger: /whatsapp-appointment-reminder-cadence-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Whatsapp Appointment Reminder Cadence Planner

Author: Aryanmouli Cherupalli

Theme: Small Business WhatsApp and Plan First Automation

Sets a WhatsApp appointment reminder cadence that cuts no shows without nagging: confirm, remind, and easy reschedule.

## How to trigger this skill

**Command style**

- `/whatsapp-appointment-reminder-cadence-planner`
- `/whatsapp-appointment-reminder-cadence-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Whatsapp Appointment Reminder Cadence Planner for this"
- "Sets a WhatsApp appointment reminder cadence that cuts no shows without nagging: confirm, remind, and easy reschedule."
- "Run /whatsapp-appointment-reminder-cadence-planner on my details"

**Help style** - hear what this skill does without running it:

- `/whatsapp-appointment-reminder-cadence-planner help`
- "What does /whatsapp-appointment-reminder-cadence-planner do?"
- "What does this skill do?"
- "Explain the Whatsapp Appointment Reminder Cadence Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. appointment type and lead time
2. current no show rate
3. reschedule policy

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Confirm at booking with date, time, and place in one message.
2. Remind once the day before and once two hours before, maximum.
3. Every reminder carries a one tap reschedule option.
4. Stop reminders the moment the customer confirms or reschedules.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
WHATSAPP APPOINTMENT REMINDER CADENCE PLANNER RESULT
Booking confirmation: <...>
Reminder timing: <...>
Reschedule path: <...>
Stop conditions: <...>
```

## Honesty rules

- More reminders past two reads as pressure and gets the business blocked.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Dental clinic with 18 percent no shows and appointments booked a week ahead.

Output:

```
WHATSAPP APPOINTMENT REMINDER CADENCE PLANNER RESULT
Booking confirmation: Confirmation includes dentist name, date, time, and clinic address link.
Reminder timing: Reminders at 24 hours and 2 hours before, no more.
Reschedule path: Reply R opens reschedule options without calling the clinic.
Stop conditions: Confirmed patients get no further reminders.
```
