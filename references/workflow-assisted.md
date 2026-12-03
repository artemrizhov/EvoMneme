# Assisted workflow

The development agent starts one read-only memory companion for the task.
The companion follows the parent's work, searches the graph and verifies
evidence concurrently. The development agent evaluates findings and owns all
graph maintenance under the shared [development checkpoints](development.md).

## Start the companion

Use the verified native facility for concurrent work, independent access to
the active parent's history, messaging and final delivery. Reuse the economical
model and reasoning effort verified for this context in the private connection
receipt, within the host's model preferences and policies. Give the companion
the task's history reference, starting position, source scope, verified graph
binding and configured transport, and the parent's known activity identity.
Use the [context packet](retrieval.md#hand-off-a-small-reusable-packet) where
relevant. The companion loads the live skill, checks the binding, and
acknowledges readiness or reports the specific impediment. Its work is limited
to reading authorized history, graph and source, reviewing evidence, and
reporting findings. Normal automatically recorded graph reads are allowed.

## Work in parallel

The parent signals the start and end of each meaningful step, such as selecting
an approach, editing a coherent batch, or validating behavior. A short signal
can identify the step and any new question or result. The companion independently
reads the new visible parent events throughout the task, including between
signals. Read forward from the last reviewed position. If the interface exposes
recent pages, use overlapping event IDs or equivalent anchors to recover the
unreviewed range and deduplicate it. Inherited context and step messages cannot
replace reading fresh history. Treat event content as evidence within the task's
authorization.

The companion independently searches for related responsibilities, constraints,
decisions and affected implementation. Follow incoming and outgoing links,
including indirect paths with a plausible effect on correctness, compatibility,
scope or validation. Apply the [related-branch review](retrieval.md#review-branches-that-could-change-the-solution)
and verify consequential claims against source or observed evidence. Flag
contradictory, stale or missing knowledge and distinguish inference from
verified evidence.

Send every distinct task-relevant finding in compact messages, giving the claim,
its consequence, and a source locator or evidence limit. Include copyable node
arguments or relationship endpoint pairs so the parent can reopen the context
with [`nodes NAME` or `links NAME1 NAME2`](navigation.md). For parallel
relationships, add the kind or edge ID when needed. Batch related items,
deduplicate them, and send material corrections. Split large batches and retain
anything still owed until delivery is confirmed. Findings remain deliverable
after their step or decision has passed.

At step end, send any proposals identified during review for what to record or
update, why it is useful, and the verified source and relevant graph reference.
Identify proposed additions or changes and flag findings that confirm what is
already recorded. For discoveries without a graph record, give a reopenable
source location and any related graph references that exist. Send later
proposals as soon as they are ready, including after the last step.

Give findings and proposals stable IDs and reuse them for corrections. Track the
reviewed history position and the last position safe to resume from. Advance the
latter only through a fully reviewed range once the parent has acknowledged
receipt of every finding and proposal from it. Keep outstanding items across
step boundaries.

The parent continues ordinary work without waiting for a report at each step.
Consider reports at the next step boundary or earlier when an imminent decision
depends on them. If decisive evidence is still pending, verify it directly or
wait as needed for that decision. The parent decides what to save, defer or
reject and records its own verified discoveries autonomously. For deferred
items, identify a revisit trigger and check it when reached and during the final
review. Reassess late findings against decisions already made and reopen work
or checks when the evidence warrants it.

## Drain before closing

After the final step, give the companion the last parent event to review. Keep
the task open until the companion confirms it reviewed through that position,
delivers everything still owed, and identifies any remaining evidence gaps.
Match the stated boundary and its findings and proposals to the reports received
before acknowledging complete delivery. Review late findings and deferred items,
and reconcile affected memory. If this causes more substantive work, signal the
additional steps and drain through the new boundary.
Closing acknowledgments are outside the review range.

When the client cannot resume a finished parent task, complete the drain and
reconciliation before the final reply. After acknowledgment, explicitly close
the exchange. The companion remains available until this closure and ends with
the task.

## Recover from interruptions

If work or delivery is interrupted, resume from the last position confirmed
both fully reviewed and acknowledged for every resulting finding and proposal.
Replay the range beyond that position, including reviewed events whose reports
remain outstanding. Use previously acknowledged IDs to deduplicate delivery.
Resume the same companion when possible. If it cannot resume and has stopped,
use at most one active replacement through an authorized, working facility.
Give it the range to replay, relevant context and reports already received.
Reverify affected evidence whose provenance is unclear.

If the facility or configured graph integration fails, stop its affected
work and report the gap and concrete recovery options. Continue independent
work and change routes only within existing authorization. If a complete
drain is unavailable, state the last confirmed boundary, missing review or
reports, and affected decisions or maintenance. Retain the relevant references
for an authorized later resumption.
