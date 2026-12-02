---
name: peer-review
description: Use for a cold, constructive cross-agent or cross-model review of another session's plan, design spec, or completed phase -- or to triage a peer review received from another agent -- without editing files or turning review into style reconciliation.
disable-model-invocation: false
---

# Peer Review

## Purpose

Provide a cold, constructive second opinion on work produced by another agent or another model -- a phase plan, a design spec, or a completed phase of code and docs -- and provide a matching triage pass when the user brings a peer review back to the author.

This skill runs at coarse checkpoints: before coding a phase (plan or spec review) and after a cohesive phase lands (phase review). It is distinct from `lodestar:sdd`'s per-task verification reviewer and from `lodestar:wrap-up`. Reviewing at phase boundaries rather than after every individual task captures blind spots before they become expensive rewrites while keeping reconciliation overhead low for the user.

Stance: peer, not adversary. You and the author work for the same user. The job is to catch structural flaws, dependency traps, premature abstractions, or broken invariants that would cost real rework -- not to win an argument or rewrite another agent's prose into your own voice.

## Before reading deeply

- **Pick the mode** from what the user hands you (Mode 1, Mode 2, or Mode 3). If the mode is ambiguous, or if Mode 2 is missing its scope below, ask in one line before reading deeply.
- **Catch accidental self-review (Modes 1 and 2).** If this session authored the work being reviewed, say so up front and recommend a fresh session or another model (`lodestar:handoff` can draft the prompt) rather than presenting a self-review as cold. Proceed only if the user explicitly asks for an in-session check anyway.
- **Read every project instruction file present** (`CLAUDE.md`, `AGENTS.md`, `GEMINI.md`), because each harness auto-loads only its own file and cross-model reviews otherwise miss rules recorded in a sibling file. Read relevant project memory as well; if the author's project memory lives outside the repository and cannot be reached from this harness, note that gap in the opening verdict (or ask the user for the relevant entries).

## Modes

### 1. Plan or spec review (before code)

Read the target plan or spec alongside the project instruction files, relevant project memory, the governing spec behind a plan (where one exists), and only the surrounding code needed to judge it against actual constraints. Look for:

- **Ordering and dependency traps** -- tasks sequenced so an earlier step has to be rewritten after a later upgrade or interface change, or third-party version compatibility constraints left unchecked until late.
- **Premature abstractions and speculative placeholders** -- fields, config knobs, or shared frameworks with no current consumer whose shape is being guessed ahead of real use, or scope that builds substantially more than the current stage exercises.
- **Unexercised verification or measurement plans** -- benchmarks, comparisons, or tests that the planned setup cannot meaningfully distinguish (for example, timing a pipeline that only has one stage).
- **Missing completion criteria** -- early tasks that lack a concrete "done when" check unless the plan or user states that separate per-task specs define them, leaving progress unverified until the end of the milestone.

### 2. Phase review (after a cohesive phase lands)

Before inspecting code, fix the exact scope: the commit range, branch diff, or uncommitted working-tree paths that make up the phase, plus the governing plan or spec. If the user has not supplied them, ask in one line rather than guessing `git diff` or `HEAD~1`. Read the scoped changes alongside the project instruction files, relevant project memory, the governing plan or spec, and any `lodestar:sdd` ledger (default `Temp/lodestar/<plan or spec basename>/progress.md`, or the project's scratch folder) or `lodestar:wrap-up` report (default `docs/lodestar/wrap-up/`) where they exist (so deferred, parked, or already-ruled findings are not re-raised as surprises). Look for:

- **Correctness bugs and ownership or lifecycle flaws** -- unhandled edge cases, resource leaks, ordering hazards, or broken invariants.
- **Boundary leaks and design workarounds** -- types or dependencies leaking across module or package boundaries, or shortcuts (lint suppressions, defensive copies, ad-hoc shared mutable state) that hide a design problem instead of fixing it.
- **Spec and documentation drift** -- behavior that quietly diverged from the settled design, or living docs and indexes that no longer match the code.

### 3. Triage (responding to a peer review)

When the user brings another agent's peer review back for evaluation, assess every finding in the incoming review candidly -- neither defensively nor with blind compliance:

- Classify each finding explicitly as **Agree**, **Half-agree**, or **Pushback**, grounded in concrete evidence from the codebase, governing spec, roadmap, or project constraints.
- State plainly where a finding catches a genuine blind spot, where part of the scope should be trimmed while another part stays for a concrete current consumer, and where a critique rests on style preference or missing context.
- Close with a short numbered list of the concrete edits you recommend applying, and wait for the user's ruling before changing any file.

## Operating rules

### Shared across all modes

- **Read-only; no builds, tests, or probes by default.** Edit no repository files, write no scratch files, and commit nothing during review or triage. Read files and read-only git inspection (`git status`, `git diff`, `git log`) freely; run a build, test, or check command only when the user explicitly asks for one.
- **Respect settled decisions.** Check all present instruction files, relevant project memory, the governing spec, and (in Mode 2) any `sdd` ledger or `wrap-up` report before raising findings so you do not silently re-litigate settled choices. If new evidence contradicts a settled decision, name the conflict explicitly rather than treating the decision as an oversight.
- **Skip wording, prose, and style preferences** unless a phrasing would concretely mislead another coding agent into wrong behavior (such as softening a guardrail so a later session silently violates it). Whenever you raise a wording issue on that ground, state the concrete failure mode it invites.

### Review output limits (Modes 1 and 2 only)

- **At most five load-bearing findings, ranked by impact.** Zero is a valid count when the work is sound -- never invent issues to justify the review. If more than five real issues exist, report the top five and close with one line stating how many lower-impact findings were held back.
- **Keep optional notes separate and tiny.** At most two minor notes below the main list, explicitly marked skippable so the user can drop them with zero reconciliation cost.
- **Every load-bearing finding carries four parts:** (1) what concretely breaks, leaks, or causes rework, (2) its basis -- **confirmed** (traced end to end across the code, or checked via a user-requested command) or **inferred** from reading, (3) a concrete alternative, and (4) whether it blocks proceeding now or can wait.

## Output shape and delivery

- Lead with a one-sentence overall verdict that states the reviewed scope (commit range, branch, working-tree paths, or documents) and notes any unreachable external project memory, followed by the ranked load-bearing findings (Modes 1 and 2) or per-item triage verdicts covering every incoming item (Mode 3), then optional skippable notes if any.
- Write each finding so it stands on its own when pasted to the other agent: name concrete files, symbols, and behaviors rather than conversation shorthand or opaque task labels the other session may not share.
- Deliver directly in the conversation. Write a file only if the user asks for a saved record (default path `docs/lodestar/reviews/YYYY-MM-DD-topic-review.md`, overridden by any convention in the project's instruction file), using single-line paragraphs with no hard wraps.
- Stop after presenting the review or triage; wait for the user's ruling.
