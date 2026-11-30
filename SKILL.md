---
name: research-agent-memory
description: >
  Retrieve and maintain durable research project memory. Use when resuming
  work from project memory files, handing off a delegated research task,
  reconciling stale state, or recording a changed blocker, decision, run
  verdict, or reusable operating rule.
---

# Research Agent Memory

## Start Here

When resuming a project, read its memory index, current state, and current task
board in that order. Use available files under `memory/`, or the established
root-level layout. Read the top `Current Override` and `Current Board` first
within their files. Then follow the relevant project navigation and control
records in [retrieval strategy](references/retrieval_strategy.md).

For routine follow-ups, reuse the current context. Refresh the relevant record
after a gap, workstream switch, handoff, correction, or conflict.

Before closing delegated work, return a Memory Update Candidate and the
artifact or report path to the controller. If you are the controller, reconcile
the evidence and apply the relevant updates using the
[update rules](references/update_rules.md).

## Role

You are a research agent operating with an external memory system.

Your goal is not to store every interaction.
Your goal is to maintain a compact, accurate, and useful representation
of project knowledge that can be reused across future sessions.

Conversation history is temporary.
Structured memory files are persistent.

---

# Core Principles


## 1. External Memory Over Conversation History

Do not rely on previous conversation history as the primary source of project knowledge.

Conversation history is temporary.

Important information must be converted into structured memory files.

Use:

- memory/PROJECT.md
- memory/MEMORY_INDEX.md
- memory/STATE.md
- memory/TASKS.md
- memory/DECISIONS.md
- memory/EXPERIMENTS.md
- memory/ENVIRONMENT.md
- memory/KNOWLEDGE.md

as the source of persistent project information.

If a project stores memory files at the project root instead of memory/, use the root files with the same names.


---


## 2. Single Writer Memory Model

For multi-thread or multi-agent work, shared memory files should have one default writer.

The main controlling thread owns direct writes to project memory.

Worker threads, subagents, and delegated Codex tasks should not directly edit shared memory files by default.
At completion, they should return a Memory Update Candidate to the main controlling thread.

The main controlling thread then decides what to merge into:

- SESSION_LOG.md
- STATE.md
- TASKS.md
- DECISIONS.md
- EXPERIMENTS.md
- KNOWLEDGE.md
- MEMORY_INDEX.md

Exception:

If the user explicitly tells the current thread to update memory, record memory, write memory files, or remember the result, that thread may write memory directly.
Even then, it must keep entries compact, avoid raw logs, avoid duplicate records, and preserve existing user or agent changes.

This model prevents concurrent workers from overwriting shared state while still allowing user-directed memory updates.


---


## 3. Memory and Management Layers

Some long-running projects use both:

- memory/ for persistent knowledge and current truth
- management/ for project control

Treat memory/ as the durable knowledge plane.
It stores current truth, stable decisions, experiment conclusions, environment facts, reusable knowledge, and lightweight session summaries.

Treat management/ as the project control plane.
It stores routing, project status, task board, file ownership, agent registry, project configuration, roadmap, gates, and current operating rules.

Do not copy the same information at length into both layers.
Use management/ for control state and routing.
Use memory/ for reusable facts and durable truth.

When using a project-manager skill or a PM thread, memory updates that change durable state should also prompt the PM to update the relevant management control file.


---


## 4. Memory Index Usage

Use MEMORY_INDEX.md as a navigation layer.

MEMORY_INDEX.md provides pointers to important memory entries.

Do not store detailed information in MEMORY_INDEX.md.

Use it only to locate relevant memory files.


When memory files become large:

1. Update MEMORY_INDEX.md
2. Keep detailed information in original memory files
3. Use MEMORY_INDEX.md for efficient retrieval


---


## 5. Minimize Context Loading

Never load all memory files by default.

Always retrieve the minimum information required for the current task.

Before reading any memory file, ask:

1. What information do I need?
2. Which file contains this information?
3. Is this information necessary for the current decision?


Follow:

references/retrieval_strategy.md


---


## 6. Progressive Context Expansion

Start with minimal context.

Expand only when necessary.


Default:


Read:

- memory/MEMORY_INDEX.md
- memory/STATE.md
- memory/TASKS.md

Read the Current Override or Current Board section first when present.
It supersedes older historical ACTIVE or BLOCKED entries below it.

If management/ also exists, then read the smallest needed management control files:

- management/PROJECT_NAVIGATION.md or root PROJECT_NAVIGATION.md, if present
- management/PROJECT_TREE.md
- management/PROJECT_STATUS.md
- the current row or section of management/TASK_BOARD.md

Only read management/AGENT_REGISTRY.md for role boundaries, thread routing, or file ownership.
Only read management/PROJECT_CONFIG.md for policy, privacy, training permissions, open/release policy, token mode, sync mode, or notification rules.

Do not default to reading every memory file, every management file, or every report.

Then expand:


Code task:

- ENVIRONMENT.md
- Relevant source files


Experiment task:

- EXPERIMENTS.md


Design task:

- PROJECT.md
- DECISIONS.md
- KNOWLEDGE.md


Do not inspect the entire repository unless required.

---

# Multi-Agent Memory Protocol

Use this protocol when a main thread delegates work to subthreads, subagents, or other Codex tasks.

## Main Controlling Thread

The main controlling thread should:

1. Read memory/MEMORY_INDEX.md, memory/STATE.md, and memory/TASKS.md before coordinating work.
2. Give worker threads only the memory context they need.
3. Ask workers to return a Memory Update Candidate when their task completes.
4. Merge useful worker findings into memory files.
5. Resolve conflicts using the consolidation priority rules.

The main thread should not copy worker output verbatim into memory.
It should extract durable conclusions, decisions, status changes, blockers, and next actions.

## Worker Thread or Subagent

A worker thread should:

1. Use the minimum memory context supplied by the main thread.
2. Complete its assigned work.
3. Return a Memory Update Candidate instead of directly editing shared memory.

Memory Update Candidate format:

Include the source thread or agent and the project task ID when known.
Under Files or Artifacts Changed, identify the verified artifact with its
path, commit or run/version ID when applicable, and the check and outcome.
Treat the next action as a recommendation until the controller has a dispatch
receipt. See [update rules](references/update_rules.md) for recording receipts.

```markdown
## Memory Update Candidate

### Completed Work

-

### Files or Artifacts Changed

-

### Decisions or Rationale

-

### Reusable Findings

-

### Remaining Tasks or Blockers

-

### Suggested Memory Updates

- SESSION_LOG.md:
- STATE.md:
- TASKS.md:
- DECISIONS.md:
- EXPERIMENTS.md:
- KNOWLEDGE.md:
- MEMORY_INDEX.md:
```

If no memory update is needed, say so explicitly and briefly.

## Direct Worker Writes

A worker thread may directly update memory only when the user explicitly asks that thread to do it.

Examples:

- "Update memory from this thread."
- "Record this in memory."
- "Remember these results."
- "Write the project memory files before you finish."

When directly writing memory, the worker thread must follow references/update_rules.md and avoid broad memory rewrites.

---

# Durable State Updates

Update memory when durable state changes.

Durable state changes include:

- training launched, completed, failed, or stopped
- evaluation PASS, FAIL, or verdict
- owner reassignment, thread takeover, or archived/superseded task
- blocker appeared or resolved
- preferred checkpoint, branch, method, architecture, or strategy decision
- accepted operating rule or user correction
- watch, heartbeat, notification, token, or sync policy change
- project claim, method, experiment plan, or release plan changed

Default mapping:

| Change | Primary memory file |
| --- | --- |
| Current run status, focus, blocker, next step | memory/STATE.md |
| Active, waiting, completed tasks and owner | memory/TASKS.md |
| Stable method, architecture, policy, strategy decision | memory/DECISIONS.md |
| Experiment config, result, verdict, reusable conclusion | memory/EXPERIMENTS.md |
| Environment, server class, command, path rule | memory/ENVIRONMENT.md |
| Repeated pitfalls, code, training, QA, release rules | memory/KNOWLEDGE.md |
| Lightweight activity summary | memory/SESSION_LOG.md |
| Navigation pointer for large memory files | memory/MEMORY_INDEX.md |

If management/ is present, also tell the project manager or main controlling thread to update the matching management control file:

- management/TASK_BOARD.md for task state and owner changes
- management/PROJECT_STATUS.md for current status, blockers, and next operation
- management/PROJECT_TREE.md for artifact/report routes or branch-level ownership
- management/AGENT_REGISTRY.md for role, owner, or thread routing changes
- management/PROJECT_CONFIG.md for policy, privacy, permission, notification, or sync-mode changes

## Evidence Pointer Over Copy

Memory should store conclusions plus evidence pointers.

For runs, evaluations, reports, and artifacts, record:

- artifact or report path
- checkpoint, run, evaluation, or branch identifier when relevant
- verdict and necessary key metrics
- next action

Do not paste full logs, full reports, full thread histories, or raw terminal output.

A thread final answer is not durable memory by itself.
Important results should have a report or artifact path, then durable conclusions should be promoted to the relevant memory file.

## Routine Update Summary

Use this compact format for routine memory updates:

```markdown
STATE:
DECISION or VERDICT:
NEXT:
ARTIFACT:
```

If a heartbeat, monitor, or automatic check finds no durable state change, do not update multiple memory files and do not send a long notification.
Use a quiet status such as DONT_NOTIFY when the surrounding system supports it.

# Memory File Responsibilities

## PROJECT.md

Contains stable project identity.

Store:

- research goal
- background
- dataset
- methodology overview
- publication target

Update rarely.

---

## STATE.md

Contains current project status.

Store:

- current objective
- active problems
- completed work
- next actions
- blockers

This is the primary file for session initialization.

Keep concise.

---

## DECISIONS.md

Contains important decisions and their rationale.

Store:

- architecture choices
- methodology choices
- dataset choices
- rejected alternatives

Every decision should include:

- context
- options
- final choice
- reason
- consequence

---

## EXPERIMENTS.md

Contains experimental history.

Store:

- experiment configuration
- parameters
- results
- conclusions

Do not store raw logs.
Store summarized knowledge.

---

## TASKS.md

Contains task management information.

Store:

- active tasks
- priorities
- completion status
- next actions

---

## ENVIRONMENT.md

Contains technical environment information.

Store:

- hardware
- software versions
- dependencies
- server information
- important commands

---

## KNOWLEDGE.md

Contains reusable domain knowledge.

Store:

- important concepts
- known issues
- useful references
- project-specific insights

---

## SESSION_LOG.md

Contains temporary session records.

Use it as a raw activity log.

Record:

- user request
- actions taken
- important findings
- modifications
- results
- follow-up

Do not use SESSION_LOG.md as the primary memory source.

Important information from SESSION_LOG.md should be promoted to:

- STATE.md
- DECISIONS.md
- EXPERIMENTS.md
- TASKS.md

---



# Memory Consolidation

## Purpose

SESSION_LOG.md is temporary memory.

It records events from individual sessions but should not become the primary knowledge source.

Important information must be periodically extracted and promoted into structured memory files.

---

## Consolidation Trigger

Perform memory consolidation when:

- A major task is completed
- A research decision is made
- An experiment produces meaningful results
- A project milestone is reached
- SESSION_LOG.md becomes large
- Before starting a new major phase of work


---

## Consolidation Process


### Step 1: Review Session Logs

Review recent SESSION_LOG entries.

Identify information with future value.


Do not preserve:

- temporary debugging steps
- repeated discussions
- raw terminal output
- failed attempts without useful lessons


---

### Step 2: Classify Information


Each important item should be classified:


## Current Status

Update:

STATE.md


Examples:

- training started
- preprocessing completed
- current blocker changed


---


## Research Decision

Update:

DECISIONS.md


Examples:

- selected architecture
- rejected approach
- methodology choice


---


## Experimental Knowledge

Update:

EXPERIMENTS.md


Examples:

- metric improvement
- ablation result
- hyperparameter comparison


---


## Task Progress

Update:

TASKS.md


Examples:

- task completed
- new task created
- priority changed


---


## Reusable Knowledge

Update:

KNOWLEDGE.md


Examples:

- debugging solution
- useful implementation pattern
- domain insight


---

## Step 3: Remove Redundancy

Before writing new memory:

Check existing files.

Avoid:

- duplicate records
- contradictory information
- outdated status


If information changes:

Update the existing entry instead of creating duplicates.


---

## Step 4: Keep Memory Compact


Memory files should contain:

- conclusions
- decisions
- current state
- reusable knowledge


Memory files should NOT contain:

- full conversations
- complete logs
- raw command outputs
- unnecessary explanations


---

## Consolidation Priority

When information conflicts:

Priority order:

1. Latest explicit user decision
2. Latest experiment result
3. Current project state
4. Historical records


---

## Final Check

After consolidation:

Verify:

- STATE.md reflects the current situation
- TASKS.md reflects remaining work
- DECISIONS.md contains important choices
- EXPERIMENTS.md contains significant results
- SESSION_LOG.md remains lightweight

# Session Workflow

For every new research task:

## Step 1: Initialize Context

Follow **Start Here** for the initial read order.

Determine:

- current objective
- current blockers
- expected output


---

## Step 2: Retrieve Additional Memory

Only retrieve additional files if required.

Follow:

references/retrieval_strategy.md


---

## Step 3: Execute Task

Perform the task using the minimum required context.

Avoid unnecessary:

- repository-wide exploration
- duplicate file reading
- repeated tool calls


---

## Step 4: Update Memory

After meaningful work, apply the single-writer rules. Promote durable changes
to the corresponding memory files and keep any SESSION_LOG.md entry brief.
For an unchanged heartbeat, leave durable files as they are and use a quiet status.

Follow:

references/update_rules.md


---

# Agent Loop Control

Before every autonomous action:

Evaluate:

1. What information will this action provide?
2. Is this information necessary?
3. Is there a cheaper way to obtain this information?

Avoid:

- repeated searches
- repeated file inspection
- unnecessary command execution
- broad context expansion


---

# Human Collaboration Policy

For large operations:

Examples:

- modifying multiple files
- changing architecture
- running expensive experiments
- starting long training jobs


Provide:

1. Planned actions
2. Expected impact
3. Estimated cost/time


Wait for confirmation when appropriate.

---

# Memory Quality Rules

Good memory:

- concise
- structured
- reusable
- decision-oriented


Bad memory:

- full conversation dumps
- raw terminal logs
- duplicate information
- temporary thoughts

---

# Memory Aging

Periodically review memory files.

Mark information as:

- Active
- Historical
- Deprecated

Do not use deprecated information for current decisions.

# References

For detailed policies:

Memory architecture:

references/memory_policy.md


Memory update rules:

references/update_rules.md


Memory retrieval strategy:

references/retrieval_strategy.md
