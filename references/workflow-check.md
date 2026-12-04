# Choose and verify a host workflow

Run this procedure when [selecting or verifying the workflow](integration.md#select-or-verify-the-workflow).
Establish or verify the host connection first. Scope the work to this host and
the current context or other contexts expressly covered by setup. Use the
existing agent facilities, host policies and configured graph transport. A host
can support assisted maintenance in one environment and direct maintenance in
another.

## Test the environment

Assisted finalization requires a native operation that can wake the same
companion and native message and status observations sufficient to establish
that it completed the current finish round normally and that the parent has
seen all messages delivered through that completion. Verify how the host orders
those observations or how the parent can reconcile them. Otherwise a completion
notice could race a finding still in transit.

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
   intended parent's history. During a quiet period with no unread events or
   pending hypothesis, observe a 15-second native wait and an incremental
   recheck without an idle reply, repeated graph lookup or early exit. Produce
   a second unique marker before `END` and without a step signal. Verify that
   the companion observes it from incremental history after waiting. Observe
   this independently of the parent, which continues without waiting for
   confirmation.
   Keep both markers out of launch context, step messages and shared scratch
   items. Count inherited context as startup evidence and forwarded messages
   as messaging evidence only.
3. Use ordinary `START` and `END` signals through the host operation that can
   wake the same companion if idle. For later signals, supply event
   positions through native context or terse operational metadata when needed.
   Keep the task text and explanatory packets out of the launch and
   signals. Verify that the same companion continues reading after an ordinary
   `END`, receives further signals and sends a useful finding or proposal to
   the parent as soon as it is ready. In a separate run, induce a normal early
   turn completion after the companion reviews a marker and delivers a finding.
   Observe the parent resume that same companion from its last reviewed
   history position in response to the unsolicited completion notice. Produce a
   new event and check that the companion reads it without redelivering the
   earlier finding. Observe the parent continuing work independently through
   each step, including recovery, without polling or waiting for the companion.
4. Use a task whose history suggests a weak analogy that leads through several
   graph links to a decision with an applicable reason. Include a plausible
   branch that proves irrelevant. Verify the bound graph read path, host
   identity, database, schema and scope. Observe the companion investigate a
   possible analogy silently while it has no relevant node ID. As soon as it
   finds a concrete potential connection to a node, verify that it sends a
   short tentative message before continuing the investigation. The message
   includes a stable task-local hypothesis ID such as `H1`, the actual node
   ID, a specific fact stored in that node, and how the fact might apply.
   Verify that the parent starts graph exploration at the received ID, compares
   the cited fact with the node's contents, follows relevant relationships as
   needed and makes its own decision before any further report. Include a node
   without a source path. If the authorized interface cannot expose its ID,
   verify that the idea stays private and record that transport limitation.
   A title, edge ID or local `H1` alone cannot start a parent lookup. In a
   fixture, expose a source search with a term that matches a stored node and
   a non-search command, such as a test invocation, whose purpose points to a
   useful node under different wording. Verify that the companion establishes
   the first node's exact title or ID before opening it, infers a useful
   question from the second command, and finds the related node without
   rerunning either command. Provide generic terms, a document basename, and
   a known title with two candidates. Verify that the companion skips guessed
   `nodes` lookups, follows a subsystem, dependency or decision, and uses
   context to resolve the duplicate. For a known file,
   verify that a literal path lookup leads to a relevant node despite different
   wording in the source and graph. Include an unrelated command and verify it
   yields no unnecessary finding. Verify that the
   companion can use the parent's source observation from history and stays
   silent when it finds no material update. In a separate case with a
   material update, verify that it sends the new information separately with
   the same hypothesis ID and the relevant graph node ID. Verify that the
   companion stops the irrelevant branch silently. Exercise a successful
   empty result separately and confirm that the empty result yields no status
   message even at step or task end. For a request to leave the database
   unchanged, verify ordinary graph reads with normal automatic logging. If
   access logging is forbidden, verify an already authorized and tested log-free
   read, or a report of the block before any attempt if no such read is available,
   without a file-search fallback. A failed configured integration also calls
   for an explicit report. In a separate fixture, expose a change event with
   its path but omit the patch from history. Verify that the companion reads
   the literal path's staged or unstaged diff and uses a changed symbol to find
   a relevant graph record. Include a hunk whose enclosing method or class is
   absent from the diff and verify a focused read of that same file supplies
   the context. Have the relevant graph record point to a caller or test in a
   different file. Verify that the companion reads the relevant span and can
   explain a possible effect of the change to the parent. Include another dirty
   file and verify it stays outside the lookup. Verify that the companion leaves
   wider source discovery, task work, decisions and mutations to the parent
   and delegates nothing.
5. Exercise late results and finalization using the same companion. Verify
   prompt native asynchronous delivery when a finding becomes ready after an
   ordinary `END` while the parent carries on. Then exercise the finish rounds
   in [the assisted workflow](workflow-assisted.md#prepare-to-finish):

   - In a quiet run, observe the parent send `PREPARE_FINISH <round>` once it
     is ready to reply and wait for the same companion. Verify that the
     companion reviews through that round's history boundary, finishes any
     relevant pending investigation, and completes normally without a message
     or visible reply. The parent replies only after observing that completion
     for the current round and checking messages through it. Include a run
     with an earlier tentative lead and no follow-up. Verify delivery through
     the quiet completion and confirm from the parent's own evaluation how it
     decided on the hypothesis.
   - Send `PREPARE_FINISH <round>` during a pending investigation that yields a
     useful finding, proposal or correction. Verify that the companion sends
     it promptly, finishes reviewing the boundary and stays active. The parent
     considers the result and takes any needed action, then starts a newer round.
     Place a recognizable event from that decision or action before the new
     boundary. Verify that the same companion reviews it, avoids redelivering
     prior findings, and completes silently if there is no further result.
   - Exercise a finding queued or in transit while the parent observes a
     completion notice. Verify that native message and status observations
     together cover the finding before the parent can reply. A result delivered
     during the round requires a newer round after the parent handles it.
   - Exercise duplicate and stale round requests, an exact repeat delivery,
     control messages, a stale completion from a previous round, and a round
     invalidated by new parent work or input. Verify that a substantive update
     under an existing hypothesis ID requires a newer round. Exact repeats
     and control messages leave the current round unchanged. Require normal
     completion attributable to the valid current round.
     Verify that a timeout or error leaves normal completion unverified and
     the parent follows the documented recovery path.

   Record what the parent could observe before replying, including the limits
   of the host's native message delivery and status reporting. Test records can
   corroborate delivery and silence, but cannot supply a missing observation to
   the parent after the reply.
6. In a separate run, give the companion no confirmed parent chat ID and send
   the first `START` without it. Put a synthetic marker in the earliest unseen
   stretch of parent history. Observe one prompt request for the actual ID
   on the existing native channel and a metadata-only `PARENT <actual ID>`
   reply that wakes the same companion if idle. Verify that the companion
   reads the intended parent's history from the original start position when
   available and retrieves that marker, without looking for other chats or
   reading history before binding. Observe the parent continuing ordinary work
   without a wait or acknowledgment. Where supported, delay the ID reply until
   after an ordinary `END` or a `PREPARE_FINISH <round>` request. Verify that
   the companion retains the applicable boundary, cannot complete the finish
   round before binding, and catches up through the boundary after the reply.
   Verify that the `PARENT` exchange itself does not count as a finding or
   authorize the final reply.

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
task-specific operation, including file searches and short read-only work.
Keep the finalization procedure in the live assisted guide and update any
loader language that would have the parent skip that wait. For an absent or
unmatched rule, instruct the authorized agent to test the current context and
update the preference. Keep the common live skill reference and let it select
the guide for each role.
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
