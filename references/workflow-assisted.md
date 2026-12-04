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
direction from that history. Send these signals without waiting for readiness,
a finding, or confirmation. The companion stays silent on empty searches.
Continue to the next step as soon as your own work is ready.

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

Mark the last step in its end signal and reply as soon as the user's task is
complete. Never poll or wait for the companion, including at the final reply.
Silence requires no action. Leave the native delivery channel available for
late findings where the host permits. Handle those on arrival or on the next
active turn if the host queues them.

If the user's task resumes after interruption, reuse the same companion when
possible. If it has stopped and needs replacement, use the same launch
instruction and include available recovery metadata (parent handle, last
known history position and received IDs) in the next step signal. Handle any
actual failure under the shared integration failure rules.
