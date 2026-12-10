---
name: review-map
description: Use when the user is about to read a commit range, branch, or uncommitted working tree themselves and wants a tiered reading map of where to look and what implicit design precedents the code sets; stays read-only and does not perform a defect review.
disable-model-invocation: false
---

# Review Map

## Purpose

Orient a human owner who is about to read code they did not hand-write, directing attention to contracts, invariants, and precedent-setting patterns rather than mechanical plumbing. In an agent-authored codebase, early structural choices get copied across later work; catching an awkward seam or implicit convention before it spreads avoids cascading refactors later.

This skill runs only when the user asks to inspect or orient themselves on code -- never automatically at the end of a session, so projects where the owner cares only about methods or outputs never pay its cost. It is distinct from `lodestar:wrap-up` (an end-of-session reflection written from author memory across all project types) and from `lodestar:peer-review` (a cold agent-to-agent critique hunting for bugs or spec gaps on the owner's behalf). `review-map` maps where the human should look and what design conventions the code establishes -- both newly landed contracts and choices made without explicit direction -- then hands the wheel to the owner.

## Scope and gathering

- **Fix the scope first.** Work from the commit range, branch diff, or uncommitted working tree the user names. If the scope is missing or ambiguous, ask in one line rather than guessing `HEAD~1` or `git diff`.
- **Inspect every changed file's diff cold.** Use read-only git inspection (`git log`, `git show`, `git status`, `git diff`) to enumerate every added, modified, renamed, and deleted file. Check the actual diff (or rename/move status) of every tracked file and inspect every untracked file before classifying it -- never file a path into Tier 3 from its filename or commit message alone. For very large ranges where inspecting every diff inline would saturate context, you may inspect candidate Tier 3 files via exact git rename confirmation (for 100%-similarity pure renames) or a read-only subagent that checks every file's actual diff and promotes any non-mechanical change into Tier 1 or Tier 2. Read the full source of every file placed in Tier 1, and of every file in Tier 2 except large mostly-untouched files with a localized change, where reading the touched section and its surrounding context suffices. Never build the map solely from a wrap-up report or commit messages; author summaries miss unmentioned choices and quiet scope creep.
- **Load standing context.** Read every present project instruction file (`CLAUDE.md`, `AGENTS.md`, `GEMINI.md`), relevant project memory (including any project-specific review priorities), and the governing spec or `lodestar:wrap-up` report where one exists for the scope. Use these to tell settled spec or standing decisions apart from unspecified choices, spec extensions, and unrequested additions.
- **Verify novelty and pattern claims outside the diff.** Whenever a tier placement or precedent claim depends on the surrounding repository or spec -- such as calling a pattern "first-of-its-kind", "following an existing pattern", or "added without being requested" -- spot-check the relevant codebase files and any governing spec or request record first, and state the checked basis. Use `unverified` only when no source exists to check against (such as no governing spec, no record of what was requested, or unreachable external memory), never as a substitute for checking.

## Tiering the changes

Classify every changed file (or distinct section of a file when implementation and inline tests or mixed concerns sit together) into three tiers by **blast radius and irreversibility** (how widely a choice spreads and how costly it is to unwind later). That criterion always overrides the example kinds below: a deleted test, removed public export, new dependency, or instruction-file edit with real blast radius belongs in Tier 1 or Tier 2, never Tier 3.

- **Tier 1 -- Read closely (contracts, seams, and precedents).** Public APIs, exported types or interfaces, cross-module boundaries, ownership or concurrency rules, core domain algorithms, and any first-of-its-kind implementation whose idiom future code will copy. Order entries in the cleanest reading sequence. For each entry, give its path (and line range when inline tests or boilerplate share the file), approximate implementation size, and one clause on what contract or precedent it sets.
- **Tier 2 -- Skim (orchestration, state transitions, tests, temporary bridges).** Lifecycle glue, state machines, non-trivial wiring, temporary shims slated for replacement, docs or instruction files that change standing rules or contracts, and behavioral test suites (pointing the reader to test names and asserted invariants rather than test scaffolding). State what behavior or invariant to verify while skimming.
- **Tier 3 -- Safe to skip (verified mechanical wiring and routine edits).** Changes whose diff confirms low blast radius and low irreversibility, such as pure moves, mechanical re-exports, routine dependency or manifest updates, formatting, migrations following a verified existing pattern, or process records and docs that introduce no new contracts or rules. Group these compactly by kind while naming every grouped path (or a directory only when every changed file under it belongs in Tier 3).

Account for every changed path in scope. Put a unique-file count on each tier header so the three counts sum to the scope's total file count; when a single file is split across tiers (for example, implementation in Tier 1 and inline tests in Tier 2), count it once in its highest tier and note that convention in the header.

## Architectural precedents and subtle choices

Below the tiers, list the non-bug design conventions baked into the changes that future code will inherit if left as-is: API error shapes, builder vs. immutable patterns, error-handling conventions, ownership or access boundaries, execution or lifecycle timing, global side effects, or unrequested safeguards added on the author's initiative.

- Cap the list at **six** items (zero is valid for purely mechanical diffs), ranked by how costly each would be to unwind once copied across the codebase. When more than six real precedents exist, report the top six and close the list with one line stating how many lower-impact precedents were held back.
- Ground every item in exact file paths and symbol names from code you read, stating what the code chose, the concrete tradeoff or alternative it implicitly ruled out, and the checked basis for any novelty or unrequested-addition claim (or `unverified` only when no source exists to check against).
- Include **unspecified choices, spec extensions, and unrequested additions** (places where the spec left room or no spec governed the choice) alongside **newly landed spec-settled conventions** whose concrete code realization locks in a high-cost reusable pattern worth confirming on first landing, and tag each item explicitly (for example, `spec-settled`, `unspecified choice`, `spec extension`, or `unrequested addition`) so the owner can immediately separate agreed contracts from author initiative. Never let already-agreed `spec-settled` items crowd unapproved `unspecified choice`, `spec extension`, or `unrequested addition` items out of the six-item cap. Keep **actual correctness bugs and contradictions of the governing spec** out of this list; if reading the code turns up any, flag them plainly in a single short note below the precedents.

## Operating rules

- **Read-only; run nothing by default.** Edit no repository files, write no scratch files, and run no state-mutating git commands. Read files and run read-only git commands freely; run builds or tests only if the user explicitly asks.
- **Skip style and wording nits.** Focus strictly on structural contracts, ownership, lifecycle semantics, and reusable idioms.
- **Use single-line paragraphs** if writing a saved file, with no hard line wraps.

## Output shape, delivery, and closing

Deliver directly in the conversation; write a file only if the user asks for one. Present the map in this order:

1. **Header and scope** -- the inspected commit range, branch, or working tree, total unique file count, and a one-line recommended reading order with approximate Tier 1 implementation size (excluding tests).
2. **Tier 1 -- Read closely (`N` files)**
3. **Tier 2 -- Skim (`N` files)**
4. **Tier 3 -- Safe to skip (`N` files)**
5. **Architectural precedents and subtle choices worth confirming** -- followed only if needed by the short bug/spec-contradiction note defined above.

Stop after presenting the map and invite the user to pick a file, tier, or precedent to walk through. Do not dump code excerpts or launch into a line-by-line review unasked.

As the user gives rulings during the walkthrough:

- Only propose an entry for project memory (or the project's instruction file where project memory is absent or unreachable) when the user identifies a real convention defect or standing rule to enforce going forward, and write it only on the user's go-ahead; if nothing warrants one, propose nothing.
- If the walkthrough surfaces concrete code changes, stay read-only until the user gives explicit go-ahead to apply them; if nothing needs changing, close without proposing follow-up edits.
