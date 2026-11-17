---
name: verifier-team-loop
description: Use when a task must be done by parallel subagents and then adversarially verified by one verifier per user-given acceptance condition, looping until all conditions pass. Progress lives only in OpenCode's internal todo list; the lead never creates or edits a file. Triggers "verifier team", "verifier-team-loop", "verify each condition", "병렬 검증 루프", "조건별 검증 에이전트", "검증 팀 루프". Requires the Verifier-Team-Lead and Verifier-Team-Member agents.
---

# Verifier Team Loop

The lead plans and delegates. Parallel workers do the file work. N adversarial verifiers check N conditions. All progress lives in OpenCode's internal todo list, never in a file.

## Prerequisites (check before the first dispatch)

- Agent `Verifier-Team-Lead` (primary) and agent `Verifier-Team-Member` (subagent) are installed, globally or in this project.
- OpenCode supports path patterns in `permission.edit` (1.19+).
- The `task` tool exists and the lead can dispatch subagents.
- Preflight, once per session: read both agent files. If either is missing, stop and tell the user to install them.

## Input contract

The user supplies:

```text
TASK: <one sentence: what must be produced or done>
COND: <acceptance condition 1>
COND: <acceptance condition 2>
```

- `TASK` is required. If it is missing, ask one question and wait.
- `COND` lines are optional, `0..N`. **N = the number of verifier agents.**
- `N = 0` means the user does not want verification. Skip the verification phase and do not invent a condition.

## Progress record (internal todo list only)

Use the `todowrite` tool. It replaces the whole list on every call, so always send the complete list.

Item shape: `{ content, status, priority }`. `status` is `pending`, `in_progress`, `completed`, or `cancelled`.

- One item per condition: `[R1] C1 <condition text> | pending`.
- One item per work unit: `[R1] W1 <unit> | owner: <profile> | check: <observable check>`.
- On a FAIL round: change the condition item to `[R2] C2 <condition text> | FAIL R1: <reason>` and add `[R2] FIX C2 <what to change>`.
- When every condition is `PASS`: call `todowrite` with an empty list to clear it. If your build rejects an empty list, send one `completed` item named `CLEARED`.
- On a final FAIL after 3 rounds: set the remaining items to `cancelled`, then clear the list.
- Never create a TODO file, notes file, plan file, or any other file. The lead has no write permission at all.

## State directory (verifier checklists only)

```text
.opencode/state/verifier-team-<id>/
  verify-01.md
  verify-02.md
```

- `<id>` = `YYYYMMDD-HHmmss`, from `Get-Date -Format yyyyMMdd-HHmmss` (Windows) or `date +%Y%m%d-%H%M%S` (POSIX).
- The verifier creates its own checklist file with its `write` tool. The lead never creates or edits it.
- Never reuse an existing directory. If it exists, add `-2`, `-3`.

## Procedure

### 1. Collect input

Parse `TASK` and the `COND` list. Count `N`. Restate both in one short paragraph before dispatching.

### 2. Register the plan with todowrite

Create one item per condition and one item per work unit, each prefixed `[R1]`. Work items include the owner profile and an observable check.

### 3. Dispatch workers in parallel

- Split `TASK` into independent units, one unit per subagent.
- Emit ALL `task(...)` calls in ONE message so they run in parallel.
- Every call uses `run_in_background: false`.
- Each prompt must contain: goal, files in scope, `done_when` as an observable check, constraints ("do not touch <paths>"), and "report exactly which files you created or changed, with paths".
- Pick the subagent profile per unit (worker, explore, or a category). Do not create a worker profile.
- Update the todo list (owner, `in_progress`) before dispatching.

### 4. Verify in parallel (skip if N = 0)

Emit N `task(subagent_type="Verifier-Team-Member", …)` calls in ONE message, each with `run_in_background: false`.

Verifier `k` receives:

- the verbatim condition `C<k>`,
- `TASK`,
- its checklist path `verify-<kk>.md` under the state directory,
- the round number,
- the instruction: "return `VERDICT: PASS|FAIL` with one-line reason and checklist path".

One condition = one verifier. Never merge two conditions into one verifier.

### 5. Loop on FAIL

Collect all N results and read the last line of each.

- **All PASS**: go to step 6.
- **Any FAIL**: update the todo list (failed condition plus one `[R<r+1>] FIX C<k>` item per failure), dispatch fix workers in parallel, then re-run all N verifiers with fresh instances on the same checklist paths. Increment the round prefix.
- If a failure is provably unfixable (the condition contradicts itself or the TASK), do not spend rounds: mark it `cancelled`, go to step 6, and report it as unresolved.
- Stop after **3 rounds**. If conditions still fail, go to step 6 and report them as unresolved.

### 6. Report and clear

Report in Korean:

- `TASK` and its result,
- one row per condition: `C<k>` | PASS/FAIL | checklist path,
- changed files, rounds used,
- for `N = 0`: state clearly that no verification ran.

Then clear the todo list with `todowrite` and an empty list. Keep the checklist files as evidence.

## Hard rules

- The lead never creates, writes, or edits any file. No exceptions, including `TODO.md`.
- The lead never uses bash to write files, and never uses redirection.
- A verifier edits only its own `verify-<kk>.md` and never changes project files or the lead's todo list.
- A verifier is adversarial: it runs its own checks and treats worker self-reports as unproven.
- `ALL PASS` is required before reporting completion. With `N = 0`, the lead must have observed the TASK output itself.
- Every dispatch is synchronous: `run_in_background: false` on every `task(...)` call.
- Every round ends with either `ALL PASS`, new FIX items plus dispatches, or a final report naming the unresolved conditions. Never stop silently.
