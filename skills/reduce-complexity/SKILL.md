---
name: reduce-complexity
description: Simplify a whole codebase, pull request, or branch down to the complexity its requirements demand. Use when asked to rethink the design, remove unnecessary mechanisms, and implement and verify fixes through repeated passes. Skip for read-only reviews or routine stylistic cleanup.
---

# Reduce complexity

Build the simplest coherent, reliable implementation of the actual requirements. At every level, ask **what complexity is inherent to the problem, and what did this design introduce?** Treat the current design as a hypothesis. If you implemented those requirements from scratch today, would you arrive at this design?

**Implement the improvements you can justify.** Reserve human judgment for decisions the available evidence cannot settle.

## Set the scope

Use the user's request and context. If the target is ambiguous, ask which scope they intend before editing. Check the working tree and preserve unrelated work.

- **Codebase** (`$reduce-complexity codebase`) — Map every subsystem and its boundaries. Track coverage as you descend through modules, files, abstractions, and functions, including tests and build tooling. For generated code, work at the source.
- **PR** (`$reduce-complexity pr 123` or a PR URL) — Read the PR's goals and resolve its actual base and head. Verify you are working on the intended revision. A PR may target another feature branch.
- **Branch** (`$reduce-complexity branch` or `$reduce-complexity branch against release`) — Use the requested branch or the current branch. Resolve its intended base from the request, associated PR, or repository default branch.

For a PR or branch, start with `git diff <base>...<head>` or the equivalent merge-base diff. Inspect the complete change, including deletions, renames, and tests. Distinguish it from pending local edits. Include those when part of the requested work. If the base or head is uncertain, resolve it before editing. An empty diff never expands the scope to the whole repository.

Follow changed behavior through callers, dependencies, and shared contracts. Edit beyond the diff only where necessary to simplify or correct that change end to end. Leave unrelated legacy issues alone, even in touched files. Keep the intended feature intact.

## Work from requirements to code and back

1. **Establish intent.** Trace representative success and failure paths. Use domain rules, documentation, tests, callers, and history to distinguish required behavior from accidents. Identify external contracts, security boundaries, data integrity constraints, and relevant verification commands. Establish a baseline where practical.
2. **Work top-down.** For each responsibility, ask why it exists, who owns it, and whether a simpler model could eliminate it. Look for defects, inconsistent behavior, wasted work, obsolete paths, and complexity justified only by hypothetical future needs.
3. **Implement a coherent change.** Fix the root cause. Prefer deleting a mechanism, then simplifying it in place, before adding another layer. Preserve intentional behavior, external contracts, security, and data integrity. Where evidence shows a bug, capture the failing case and correct it.
4. **Validate and work bottom-up.** After each meaningful change, run the relevant tests, type checks, lint, and builds. Update tests without weakening regression coverage. Revisit callers, neighboring code, and architectural boundaries. What is now redundant? Did a caller inherit new state, branching, or error handling? Rework changes that only move complexity elsewhere.
5. **Repeat across the full scope.** Revisit earlier decisions in light of later changes. Continue until a complete top-down and bottom-up pass finds no further justified, actionable improvement. A smaller diff or a green test run alone cannot establish that.

## Judge the design

- **Clarity.** Use meaningful names, explicit contracts, predictable data flow, and standard language or framework features. Remove speculative configuration, unused extension points, and compatibility paths once their obligations have expired. Judge the effort to understand, change, and debug the result. Line count is a poor proxy.
- **State.** Give each fact one owner. Derive values when possible, make transitions explicit, and choose representations that rule out invalid combinations. For example, if a status already determines whether work is pending, remove the synchronized boolean and its update paths.
- **Boundaries.** Keep related responsibilities together and independent ones separate. Expose dependencies and side effects. Check whether a local shortcut makes the rest of the system harder to reason about.
- **Platform APIs.** Look for competing implementations of the same capability. When a minimal API can enforce an invariant once, design it around a stable domain concept. Give it consistent naming and semantics and make correct use straightforward. Migrate the affected callers and remove redundant enforcement where safe. Similar-looking code alone does not justify a shared abstraction.

## Finish

Review the resulting diff against the original scope and requirements, including any new files. Run the broader checks warranted by the final design. Report meaningful changes, validation results, and any decisions that genuinely need human input. If blocked, identify unexamined areas or unverified behavior and avoid claiming convergence.
