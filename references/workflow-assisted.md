# Assisted workflow for the parent

## Start the companion

Once required initialization is complete and Assisted is selected, start one
memory companion or reuse the one already active for this task. Follow this
startup sequence even for “let’s just discuss this” or “inspect without making
changes.” EvoMneme normally logs graph reads while leaving stored knowledge
unchanged. Honor any explicit ban on companions or EvoMneme access. If the user
forbids logging reads, use the companion only with an already authorized and
verified way to read without logging.

Use the host's verified model, reasoning effort and native subagent facility.
A new companion's entire launch message is a reference to the live skill and
its role guide. Substitute the host's trusted skill path in this example:

> Use EvoMneme at `<live-skill>/SKILL.md` and its `references/memory-companion.md` rules.

The companion reads that guide. As parent, use this page. Send `START`
immediately after launch or reuse, before any task-specific operation,
including the first file search. This order applies to short and read-only
requests too. Put the actual parent chat ID in the first signal. In Codex,
obtain it from native metadata or read `CODEX_THREAD_ID` in the parent shell
during initialization. Send `START 1 | parent <actual ID>` with that value.
If the host exposes no ID, use a verified native binding to this chat's
history. Include the starting event position when available, especially when
the history interface needs it. Keep task briefs, files to check and context
packets out of both messages.
Proceed with the task without waiting.

If the companion asks for a missing parent ID, send `PARENT <actual ID>` to
that same companion through the wake-capable channel used for step signals.
If the host exposes no ID, identify the verified native history binding or
report that neither is available. The reply supplies the missing metadata for
the original step. Continue working without waiting for acknowledgment.

## Work and receive findings

Signal the start and end of meaningful steps while doing the user's task.
For later steps, short signals such as `START 2` and `END 2` suffice, with
the applicable history boundary when needed. The companion gets the task and
changes of direction from that history. Send every `START` and `END` through
the native operation that delivers the signal and wakes the same companion if
it is idle (in Codex, `collaboration.followup_task`). An ordinary `END` closes
its step. Send signals without waiting for readiness, a finding, or confirmation,
and continue to the next step as soon as your own work is ready.

Do the task as usual. Until the companion sends a lead from EvoMneme, do not
search the graph for task context, even for an unfamiliar task. When a lead
arrives, judge from its summary whether it could affect your work or a decision.
You may use the summary alone or open the cited node or relationship and follow
its connections as many hops as you find useful. A lead that does not apply
needs no lookup. Each new line of graph exploration must trace back to a
relevant companion finding.

You own the work and all graph writes. Verify consequential claims against
their sources. The exact record checks needed to save a decision or reconcile
a changed locator are maintenance. Keep those checks scoped to that operation.
Decide which proposed records to save, defer or decline, and revisit deferred
items when their condition is met. Apply the shared
[development checkpoints](development.md). Handle findings when they arrive,
deduplicate by ID, and reopen an earlier decision when warranted.

## Finish or resume

Send `END n FINAL` for the last step, with the final history position when
available or needed, and reply as soon as the user's task is complete. Never
poll or wait for the companion, including at the final reply. Silence requires
no action. Leave the native delivery channel available for late findings where
the host permits. Handle those on arrival or on the next active turn if the
host queues them.

If the host reports an unsolicited normal exit before `FINAL`, resume only
while the task is active and uncanceled and the companion has no unresolved
blocker. Use the same wake-capable operation to resume that companion from its
last reviewed history position. Supply the parent handle and position if needed.
Skip stale or duplicate notices and resumes that are already pending. Carry on
with the task and apply the shared integration failure rules to actual failures.

If the user's task resumes after interruption, reuse the same companion when
possible. If it has stopped and needs replacement, use the same launch
instruction and include available recovery metadata (parent handle, last
known history position and received IDs) in the next step signal.
