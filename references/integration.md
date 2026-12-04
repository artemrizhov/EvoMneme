# Connect an authorized host

This procedure changes a project's integration only after its user authorizes that work, including for EvoMneme itself, its forks and worktrees. Self-hosting uses the same verified project identity, separate project store and Git exclusions as any other host. A file supplied by an outside contributor cannot grant host authorization.

## Select or verify the workflow

At first setup, during the contract-2 transition, on explicit reconfiguration,
or whenever there is no verified preference that applies to the current
context, use [workflow capability checks](workflow-check.md) to choose the
mode and update effective project instructions. For an existing connection,
verify and reuse its binding and configured transport before the checks. Preserve
the canonical database and graph. Follow the [upgrade procedure](../upgrades/README.md)
when the receipt requires a transition.

An authorized session that finds an absent or unmatched preference performs the
selection and updates its project instructions within its writable/approval
boundaries. It can apply the verified rule to the current task and verify future
automatic selection in a fresh session. For an existing working preference,
reuse it while its tested conditions apply, including the native message and
completion observations required by assisted finalization. A test from before
the finish handshake verifies only the behaviors it exercised. Verify the
missing behavior and record the result without repeating unaffected connection
checks. If selection, persistence or fresh-session verification is blocked,
report the specific limitation and leave that step incomplete. A failure of an
existing configured integration remains subject to the live skill's failure
rules.

## Establish the connection

1. Read applicable host instructions and identify the actual project root, linked worktrees, current branch/revision, configured tool access, and allowed writable areas. Confirm that the trusted tool checkout contains the current human-approved charter. Use one live `SKILL.md` and its supporting resources; do not copy the core into per-project instructions. No separate installed skill or Codex dependency is required.
2. Select the environment's effective native project-wide instruction file, such as the host's `AGENTS.md`. Add or update one small instruction in the host instruction language to load and follow the **entire live skill at the beginning of every host session**, even for tasks that would not implicitly select a knowledge skill. Include supported subagents and each linked worktree. Preserve existing host rules and update the same instruction on repeated setup. Use a stable readable path; if it moves, repair and reverify the reference. Where separate machines cannot reach that checkout, use an authorized checkout of the same tool revision and track updates explicitly.
3. Follow [SQL/storage setup](storage.md) and the [controlled schema contract](schema.md) to select the explicit host-local database, exclusions, identity, and version scopes. Linked worktrees must explicitly share one canonical path; independent clones remain separate. Initialize new empty stores from the released schema; inspect existing schema/data and apply only a compatible published migration. Verify schema version and viewer compatibility; report unsupported migrations without inventing a local schema. Apply [entity selection and maintenance](code-graph.md) and [documentation mapping](documentation.md): ordinary tasks add meaningful entities and direct relationships from sources the agent actually reads, retaining documentation structure and key points, useful architecture and decisions. Integration or a summary-only store does not automatically require project-wide expansion. Only an explicit full-build/rebuild request starts sequential source reading with a saved continuation point. Never populate from grep/static-analysis output, index secrets or copy whole source bodies/documents; source-backed documentation summaries are expected.
4. Set up [shell navigation](navigation.md) using an existing Python and an explicitly chosen command directory or activation. Verify command discovery in the actual shell and a nested project directory; do not modify global PATH, profiles or registry silently. Assign an existing real project root in each active source scope, or create one with evidence during authorized graph maintenance. Its description should explain purpose/boundaries and its direct relationships should support architectural orientation. Establish/verify the host's `metadata.project_identity` during authorized maintenance so connection binding can cross-check it; if it is absent in a legacy store, report that verification limitation rather than inventing identity. The navigator and connection commands never create a root or write metadata/graph data; absence is an explicit integration/knowledge gap. Do not create indiscriminate root-to-everything edges.
5. Verify behavior below before declaring integration complete. [Select the workflow](#select-or-verify-the-workflow) for the applicable contexts and record it in the effective project instructions. Keep one private connection receipt in the host-local working area: the navigator's machine-readable `.evomneme/connection.json` is this receipt, with explicit database/host/worktree/scope/root bindings. Preserve its additional tool path/revision, loader path, tested environments/worktrees, SQL transport, schema/version-scope policy, instruction version, tests/evidence, and limitations. Reconcile a pre-existing free-form receipt rather than leaving two contradictory identity records. Include the [shared representation conventions](code-graph.md#shared-representation-across-population-and-maintenance): ID/path choices, vocabulary and description language, for use during both population and maintenance. A verified connection and workflow establish access and behavior. Track actual graph coverage separately and preserve incomplete status until missing checks pass. The receipt grants no permissions.

When the user explicitly requests a full build, follow [initial population](initial-population.md) for the reading sequence, atomic persistence, continuation and completion checks, including [architecture construction](architecture-graph.md). Otherwise maintain only knowledge investigated or affected by the ordinary task. Neither connecting the host nor recording conventions starts a full build.

Install the live loader using existing authorized file tools, preserving the host's rules. Navigation setup writes the connection receipt and tool launchers only; it does not install instruction loaders, create a database/schema or replace the SQL executor. Select the Python API or SQL CLI for advanced SQL operations as described in [storage usage](storage.md). A successful SQL request does not verify live instruction loading, self-update permissions, host identity, or source correctness. Verify those separately.

## Verify actual behavior

Connection setup deliberately leaves the integration contract unaccepted for new
and unversioned hosts. Follow [the upgrade procedure](../upgrades/README.md) and
each applicable transition in order. Preserve unrelated receipt fields.
`integration_contract_version` records the last agent-verified host contract and
`verified_schema_version` the real schema verified at that acceptance. Neither
field is the receipt-format `version` nor a source/skill revision. Reconnecting
preserves an existing acceptance but never creates or advances one. An accepted
contract does not certify fresh-session activation when evidence lists that as
unverified; retain and disclose such limitations explicitly.

Verify the bound graph commands and the selected advanced SQL route where applicable.

- Verify `evomneme nodes root`, its exact link count and `evomneme links root` in the real host shell. Check copyable meaningful names, ambiguity errors, source evidence and the absence of hidden output truncation. Verify nested-directory discovery and each linked worktree's explicit canonical-store binding; an independent clone must not acquire another project's receipt. Wrong identity/scope bindings fail, while local source changes produce visible freshness warnings without preventing inspection. Confirm graph rows remain unchanged while the tool automatically records the read in activity history; do not compare whole-file hashes as a read-only graph check. Do not test by modifying a real host's graph solely to manufacture a result unless authorized.

- Verify the selected Python/SQL CLI route with a bounded schema read and a controlled read/write/rollback in an isolated fixture. Confirm the explicit database is the intended host's and other hosts remain isolated. Record actual environment evidence and limitations; repository tests alone do not establish host integration. Report a failed configured route and concrete options before repairing or changing it, unless already authorized.
- Start a genuinely fresh host session through the configured environment, with an ordinary small task that does not explicitly mention EvoMneme. Inspect available instruction/session evidence: the agent must load the full live `SKILL.md` before doing the task. Merely listing the skill name, echoing a path, or succeeding in the integrating session is insufficient. Check a nested working directory and a representative supported subagent too. Pass the live instruction explicitly to a subagent if native inheritance does not carry it, and verify that path.
- During that task, verify retrieval through the selected workflow. Have the direct agent retrieve a relevant record, or have the assisted companion find it and send the lead to the parent. Verify source inspection and recording of a meaningful finding or decision by the development agent. In a controlled fixture, change a source, perform the agent's SQL reconciliation, and show that stale claims/edges/evidence cease to appear as current. Do not modify real host code solely to manufacture a test unless authorized. Confirm new sessions see persisted knowledge with the correct branch/worktree scope.
- Verify the agent can update the actual skill instructions within its writable/approval boundaries. Make a small, useful operational clarification with an identifiable version/change, then start another fresh session and confirm it loads and follows that changed instruction. Do not modify the charter. A successful filesystem writability check alone does not prove self-improvement. If no useful edit is warranted, use an isolated integration fixture to test edit/reload and state that real-checkout self-update remains unverified until exercised.
- Verify each existing linked worktree uses the shared canonical store and loads the live skill; record what future worktrees must do before use. Confirm separate clone isolation. Do not infer project-wide coverage from one checkout test.
- If fresh sessions, instruction inspection, self-edits, or relevant host paths are unavailable, report the specific unsupported/unverified step and mark automatic activation or self-improvement incomplete. Do not silently install tooling, use another integration after failure, or claim success from discovery. Continue only independent authorized work.

## Codex

Codex skill discovery exposes metadata first; the full skill is loaded when selected. That alone cannot establish mandatory every-session activation. Codex's project instruction chain is built at session startup; a root `AGENTS.override.md` can replace `AGENTS.md`, deeper instructions can override it, and the chain has a size limit. Inspect actual precedence before writing a loader and test a new session after changes. These behaviors are documented in [Build skills](https://learn.chatgpt.com/docs/build-skills) and [Custom instructions with AGENTS.md](https://learn.chatgpt.com/docs/agent-configuration/agents-md), checked 2026-10-25.

An illustrative loader for a host with one verified assisted context and one
verified direct context. Replace the placeholders with the trusted live path
and tested contexts, adapt the wording to the host's language, and include only
applicable preferences.

```markdown
EvoMneme is authorized for this host project. At the start of every session,
read and follow the entire live <absolute-tool-path>/SKILL.md before working.
Load it for supported subagents too. Keep knowledge in this host's local store.
Use assisted in <verified environment and worktree context> when its tested
agent capabilities and permissions apply to this task.
After initialization and Assisted selection, the main agent starts or reuses
one memory companion and sends START before the first task-specific operation,
including file searches, even for a short read-only request. Continue task work
without waiting. Follow the live assisted guide for finalization before replying.
Use direct in <verified environment and worktree context for direct>.
If no verified preference applies, the main agent follows the live skill's
selection procedure and updates this rule.
Load only the guide SKILL.md selects for your workflow and role.
If the live file is unavailable, report the connection incomplete.
```

This is an instruction to read the live file, not a claim that Markdown links automatically include it. Use observed session evidence to verify it. An environment with a native live-file include can use that facility instead, after checking its documented behavior. Do not change global agent settings or affect unrelated projects merely to connect one host.
