---
name: relentless-review
description: Use when asked for a relentless review, or to review a codebase, branch, or pull request hard and simplify it. Edits and verifies code. Skip for read-only reviews, bug hunts, and stylistic cleanup.
---

# Relentless review

Review the code, simplify it, and review the result again, until a full review finds nothing left worth changing.

Hunt for restructurings that make concepts disappear: a state, a mode, a layer, a special case, a copy of a fact. Ask of each mechanism whether the requirements need it or the current design introduced it. Keep what users, callers, operators, and stored data can observe exactly as it is.

## 1. Set the scope

- **Codebase** (`$relentless-review codebase`): every subsystem, including tests and build tooling. Track which ones you have covered.
- **Branch** (`$relentless-review branch`, or `branch against release`): the merge-base diff against the requested base, the associated PR's base, or the default branch.
- **PR** (`$relentless-review pr 123` or a URL): the PR's real base and head. Check that you are on that revision.

If the target or base is unclear, ask before editing. For a branch or PR, read the whole diff, including deletions and tests, then follow the changed behavior through its callers and dependencies. Edit outside the diff only where the simplification needs it. An empty diff does not widen the scope. Preserve unrelated work in the tree.

## 2. Write the behavior contract

Before the first edit, write down what must stay the same. Take it from the request, design documents, specs, callers, and the code itself. Cover each of these:

- **Results:** outputs, stored data, messages, and logs.
- **Partial failure:** what survives when one step fails, or one item of several.
- **Unusual input:** what the code accepts, skips, or refuses, and what happens to the rest.
- **Concurrency and interruption:** what is locked, for how long, and what a resumed or repeated run does.
- **Decisions:** anything a person chose on purpose, and why.

Run the relevant checks once to get a baseline.

## 3. Run a pass

1. **Read the whole scope as it is now**, top-down from requirements to code, then bottom-up from functions to boundaries. List the candidates, using the lenses below.
2. **Rank them** by how many concepts each one removes. Take the largest first: it often removes the smaller ones too.
3. **Say what the old code absorbed.** Before you remove or replace a mechanism, list the cases it handled without saying so. A sort also makes the output stable; a cache also keeps serving while its source is down; a retry also hides a slow start.
4. **Sort each candidate** with the contract:
   - Same behavior, simpler code: apply it.
   - Different behavior, however small or sensible: add it to the proposals in the report, and leave the code alone.
   - A bug: write a test that fails, then fix it.
   - Not worth it: record why.
5. **Verify each change.** Exercise the contract's cases that it touches, above all the ones from step 3, through the real code path. A mock of the part you replaced proves nothing. Then run the relevant tests, types, and lint. Remove a test only when the code it covers is gone.
6. **Log the pass** with one row:

| Pass | Reviewed by | Found | Applied | Proposed | Rejected, and why |
| --- | --- | --- | --- | --- | --- |

## 4. Repeat with fresh eyes

Start the next pass from the code, not from your memory of it. When you can start a subagent, have a new one do the reading and listing for every pass after the first. Give it the scope, the contract, and the lenses. Leave out what earlier passes changed or rejected, so that it judges the result alone. Check its candidates yourself, then compare them with the log.

**Finish on a pass that reads the final code and applies nothing.** Any applied change calls for another pass. After five passes, stop and report that the review has not converged.

## Lenses

- **State:** does each fact have one owner? Look for values that can be derived, flags that repeat a status, and combinations that should be impossible.
- **Existence:** what would break if this were gone? Look for wrappers that only pass through, options nobody sets, steps whose result is used once, and support for needs nobody has.
- **Ownership:** does the logic live where its concept lives? Look for one feature's rules inside general-purpose code, details that leak across a boundary, and checks repeated by every caller.
- **Flow:** can special cases become the normal case? Look for conditions bolted onto unrelated code, updates that can stop halfway, and independent work done in sequence.
- **Reuse:** does the codebase, framework, or language already do this? Look for hand-written versions of existing helpers.
- **Contracts:** do types say what is true? Look for casts, needless optional values, loose objects, and fallbacks that hide an unclear rule.
- **Size:** can a reader hold it in mind? Look for files and functions that grew past one responsibility. Around 1,000 lines, a file needs a reason to stay whole.

Moving complexity elsewhere is not a simplification. Line count is a hint, not the goal. Similar-looking code alone does not justify an abstraction.

## Report

1. **Proposals:** each simplification that would change behavior, with what changes, for whom, and what it would remove. Ask for a decision. Write "none" if there are none.
2. **Bugs** found and fixed, with their tests.
3. **Simplifications** applied, largest first.
4. **The pass log**, and whether the review converged.
5. **Verification:** the checks that ran and their results, and what was not verified.
