---
name: Post Live Replay Sales Followup Planner
description: "Plans the 48 hours after a live shopping session: replay chapters, unanswered questions, and honest remaining stock. Trigger with /post-live-replay-sales-followup-planner, or in plain words such as use Post Live Replay Sales Followup Planner for this. Help trigger: /post-live-replay-sales-followup-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Post Live Replay Sales Followup Planner

Author: Aryanmouli Cherupalli

Theme: Shoppable Video and UGC Commerce

Plans the 48 hours after a live shopping session: replay chapters, unanswered questions, and honest remaining stock.

## How to trigger this skill

**Command style**

- `/post-live-replay-sales-followup-planner`
- `/post-live-replay-sales-followup-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Post Live Replay Sales Followup Planner for this"
- "Plans the 48 hours after a live shopping session: replay chapters, unanswered questions, and honest remaining stock."
- "Run /post-live-replay-sales-followup-planner on my details"

**Help style** - hear what this skill does without running it:

- `/post-live-replay-sales-followup-planner help`
- "What does /post-live-replay-sales-followup-planner do?"
- "What does this skill do?"
- "Explain the Post Live Replay Sales Followup Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. live recording and products shown
2. unanswered questions from chat
3. real remaining stock and offer end

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Chapter the replay by product with timestamps.
2. Answer every unanswered buying question in a pinned comment or short clip.
3. State remaining stock once with the real count and offer end time.
4. Email or message only people who asked or bought, not the whole list.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
POST LIVE REPLAY SALES FOLLOWUP PLANNER RESULT
Replay chapters: <...>
Question follow up: <...>
Stock honesty: <...>
Message scope: <...>
```

## Honesty rules

- Never reset a countdown timer for the replay; the deadline that ended stays ended.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Live sold cookware bundles; 41 unanswered questions; 63 bundles left; offer ended at midnight.

Output:

```
POST LIVE REPLAY SALES FOLLOWUP PLANNER RESULT
Replay chapters: Replay chaptered into pan, lid, and bundle segments with timestamps.
Question follow up: Top five questions answered in a pinned comment, rest in one follow up clip.
Stock honesty: Post states 63 bundles remain at regular price; live discount ended at midnight.
Message scope: Follow up sent only to question askers and buyers, not all followers.
```
