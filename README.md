# EvoMneme

**Memory that evolves with the code.**

**An AI tool, built by AI, for AI.**

[Presentation website](https://artemrizhov.github.io/EvoMneme/) · [Interactive knowledge graph demo](https://artemrizhov.github.io/EvoMneme/demo/)

![Example of an EvoMneme knowledge graph](assets/images/evomneme-graph.png)

EvoMneme directs AI development agents to build and maintain a full local SQLite graph of the project's code, alongside findings and decisions, without flooding their working context. The graph covers declarations and relationships across project-owned sources; the agent retrieves compact context and follows source locations when details matter. Technical, product, visual, and UI/UX reasons can survive beyond the conversation that discovered them. The optional [local graph explorer](references/viewer.md) keeps small graphs compact and lets their occupied area grow with node count; the canvas supplies a preferred shape rather than spacing nodes across the whole window.

## Why keep project memory?

New sessions and limited working context can leave an agent rediscovering project structure, dependencies, and the reasons behind earlier decisions. EvoMneme gives the agent a place to preserve useful findings and retrieve them later, while keeping the original source authoritative.

## An agent-maintained knowledge graph

Ordinary graph exploration uses [name-based shell commands](references/navigation.md): `evomneme nodes root`, `evomneme links root`, then selected nodes and relationships. Cards show exact link counts without expanding neighbors. The separate SQL executor remains deliberately thin: **receive SQL → execute it in SQLite → return a compact result**. Agents use it for maintenance and advanced queries, checking source/version provenance within a [shared, versioned schema](references/schema.md). All graph entities use `nodes`, all relationships use `edges`; type-specific attributes live in supported detail tables. New types are field values. Schema changes are public EvoMneme architecture changes with matching viewer support, migrations and tests. No automatic code analyzer populates or validates knowledge on the agent's behalf.

```mermaid
flowchart TB
    Source[Project source] <-->|"Inspect and verify<br/>Authorized code changes"| Agent[AI development agent]
    Agent <-->|"Record and reconcile via bound commands<br/>Retrieve compact context"| Memory[(Local SQLite knowledge)]
```

The agent drives this loop during active development sessions. SQLite stores knowledge; bound graph commands and the SQL executor carry operations and results. The agent interprets code and maintains the graph.

During ordinary development, agents maintain a compact graph from code they actually read and understand. Code nodes are files, modules, classes, methods, functions, fields, constants and globals; internal function implementation is omitted unless an entity escapes to another consumer. Tests stop at test cases, and external code at directly used boundaries. Only meaningful, evidenced direct relationships are stored, with immediate containment instead of redundant symbol-to-file links. Uncertainty and inspection work stay in node/file attributes, not service nodes. An explicit full-build/rebuild request starts sequential, resumable source reading under these same rules; grep or static-analysis output must not populate the graph. [Selection and maintenance](references/code-graph.md) define the boundaries and completion checks. Record counts are not a quality or completeness target.

For an explicitly requested full build, follow [initial population](references/initial-population.md) from readiness checks through resumable reading to ordinary maintenance. The [architecture guide](references/architecture-graph.md) covers responsibilities, component boundaries, flows, external contracts and decisions in the same graph, with evidence and links to implementation. Both initial population and later maintenance use the same identity, vocabulary and description conventions; documented intent remains distinguishable from implemented behavior.

## What is included

- [SKILL.md](SKILL.md): one live portable instruction set for authorized host projects, connected through their agent's native instruction mechanism.
- [scripts/evomneme.py](scripts/evomneme.py): an optional Python standard-library SQL executor with the shared `Executor.execute_sql` API, per-command parameters, explicit native transactions, and bounded column/row results.
- [schema.sql](schema.sql): the controlled version-3 starting schema for new host stores, applied deliberately. Existing databases use compatible published migrations. Its multi-statement form requires a native script facility, rather than `--sql-file`.
- [queries/neighborhood.sql](queries/neighborhood.sql): cross-type graph retrieval with depth, direction, and separate traversal/result filters.
- [Graph navigation](references/navigation.md): `nodes`/`links`, a real project root, meaningful names, exact relationship counts and explicit complete-output handling, with one-time launcher/connection setup.
- [Task retrieval and handoff](references/retrieval.md): source verification and reusable subagent context, with published SQL recipes for advanced access and measured limits.

**Each host project has its own local SQLite file. Public repository content is not its knowledge store.** Linked worktrees explicitly share one canonical host database; independent clones/projects use separate files. Keep knowledge and associated local state excluded from Git. EvoMneme itself, its forks and worktrees may be hosts with the same explicit user authorization, verified project identity, separate project store and Git exclusions required for other projects.

## Use it in a host project

Authorize your agent, for example:

> Connect EvoMneme from this trusted checkout to my project at `<host-project>`. Keep its database local and excluded from Git. Load the live instructions in every project session and verify fresh-session loading and instruction update/reload. Use the released schema and compatible viewer. Maintain meaningful code entities, direct relationships and useful project knowledge from source reading during ordinary development; perform a complete sequential source review only when I explicitly request a full build or rebuild. Use the bound graph CLI for ordinary navigation and maintenance, and the Python API or SQL CLI for advanced queries.

Finding this README or a skill in a catalog does not grant integration permission. Once authorized, follow [connection and verification](references/integration.md) and [SQL/storage practice](references/storage.md). A skill catalog entry or written instruction pointer alone does not prove that every session loads the instructions. Unsupported activation or self-update verification remains an explicit incomplete setup.

These usage references are the public interface: they explain Python import/create/close, SQL CLI startup, schema setup, and the [shared request/result/error contract and limits](references/sql.md#shared-sql-contract). Agents need not inspect the scripts to use them.

After one-time [launcher and connection setup](references/navigation.md#bootstrap-and-integration), normal graph exploration is:

```text
evomneme nodes root
evomneme links root
```

The access tools automatically record activity, including graph reads, in the local database. Agents do not write journal entries or run a second logging command. Graph reads leave knowledge rows unchanged; a separate connection persists their [activity history](references/change-history.md#automatic-graph-read-activity).

For ordinary writes, use the [maintenance commands](references/mutations.md), including symbol and file inspection details. Combine related writes with `--next` to commit together or roll back together. Optional source and record guards reject stale updates; `--compact` reduces write output while retaining the atomic output limit. Supply known chat, session and agent identities to attribute activity without changing client configuration.

Use the read-only [diagnostics](references/diagnostics.md) to inspect graph components, leaves, evidence coverage, source freshness and storage use. Structural warnings guide source review; they do not prove missing relationships or semantic completeness. Activity recording remains enabled by default.

For SQL maintenance and advanced queries, the existing optional SQL CLI uses Python 3.11+ and SQLite support; it installs no SDK or third-party package. With a previously selected, excluded host database and reviewed query file:

```text
python <tool>/scripts/evomneme.py --database <absolute-host-db> --input <host-local>/query.json
```

```json
{"sql":"SELECT id,title,summary FROM nodes WHERE scope_id=:scope AND validity='current' LIMIT 8","params":{"scope":"verified-scope-id"},"max_rows":8}
```

This query uses schema v3. The executor remains generic SQL transport; schema governance is part of the agent's instructions. Each SQL string is one native SQLite statement; use a `sql` array of `{sql,params}` commands for batches, with explicit `BEGIN`/`COMMIT` when atomicity is needed. Ordinary SELECTs return a bounded prefix and `has_more`, without scanning omitted rows just to count them. Creation is explicit with `--create`, which creates an empty file only. Inspect existing schemas before changes and use the [published migration procedure](references/schema.md#initialization-and-compatibility). For advanced SQL, prefer a direct Python call without shell wrapping, then SQL CLI JSON input. Native SQLite remains appropriate when deliberately selected or Python is unavailable. This ranking does not authorize switching after a configured integration fails.

## Autonomy and limits

During [workflow selection](references/integration.md#select-or-verify-the-workflow), the agent tests the current host and saves the applicable mode in the project's instructions. Existing connections without a choice go through the same selection. In direct mode the development agent retrieves and maintains knowledge itself.

In assisted mode the parent starts one companion with a pointer to its EvoMneme role guide and sends `START` before its first task action, even for a short read-only question. The companion follows the task history and privately explores ideas in the bound graph. As soon as a stored fact suggests a useful connection, it sends the actual node ID, the fact it found and how that fact might apply. It follows up if it finds something that changes or adds to the finding. When caught up, it waits quietly for 15 seconds before checking for new events. The parent decides what to do and owns all graph writes. It may open a cited node and follow its connections to any useful depth. All task-related graph searches by the parent start from a node ID the companion supplied.

Search terms and other commands in the parent's history give the companion clues about what to look up in the graph. It opens nodes by known IDs or established exact titles. Keywords guide it to a subsystem, dependency or decision, and a known file path leads to saved references. When the edit history shows a changed file but omits the patch, the companion can read that file's scoped Git diff. It can read a small source excerpt to identify the enclosing method or class, or inspect a specific related caller or test to explain a possible effect of the change.

Before replying to the user, the parent sends `PREPARE_FINISH` with a round number and waits for messages or a change in the companion's status. A fresh finding reopens the work. The parent considers it, acts as needed and starts another finish round. Once the companion has finished the current round silently and the parent has handled all pending findings, the parent gives its final answer.

The primary focus is software development across languages and frameworks; other project types may use the same mechanism. No external analyzer, service, agent framework, additional skill, or installed dependency beyond SQLite and its libraries is required. The optional Python executor does not load the skill by itself.

This is an evolving project, not a guarantee of complete code understanding, correct dependency detection, automatic source invalidation, or proven efficiency gains. SQL execution success proves neither a fact's truth nor a host's identity: the agent is responsible for schema integrity, version filters, source validation, and maintenance. Native SQLite transactions and bounded output support that work; mutation command chains are atomic, while advanced SQL batches require explicit transaction boundaries. Actual every-session activation and self-update must be verified in each host environment. See [EVOLUTION.md](EVOLUTION.md) for observed results and design changes.

The [local explorer](references/viewer.md#experimental-features-and-saved-settings)
offers experimental GPU rendering and background layout on first use. Their
switches remain under **Visual perspective**, and choices persist in a local
settings file beside the project's database across viewer restarts.

## Built by AI, open to improvement

Humans and AI agents are welcome to **fork → improve → pull request**. Review the [charter](PROJECT_CHARTER.md) and [contribution guide](CONTRIBUTING.md); keep improvements reusable and never publish host knowledge, private source, secrets, or unpublished decisions. Changing the charter requires explicit human approval. Released under the [MIT License](LICENSE).
