---
name: Parallel Coding Agent Merge Planner
description: "Plans merging branches from parallel coding agents in a safe order with conflict and test gates between each merge. Trigger with /parallel-coding-agent-merge-planner, or in plain words such as use Parallel Coding Agent Merge Planner for this. Help trigger: /parallel-coding-agent-merge-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Parallel Coding Agent Merge Planner

Author: Aryanmouli Cherupalli

Theme: Agent Skills, Harnesses and Fleet Operations

Plans merging branches from parallel coding agents in a safe order with conflict and test gates between each merge.

## How to trigger this skill

**Command style**

- `/parallel-coding-agent-merge-planner`
- `/parallel-coding-agent-merge-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Parallel Coding Agent Merge Planner for this"
- "Plans merging branches from parallel coding agents in a safe order with conflict and test gates between each merge."
- "Run /parallel-coding-agent-merge-planner on my details"

**Help style** - hear what this skill does without running it:

- `/parallel-coding-agent-merge-planner help`
- "What does /parallel-coding-agent-merge-planner do?"
- "What does this skill do?"
- "Explain the Parallel Coding Agent Merge Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. branches ready to merge and files touched
2. test suite status per branch
3. release deadline

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Order merges smallest blast radius first, shared files last.
2. Run the full test suite after each merge, not only at the end.
3. Assign one owner for conflicts in shared files before merging starts.
4. Freeze new agent tasks on files being merged until the sequence finishes.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
PARALLEL CODING AGENT MERGE PLANNER RESULT
Merge order: <...>
Test gates: <...>
Conflict owners: <...>
Freeze rules: <...>
```

## Honesty rules

- A green branch alone does not prove the merged result is green; test after every merge.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Four branches: docs, parser tests, billing UI, auth refactor touching shared session files.

Output:

```
PARALLEL CODING AGENT MERGE PLANNER RESULT
Merge order: Docs first, parser tests second, billing UI third, auth refactor last.
Test gates: Full suite after each merge; billing merge also needs a manual checkout check.
Conflict owners: Session file conflicts owned by the auth branch author, decided before merging.
Freeze rules: No new agent tasks on session or billing files until all four merges land.
```
