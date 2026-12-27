---
name: code-change
description: Use when changing behavior in an existing codebase. Find and reuse existing capabilities, keep implementation aligned with local contracts, and avoid unjustified defensive code or abstractions.
---

# Code Change

Make the requested change easy to understand and maintain within the project's existing design. Scale the process to the change; a small, clear fix does not need ceremony.

## Before editing

- Read applicable repository instructions and inspect the relevant call path, neighboring code, and focused tests.
- Search the repository for existing implementations and conventions before adding a helper, validation, error handler, or abstraction.
- Reuse a suitable existing capability. If adding a new one, be able to explain why the candidates found do not fit and where the new code belongs.
- Clarify behavior and invariants when they affect the implementation. Do not invent requirements or expand the change to unrelated cleanup.

## While implementing

- Prefer the smallest implementation that fits the existing architecture. Follow local naming, layering, and error-handling conventions.
- Keep business behavior near its owning module. Extract a private helper when it makes a meaningful operation easier to understand.
- Treat a second similar use as a reason to reconsider extraction, not an automatic requirement. Abstract when behavior is truly shared or a real variation point exists; do not add layers for hypothetical future needs.
- Put validation at the boundary responsible for establishing the contract. Do not repeat checks already guaranteed upstream without a concrete reason.
- Use defaults only when they are valid domain behavior. Required configuration should fail clearly when absent.
- Catch an exception only when this layer can recover, translate it meaningfully, or add necessary context. Otherwise let the established error path handle it.
- Add null checks, trimming, fallbacks, retries, and other defensive behavior only when supported by an input contract or failure mode.

## Review before finishing

- Read the diff from the main flow. A reader should be able to follow where data comes from, what happens, and where it goes without unnecessary jumps.
- Reconsider each new file, layer, interface, factory, strategy, helper, fallback, null check, and catch. Keep it only when its current purpose is clear.
- Check for duplicated behavior, hidden side effects, repeated validation, swallowed failures, and changes outside the requested scope.
- Run the relevant checks that are requested and appropriate for the project and change. Report what was run and any important behavior that remains unverified.
