# Assisted workflow for the parent

## Start the companion

Start one memory companion for this task using the host's verified model,
reasoning effort and native subagent facility. Its entire launch message is
a reference to the live skill and the companion's rules. Substitute the host's
trusted skill path in this example:

> Use EvoMneme at `<live-skill>/SKILL.md` and its `references/memory-companion.md` rules.

The companion reads that guide. As parent, use this page. Send no task brief,
instructions, files to check, or context packet. Where native launch metadata
does not identify the parent history, include its handle and starting event
position in the first ordinary step signal.

## Work and receive findings

Signal the start and end of meaningful steps while doing the user's task.
Short signals such as `START 1` and `END 1`, with the applicable history
boundary when needed, suffice. The companion gets the task and changes of
direction from that history. Continue working while it searches memory.

Use returned graph arguments or relationship pairs to expand a finding when
useful. You own source inspection, implementation, tests, answering the user,
and all graph writes. Verify consequential claims against the actual source.
Decide which proposed records to save, defer or decline, and revisit deferred
items when their condition is met. Apply the shared
[development checkpoints](development.md). Acknowledge the finding IDs you
received, including late arrivals. Reopen an earlier decision when warranted.

## Finish or resume

After the last step, signal the final event to review. Keep the task open,
match the companion's reported boundary and finding IDs to the deliveries
you actually received, and handle outstanding proposals and evidence gaps.
If new substantive work follows, signal it and repeat the final check. Close
the exchange after complete delivery and any necessary reconciliation, before
the final reply on clients that cannot resume a finished parent task.

After interruption, resume the same companion if possible. Resume from the
last fully reviewed boundary for which all resulting findings and proposals
were acknowledged. Replay later events and deduplicate by ID. If replacement
is needed and the old companion has stopped, use the same launch instruction
and supply only recovery metadata (parent handle, acknowledged boundary and
IDs) in the resume signal. If the verified facility fails, report the last
confirmed position and affected work under the shared integration failure rules.
