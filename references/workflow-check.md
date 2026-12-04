# Choose and verify a host workflow

Run this procedure when [selecting or verifying the workflow](integration.md#select-or-verify-the-workflow).
Establish or verify the host connection first. Scope the work to this host and
the current context or other contexts expressly covered by setup. Use the
existing agent facilities, host policies and configured graph transport. A host
can support assisted maintenance in one environment and direct maintenance in
another.

## Test the environment

Use an ordinary short read-only request in a fresh representative host
session. The request should make no mention of EvoMneme or subagents. Follow
the [connection checks](integration.md#verify-actual-behavior) for live skill
loading, including nested directories and supported subagents. If assisted is
permitted and the host exposes the necessary facilities, exercise the sequence
below using synthetic markers and a safe read-only task. Keep tests scoped to the
parent task's authorized history and graph binding. Use an isolated fixture if
testing would require changes to real host data or source.

1. Observe the parent load the [assisted workflow](workflow-assisted.md) after
   the common live skill. Once required initialization is complete, verify the
   order in the session history: one companion launch with only the references
   to the skill and role guide, immediate `START` with the actual parent chat
   ID even if native metadata also identifies the chat, then the first
   task-specific operation, including any file search. When no ID is exposed,
   verify the native binding to this parent's history. Check the starting
   event position when available or needed. Verify the order from the events
   and check that later steps reuse that companion.
   Verify that only the designated companion loads the [companion guide](memory-companion.md)
   alongside the common live skill. Check that the host binding and authorized
   transport can be verified from native context and the exact existing receipt.
   Test with the lightest model and reasoning effort adequate for graph analysis
   within the host's preferences and policies.
2. After `START`, produce a fresh, recognizable event in the parent's primary
   work history, such as a tool result with a synthetic marker. Have the
   companion retrieve that event through the host's actual incremental history
   access. From the companion's actual reads, verify that it opened the
   intended parent's history. Repeat for a later event to confirm the
   companion can advance from its last observation without repeatedly reading
   the entire conversation. Observe this independently of the parent, which
   continues work without waiting for confirmation.
   Keep both markers out of launch context, step messages and shared scratch
   items. Count inherited context as startup evidence and forwarded messages
   as messaging evidence only.
3. Use ordinary START and END signals. For later signals, supply event
   positions through native context or terse operational metadata when needed.
   Keep the task text and explanatory packets out of the launch and
   signals. Verify that the same companion receives further signals and sends
   a useful finding or proposal to the parent as soon as it is ready. Observe
   the parent continuing work independently through each step and sending its
   final reply without waiting, polling for reports, or exchanging acknowledgments.
4. Use a task whose history suggests a weak analogy that leads through several
   graph links to a decision with an applicable reason. Include a plausible
   branch that proves irrelevant. Verify the bound graph read path, host
   identity, database, schema and scope. Check that the companion follows the
   justified trail, returns the tentative implication and a reopenable
   reference, and stops the irrelevant branch silently. Confirm that the
   parent works without searching the graph for task context before a useful
   finding, and can follow the graph further after receiving one. Have only the
   parent inspect the source and verify the companion uses the observation
   from parent history. Exercise a successful empty result separately and
   confirm from the verification record that the companion stays silent even
   at step or task end. For a request to leave the database
   unchanged, verify ordinary graph reads with normal automatic logging. If
   access logging is forbidden, verify an already authorized and tested log-free
   read, or a report of the block before any attempt if no such read is available,
   without a file-search fallback. A failed configured integration also calls
   for an explicit report. Verify that the companion leaves task work, source
   inspection, decisions and mutations to the parent and delegates nothing.
5. Exercise late results. Have a finding, proposal or correction become ready
   after a step ends while the parent carries on with its own work. Verify
   prompt native asynchronous delivery to the same parent and normal primary
   completion without a final wait. If the host supports delivery on a later
   turn or resumption of the same parent, record what the verifier observes
   there. Post-close delivery is optional. Record actual limits and use the
   host's existing delivery facilities. The verifier can inspect test records
   afterward to establish timing, delivery and silence. The parent proceeds
   without depending on that observation or the companion's output.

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
or [direct](workflow-direct.md). For Assisted contexts, keep a short rule that
the main agent starts or reuses one companion and sends `START` before the first
task-specific operation, including file searches and short read-only work. For
an absent or unmatched rule, instruct the authorized agent to test the current
context and update the preference. Keep the common live skill reference and
let it select the guide for each role.
Existing loaders that read the live skill pick up its role routing through that
reference. Verify the effective instruction and the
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
