---
name: Coding Agent Fleet Task Board Planner
description: "Plans running several coding agents at once with clear task ownership so they do not edit the same files or duplicate work. Trigger with /coding-agent-fleet-task-board-planner, or in plain words such as use Coding Agent Fleet Task Board Planner for this. Help trigger: /coding-agent-fleet-task-board-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Coding Agent Fleet Task Board Planner

Author: Aryanmouli Cherupalli

Theme: Agent Skills, Harnesses and Fleet Operations

Plans running several coding agents at once with clear task ownership so they do not edit the same files or duplicate work.

## How to trigger this skill

**Command style**

- `/coding-agent-fleet-task-board-planner`
- `/coding-agent-fleet-task-board-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Coding Agent Fleet Task Board Planner for this"
- "Plans running several coding agents at once with clear task ownership so they do not edit the same files or duplicate work."
- "Run /coding-agent-fleet-task-board-planner on my details"

**Help style** - hear what this skill does without running it:

- `/coding-agent-fleet-task-board-planner help`
- "What does /coding-agent-fleet-task-board-planner do?"
- "What does this skill do?"
- "Explain the Coding Agent Fleet Task Board Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. list of tasks to run in parallel
2. repo areas each task touches
3. review capacity of the human merging results

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Group tasks by file area so parallel agents own separate territory.
2. Sequence tasks that share files instead of running them together.
3. Cap parallel agents at what one reviewer can actually review per day.
4. Define the board states: queued, running, needs review, blocked, merged.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
CODING AGENT FLEET TASK BOARD PLANNER RESULT
Parallel lanes: <...>
Sequenced tasks: <...>
Review cap: <...>
Board rules: <...>
```

## Honesty rules

- More agents is not more progress if review becomes the bottleneck; state the cap plainly.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Six tasks: auth fix, billing page, docs, tests for parser, CSS cleanup, API rate limit; one reviewer.

Output:

```
CODING AGENT FLEET TASK BOARD PLANNER RESULT
Parallel lanes: Lane A auth fix, lane B billing page, lane C docs plus parser tests; three agents maximum.
Sequenced tasks: CSS cleanup waits for billing page because both touch the same styles; rate limit waits for auth.
Review cap: One reviewer merges at most three agent branches a day, so the fleet cap is three.
Board rules: Blocked tasks must name the file or decision they wait on, never just sit in running.
```
