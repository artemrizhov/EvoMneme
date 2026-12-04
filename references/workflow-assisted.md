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

Do the task as usual. Choose independently whether to use, check or ignore a
recollection or concrete possible connection from the companion. Use it at
once if helpful. Start each graph lookup for task context only from an actual
node ID sent by the companion. Check that node and follow related nodes as far
as useful for the task. A name, edge ID, search term or task-local finding ID
cannot serve as the starting node ID.

Commands in the parent history can guide the companion's graph search through
their literal terms and through the purpose suggested by their operation and
arguments. This applies to search commands and other development commands.
The companion uses stored IDs or established exact titles when opening nodes.
Other clues guide it to a subsystem, dependency or decision in the graph, or
to saved references for a known source path.
An edit event in the parent history can guide the companion to a scoped diff
and a small source excerpt to identify the enclosing symbol. A concrete lead
can also justify reading a related caller, implementation or test. Keep the
edit event's path and location available in history when the tool exposes them.
The companion uses code context to search the graph and report possible effects
of the change. The parent remains responsible for verifying consequential claims.

You own the work and all graph writes. Verify consequential claims against
their sources. The exact record checks needed to save a decision or reconcile
a changed locator are maintenance. Keep those checks scoped to that operation.
Decide which proposed records to save, defer or decline, and revisit deferred
items when their condition is met. Apply the shared
[development checkpoints](development.md). Handle findings when they arrive.
Skip only retransmissions of unchanged content under the same finding ID.
Treat the first reference, new evidence, confirmation, refinement or correction
under an existing ID as a new substantive fragment. Reopen an earlier decision
when warranted.

## Prepare to finish

Finish the last work step with an ordinary `END n`. When ready to reply and
current findings have been evaluated, send `PREPARE_FINISH <round>` to the
same companion through the wake-capable channel. Increase the round number
each time. Include the latest task history position when available or needed.
Keep the signal to operational metadata.

Wait for this companion only at finalization. Use bounded native waits or
status checks and handle incoming messages as they arrive. In Codex, use a
bounded `collaboration.wait_agent` and consider only this companion's messages
and status. Correlate any normal completion with the current request, companion
and run. Drain native reports through that completion before accepting it,
including deliveries that were already in flight before the request. Silence,
timeout, idle status and a completion from an earlier run leave the round open.

Any substantive fragment you have not evaluated yet, including a tentative
hypothesis, proposal or correction, invalidates the current round, even if it
is eventually declined. Evaluate it, resume any needed decisions or work, and
send a fresh round when ready again.
A new `START` or new user work also invalidates the current round. Disregard
your own status checks, control messages and their echoes as task input.

Reply to the user after a quiet normal completion of the current round and
after handling every received substantive report. Native completion status
closes the delivery check. The parent judges the report and owns the decision.
On explicit cancellation, stop as requested. If an actual failure prevents
the required completion or delivery check and cannot be resolved within the
authorized workflow, report the concrete limitation and any unfinished work.

## Resume during work

If the host reports an unsolicited normal exit outside the current finish
request, resume only while the task is active and uncanceled and the companion
has no unresolved blocker. Use the same wake-capable operation to resume it
from its last reviewed history position. Supply the parent handle and position
if needed. Skip stale or duplicate notices and resumes that are already pending.

If the user's task resumes after interruption, reuse the same companion when
possible. If it has stopped and needs replacement, use the same launch
instruction and include available recovery metadata (parent handle, last
known history position and received IDs) in the next step signal.
