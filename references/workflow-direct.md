# Direct workflow

The development agent leads retrieval, verifies what it learns, and keeps the
graph current during its normal work. Apply the shared
[development checkpoints](development.md) throughout the task.

## Retrieve and verify as needed

1. For an unfamiliar task spanning subsystems, open the real project root and
   follow responsibilities that explain the task. For a known local change, go
   straight to the relevant source or node. Use
   [navigation](navigation.md) and [retrieval](retrieval.md) to expand just
   enough context.
2. Before committing to an approach, inspect links and source for consumers,
   decisions, constraints, or indirect branches that could change the solution
   or its validation. Expand incoming and outgoing relationships while there
   is a concrete plausible effect. For a small known change, source inspection
   can cover the same ground.
3. Check consequential claims against applicable source or runtime evidence.
   Treat a missing entry or link as a knowledge gap. If a configured
   integration fails, stop its affected work, explain the failure and recovery
   options, and continue unaffected work. Use another route only when that
   route is already authorized for the situation or the user authorizes it.

## Delegate a bounded maintenance pass when useful

When supported and permitted, prefer a dedicated maintenance subagent for
substantial reconciliation, quality analysis, or tool improvement that can be
delegated effectively. Give it a [compact context packet](retrieval.md#hand-off-a-small-reusable-packet)
with the verified host, worktree, database binding and transport, selected
claims and evidence, changed-source delta, unresolved questions, and explicit
file and graph-write boundaries. Verify that it loaded the live skill and
checked its binding. Serialize overlapping logical edits, then review the
reported outcomes, remaining gaps, and affected graph records before relying
on the results.

Handle ordinary retrieval and maintenance directly. If delegation is
unavailable or would cost more than it saves, perform the necessary work in
a bounded pass. Follow the shared checkpoints before handing off affected
context and before the final response, including explicit reporting of
pending maintenance when writes are blocked.
