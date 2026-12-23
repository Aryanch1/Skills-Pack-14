---
name: Agent Skill Version Upgrade Planner
description: "Plans upgrading an installed agent skill to a new version without breaking triggers, outputs, or saved user habits. Trigger with /agent-skill-version-upgrade-planner, or in plain words such as use Agent Skill Version Upgrade Planner for this. Help trigger: /agent-skill-version-upgrade-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Agent Skill Version Upgrade Planner

Author: Aryanmouli Cherupalli

Theme: Agent Skills, Harnesses and Fleet Operations

Plans upgrading an installed agent skill to a new version without breaking triggers, outputs, or saved user habits.

## How to trigger this skill

**Command style**

- `/agent-skill-version-upgrade-planner`
- `/agent-skill-version-upgrade-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Agent Skill Version Upgrade Planner for this"
- "Plans upgrading an installed agent skill to a new version without breaking triggers, outputs, or saved user habits."
- "Run /agent-skill-version-upgrade-planner on my details"

**Help style** - hear what this skill does without running it:

- `/agent-skill-version-upgrade-planner help`
- "What does /agent-skill-version-upgrade-planner do?"
- "What does this skill do?"
- "Explain the Agent Skill Version Upgrade Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. current skill version and what changed in the new one
2. commands and triggers users rely on
3. known failures of the current version

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Diff triggers, inputs, and output format between versions.
2. Mark breaking changes separately from quiet improvements.
3. Pick three real past tasks as regression checks for the new version.
4. Plan rollback: keep the old folder until the new one passes those checks.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
AGENT SKILL VERSION UPGRADE PLANNER RESULT
Breaking changes: <...>
Regression checks: <...>
Rollout order: <...>
Rollback trigger: <...>
```

## Honesty rules

- Never claim an upgrade is safe from a changelog alone; the regression checks decide.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Email drafting skill v3 renames its command and adds a required tone input; team uses it daily.

Output:

```
AGENT SKILL VERSION UPGRADE PLANNER RESULT
Breaking changes: Command rename and new required tone input break existing habits; longer output is non breaking.
Regression checks: Three past drafts: complaint reply, quote follow up, and meeting reschedule must keep tone and length.
Rollout order: Install beside v2 for one week, announce the new command, then retire v2.
Rollback trigger: Rollback if any regression draft invents a price or drops the sign off.
```
