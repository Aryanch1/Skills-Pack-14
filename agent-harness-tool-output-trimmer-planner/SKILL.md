---
name: Agent Harness Tool Output Trimmer Planner
description: "Trims bloated tool output fed to a coding agent so context stays for reasoning instead of raw logs and file dumps. Trigger with /agent-harness-tool-output-trimmer-planner, or in plain words such as use Agent Harness Tool Output Trimmer Planner for this. Help trigger: /agent-harness-tool-output-trimmer-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Agent Harness Tool Output Trimmer Planner

Author: Aryanmouli Cherupalli

Theme: Agent Skills, Harnesses and Fleet Operations

Trims bloated tool output fed to a coding agent so context stays for reasoning instead of raw logs and file dumps.

## How to trigger this skill

**Command style**

- `/agent-harness-tool-output-trimmer-planner`
- `/agent-harness-tool-output-trimmer-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Agent Harness Tool Output Trimmer Planner for this"
- "Trims bloated tool output fed to a coding agent so context stays for reasoning instead of raw logs and file dumps."
- "Run /agent-harness-tool-output-trimmer-planner on my details"

**Help style** - hear what this skill does without running it:

- `/agent-harness-tool-output-trimmer-planner help`
- "What does /agent-harness-tool-output-trimmer-planner do?"
- "What does this skill do?"
- "Explain the Agent Harness Tool Output Trimmer Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. tools the agent uses and typical output sizes
2. tasks where context ran out
3. details the agent truly needs from each tool

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Rank tool outputs by size and by how often the agent uses them.
2. Replace full dumps with search first, then read only matching sections.
3. Set per tool caps: lines, matches, and a summary line for the rest.
4. Keep an escape hatch so the agent can request the full output when trimming hides the answer.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
AGENT HARNESS TOOL OUTPUT TRIMMER PLANNER RESULT
Biggest context drains: <...>
Trim rules per tool: <...>
Caps and summaries: <...>
Escape hatch: <...>
```

## Honesty rules

- Trimming must never silently drop errors; failures always pass through in full.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Test runner prints 4000 lines, file reads dump whole files, search returns 200 matches.

Output:

```
AGENT HARNESS TOOL OUTPUT TRIMMER PLANNER RESULT
Biggest context drains: Test output and whole file reads drain most context; search is third.
Trim rules per tool: Tests: failing cases only plus count passed. Files: read named ranges. Search: top 20 matches with file names.
Caps and summaries: Caps: 200 lines per tool result, with one summary line stating what was omitted.
Escape hatch: Agent may re request full output for one named file or test when the summary is not enough.
```
