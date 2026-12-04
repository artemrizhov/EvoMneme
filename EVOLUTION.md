# Operational evolution

## 2026-12-04 — Require known selectors for opening graph nodes

Generic infrastructure keywords and a documentation basename were passed to
the exact node lookup. The companion now opens cards and follows their links
using known IDs or established exact titles. Keywords guide graph navigation,
and an exact file path leads to saved references. The workflow check covers
these choices before the first lookup.

## 2026-12-04 — Change graph entry after an exact lookup misses

The companion tried a sequence of generic words as exact node names and found
no usable cards. It now chooses an entry by known node, literal source path,
subsystem, dependency or decision. The workflow check covers a miss, an
ambiguous title and a file whose saved graph nodes use different wording.

## 2026-12-04 — Use parent commands as retrieval clues

The companion can use any task-relevant command in parent history as a lead.
It can match a useful search term directly or infer a question from the purpose,
arguments and scope of a search, test run or other command. The workflow check
covers exact matches, inferred questions and irrelevant commands.

## 2026-12-04 — Use changed-file context in companion retrieval

An edit event may expose the file path while omitting the patch and enclosing
symbol. The companion can read the identified file's scoped Git diff and the
small source span needed to identify its method or class. A concrete lead can
justify reading a related caller or test. The companion can use these reads to
find stored dependencies and report effects of the code change during the task.
The workflow check covers a missing patch, an enclosing symbol absent from the
hunk, a related caller or test, and an unrelated dirty file.

## 2026-12-04 — Let late findings inform the final answer

A finding sent after the user's final answer could sit unread until another
turn. Ordinary steps still run independently. The companion explores ideas privately,
then sends a stored fact, its node ID and its possible relevance as soon as it finds them.
Before replying, the parent signals preliminary completion and waits. A fresh
finding reopens the work. Once it is handled, the parent starts a new round.
Only a quiet completion of the current round ends the task. This replaces the
earlier practice of relying on delivery after the final answer.

## 2026-12-04 — Keep listening between step signals

A companion returned while its parent was still working. A quiet companion now
waits 15 seconds before checking for new history. An ordinary step end keeps it
available for the next step. The final signal lets it finish outstanding leads.
The parent sends signals that can wake the same companion and responds to an
early completion notice while continuing its own work.

## 2026-12-04 — Start the companion before the first task action

Parents skipped startup during read-only work, once because graph reads log activity.
The parent guide now covers discussion and explicit opt-outs. The host checks for
launch and the first `START` before file search. If the parent chat ID is missing,
the same companion asks its parent for it and picks up the original step.

## 2026-12-04 — Let the companion discover leads for the assisted parent

The companion can investigate a weak analogy and follow its relationships until
it finds a decision, cause or constraint that might transfer to the current
task. It sends the reference and explains what might apply. The parent can
ignore the lead, use the summary, or explore the cited record and its neighbors
to any useful depth. It initiates no independent graph search for task context
and decides whether a proposed connection has enough evidence to record.

## 2026-12-04 — Keep memory retrieval off the parent's critical path

The companion stays silent when a search returns nothing relevant. It sends
useful findings, corrections and suggestions for the parent to record as they
become available, even after a step ends. The parent proceeds with its work
and replies to the user without polling, waiting or acknowledging delivery.
Late findings can reach a finished parent when the host supports delivery on
a later turn. The host workflow check now exercises quiet misses and independent
completion, superseding the reporting and final check described below.

## 2026-12-03 — Give the memory companion its own graph-only role

In a short README lookup, the companion repeated a search already completed
by the parent. The assisted workflow now launches the companion with just
the skill and role-guide references. The companion searches stored knowledge
and uses parent history to interpret it. The parent reads project sources,
does the task and decides what to record. An ordinary graph read is allowed
on read-only tasks even when it records access in a database log table. A
missing graph result or an explicit restriction on access logging is reported.

## 2026-12-03 — Select a memory workflow for each host environment

Contract 2 adds an end-to-end capability check and a persistent choice in the
host's effective project instructions, including for previously connected hosts
without a choice. Direct and assisted sessions load separate workflow guides
and share the same graph, evidence rules and development checkpoints. In
assisted mode one companion searches alongside the development agent and
suggests records. The development agent owns graph writes and accounts for
late findings before closing. The transition retains schema 3 and existing
host knowledge. In one desktop session a companion independently retrieved
new parent events, checked a graph claim against its source and delivered a
late finding after the step ended. The parent confirmed receipt through the
last event before closing. Cost savings and retrieval quality remain unmeasured.

## 2026-11-09 — Separate operator settings from reusable website sources

Move deployment-specific operator/contact and Google settings out of tracked
files into an excluded local configuration and an Actions secret. Default and
fork builds do not enable analytics or inherit another operator's identity.
Configured builds render the actual notice and verification metadata and retain
the existing consent gate. Public artifacts still disclose those values by
design. Rewrite affected recent source history while preserving Git identity
metadata and unrelated work; old copies and external caches remain outside Git
branch control. Contribution guidance prohibits personal data in source content.

This history records reusable design decisions and evidence. Host-specific knowledge and detailed feedback stay in each host's excluded local store. The founding specification remains [PROJECT_CHARTER.md](PROJECT_CHARTER.md).

## 2026-11-08 — Version host obligations independently from runtime edits

Introduce integration contract 1 while keeping database schema 3. Existing and
new hosts remain unaccepted until an agent inspects the published sequential
transition, performs authorized data/configuration/loader work and attests its
verification. Connection setup preserves receipt fields but cannot certify an
upgrade. Explicit sequential acceptance validates binding/schema/root and uses
an atomic receipt replacement; semantic verification stays the agent's duty.
Bound tools warn first on stderr even on successful or failing requests; matching
SQL/viewer/export routes preserve machine output and generic foreign databases.
The checker adds only bounded local receipt/path reads. Immutable transition
guidance defines interruption recovery, persistent warnings and the required
pause-or-continue choice when blocked; runtime compatibility never waives work.

## 2026-11-08 — Include the standalone demo in search discovery

Excluding the demo solely for JavaScript dependence was overly cautious. Include
its canonical `/demo/` URL in the sitemap, retaining omission of embedded and
viewer-state variants. Build a short visible static summary, branded title and
H1 into the generated demo HTML; JavaScript remains necessary for exploration.
Hide the summary in the embedded mode to preserve its compact graph view. A
content-versioned demo CSS URL avoids the stale styles observed in browser QA. Keep
the shared local viewer and committed data unchanged. Static artifact checks
verify the description and canonical sitemap URLs; indexing is not guaranteed.

## 2026-11-08 — Use a full-width cookie notice with footer preferences

Replace the floating analytics-focused box and settings button with a persistent
full-width cookie bar, bounded to half the viewport. Keep accept and reject
easy to choose and the page usable; at the owner's request, highlight acceptance
in project green. Link to the project's detailed privacy
notice; disclose Google Analytics and its provider links there rather than in
the short banner. Footer preference links reopen consent without navigation,
retain a static policy fallback and restore keyboard focus without scrolling.
The website build copies the reviewed privacy HTML explicitly so adjacent local
backups cannot enter the generated artifact. Consent gating remains unchanged.

## 2026-11-07 — Explain website privacy and renew consent

Add a static Privacy & Cookies notice and links from the public landing/demo
footers and consent panel. Document user-supplied owner contact, actual cookie
names, browser preferences, withdrawal and data-processing boundaries. Keep the
owner-confirmed GA4 retention of 2 months with user-identifier reset on new
activity distinct from individual event records, cookies and aggregated reports.
Renew consent with a new preference version and discard the old grant; the same
opt-in gate serves European and other visitors without a geolocation dependency.
The notice is accessible before consent, has a canonical and joins the sitemap.

## 2026-11-07 — Add optional public website analytics

The maintainer requested optional GA4. Load its Google tag
only after explicit visitor consent, keep advertising consent denied, and offer
a persistent settings control for withdrawal. Exclude iframes and local tools
from collection so the embedded graph does not duplicate the landing view.
Use project-scoped preferences and cookies rather than affecting sibling Pages
projects. Browser-side checks cover consent, reload/withdrawal and embed/local
exclusion. Analytics is optional presentation instrumentation, not a dependency
of the instruction set, knowledge store or local viewer.

## 2026-11-07 — Make the public project identity discoverable

The landing page had static explanatory content but lacked canonical URLs,
social metadata, structured project data and a sitemap; its H1 omitted the
project name. Add consistent EvoMneme identity metadata, SoftwareSourceCode
JSON-LD, the existing public graph screenshot for social cards, and a landing-only
sitemap. Give the distinct JS-dependent demo its own canonical, consolidating
embedded and viewer-state variants. Retain ordinary crawl/follow defaults.
Document the project Pages boundary: its nested robots.txt cannot govern the
host root, so sitemap submission and owner verification remain separate steps.
Build-output checks cover metadata, canonical/sitemap agreement, static content,
and local link/asset targets. No ranking or indexing-time gain is claimed.

## 2026-11-04 — Verify Git boundaries before rejecting non-Git hosts

Connection setup treated any ancestor `.git` path as a repository boundary,
rejecting a non-Git host below unrelated service metadata. Ask Git for the actual
working-tree root instead of maintaining a partial repository-format detector.
Ignore Git directory/worktree overrides and inherited discovery ceilings; retain exact-root restrictions for real
repositories and linked worktrees, cross-root identity checks, and conservative
receipt discovery. Missing Git or a timeout during boundary verification is an
explicit error. Synthetic directory and file markers reproduce the old rejection
and verify connection/discovery without changing store bytes. An outer synthetic
malformed gitfile stops fixture discovery before it reaches this checkout's Git
root. Review caught a ceiling-based exact-root bypass in the first implementation;
the regression now checks that a ceiling cannot hide a real ancestor repository.

## 2026-11-03 — Inspect selections in the expanded graph

Expanded mode hid the selection inspector even though graph taps still loaded
details. Reuse that inspector as a right-side sliding overlay, preserving graph
geometry and the existing evidence, aggregate and Replay behavior. Only an
explicit selection opens it; polling cannot reopen a dismissed panel. Close,
Escape, outside pointer input, focus leaving the panel and window blur dismiss
it. Internal focus changes preserve it, hidden controls are inert, and reduced
motion disables the slide. Automated handler regressions cover nodes, edges,
aggregates, Replay, focus transitions, dismissal, late responses and background
refreshes. The viewer lifecycle regression passed. Real-browser animation and
focus behavior remain unverified because the configured browser was unavailable.

## 2026-11-03 — Use the stored project title in the viewer

Folder-derived headings could differ from a project's real name. Reuse the
existing bound root node's title, resolved once at server startup and escaped
into the initial HTML. No new name setting, graph entity or browser round trip
is introduced. Binding/path/identity checks and the existing filename fallback
keep unbound or incompatible stores usable. Synthetic tests verify scope/root
selection, fallback, escaping, unchanged database rows and no lookup on page loads.

## 2026-11-03 — Stabilize graph toolbar and messages

User feedback rejected scrolling controls and viewport-centered headings.
Expanded mode now gives the logo and buttons their natural widths, centering
the heading in the space between them; narrow button groups wrap without scroll.
Messages occupy a fixed-height slot to the right of the saved-history status,
with a gap, right alignment, ellipsis and full hover text. The layout counter
waits one second before appearing, so fast calculations stay silent and status
changes cannot resize the graph.

## 2026-11-03 — Use icons for graph expansion

The graph expansion control now uses outward/inward corner icons to save toolbar
space. Hover text and accessible names retain the expand/restore actions and the
Escape hint; the existing toggle and keyboard behavior remain unchanged. Expanded
mode centers the project heading between equal side columns, with the compact
brand on the left and horizontally scrollable controls on the right. The layout
timer names the calculation without an ambiguous On/Off prefix and shares the
common message row. It appears only during calculation, including expanded
mode, and disappears on completion or cancellation.

## 2026-11-03 — Keep expanded graph identity and layout status visible

Expanded mode previously hid the project identity and the sidebar's background
layout timer. It now moves the existing logo and project heading into a compact
single toolbar row, restoring them on exit. The row scrolls on narrow screens.
Background layout status, including elapsed calculation time and errors, now
lives above the graph in both modes, retaining its accessible status identity.

## 2026-11-03 — Record graph reads automatically through the access tool

The user clarified that activity history must be recorded by the access tool,
without manual journal entries by the agent. Bound navigation previously bypassed
the automatic SQL-call history, leaving ordinary graph reads invisible to the viewer.
The graph CLI now records reads in the existing format-2 journal while preserving
read-only graph snapshots. History writes happen separately after the snapshot closes
and revalidate the bound store. No base-schema change or new dependency is required.

Standalone reads and complete read chains produce one event each. Returned graph
references come from accepted results; failed buffered results produce no returned
references. Optional known caller labels do not gate recording. A history failure
is visible on stderr without discarding successful graph output; recording therefore
remains an observation aid, not a guarantee of lossless audit or caller receipt.

Validation: 104 related tests passed across navigation, references, diagnostics,
chains, write controls, automatic history and journal suites, including 13 focused
read-activity cases. They cover unchanged graph rows, exact/Unicode references
through the viewer API, rejected output, failed chains, binding changes, suspended
and corrupt journals, and one cumulative history-lock budget. Of 30 broader viewer
tests, 28 passed; two JavaScript harness failures involve concurrent viewer changes
outside this task. Windows subprocess/HTTP checks required same-command sandbox
escalation. No browser visual verification or lossless-audit guarantee is claimed.

## 2026-11-03 — Distinguish read, update, create and delete activity

Activity colors now distinguish reads (yellow), updates (blue), creations
(green) and deletions (red) for live pulses and retained/history highlighting.
Journal entity phases determine the operation; deleting evidence or details
updates the attached entity rather than claiming the entity was deleted.
Deleted geometry cached from the visible slice uses a separate dashed canvas
overlay, preserving live topology, layout and pathfinding in both renderers.
Cached history deletions can stay highlighted; unknown geometry is not invented.
The cache is bounded at 10,000 removed elements and clears on graph-filter changes.
The existing 300 ms transitions and accelerating 5 second fade are retained.
Regressions cover operation phases, identity changes, attachment deletion,
ghost timing/retention, unchanged topology and camera/device-pixel transforms.

## 2026-11-02 — Make quick highlight transitions perceptible

User feedback found 100 ms highlighting too abrupt. Access flashes now rise
over 300 ms; retained/history colors turn on and off over 300 ms with
ease-in-out timing. The accelerating 5 second access fade remains unchanged.
Existing timing and shipped-style regressions verify the revised durations.

## 2026-11-02 — Ease text growth into its maximum

The user found the hard font ceiling too abrupt. Label sizes now grow linearly
to 80% of their current maximum, then a quadratic transition reduces the growth
rate continuously from one to zero, reaching the same ceiling at 120% of the
nominal uncapped size. Extending that input range allows both smooth joins and
an unchanged ceiling. Opacity reads the same smoothed size, preserving the 3–7
pixel fade contract even for small element-size presets. Model dimensions and
node sizes are unchanged. Shipped Cytoscape regression coverage checks both
font types, all presets, monotonic growth, continuous join slopes and limits.

## 2026-11-02 — Flash new graph accesses without enabling accumulation

Previously, access colors required recording or selecting loaded history. New
accesses now show a yellow read / green change halo with a 100 ms attack and
5 second accelerating quadratic fade, restarting from current brightness on
repeat access. A shared frame loop visits only active IDs and stops when idle.
Initial/older history and duplicate polls do not replay flashes. Accumulated
and selected colors use independent 100 ms transitions; recorded colors stay
on. History stroke-width switches remain immediate; transient edge widths
follow the pulse while preserving zoom-dependent arrow sizing.
Synthetic regressions check timing, colors, repeated access, off-page expiry,
cleanup, ingestion and existing zoom behavior. GPU relationships also blend
their line/arrow colors because the shipped renderer omits edge underlays;
retained/history colors take priority while stroke width still pulses on
already highlighted edges. Arrow sizing follows the animated stroke. All 31 viewer tests
passed outside the sandbox after local HTTP checks were denied inside it.
Configured Chrome inspection
was blocked by a browser-profile conflict; visual/GPU verification is pending.

## 2026-11-02 — Keep smaller labels visible longer

User tuning lowers the label fade interval from 10–7 to 7–3 CSS pixels. Text
is fully opaque at 7 pixels, half opaque at 5 and hidden at 3, with the same
smooth transition and GPU cache handling. Node/font limits and size presets
are unchanged. The 30–40% presets can now show partially transparent labels
at their font ceilings. The zoom regression checks these capped values and
the fixed fade thresholds across all presets.

## 2026-11-02 — Offer a persistent element-size control

Repeated size tuning now has a graph-toolbar selector, available in the expanded
view and Replay. Its requested presets span 30–400%, with 100% as the default.
The multiplier affects base and maximum node/font sizes, leaving minimum sizes
and the 7–10 CSS pixel fade interval unchanged. Alpha uses the actual capped
font size; small presets whose font ceiling never exceeds 7 pixels keep labels
hidden rather than exposing unreadable text. CSS pixels already account for
display density, so these lower bounds do not depend on physical resolution.
The existing local visual preferences retain the choice. Setting it updates
styles without changing the camera, layout or replay progress. Regression
checks exercise every preset, capped-font fading, stable layout measurements,
preference restoration and changes during history replay. Browser appearance
and GPU performance remain unverified in the configured browser.

## 2026-11-02 — Tune the node ceiling and text scale

User tuning raises only the maximum node diameter from 12 to 18 CSS pixels.
The minimum diameter and base node scale remain unchanged. Label base fonts
are halved to 5 pixels for nodes and 4.5 for relationships at 100% zoom, with
the same 2–14 pixel font limits and 7–10 pixel fade interval. Fading therefore
starts at the same rendered text size, at a different camera zoom. Layout
measurements retain the previous base fonts to preserve spacing. The zoom
regression checks exact base fonts, both limits and the unchanged fade sizes.

## 2026-11-02 — Center the project heading

User feedback moved the project name out of the small brand subtitle into a
separate 26px heading centered between equal side columns. Long names truncate
with their full text in a tooltip; narrow screens give the heading a centered
second row. The browser title retains its project prefix.

## 2026-11-02 — Fade GPU labels and halve node sizes

User observation isolated inconsistent fading and flashing labels to GPU mode.
The bundled WebGL atlas bakes text opacity into label pixels, but its cache key
omits that opacity. The viewer now includes effective text opacity in all three
GPU label texture keys and skips labels at zero opacity. This preserves the
existing renderer and shader while preventing reuse of an opaque texture for a
faded label. Regression coverage reproduces the unchanged upstream label key,
checks the renderer's actual paint alpha and matches cache keys during fade-out
and fade-in. Full GPU appearance remains unverified in a browser.

A further user adjustment halves visible node diameters and border widths:
nodes now span 1.5–12 CSS pixels, with 32.5% of the original base diameter.
Layout dimensions and text readability retain their existing behavior.

## 2026-11-02 — Identify the project in Memory Explorer

Identical viewer headings made multiple project tabs hard to distinguish. The
local server now prefixes Memory Explorer in the header and browser title with
the project directory name for `.evomneme` stores, or the database filename stem
elsewhere. Names are HTML-escaped and available before graph loading. HTTP
regression coverage checks both path conventions, Unicode and escaped text.

## 2026-11-02 — Reduce node crowding

User feedback found nodes too large relative to their placement density even
after zoom clamping. Visible diameters now use 65% of the base size and a tighter
3–24 CSS pixel range. Layout measurements retain their previous dimensions so
smaller nodes create breathing room rather than pulling the layout closer.
Label readability and fading remain unchanged. The shipped Cytoscape regression
checks representative diameters, screen limits and stable model measurements.

## 2026-11-02 — Keep graph zoom readable

Camera zoom previously enlarged nodes, labels and strokes up to fivefold,
obscuring structure during close inspection. Visual dimensions now compensate
for camera zoom: node diameters stay within 4–42 CSS pixels and fonts cap at 14.
Text still shrinks on zoom-out, with smooth opacity loss between 10 and 7 pixels
instead of an abrupt visibility cutoff. Hovered and selected relationship labels
follow the same rule; tooltips and the inspector retain full text. Position zoom
remains independent, so zooming in continues to separate neighboring nodes.
Viewport texture caching is disabled so an old scaled bitmap cannot temporarily
override these limits during gestures. Layout and fit measure stable model
dimensions so screen-size clamps cannot inflate force or collision distances.
Arrow scaling compensates for Cytoscape's nonlinear model stroke conversion.
Regression checks use the shipped
Cytoscape styles to cover limits, fade thresholds, highlights and inserted nodes.
Browser visual verification is blocked by an occupied DevTools profile.

## 2026-11-02 — Expand the graph to fill the page

The graph shared space with navigation, side panels and activity history.
A page-wide toggle now leaves only the canvas and graph/history controls, with
a restore button and Escape exit. CSS reuses the existing canvas and resize
observer, preserving loaded data and replay state without requiring browser
fullscreen permission. The shared viewer also supplies this mode to the public
demo; no separate renderer or dependency is introduced. Validation: 28 viewer
tests, shared website build and a shipped-handler check for toggle, Escape,
focus, replay preservation and the graph-view guard passed. Visual browser
verification remains incomplete because the configured browser navigation
timed out.

## 2026-10-27 — Combine viewer facet values

Single-choice facet dropdowns prevented selecting several node types, scopes or
relationship attributes together. Expandable checkbox lists now retain explicit
selections and expanded state across refreshes. Empty selections mean all values;
values within one field match by OR and separate fields combine by AND. The local
SQL projection and public snapshot adapter accept the same bounded string arrays,
while retaining scalar-string request compatibility. Group drilldown replaces a
field's selection; clearing filters resets both node and relationship facets.
Regression checks cover combined fields, relationship filters, grouping, malformed
requests and checkbox state across refresh/reset. Category discovery remains capped
at 200 values per field; SQL inspection remains available for larger vocabularies.

## 2026-10-27 — CLI-first population and source-backed quality controls

Population feedback exposed a mismatch between an existing atomic maintenance CLI
and instructions that still prescribed SQL batches. Missing detail commands left
inspection/signature tables unused; disconnected areas and legitimate leaves also
hid overlooked errors, handlers, callbacks, inheritance and runtime interactions.
The workflow now uses ordinary CLI mutation chains for population and maintenance,
starts with meaningful architecture, saves sequential reading progress and keeps
declaration/relationship review independent. Temporary SQL importers are unnecessary
for supported operations. File-wide reconciliation includes all locator records
and separate textual-citation review, without refreshing unverified claims by hash.

The maintenance interface adds symbol/file details, optional known activity labels,
compact acknowledgements, expected-update guards and source verification. Read-only
diagnostics expose structural/source concerns and storage estimates. These controls
cannot certify semantic coverage or resolve conflicting interpretations; component
counts and leaves are advisory, never targets for invented links. A small repeated
retrieval control records correct required anchors, lookup count and returned bytes
for errors, cancellation, rollback and reconciliation. No efficiency gain follows
merely from successful commands or a connected graph.

Validation: scoped documentation whitespace checks passed. The four isolated
retrieval controls passed and report actual lookup/segment/output-byte metrics;
seven diagnostics tests passed, including source checks and storage-estimate fallback.
Remaining runtime checks and independent review belong to the implementation checkpoint;
this instruction change alone does not establish fresh-agent adoption, complete
host coverage or measured savings. The schema and protected charter are unchanged.
Database history remains enabled by default. **Undecided TODO:** evaluate whether
disabling history by default would improve the measured total cost without losing
required observation; no default change is approved or implemented by this entry.

## 2026-10-27 — Permit explicitly authorized self-hosting

At the user's request, removed the public prohibition on using EvoMneme for its own repository, forks and worktrees. Self-hosting follows the same explicit user authorization, verified project identity, separate project store and Git exclusions as other hosts; installing or developing the tool does not automatically activate it. Earlier exclusions and isolated evaluations below describe their historical scope. The protected charter is unchanged.

Validation: public-rule consistency review and scoped whitespace checks passed; runtime implementation and schema definitions are unchanged. The existing binding test now verifies preservation of a sentinel project store in an isolated fixture without accessing a real host store; that changed case passed. The 25-test executor suite had 24 passes and one failure in the unchanged `test_shared_defaults_bounds_and_validation` with `timeout_ms=1` (`False != True`); the same case also failed against HEAD, whose method and setup were textually identical. The cause is not established and no timing fix was made. Fresh-session activation remains unverified.

## 2026-10-26 — Remove the EvoMneme MCP adapter

The user requested removal of the EvoMneme MCP utility and its project configuration. Ordinary navigation and maintenance use the bound graph CLI; advanced SQL remains available through the existing Python API and SQL CLI. Current instructions no longer request MCP connection, absence notices or project refusal records. The shared request/result contract moves to [references/sql.md](references/sql.md#shared-sql-contract), retaining parameters, limits, errors and native transaction semantics. Configured integration failures still require reporting and an authorized repair or route. Eight configurations containing only EvoMneme MCP setup were removed, and six project instruction files were aligned with graph CLI use. Earlier MCP design and measurement entries below remain historical evidence; the protected charter was unchanged.

Validation: the full Python suite passed all 201 tests in 66.821 seconds after the required same-command sandbox escalation. Focused SQL (25), history (20), viewer (26) and retrieval (9) suites passed. The initial sandbox viewer run had four Windows 10013 HTTP-bind errors; the same viewer suite passed with escalated execution. Independent static review left no unresolved findings. These isolated-fixture checks ran on Windows through PowerShell; they establish neither other-platform behavior, real-host integration nor performance gains.

## 2026-10-26 — Name-based read-only graph navigation

Manual exploration still required agents to construct scope/current joins and distinguish a bounded SQL prefix from a full result. Added a separate v3 read-only navigator: `evomneme nodes NAME ...`, `evomneme links NAME` and `evomneme links NAME1 NAME2`. A real stored project root is assigned explicitly in the connection receipt; navigation never creates root/data or falls back to a virtual catalog. Cards include exact incident relationship counts without neighbors; lists preserve original direction, parallel/self-loop semantics, confidence/resolution and available evidence. Names use unambiguous existing titles/IDs with ready shell commands; qualified addresses are reserved for collisions/advanced use. Each command uses one read snapshot. Ordinary output is complete; an exceptional 64 KiB guard refuses partial stdout and offers an installed-command `--all` retry. The generic SQL executor/MCP, viewer and schema remain unchanged.

Versioned project-local connection receipts preserve other fields and bind project/canonical store/scope/root. Nested discovery, actual linked Git identity and independent-clone rejection are explicit; checkpoint/dirty-state freshness remains a visible warning rather than blocking normal edits. Setup creates only the receipt and explicitly selected launchers/session activation, using the existing Python without global PATH/profile/registry or runtime installs. Root creation and useful evidenced architecture links remain authorized maintenance. The live skill teaches the short root/name route; SQL tool setup notices apply to SQL maintenance/advanced access, not ordinary navigation.

Independent review exposed native CMD argument expansion/quote loss, incorrect fixture-root binding and rejection of a linked checkout's own source scope. PowerShell now transports argument strings internally to Python without CMD parsing or policy changes; native tests execute returned neighbor/retry commands containing combined special characters. Scope checks validate common Git identity without conflating it with source freshness. Final targeted validation passed 22 navigation/setup tests. A full 141-test Python run passed earlier in development; subsequent launcher/copy changes received affected checks rather than another unrelated full run. Whitespace/local documentation checks passed. Native Windows PowerShell was exercised; POSIX execution remains unverified.

One fresh agent investigated the isolated timeout/edit/retry task with 10 successful CLI calls after one preserved sandbox activation failure, no agent-authored SQL, exact root count/list parity (5/5), four matching source hashes and unchanged database hash. It left remote guarantees unverified; however, its transaction wording was stronger than reading a context manager on an injected connection establishes. An evaluator note distinguishes the intended boundary from atomicity/commit guarantees requiring unverified connection configuration; the first answer was not rewritten. Successful output totaled 21,548 bytes; instruction/source/prompt/activation costs are additional. The instructed, curated fixture and separately supplied source base do not prove generic adoption, locator-base discovery, total savings or application correctness. The first failed activation and incorrect abbreviated documentation path are retained in local evidence, not rewritten. [`--all` buffering, platform and evaluation limits](references/navigation-evaluation.md) remain explicit. No host store, prior experiment artifact, protected charter or user's global environment was changed; work remains local under the no-push/no-PR instruction.

## 2026-10-26 — File-wide locators and explicit write checkpoints

General reconciliation rules did not explicitly cover line shifts of unchanged, unrelated entities, and maintenance timing left room to defer all writes until task end. The live skill and code-graph reference now require checking existing references across each changed file in the applicable current scope, including edge/evidence and textual citations. Verified locations are re-anchored; unsupported line numbers are cleared and uncertainty or stale claims recorded without changing historical snapshots or falsely refreshing hashes. This does not expand ordinary maintenance into unrelated population. Write checkpoints now precede reuse/handoff of affected knowledge, follow completed inspection/change units containing material discoveries or decisions, and occur before the final task response. Handoffs must identify unfinished/dirty areas; blocked or forbidden writes are reported rather than presented as completed maintenance. The handoff guide links these obligations.

Validation: scoped whitespace and local link/anchor checks passed. Independent documentation review walked through displaced unchanged entities, cross-file evidence, multiple hunks, ambiguous/deleted targets, historical scopes, blocked writes and unfinished handoffs without blocking findings. This is an instruction clarification, with no schema/runtime changes or host-store updates; runtime tests were not rerun. Actual agent compliance and automatic locator repair are not demonstrated or implemented by this change.

## 2026-10-26 — Architecture orientation before source anchors

Review of the previous retrieval iteration found that exact/prefix anchors still required a useful name, physical paths could hide pathless knowledge, and exact file paths implicitly enumerated declarations. For unfamiliar work spanning subsystems, the live skill now starts with a bounded knowledge-type architectural catalog. The agent maps task actions/invariants to the supplied responsibility previews, opens selected full details and follows explained incoming/outgoing relationships to decisions and code. Scope candidates have a shipped query when no trusted receipt/packet establishes the source scope. Physical declaration listing is explicit; exact-path anchors return file/module entrypoints. Source verification, compact schema/scope handoffs and the inherited-boundary caution remain. Known local edits need no architecture ritual. Schema v3, SQL runtime, viewer and neighborhood contracts are unchanged; no external dependency or automatic semantic-ranking service was added.

Validation: nine lexical retrieval and eleven schema checks passed; the architecture suite grew from eight to ten passing tests after a fresh probe exposed an audit-launcher issue. Tests use pathless architecture/decisions, code distractors, cross-module relationships, stale/alternate scopes, uncertainty, paging/preview expansion, missing knowledge and synthetic raw-draft/transaction/retry source behavior. One fresh agent executed the route for the first neutral fixture task, without supplied answer IDs/titles/locators: thirteen audited calls, 13,626 shared-result bytes, zero recorded SQL/schema errors, four source hashes verified and external guarantees explicitly unverified. It produced a handoff packet; no recipient or second task was tested. The first launcher attempt lacked an audit parent and was not recorded structurally; the error/first answer were preserved. The helper now opens audit before SQL and rejects unsafe/unavailable audit destinations; the first probe was not rerun.

The guide's example resembles the task, so this is instructed synthetic usability rather than independent generalization or spontaneous workflow adoption. The receipt supplied scope, and fixture scope metadata does not distinguish versions. Reported instruction/query/receipt/source file bytes add 42,415 bytes beyond SQL results, excluding requests, wrappers and other overhead; no total-context/token/time saving is claimed. Missing architecture/edges and inherited-boundary errors remain separate risks, not solved merely by a successful walk. [Evaluation and limits](references/retrieval-evaluation.md) preserves the earlier lexical ablation and fuller observation; moving that history out of the operating guide avoids loading it during ordinary retrieval. Host data and prior experiment artifacts were not changed. Work remains local under the user's no-push/no-PR instruction.

## 2026-10-26 — Task anchors, explained neighbors and reusable context

Observed agent use exposed repeated guessing of v3 column names and broad substring retrieval; a separate component replacement exposed an unchecked inherited boundary. These observations do not establish that retrieval noise caused the coding error. Added executable SQL recipes for literal exact/prefix anchors, direct incident relationships and selected evidence, with scope/current filters, deterministic keyset paging and executor lookahead. A task retrieval reference and concise live-skill guidance now cover progressive expansion, schema/scope reuse in subagent handoffs, source verification, missing-edge limits and checking existing component guarantees before replacement. Selection guidance connects understood responsibilities to representative implementations without keyword stuffing or guessed edges. The storage example uses an exact identifier with lookahead. Existing neighborhood traversal, v3 schema, viewer and generic SQL API remain unchanged; a retrieval API/schema migration and mandatory graph-first ritual were unnecessary.

Eight isolated recipe tests cover literal matching, scopes, stale claims, uncertainty, incoming/outgoing edges, self-loops, evidence and pagination under byte truncation. `python tests/test_retrieval.py --compare` uses three deliberately adversarial synthetic lexical scenarios with identical terms/scope/anchor projection/budgets. Substring lookup returns eight distractors; exact lookup returns none. In two cases, expanded context finds both required entities, but total shared-result bytes increase from 1370/1378 to 1674 and calls from one to three. In the missing-edge case it finds only one of two entities (1001 bytes, two calls). The measurement includes all new result envelopes, excludes requests/instructions/MCP duplication, and is not a token or agent-efficiency result. Natural-language wording misses, graph incompleteness and unbounded scan work within a selected scope remain limitations. Fresh-agent behavior and application-level correctness improvements require matched follow-up experiments. No private host artifacts, host maintenance SQL or databases are included or changed.

Integration validation: all 109 Python tests in the current checkout passed, including the eight new retrieval tests. The first sandbox run had five loopback HTTP permission errors; retrying the same suite outside the sandbox passed. Git whitespace checks passed. Concurrent viewer/website/README changes belong to their existing owners and are excluded from this change.

Follow-up ablation distinguishes a poor substring baseline from graph utility: an exact lexical query returns exactly the same anchor rows/bytes (424 bytes for billing/session, 422 for policy, one call, one of two required entities). Anchor plus hop costs 1283 bytes/two calls for billing/session and reaches the related decision outside the lexical match; selected evidence raises that to 1674 bytes/three calls. The missing-edge case stays at one of two (1001 bytes/two calls). Thus good predicate selection explains noise reduction; traversal adds stored context with an explicit cost. Equal-sufficiency time/effort and semantic discovery remain unmeasured. The eight affected tests and comparator passed after this delta; the full suite was not repeated without a runtime change. A task navigation link was added to README after its owner released that narrow edit; its pre-existing changes remain excluded.

## 2026-10-26 — Initial population and architecture share maintenance rules

Full builds had selection and completion rules but no end-to-end population procedure, leaving room for initial records to diverge from later maintenance. The new procedure covers readiness, existing knowledge, source boundaries, bounded reading, atomic persistence, interruption/resumption, completion and handover. Shared conventions for identities, paths, vocabulary and description language now apply to both modes and live in the existing private connection receipt. A separate bootstrap format or automatic repository scan would create a competing representation; integration still does not start a full build, and incompatible existing records are not a template or an authorization for bulk cleanup.

The architecture guide adds responsibilities, component boundaries, important flows, external contracts and supported decisions within the same graph. It connects claims to evidence and representative implementation, distinguishes intent from implemented/runtime behavior, and covers architectural changes during ordinary maintenance. It does not derive architecture mechanically from directories or call graphs, or change the schema, API or executor.

Validation: documentation links and whitespace were checked, and a scenario walkthrough covered empty/partial stores, interruption after commit, source changes, unknown targets, ordinary follow-up edits, proposed versus implemented architecture, and configuration-only architectural changes. These are documentation checks, not an execution of the procedure in a fresh host session or a measured quality improvement. No real host database was populated; fresh-session behavior remains unverified.

## 2026-10-26 — Report unavailable SQL tools

The transport preference allowed agents to proceed with Python/CLI without explicitly reporting that MCP `execute_sql` was unavailable. Authorized host sessions must now report its absence and offer to connect the host-bound adapter before using another authorized SQL route, unless the user has explicitly declined connection for that project. Record that refusal in the host project's `AGENTS.md` and suppress routine absence notices and connection offers across sessions until the user revises the decision; silence or another transport alone is insufficient. Causes must be grounded in observed configuration or discovery evidence, with unknown causes stated as unverified. Existing transport choices and authorization remain effective; unchanged notices are not repeated within a session. The integration checklist now covers missing-tool reporting, refusal persistence, fresh-session suppression and user reversal. This instruction change does not establish fresh-session compliance; that behavior remains unverified.

## 2026-10-26 — Select code knowledge through source understanding

The previous full-coverage instructions encouraged lexical declaration dumps, test internals, redundant file links and service nodes for every review or unresolved site. They are superseded by a bounded entity policy: files/modules, classes, methods/functions, fields, constants and globals, with local implementation omitted unless an entity escapes. Tests stop at cases, external code at directly used boundaries, and properties/overloads are consolidated. Ordinary tasks maintain knowledge from relevant source reading; only explicit full builds/rebuilds trigger sequential, resumable project-wide reading. Search remains navigation, not a record generator.

Direct relationships require the agent's own analysis and source evidence. Immediate containment replaces redundant descendant-to-file links; uncertainty and routine review work stay in summaries and file inspection attributes. The viewer now retrieves file inspection state by its own node or a matching current file locator in the same scope. The v3 schema and generic SQL transport are unchanged; existing host data is not automatically cleaned or reclassified.

Validation: the staged change passed all 30 schema/viewer tests independently of concurrent edits, including three new regressions for edge-free file lookup, scope isolation, missing/empty locators and stale/non-file exclusions. The combined working tree also passed its 11 schema and 22 viewer tests; three loopback HTTP checks required an outside-sandbox retry after WinError 10013. The selection examples were reviewed for private methods, local helpers, escaping callbacks, properties/overloads, external bases, shallow parameterized tests and the two population modes. This is not a fresh-session agent behavior evaluation or a measured reduction in host data. The skill-creator validator could not start because its environment lacks PyYAML; no dependency was installed. Viewer work was coordinated at the detail-method boundary; concurrent UI/large-graph changes are separate.

## 2026-10-26 — Viewer requires v3

At the user's request, removed legacy graph projections, detail adapters, graph-ID aliases and legacy activity/journal link mappings. The viewer now validates the controlled v3 contract at startup and on database reads, including custom projections, before optional journal installation can write anything. Unsupported stores require a compatible published migration. The generic SQL executor and explicit v2 migration remain available; neither provides legacy viewing.

Viewer and journal fixtures now use the canonical v3 schema. All 65 tracked Python tests passed, including explicit v2/custom/unversioned rejection, mapping and recording bypass prevention, byte-for-byte preservation on rejection, v3 graph layers/detail/traversal, activity, HTTP boundaries and persistent history. Consumers of `projection_sql` must now supply a valid v3 store; ad hoc or legacy projected databases are no longer accepted. No host database was changed.

## Controlled graph architecture v3

The user requested a controlled starting model rather than a new agent-designed schema in every host. Schema v3 places all graph entities in `nodes` and all adjacency in `edges`, with open type/layer values and supported `symbol_details`, `file_details` and provenance attachments. The shared neighborhood SQL separates traversal and result filters, preserves scope/direction, and returns minimum hop depth across entity types. The thin executor remains generic SQL transport.

Schema changes now follow public EvoMneme architecture development: versioned core/extensions, compatible published migrations, viewer support, documentation and synthetic verification before host adoption. Custom mappings remain inspection aids. The viewer recognizes v3, shows supported details/coverage/evidence, includes detail fields in fingerprints and rejects unsupported version/column contracts; legacy graphs remain readable. The published migration covers only the unextended official v2 starter and preserves IDs, data and provenance. Extended legacy stores require a separately published compatible migration; no live host database was migrated.

Validation: eight new tests cover foreign keys and evidence targets, cross-type depth/direction/cycles and independent result filters, scope/stale exclusion, viewer details/layers/read-only behavior, detail fingerprints/new type values, incompatible versions/columns, SQL tracing and transport, and migration preservation/rollback/structure parity. The existing 25 executor and 19 viewer tests also passed; two loopback HTTP tests required retry outside the network-restricted sandbox after WinError 10013. These are synthetic checks, not fresh-session integration or measured development-efficiency gains. Viewer/Live/journal work in the concurrent chat was coordinated at file/method boundaries.


## Usage contract without implementation reading

Documentation review found that Python imports/creation failures, exact parameter types and limits, CLI result/exit rules, and MCP startup/lifecycle details required assumptions beyond the usage references. The references now publish those details and schema-setup choices in one shared contract with transport-specific examples; the concise skill routes normal use there. The contract was cross-checked against the committed SQL interface and local links/whitespace checked. An independent agent then used the documentation without reading runtime sources against an opaque committed-runtime snapshot: Python lifecycle/bindings/transaction effects, CLI requests/errors, and MCP handshake/calls/recovery/EOF passed. This establishes source-free interface use on that snapshot, not live host integration.

## 2026-10-25 — Initial operational implementation (superseded runtime)

- **Problem:** The charter and a skill name alone did not supply an executable host workflow, local knowledge model, or proof of persistent activation.
- **Decision:** Use one live portable instruction set, a host-local SQLite graph with evidence and conservative version scopes, and an optional standard-library helper. Linked worktrees share one canonical store; clones remain isolated. Retain a raw SQLite path rather than requiring an additional runtime installation or analyzer.
- **Activation:** Require native project instruction loading and separate fresh-session and edit/reload verification. Skill discovery and a written loader are insufficient. The tool's own repository, forks, and worktrees remain excluded from activation.
- **Evidence:** Documentation was checked against official Codex instruction/skill guidance. The full isolated runtime suite passed on Windows with Python 3.13: graph/decisions/evidence, atomic rollback, concurrent initialization/writers, linked-worktree sharing and clone isolation, dirty-snapshot and branch-history handling, source/edge invalidation, path confinement, migrations, read-only SQL, integrity/recovery, and tool-repository refusal. Loader tests verified idempotence, host-rule preservation, and explicit unverified-session status. No actual fresh agent session, production host integration, or development-efficiency gain is established by these tests.
- **Refinement:** Reconciliation originally considered all observations in a worktree; branch-switch testing established the need to restrict invalidation to its current branch and HEAD across dirty snapshots. Historical observations now retain their version meaning and remain visibly out of scope. Batch writes also reject a source snapshot that changes during the update, rather than committing misplaced claims.
- **Limit:** Non-Git helper snapshots hash non-excluded files and may cost too much for large trees; explicit agent-managed SQLite scopes remain available. The skill-creator validator could not run because its existing environment lacked PyYAML; no dependency was installed. Separate documentation link and whitespace checks passed.
- **Open:** Evaluate usefulness and retrieval costs in authorized host projects. Record failed approaches, stale/omitted knowledge, and measured before/after outcomes before expanding the design.

### Initial independent review corrections

An independent verifier reproduced a claim still appearing in current search after its evidence was explicitly marked stale. Evidence invalidation now propagates to claims, relationships, and dependent edges within the update transaction. Review also identified dirty submodule snapshots and evidence outside snapshot coverage: submodule revisions/state and recursive dirty content now contribute to scope, and excluded source paths are refused. These corrections preserve version/evidence validity without fetching submodules or scanning ignored dependencies. The developer and an independent builder passed the full isolated suite, including regressions for all three findings; independent re-review accepted the fixes and matching documentation. Separate black-box CLI checks confirmed loader preservation, graph/decision/evidence retrieval, source-change invalidation, host isolation, integrity, and Git exclusion. Actual fresh-session instruction loading and update/reload remain unverified.

## 2026-10-25 — User-directed thin SQL architecture (first wrapper superseded)

The user corrected the initial division of responsibility: domain-specific commands and automatic schema/source/Git/integration behavior overconstrained an agent-owned knowledge system. The runtime now accepts SQL and parameters for an explicit SQLite file and returns bounded column/row results. An optional stdio MCP adapter exposes the same executor without outer shell quoting. Agents own schema evolution, version/source checks, reconciliation, path selection, exclusions, and live instruction integration; the version-2 schema remains an optional compatible starter rather than an automatically imposed model.

This simplifies the tool and permits arbitrary agent-designed schemas and SQL migrations. The tradeoff is explicit: successful execution no longer implies correct source validity, host identity, or automatically propagated stale evidence. Operational instructions require those checks and coherent updates from the agent. Earlier runtime test results above describe the superseded implementation only.

The developer's full thin-runtime suite passed in the normal sandbox, covering SQL parameters, arbitrary schemas, atomic DDL/write rollback, bounded output/errors, concurrency, fixed-file execution controls, and MCP lifecycle/tool wire behavior. The optional starter and documented decision/evidence, graph, and invalidation SQL examples also passed isolated in-memory checks. This is not evidence of a configured real MCP client, actual host fresh-session instruction loading/update-reload, or efficiency gains; those remain unverified.

Independent interface review found that empty/comment-only SQL fragments incorrectly affected parameter binding and that Python's JSON decoder admitted nonstandard NaN/Infinity values in unused MCP envelope fields. The fixes ignore non-executable fragments without changing quoted SQL/triggers, and reject nonfinite JSON values before dispatch. The expanded developer suite passed with regression coverage for both failures; this evidence does not establish independent follow-up verification. Earlier independent CLI/MCP checks exercised the thin interface and exposed the framing defect, rather than proving that case correct.

## 2026-10-25 — Optional GitHub CLI workflow and display name

At the user's request, the skill explicitly permits an available `gh` for authorized GitHub collaboration. When it is absent and genuinely needed, the agent reports the blocked operation and requests approval for a concrete installation; missing `gh` alone does not justify installation. It remains optional, with existing permission, integration-failure, dependency-policy, and charter-protection boundaries preserved. This instruction change does not install or authenticate the CLI.

The user also approved the UI display name `EvoMneme`. Optional `agents/openai.yaml` metadata supplies that name while the portable skill identifier remains lowercase `evomneme`; invocation policy and tool dependencies are unchanged.

## 2026-10-25 — Native SQL commands and tool priority

The user requested a simpler wrapper with one execution contract across Python, CLI, and MCP. SQL strings now go directly to SQLite as single native statements; command arrays carry per-statement parameters. Native transactions/savepoints and maintenance SQL replace automatic wrapper transactions, while bounded SELECT retrieval uses `has_more` rather than scanning omitted rows for an exact count. DML RETURNING still finishes writes. Errors or request-end open transactions roll back only the open transaction; earlier autocommitted effects remain and must be reported honestly.

Instructions now prefer working authorized host-bound MCP, then direct Python without shell wrapping, then CLI structured JSON; deliberate native SQLite use remains available. This ranking is not permission to switch after an integration failure or install a runtime. The multi-statement optional starter remains a raw SQLite example, not input to the single-statement SQL-file API.

The developer's full native-command suite passed in the normal sandbox: the shared Python/CLI/MCP contract, native transactions and maintenance, temporary workspace boundaries, bounded SELECT work, and completed RETURNING writes including late SQLite failures were exercised. A million-row SELECT produced fewer than ten observed row callbacks under a small output limit, rather than scanning omitted rows. The raw starter, documented JSON setup/invalidation requests, and single-statement decision/evidence/graph examples passed separate isolated in-memory SQLite checks. These observations supersede earlier wrapper semantics above; they establish neither real host/client integration nor fresh-session instruction loading/update-reload or development-efficiency gains.

An independent multi-request scenario confirmed Python/CLI/MCP parity. Further review found that output-budget failure after a completed COMMIT/outer RELEASE could misreport durable effects, and an unexpected `self` argument could terminate MCP before shared validation. Native completion/effects are now recorded before output formatting, so completed commands can outnumber retained results; unexpected arguments reach shared validation. The expanded developer suite passed with both regressions. This evidence does not establish independent follow-up verification of those corrections.

## 2026-10-25 — Malformed-frame recovery and temporary attachment audit

Audit inputs exposed MCP process termination on deeply nested JSON and lone-surrogate request IDs. Shared input validation now rejects unsupported depth/unencodable Unicode before SQL; MCP returns a bounded parse error with null ID and continues with subsequent frames. The developer's full suite passed, including invalid UTF-8/deep/surrogate rejection without writes, next-frame recovery, valid Unicode pairs, and direct Python pre-execution rejection. Attachment regressions confirmed the unchanged guard: literal `ATTACH '' AS name` works, while bound-empty and external filenames are refused. Documentation now states that distinction and preserves SQLite-owned VACUUM scratch behavior. These are developer checks, not independent follow-up or real-client integration evidence.

## 2026-10-25 — Human-approved optional collaboration-client exception

With explicit human approval for this amendment, the dependency clauses in charter §§3 and 13 now permit installing a necessary optional GitHub client such as `gh` only after explaining the concrete need/scope and receiving explicit user consent. The exception permits neither automatic installation nor additional storage/analysis/SQL-MCP runtime dependencies, account/repository privileges, or disregard of environment restrictions. Skill/contribution wording is aligned; no client was installed. Charter scope checks confirmed that all other sections and protection clauses remain unchanged.

## 2026-10-25 — User-requested visual database exploration and session observation

The user requested a Cytoscape.js database explorer, clarified that quality should be assessed visually rather than through a quality score, and proposed explicit agent/main-chat identities for selectable activity highlighting. The optional loopback viewer now provides whole-store structural counts, whole-store aggregate maps with group drilldown, bounded graph slices, independent node/relationship filters, evidence and source perspectives, whole-store isolated/unsupported-node focus, neighborhood retrieval, path inspection, schema/table/SELECT inspection, exports and live snapshot comparisons. Starter scopes use composite graph IDs; arbitrary schemas use agent-authored read-only SQL projections without migrations. The specifically requested browser dependency is vendored with its MIT license and SHA-256 manifest; SQL execution remains standard-library-only. The protected charter and concurrently edited README were not changed by this implementation.

Opt-in per-process JSONL activity logs and per-call `activity_context` distinguish main chat, work session and agent. Highlight recording, pause, reset, history loading and identity selectors operate locally in the browser. Returned identifiers and explicit graph-ID aliases support precise highlighting; ambiguous reads/writes remain table-level, rollback and possible durable effects are reported, and snapshot changes have no inferred author. No SQL/parameters/content are logged beyond identifiers, no database triggers/schema are installed, and chat ancestry is never guessed. Browser and disk retention limits are explicit. This avoids promising lossless auditing or identifying reads made outside instrumented processes.

Validation: all 36 isolated Python/CLI/MCP/HTTP tests passed on Windows, including fixed scopes, arbitrary mappings, evidence, filters, whole-store grouping independent of browser pagination, neighborhood traversal, bounded rows/relationships/value previews, token/origin rejection, read-only database preservation, incremental logs, rollback, transport parity and SQL durability when trace I/O fails. Loopback tests required execution outside the network-restricted sandbox. Chrome checks verified actual rendering, validity colors, evidence text without HTML execution, unsupported/isolated-node views, aggregate counts and drilldown including unspecified-source groups, session and subagent selection, committed insertion appearing live, pause leaving accumulation unchanged while events continue, reset and history restoration; the final checked page had no console warnings/errors. A synthetic custom graph with 10,000 nodes and 20,000 relationships returned a 500-node/975-relationship slice, global counts and 50 boundary relationships in approximately 60 ms on this machine. These are developer checks, not independent review, production host integration, a general performance guarantee or evidence of better agent outcomes. Real host configuration and providing accurate caller identities remain explicit integration work.

## 2026-10-25 — Selectable activities and explicit human-readable caller metadata

User feedback identified a missing timeline click handler and misleading synthetic chat/session/agent choices for database snapshot observations. Activities are now keyboard-accessible buttons selecting an event's own identifiers without modifying accumulated recording; selection survives refresh, and the UI explains table-level-only, off-page/grouped or removed identifiers. A separate control restores accumulation. Snapshot observations retain unknown authorship and are excluded from identity filters, with an explicit explanation when no traced caller data is loaded.

At the user's suggestion, optional `chat_title`, `session_title` and `agent_name` accompany stable IDs. Tool discovery and the portable instructions ask callers to provide known metadata and preserve parent-chat identity across subagents. MCP client name/version comes from initialization when reported; titles and ancestry are never inferred. Filters show readable labels with stable IDs. Existing MCP processes need restarting/reconnection and the browser needs reloading; historical missing metadata cannot be recovered from snapshots.

All 36 isolated tests passed, including CLI/MCP result parity with titles, actual MCP clientInfo propagation, and rejecting invalid label values before writes. Chrome checks confirmed selection of both a node and a relationship, persistence across refresh without accumulated-recording changes, return to accumulation, informative table-only events, readable caller/agent filter labels, exclusion of snapshot placeholders, and the observations-only explanation. The checked page had no console errors/warnings. The skill-creator validator could not start because its Python environment lacks PyYAML; no dependency was installed and that validation remains incomplete. Only synthetic fixtures were exercised; no host integration or Codex chat-title discovery is established.

## 2026-10-25 — Layout follows incremental growth and viewport geometry

The user reported crowded oversized nodes during database construction and a tall layout in a wide window after reload. New nodes had been seeded into a small central spiral without rerunning the layout, while the viewport retained its initial zoom. Full reload happened to trigger layout again; the force layout did not choose an orientation matching the viewport.

The viewer now follows topology growth by default, seeds fresh layouts across the available aspect ratio, resolves remaining node/label collisions, chooses a rigid rotation by viewport fit, and caps automatic fitting at 100%. Bounded logarithmic node sizes and relationship labels on hover/selection reduce clutter; unreadably small overview labels are suppressed until zooming. Rearrange is explicit. Manual pan/zoom/drag/activity focus disables following; incremental placement then preserves existing positions and viewport. Resize and hidden-tab initialization are handled explicitly. The implementation uses the existing Cytoscape core without new libraries.

All 37 tests passed, including real vendored-Cytoscape geometry checks for 1→12→35→65-node growth, node/label separation, frozen manual positions and landscape/portrait orientation. Browser checks confirmed the growing graph had zero overlapping node/label boxes, automatic zoom never exceeded 1, a 65-node fixture fit the wide viewport, and manual positions/pan/zoom survived further growth. A hidden-tab check exposed a missed same-frame visibility transition; tab activation now explicitly completes pending layout rather than relying only on ResizeObserver. Final Chrome checks confirmed hidden-tab recovery, relationship labels on hover, manual wheel zoom disabling following, and no console errors/warnings. These checks use synthetic fixtures, not the user's host data, and establish neither optimal layouts for every topology nor a general performance guarantee.

## 2026-10-25 — Full code graph as the ongoing default

User feedback described an architecture summary presented as a complete code knowledge base despite missing systematic module/class/member coverage. The user requested that agents maintain the full code graph as their normal responsibility. The live instructions now distinguish full source coverage from compact retrieval, require declarations and traversable relationships across project-owned code, and expand existing summary-only stores. The integration guide's repository-crawl prohibition was replaced with initial graph construction and explicit coverage tracking.

The coverage reference defines independent source inventories, qualified symbol identities, per-file declaration and relationship review, explicit exclusions and unresolved targets, resumable construction, and reconciliation of additions, edits, moves, deletions, and affected dependents. Architecture and decisions remain useful graph content. Complete declaration coverage does not imply complete dynamic dependency resolution; graph counts and hashes cannot establish either by themselves. The change uses agent-owned SQL/schema design and existing environment facilities, without adding an analyzer or changing the charter, SQL runtime, or optional starter schema.

Validation: reviewed the instruction/documentation diff and coverage workflow; `git diff --check` passed. The skill-creator validator could not start because its Python environment lacks `yaml` (PyYAML); no dependency was installed or alternative validator substituted. Automated skill validation and behavioral verification in a fresh host session remain unverified. No real host graph was rebuilt by this documentation change, and no completeness or efficiency improvement is claimed as measured.

## 2026-10-25 — Proportional PNG export margins

The user requested background continuation around exported graphs, then chose proportional margins because fixed pixel padding would disappear on large images. PNG export now adds 5% of the original image width on each horizontal side and 5% of its height on each vertical side, rounded up. It copies the original bitmap without scaling onto a larger canvas filled with the same background. Browser image/canvas resources are released after export; errors reach the viewer's existing error display. Existing user exports are not modified.

Browser verification exported a 5,000×246-pixel synthetic graph to 5,500×272 pixels, with 250-pixel horizontal and 13-pixel vertical margins. Pixel comparison confirmed the graph bitmap was unchanged and all four corners matched the opaque graph background. JavaScript syntax and Git whitespace checks passed. This tests export behavior only, using synthetic host data.

## 2026-10-25 — Complete code/knowledge graph with independent layers

The user identified that program entities were stored separately from semantic records and requested one full graph with switchable layers. Built-in read-only projections now combine `records`/`relations` and `code_symbols`/`code_edges`, keeping code, knowledge and scopes in separate ID namespaces. Cross-domain raw/explicit record aliases resolve only when unique. Missing or ambiguous endpoints become clearly marked reference placeholders, preserving stored relationships without inventing declarations. Code detail retrieves original signatures/owners/locations and compatible stored file-review status; evidence cannot attach to an unrelated same-ID code symbol.

All available code, knowledge, cross-layer and reference layers start enabled. Node switches also remove incident edges and hidden-layer paths. Full selection loading is the default, replacing first-page-only rendering; bounded pages remain optional. Complete graphs have explicit node/edge/byte limits that fail visibly rather than silently truncate. Compact overview payloads retain content fingerprints, so signature/detail edits remain observable. In-memory temporary projections/indexes support efficient graph queries without modifying the read-only main file. A persistent read-only data-version watcher detects commits, including active WAL writers, and skips unchanged full snapshots. Large responses use gzip; batch rendering, incremental updates and a linear grid overview support large graphs without a force simulation over every symbol. Small filtered graphs retain normal layouts.

Validation: the 44 SQL/CLI/MCP/viewer tests passed, covering layers independently, cross-links, code-only databases, namespace collisions, ambiguous/unresolved endpoints, original code detail and review state, custom layers, byte/count limits, gzip, result compatibility, database byte preservation, code telemetry, hidden-layer neighborhood exclusion, and cache invalidation while a WAL writer stays open. Optional geometry checks use only an existing Node.js and the bundled Cytoscape. Chrome loaded all 30,512 nodes and 42,007 edges of a synthetic fixture, disabled/restored layers, inspected method detail, grouped/drilled by layer, and refreshed unchanged data without rebuilding. A signature edit changed its fingerprint/highlight while unrelated node objects/positions survived. No console errors/warnings were observed. The final normalized synthetic query took about 2.1 seconds (25.6 MiB JSON / 4 MiB gzip); a fixture with long qualified IDs/scopes remained complete at about 3.5 seconds. These are local developer measurements, not a performance guarantee or semantic coverage claim. No real host store was migrated or changed. README and concurrent website work were left to their owning chat.

## 2026-10-26 — Stable Live controls and persistent row changes

The user reported dropdowns closing under Live and requested database-resident change history with links to affected graph elements. Facet/table/caller selects now retain their DOM elements and unchanged options; changed options wait until a focused select loses focus. The viewer can explicitly install the published format-1 SQLite journal with `--record-changes`. Default inspection remains read-only. Automatic approval review rejected unconditional installation in arbitrary selected databases; the implementation instead uses an explicit CLI opt-in and did not alter any real host database.

Owned transactional triggers record one ordinary-row insert, actual update or deletion per change ID, typed bounded before/after values, keys and supported graph references, including v3 nodes/edges/details/evidence and legacy graph identities. Rollback removes journal entries; no-op updates produce none. History persists across page/server restarts and continues with external ordinary SQLite writers while the viewer is closed. The UI restores recent changes, pages older IDs, highlights selected elements and displays stored values even after deletion. Highlight reset/pause does not erase or suspend the database journal. Trigger events have no invented caller identity. Versioned install/suspend operations preserve history and the base `user_version`; schema gaps, unsupported tables, preview bounds, write/storage cost and SQLite REPLACE/DDL limits are documented. This is not a complete backup or tamper-proof/lossless audit log.

Validation: all 69 current repository tests passed, including 13 isolated journal tests for explicit opt-in/default byte preservation, transaction/savepoint rollback, concurrent writers, bulk statements, no-op suppression, primary-key renames, graph/detail/evidence links, typed previews, pagination byte limits without skipped IDs, cleanup, schema refresh/suspension, ownership collision refusal, legacy IDs and authenticated read-only HTTP inspection. JavaScript syntax and Git whitespace checks passed. Chrome verified an actually opened node-type dropdown remained focused with unchanged options across multiple Live polls; newly added options were deferred until blur. It restored changes after a true page reload, highlighted an existing node, displayed update before/after and deleted-row snapshots, expanded 35 visible changes to 100 then all 131 synthetic changes, and retained history after highlight reset. No browser warnings/errors were observed. Tests used excluded synthetic databases only; no real host recording was enabled. Concurrent README/website work was left untouched.

## 2026-10-26 — Bounded large graph loading and visible refresh failures

The user reported a viewer stuck at Loading graph and approved investigation/fixes after diagnosis. Read-only inspection of the selected host returned SQLite quick_check=ok and schema v3, but graph construction hit the shared five-second deadline. Its complete overview was about 105 MiB of JSON, above the previous 64 MiB limit. Snapshot construction now has a separate 30-second SQLite deadline and a 128 MiB response bound; SQL/table/detail reads keep their five-second limit. Built-in overview fields are selected before Python serialization/byte accounting, while fingerprints still cover omitted details; membership joins materialize graph IDs alone. Full-graph comparisons retain compact fingerprints plus node evidence counts instead of duplicating every row as JSON. Large overviews use straight edges; smaller selections keep curved edges.

Live no longer queues automatic refreshes during a running load or restyles the graph for empty activity responses. Refresh failures pause Live, clear pending retries and retain an explanatory message until manual retry. SQLite deadline errors identify the time limit instead of just saying interrupted; a 90-second browser request deadline also covers response transfer. Rendering progress and full node/edge limits remain explicit.

Validation: all 73 current repository tests passed, including new regressions for compact overview byte accounting without losing long detail/fingerprint changes, and a useful HTTP timeout response followed by a successful request. JavaScript syntax and Git whitespace checks passed. Read-only construction returned all 57,864 nodes and 98,468 relationships in about 5.8 seconds with zero boundary edges; Chrome loaded the full graph, used the large grid/straight-edge overview and reported no console warnings/errors. The observed initial browser refresh took about 21 seconds, so large stores still require loading/rendering time; this is a local measurement, not a performance guarantee. Isolated browser fault injection confirmed one failed request paused Live without an automatic retry, retained the error, and recovered on manual refresh. Empty polls caused zero highlight restyles; a simulated stalled request exercised browser cancellation. The host was opened without recording and was not modified by these checks. README/website changes remain owned by the other chat.

Follow-up review found that unchanged retained edges did not switch curve style across the large/small threshold; curve changes now independently update existing edge data. An isolated browser check also exposed an older journal-enabled draw branch that skipped real graph changes when suppressing duplicate snapshot observations. Only unchanged graphs now take that early return. Synthetic checks confirmed journal-backed changes update the visible node/compact comparison signature and that retained edges switch straight → bezier → straight through large/small selections.

## 2026-10-26 — Progress through browser graph preparation

The user reported a silent delay after downloading the graph and approved visible progress for the remaining work. The viewer now reports preparation, element addition/finalization, component calculation, styling, highlighting, layout and rendering stages with elapsed time. Known item counts show completed/total; opaque Cytoscape operations stay indeterminate. Owned loops yield in batches of 1,500 elements. Incremental union-find replaces Cytoscape components() calls for the loaded graph and component coloring. Connected is reported after computation and bounded render handoff. UI work is serialized; success, exceptions, retries and hidden views release progress/busy state. Synchronous Cytoscape batch finalization/layout can still pause JavaScript, but their named indeterminate stage is painted beforehand. No new runtime assets, routes, dependencies or database writes are required.

Validation: all 74 repository tests passed. The new real-vendored-Cytoscape VM harness covers lifecycle ordering/counts, isolated/disconnected/self-loop/parallel/missing-endpoint components, component colors, highlight context, preserved positions, large/small curve transitions, invalidated endpoints, unchanged snapshots, manual refresh coalescing, queued UI work, hidden-view/render fallbacks and failure cleanup/retry, including cy.add exceptions. Existing layout regressions, JavaScript syntax and Git whitespace checks passed. An isolated browser loaded 24,000 nodes and 42,000 edges, observed intermediate counters and UI heartbeat advances throughout chunked work, and transitioned from Rendering graph to Connected at completion (about 28 seconds locally). No console warnings/errors appeared in that successful load. A later browser check with the graph hidden encountered ERR_NO_BUFFER_SPACE on the activity request, so that additional browser case remains incomplete; hidden-view coverage is automated. The working host database was not opened or modified for these checks. Concurrent README/website work remains untouched.

## 2026-10-26 — Independent panel scrolling

The user requested scrolling inside the filter sidebar and no page-level scrolling. The viewer now uses a viewport-height flex/grid shell with shrinkable grid tracks. Filters, workspace and inspector own their overflow; header and overview stay outside these scroll areas. Responsive inspector rows and stacked small-screen panels retain independent bounded scrolling instead of expanding the document. No JavaScript, server or database behavior changed.

Browser verification on a synthetic fixture checked actual viewports of 1440×900, 900×700, 600×800 and 500×640. Document width/height matched each viewport; the sidebar scrolled to its last content, the workspace could reach its bottom, and window scroll stayed zero. Desktop visual inspection confirmed the graph and panel boundaries. Git whitespace checks passed. No host database was opened; concurrent README/website work remains untouched.

## 2026-10-26 — Single-line header status

The user reported progress messages wrapping in the top-right header. The status now occupies the flexible remaining header width with nowrap/ellipsis; Live and Refresh do not shrink. On small screens the action row gets the full width. All progress, connected and failure messages use one setter that updates both visible text and the native full-text tooltip, keeping ellipsized messages available on hover.

Browser checks on a synthetic fixture at 1440×900, 900×700 and 500×640 confirmed a one-line 18px status, visible controls and no document overflow. The real Cytoscape lifecycle/component/highlight/retry/queue harness, JavaScript syntax and Git whitespace checks passed. No host database or concurrent README/website files were changed.

## 2026-10-26 — Automatic database history with session groups

The user found separate recording/tracing flags and log-directory setup unnecessarily complex, explicitly approved automatic change and agent-activity history in the database, and requested session grouping. The published history extension now has format 2: it upgrades existing format-1 history without changing graph schema v3 or losing entries, adds durable SQL-call events and optional per-change call/actor attribution, and is managed automatically by the viewer and Python/CLI/MCP executor for compatible v3 stores. Generic/empty SQLite files are not force-initialized. `--no-history` / `history=False` provide a process opt-out without erasing saved history or silently removing existing global triggers; legacy recording/JSONL options remain compatible.

Connection-local TEMP attribution/counters distinguish instrumented calls from concurrent external SQLite writers; permanent triggers remain usable without Python callbacks. Setup and completed-call persistence use separate connections so later native last_insert_rowid()/changes() queries retain their meaning. Rollback/savepoints, native partial commits and source affected-row counts remain distinct from bookkeeping. Call-log failures report to stderr without undoing completed SQL; old or external unattributed rows are never assigned to the last known caller. Existing processes need restarting to adopt the new defaults. Caller-supplied chat/agent names remain optional, honest metadata; the tool does not discover platform chat ancestry. A newly created table inside an open native transaction begins tracking after COMMIT, preserving native transaction behavior; that initial population cannot be reconstructed.

The viewer reads recent calls and changes directly from the database, deduplicates optional JSONL copies, and groups loaded actions by chat/session with collapsed headers. Unknown observations remain separate. Expansion shows 50 children at a time; a group can highlight the union of its loaded IDs while individual changes retain before/after inspection. Expansion, selection and focus survive Live updates. Older paging covers both streams, browser history remains bounded to 10,000 events, and counts explicitly describe loaded history. Activity-only writes do not invalidate the normal tracked graph; safe data_version fallback remains for custom/missing/disabled/incomplete journal tracking.

Validation: all 97 repository tests passed, including new automatic persistence, v1 upgrade, opt-out, generic initialization, client/context metadata, native SQL state, concurrent/external writers, transaction/DDL/failure/pagination cases and activity-only cache regressions. The real-app JS harness also verifies session keys, attributed versus unknown changes, independent call/change deduplication, grouped DOM bounds, group/individual highlighting, Live preservation, paging and reset/pause behavior. Browser integration used only a synthetic store: seven calls, 123 row changes, four collapsed groups, older-history restoration, 50→100 child expansion, group union, deleted-row values, and reload persistence all worked. A new read call updated history while preserving the graph snapshot and node objects. Initial browser navigation timed out, but subsequent inspection through the same tool confirmed the page had completed successfully; no console warnings/errors appeared in the completed checks. Skill frontmatter validation could not start because the configured Python lacks PyYAML; no dependency or alternate environment was installed. The narrow instruction/reference edits received manual review. No real host database or client configuration was changed; concurrent README/site/config work remains untouched.

Independent review caught two opt-out regressions: existing trigger bookkeeping inflated affected_rows, and explicit JSONL export was skipped when database recording was off. Connection-local observation of an existing journal now accounts for bookkeeping independently of recording, while user-trigger effects remain included; explicit legacy export also creates its event independently. Both gained regression tests and passed follow-up review. A concurrent committed change raised the large-graph threshold to 10,000; the old 1,601-node harness fixture was updated to 10,001 with the same geometry/yield assertions, without altering that production choice. The final 97-test run and independent reviews passed.

## 2026-11-03 — Preserve documentation structure and key knowledge

The previous ban on redundant documentation could discourage agents from retaining useful requirements and document structure. The skill now treats documentation as a source of truth alongside code and observed behavior, with explicit distinctions between documented requirements, proposals, implementation and observations. Useful source-backed overlap is expected: remember document purposes, meaningful sections, key contracts, constraints, workflows and decision reasons, and preserve disagreements between sources.

The new documentation guide uses existing graph fields for document/section nodes, meaningful relationships and evidence. It covers partial reading, exact terms, source anchors, retrieval and reconciliation after document or implementation changes. Integration, architecture and full-population guidance use the same rules. Whole-document dumping and automatic unrelated indexing remain outside ordinary maintenance; no schema or runtime change is needed.

Validation: instruction/reference review and Git whitespace checks cover this documentation-only change. The standard skill validator could not start because the existing Python environment lacks PyYAML; that check remains unperformed. No dependency was installed, and no runtime behavior or measured retrieval improvement is claimed.

## 2026-11-03 — Scalable background layout and settled zoom styling

A several-thousand-node graph could spend minutes computing its force layout,
while repeated whole-graph style updates made zooming stall. The bundled CoSE
repulsion visits every node pair and offers no spatial approximation option.
Reducing large graphs to one iteration had previously left them close to the
initial grid; restoring 350 iterations exposed that quadratic cost.

Large flat connected regions now use an in-project Barnes–Hut force calculation
with exact relationship springs and the full 350 iterations. Small regions and
compound graphs retain CoSE. No library, served asset, database schema or graph
truncation was added. Existing worker cancellation, locked nodes, component
placement and label-aware collision handling remain part of the layout path.

For more than 2,000 loaded elements, zoom now postpones the full style refresh
until 150 ms of camera inactivity. Native camera motion uses the existing styles
in the meantime; the normal screen clamps and fading return at rest. This accepts
temporary scaling of text and strokes during motion rather than repeatedly
invalidating every geometry and label cache. The final refresh still costs work.

Local synthetic measurements: one native CoSE iteration on a 6,000-node tree took
8.3 seconds. The completed new worker calculation on a 6,000-node tree with hub
links took 15.1 seconds for 350 iterations; median edge length fell from 5,165 to
261 model units. These are different iteration budgets/topologies, not an exact
speedup ratio. In Chrome on 6,000 nodes and 8,997 relationships, the same 20-step
zoom sequence took 43.95 seconds with the old listener and 1.66 seconds with the
settled listener. Style notifications during the gesture fell from 299,970 to
zero, followed by one final graph refresh. Timings are machine-specific;
topology, labels and rendering mode still affect responsiveness.

Validation: the 30-test viewer integration suite and the separate zoom regression
passed, including actual large-worker completion, locks, disconnected/degenerate
layouts, label overlap, cancellation, retries and HTTP assets. The final Chrome
worker check retained 6,000 nodes and 6,351 relationships with finite coordinates
and completed in 17.6 seconds while a 50 ms UI timer advanced 325 times. There were
no console warnings/errors. Independent review passed. Local HTTP tests initially
hit sandbox socket restrictions; the same commands passed outside the sandbox.
Only synthetic fixtures were used, not a private host database. Large compound
graphs still use quadratic CoSE, and no universal timing or visual-quality bound
is claimed.

## 2026-11-03 — Allocate graph space by node count

Small graphs previously inherited the canvas dimensions as their layout bounds,
so enlarging a window spread the same few nodes farther apart. Full layouts now
derive their model-space area from node count and label-aware cell dimensions.
The canvas supplies a preferred aspect ratio, bounded between 1:4 and 4:1;
topology and collision clearance can override that preference. Large spatial
force regions retain their natural spring/repulsion scale. The existing local
collision pass also clears labels after native layouts, whose center-only bounds
and headless label measurements can otherwise leave overlaps.

Small graphs remain compact and camera-centered, with fit capped at normal
100% zoom. Follow graph growth retains automatic fitting, explicit Fit remains
available, and manual camera views and unaffected incremental regions remain
stable. Resizing while following refits existing geometry without relayout.

Real-Cytoscape regressions cover single nodes, three-node and disconnected
graphs, landscape/portrait shapes, unchanged geometry for identical inputs on
double-size canvases, approximate occupied area per node, label clearance,
manual camera preservation and explicit Fit. Actual worker tests cover layout
parity, force density/orientation and completed 6,000-node calculations.
The layout, worker and zoom Node regressions passed. These are geometry and
runtime checks; browser/GPU visual verification remains incomplete because the
configured browser connection timed out. No universal density or timing bound
is claimed for every topology or label set.

## 2026-11-03 — Offer experiments once and persist viewer settings in a file

Browser-origin storage lost visual preferences when the viewer started on a
different allocated port. The first-use dialog now offers GPU rendering and
background layout, explains where to disable each, and remembers either choice.
It appears three seconds after the page-load event without waiting for graph rendering.
The server reads and atomically writes a database-adjacent settings JSON through
the existing authenticated, same-origin API. Graph data stays separate. Keeping
browser storage as the authority was rejected because it cannot follow port or
browser changes. Serialized browser writes preserve toggle order; unsupported
features save their effective off state. File errors remain visible with retry
instead of silently losing settings or replacing invalid content.

Focused backend and shipped-JavaScript tests cover restart/new-port persistence,
both on/off states, prompt acceptance/decline/Escape, startup ordering, rapid
toggles, unavailable features, failed saves/retry, corrupt files, authorization,
atomic replacement failure and concurrent server writers. No rendering speedup
is claimed by these persistence tests. In a real browser with a deliberately
delayed synthetic graph response, the dialog opened 3.002 seconds after the
page-load event while the graph was still loading. Browser toggles wrote both
off states to the file; reload restored them without repeating the offer.
Choosing either offer action during startup explicitly retries an interrupted
graph load even with Live paused; a regression uses the real cancellation and
refresh queue to cover that interaction.

## 2026-11-07 — Review related influences before settling on a solution

Question-driven retrieval could stop after locating the requested mechanism,
leaving related constraints or consumers unexplored. Require a proportional
review of incoming and outgoing relationships around the selected responsibility
and affected implementation, including branches that may challenge the initial
approach before the agent has formulated a question about them. Follow indirect
influences while a concrete task-relevant effect remains plausible, verify
consequential findings against sources, and revise the approach or validation.
Retain material unreviewed candidates and uncertainty; scope-expanding decisions
remain with the user. Exhaustive neighborhood traversal and fixed hop quotas
were rejected because graph proximity alone does not establish task relevance.

The live skill and both CLI/SQL retrieval guides now share this rule. Four
isolated retrieval controls passed before and after the instruction change,
with unchanged lookup counts and returned bytes; these controls exercise
existing transport/fixtures, not agent adoption of the new reasoning rule.
Fresh-agent behavior and practical impact on solution quality remain unmeasured.
