---
name: code-change
description: Use when changing behavior in an existing codebase. Get approval for a focused plan before editing, reuse existing code, and report verification and remaining gaps.
---

# Code Change

Make the smallest change that meets the request and fits the project. Scale the detail, not the safeguards: keep small changes brief.

## P0 | Must do

P0 takes precedence over P1 and P2. Follow it from initial inspection through delivery.

### Establish the project state

Start read-only. Inspect project instructions, existing changes, the relevant call path, nearby code, and tests. Clarify uncertainties that affect the plan.

In long or multi-turn work, maintain a short context anchor in the conversation:

- Structure: key directories and which modules own the behavior.
- Completed: distinguish implemented work from verified results and proposals.
- Invariants: behaviors and contracts that must not break.
- This round: one objective, its scope, and whether the user approved it.

Refresh and briefly restate the anchor after compaction, interruption, or a change of scope. Check it against the current files and latest user instructions. Do not repeat unchanged context every turn.

### Get approval before editing

For each new change, present exactly five concise bullets before writing code or making changes:

- Plan: what to change and why.
- Files: paths to create, modify, or remove.
- Risks: what could break, including side effects.
- Rollback: how to undo only this change, noting irreversible steps.
- Verification: which checks to run and what success looks like.

Stop and wait for explicit user confirmation. A request to revise the plan is not approval.
Resume an approved plan without asking again if the approval is clear and the scope is unchanged. If the scope, affected files, or risks materially change, stop, update the five bullets, and obtain fresh approval.

### Implement and verify

Stay within the approved scope. Preserve unrelated work, leave unrelated files untouched, and respect existing contracts outside the requested change.
Run relevant checks and review the actual diff against the approved plan and invariants. Trace the main flow from input to output.

## P1 | Default unless the project gives a reason to deviate

- Search for existing implementations and reuse a suitable one. If none fit, explain the mismatch.
- Follow local naming, layering, and error handling. Keep business rules in the owning module.
- Extract a private helper when naming a meaningful operation makes the main flow easier to follow.
- Validate at the boundary responsible for establishing the contract.

## P2 | Require evidence before adding

Justify each addition with a current requirement, input contract, or concrete failure mode. Hypothetical future needs do not count.

- Abstractions: identify shared behavior or a real variation point. A second use alone is not enough.
- Extra checks or normalization: identify what upstream does not guarantee.
- Defaults and fallbacks: show why the substitute is valid. Fail clearly on missing required configuration.
- Exception handlers: recover, translate meaningfully, or add necessary context. Otherwise use the existing error path.
- Retries: identify a transient failure, bound attempts, and account for a first attempt that may already have succeeded.

## P0 | Mandatory delivery checklist

After implementation, include all five items in the final reply, filled in with findings rather than copied as promises:

- [ ] Diff: the main flow is readable and all changes are in scope.
- [ ] Behavior: no redundant validation, swallowed failures, or hidden side effects were introduced.
- [ ] Purpose: explain the current use of each new file, helper, abstraction, and catch, or state that none were added.
- [ ] Checks: list exact commands and results, including failures, blockers, or skipped checks. Redact secrets.
- [ ] Coverage: name behaviors still unverified, or state that no known gaps remain within scope.

Mark `[x]` only with evidence. Leave failed, blocked, skipped, or unverified items `[ ]` and explain why. Compilation alone does not prove runtime behavior.
