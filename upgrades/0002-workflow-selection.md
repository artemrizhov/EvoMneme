# Transition 0002 · Verify and persist the host workflow

Upgrade accepted contract **1** to **2** using schema **3**. For an unversioned
host, complete and accept [transition 0001](0001-integration-tracking.md) first.
Keep the canonical database, existing graph, receipt binding and acceptance
history. This transition requires a project instruction update when no verified
workflow is recorded. Schema and graph migrations are unnecessary for this step.

1. Confirm the authorized project, worktree, canonical binding, active loader
   and configured transport. Inspect the effective native project instructions
   for a workflow preference that applies to the current context. Reuse an
   applicable preference when the recorded verification still matches that
   context.
2. When the preference is absent, unverified or inapplicable, follow
   [workflow selection](../references/integration.md#select-or-verify-the-workflow)
   and the [capability checks](../references/workflow-check.md). Test the actual
   facilities available in the current environment. Select assisted only after
   verifying its required capabilities. When those capabilities are unavailable,
   denied or unverified, record the reason and verify direct mode using the
   configured graph path and host source.
3. Persist the verified `assisted` or `direct` preference and its conditions in
   the effective project instruction file, such as project `AGENTS.md` in an
   `AGENTS.md` host. Preserve host rules and its whole-live-skill loader, account
   for instruction precedence, and update the same loader block on retries.
   Confirm the preference is applied in a fresh representative session as
   directed by the capability checks. Record the instruction path, tested
   context, worktree, tool revision, results and any limitations in the private
   connection receipt. Do not copy raw histories or source excerpts into it.
4. Once the required workflow checks and instruction update are complete, run
   `accept-integration --from-version 1 --to-version 2 --verification ...` with
   the concrete evidence. A successful graph command or numeric receipt field
   alone cannot verify the preference in project instructions.

On interruption, inspect the receipt, effective instructions and available
verification evidence. Reuse completed checks that still apply and resume at
the first incomplete step. If a required step is blocked, follow the
[upgrade recovery procedure](README.md#agent-procedure) and preserve the prior
accepted version. If contract 2 is already accepted but a preference is absent
or no longer applies, run workflow selection for the current context and update
its instructions and evidence while retaining the existing acceptance history.
