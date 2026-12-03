# Choose and verify a host workflow

Run this procedure when [selecting or verifying the workflow](integration.md#select-or-verify-the-workflow).
Establish or verify the host connection first. Scope the work to this host and
the current context or other contexts expressly covered by setup. Use the
existing agent facilities, host policies and configured graph transport. A host
can support assisted maintenance in one environment and direct maintenance in
another.

## Test the environment

Use a small ordinary task in a fresh representative host session. Follow
the [connection checks](integration.md#verify-actual-behavior) for live skill
loading, including nested directories and supported subagents. If assisted is
permitted and the host exposes the necessary facilities, exercise the sequence
below using synthetic markers and a safe read-only task. Keep tests scoped to the
parent task's authorized history, source files, and graph binding. Use an isolated
fixture if testing would require changes to real host data or source.

1. Launch one memory companion that loads the live skill and can remain available
   for the task across multiple steps. Verify the parent can make independent
   progress while the companion works. Use the lightest available model and
   reasoning effort adequate for source and graph analysis, within the host's
   model preferences and policies. Verify the launch with the settings to be used.
2. After launch, produce a fresh, recognizable event in the parent's primary
   work history, such as a tool result with a synthetic marker. Have the
   companion retrieve that event through the host's actual incremental history
   access. Repeat for a later event to confirm the companion can advance from
   its last observation without repeatedly reading the entire conversation.
   Keep both markers out of launch context, step messages and shared scratch
   items. Count inherited context as startup evidence and forwarded messages
   as messaging evidence only.
3. Use the host's step signals in both directions. Have the parent signal a
   checkpoint and have the companion acknowledge it, then have the companion
   signal a finding while the parent is still working. Verify that the parent
   can receive and act on that finding at a useful checkpoint and signal the
   next step to the same companion without launching another agent. Exchange
   compact status and evidence.
4. Have the companion retrieve a bounded result through the real bound graph
   read path and check a meaningful claim against its source in the intended
   worktree. Verify host identity, database, schema, scope and locator from
   the actual reads. Limit the companion to read-only work. The parent reviews
   findings, makes decisions and performs any approved graph mutations.
   Tool-generated activity from graph reads follows the normal recording rules.
5. Exercise the end of the task with outstanding work. Have the parent signal
   the last event to be reviewed after its primary work ends. Have the companion
   deliver several distinct findings across the task, including one produced
   during this final review. Verify that the parent can match the reviewed
   boundary and complete list of findings and limitations to the reports it
   received, recover any delivery gaps, and acknowledge the complete handoff
   before closing the companion. The parent completes any needed reconciliation
   before its final response. If completion relies on a later parent turn,
   test the actual supported resumption path end to end, including retention,
   delivery, acknowledgment and the parent's ability to reconcile. Keep the
   task pending until verified delivery and reconciliation. Treat work after
   session end as available only when the host actually supports and verifies
   that behavior.

Use assisted for a context only when that complete path works within its
permissions. Tool discovery, documentation, a launch that inherits the initial
conversation, or an early delivered report alone establishes only the behavior
actually observed. If a necessary assisted capability is unavailable, denied
or unverified, record the concrete reason and verify that the parent can use
the bound graph and source in direct mode before selecting it. Use the existing
connection checks for the parent's retrieval and reconciliation. A failure of
an existing configured integration still stops the affected work. Report the
failure and concrete options and repair or change routes only within existing
authorization.

## Install and confirm the preference

Update one short EvoMneme loader block in the native project instruction file that
actually governs the tested sessions. For an `AGENTS.md` host, inspect root,
override and nested project instructions and use `AGENTS.md` wherever it is
effective. Account for instruction precedence and load limits before editing.
Keep existing instructions and their language. Update a prior EvoMneme block in
place so repeating setup produces the same rule. Resolve contradictory copies
within this project's authorized instructions. Verify that a repeated setup with
the same results leaves a single rule in the same place.

For each configured context state the observable environment, agent context
and worktree conditions and its tested mode, [assisted](workflow-assisted.md)
or [direct](workflow-direct.md). For an absent or unmatched rule, instruct the
authorized agent to test the current context and update the preference. Keep
the common live skill reference, and have each new session open only its selected
guide after reading the skill. Verify the effective instruction and the
resulting selection in a fresh session in each configured context, including a
representative supported subagent and a nested location affected by precedence.
Where scope or precedence prevents verification, disclose the gap.

Record the effective instruction path, tested environment and permissions,
worktree, tool revision, check results, evidence and limitations in the private
`.evomneme/connection.json`. Preserve existing binding and acceptance fields.
Keep the notes compact and omit raw histories, source excerpts and secrets.
Store the notes as optional receipt metadata and follow the separate upgrade
procedure for contract acceptance. Reuse a result while its tested mechanisms
and permissions apply. Recheck changed contexts when their verified preference
ceases to apply or during authorized reconfiguration.
