# Public Documentation Audit

Audit date: 2026-07-10

Public baseline: commit `b14b243`

Scope: `README.md`, `architecture.md`, `design-principles.md`, `evolution.md`, `history.md`, `sensorium.md`, and `war-stories.md`

This report compares the public blueprint with current private implementation evidence, operating documentation, change history, focused tests, and installed-job state. Evidence is intentionally described only by class. No private implementation excerpts, credentials, identifiers, infrastructure details, source content, or identifying examples are included.

## Verdicts

- **CURRENT**: matches current behavior, or is clearly presented as a dated historical claim.
- **STALE**: no longer describes the current system or lacks a date that would make its historical scope clear.
- **DESIGNED_NOT_LIVE**: remains a design, policy, or roadmap item and must not read as observed production behavior.
- **REMOVE_PRIVATE**: reveals operational or identifying detail that is not needed to teach the public lesson.

## Executive summary

The public package remains directionally accurate, but it mixes three different things: a dated retrospective, current production behavior, and planned work. The most important update is not a wholesale rewrite. It is a clear status boundary.

The audit grouped related statements into 83 verifiable claim groups across the seven public Markdown documents.

| Verdict | Claim groups |
|---|---:|
| CURRENT | 29 |
| STALE | 41 |
| DESIGNED_NOT_LIVE | 5 |
| REMOVE_PRIVATE | 8 |

The highest-priority corrections are:

1. Present the notification policy chokepoint, trust-demotion loop, fleet-truth check, and several briefing surfaces as live capabilities, not future work.
2. Date all fast-moving counts and schedules. Do not mix a historical snapshot with current totals.
3. Rewrite `evolution.md` as "shipped since the retrospective" and "still open."
4. Update `sensorium.md` for the current sensor set, class-based retention, provenance, citation limits, messaging privacy, and feedback-loop prevention.
5. Preserve `history.md` as a dated record instead of silently refreshing its historical numbers.
6. Remove indirect identification risk and unnecessary security mechanics from `war-stories.md`.
7. Require a package-wide release check for claims such as "now," "always," "never," and "all."

## Claim inventory

Each claim row records the public file and location, a primary claim type, the claim being tested, the evidence needed and reviewed, a verdict, and the recommended correction. The primary claim type appears in square brackets at the start of the claim. Types are `behavior`, `count`, `schedule`, `status`, `architecture`, `policy`, `security`, `privacy`, `retention`, `command`, and `roadmap`. Evidence entries name only sanitized evidence classes. Recommended corrections intentionally avoid private values and implementation detail.

### `README.md`

| Location | Claim type and claim | Verdict | Evidence needed and reviewed | Recommended correction |
|---|---|---|---|---|
| Line 5 | `[privacy]` Direct operator, company, and assistant names | REMOVE_PRIVATE | Package naming inventory and public-release approval | Replace direct names with generic role labels unless each public identity is explicitly approved. Apply the same convention across prose and diagrams. |
| Lines 5 and 30 | `[status]` Production age and the age of the metric snapshot | CURRENT | Dated architecture overview | Keep, but date the metric block so the age does not drift. |
| Line 11 | `[behavior]` Transcript pickup, deduplication, calendar matching, and single-call classification | CURRENT | Ingestion flow and watcher inventory | Keep. If concurrency is described, say processing is serialized. |
| Lines 14-15 | `[behavior]` Local task desk and rapid chat polling | CURRENT | Daemon inventory and task lifecycle | Keep. |
| Line 16 | `[status]` Brief and digest inventory | STALE | Installed-job state and activation history | Add the live morning, pre-meeting, priority-audit, and pipeline briefing surfaces. Separate enabled from observed delivery. |
| Line 24 | `[policy]` Response data promotes consistently approved item types | STALE | Trust-report and demotion-flow evidence | Describe the loop in both directions: evidence can promote or demote an item type. |
| Lines 34-43 | `[count]` System metrics | STALE | Reproducible repository, test, ledger, and job counts | Replace with one dated, reproducible snapshot. Do not combine incompatible counting methods. |
| Line 41 | `[count]` Laptop and secondary-machine job totals | STALE | Installed and loaded job state | Replace with a dated locally verified count. Track the secondary machine separately unless it is checked at release time. |
| Line 42 | `[architecture]` Model-tier responsibilities | STALE | Current call-site inventory | Keep the tiering idea, but describe roles without pinning the page to fast-moving model versions. |
| Line 43 | `[behavior]` No marginal metered model-call cost | CURRENT | Active LLM integration inventory | Narrow to the active production path. Do not claim that no credential or legacy integration exists anywhere. |
| Lines 54-58 | `[privacy]` Package-wide names-only anonymization assurance | STALE | Cross-package direct and indirect identification review | Replace the assurance with a broader release standard. Use generic roles and generalize distinctive subjects, amounts, timing, and sequences, not only names. |

### `architecture.md`

| Location | Claim type and claim | Verdict | Evidence needed and reviewed | Recommended correction |
|---|---|---|---|---|
| Line 3 | `[count]` Script count | STALE | Tracked-file inventory | Use a dated count with a defined method, or use a rounded description. |
| Lines 9-18 | `[count]` Topology and scheduled-job count | STALE | Installed and loaded job state | Replace the fixed count with a dated snapshot or "dozens." Add the memory subsystem and fleet-truth check. |
| Lines 42-43 | `[architecture]` Webhook health stub and two bot roles | CURRENT | Daemon inventory | Keep at the current abstraction level. |
| Line 44 | `[security]` Authentication lifetime and subprocess injection mechanics | REMOVE_PRIVATE | Authentication architecture | Replace with a general statement that model calls use authenticated command-line sessions. |
| Lines 54-72 | `[behavior]` Transcript-ingestion mechanics | CURRENT | Ingestion flow, deduplication store, and watcher behavior | Keep. Replace "isolated" with "serialized" if exact concurrency matters. |
| Lines 81-92 | `[policy]` Builder-reviewer split, deterministic safety rules, and promotion threshold | CURRENT | Debrief pipeline and trust-report evidence | Keep the architecture, remove volatile counts, and add the demotion branch. |
| Line 88 | `[count]` Response-ledger total | STALE | Current ledger count | Remove the count or label it as a dated snapshot. |
| Line 99 | `[status]` Dismissal evidence is only "driving work" toward demotion | STALE | Live demotion consumer | State that qualifying item types now route to lower-interruption suggestions. |
| Lines 107-137 | `[architecture]` Multiple creation paths use one task gate | CURRENT | Shared task-creation wrapper and operating rules | Keep. Relabel the diagrammed sources as examples unless every source is shown. |
| Lines 142-156 | `[status]` Notification chokepoint is a target design | STALE | Shared sender, policy registry, repeat ledger, and change history | Rewrite as live behavior: one sender, source policy, repeat suppression, budget enforcement, and digest fallback. |
| Line 147 | `[policy]` One fixed real-time interrupt budget | STALE | Current notification policy | Distinguish the product target from deterministic source budgets and the system-wide flood ceiling. Do not publish private values. |
| Line 157 | `[behavior]` One model prompt is the interrupt bar for all notifications | CURRENT | Email attention gate and shared sender | Clarify that model judgment applies to candidate email attention; deterministic policy governs notification lane, repeats, and budgets. |
| Lines 167-193 | `[schedule]` Daily schedule | STALE | Installed-job state and fleet verification | Regenerate the table from current installed state, add current brief and fleet checks, and remove retired work. |
| Lines 171 and 186 | `[schedule]` Retired context-refresh job is scheduled | STALE | Retirement record and current job inventory | Remove it. Current flows obtain live context through other paths. |
| Lines 173 and 187 | `[schedule]` Hourly desk review also runs reconciliation | STALE | Desk-review flow and dedicated reconciler state | Show reconciliation as its own job so one long pass cannot starve the review cycle. |
| Line 192 | `[schedule]` Weekly preview schedule | STALE | Installed schedule | Update from installed state at release time and preserve the operating guard. |
| Lines 201-205 | `[count]` Task and state-file counts | STALE | Current ledger and state inventory | Date and define the counts, or replace them with rounded magnitudes. Treat memory-subsystem state separately. |
| Missing | `[architecture]` Daily fleet truth | STALE | Fleet canary and installed state | Add a section explaining that declared, installed, loaded, and recently exercised jobs are reconciled, with silence when clean. |

### `design-principles.md`

| Location | Claim type and claim | Verdict | Evidence needed and reviewed | Recommended correction |
|---|---|---|---|---|
| Line 11 | `[status]` A high-dismissal type remains pinned at approval pending a future fix | STALE | Live demotion path | Replace with the shipped result and retain the evidence-based policy rationale. |
| Lines 13-15 | `[policy]` Promotion exists, but demotion is only a roadmap item | STALE | Trust report and live demotion consumer | Describe promotion and demotion as two halves of one evidence loop. |
| Line 37 | `[status]` Notification chokepoint is planned | STALE | Live sender policy and volume reporting | Change to present tense and mention the live reporting loop. |
| Line 49 | `[behavior]` Daily task reconciliation and evidence threshold | CURRENT | Dedicated reconciler state | Keep, optionally noting that it runs independently from hourly review. |
| Line 61 | `[behavior]` Notify-once generalizes through the chokepoint | CURRENT | Content-key ledger and source registry | Keep and use present tense. |
| Lines 69-75 | `[status]` Reconciler graduated from shadow mode | CURRENT | Reconciler mode history | Keep as dated historical evidence. |
| Line 97 | `[security]` Harness enforcement is still moving down the stack | STALE | Current execution postures and safety rules | State that harness-enforced restrictions shipped and remain effective in unattended execution. Remove invocation flags, bypass mechanics, command-level deny details, and session-specific security posture from the public explanation. |
| Lines 117-123 | `[architecture]` One task-creation chokepoint | CURRENT | Shared wrapper and task gate | Keep. |
| Lines 131-133 | `[status]` Noisy Drive sensor remains off | STALE | Current sensor inventory and activation history | Preserve the incident, then add that a content-diff replacement with filtering and per-item cursors is live. |

### `evolution.md`

| Location | Claim type and claim | Verdict | Evidence needed and reviewed | Recommended correction |
|---|---|---|---|---|
| Line 9 | `[status]` Demotion is only flagged | STALE | Live demotion path | Move to a shipped section. |
| Line 13 | `[architecture]` Notification policy is scattered while the task gate is singular | STALE | Live notification registry and task gate | State that both chokepoints are live. Avoid volatile source counts. |
| Lines 17-20 | `[roadmap]` Notification chokepoint is next | STALE | Shared sender, policy registry, repeat ledger, and reporting | Move to "shipped since the retrospective" and summarize the capability. |
| Lines 21-23 | `[security]` First wave of harness enforcement shipped | CURRENT | Current execution postures | Keep only the public lesson that safety rules are enforced below the prompt and hold in unattended execution. Remove invocation flags, bypass mechanics, exact denied commands, and per-session security configuration. |
| Lines 25-27 | `[roadmap]` Schema-validated debrief output | DESIGNED_NOT_LIVE | Current debrief parsing behavior | Keep under "still open." Do not imply the model boundary is schema-enforced. |
| Lines 29-31 | `[roadmap]` Packaged desk skill | DESIGNED_NOT_LIVE | Current skill inventory and operating instructions | Keep under "still open." |
| Lines 33-35 | `[roadmap]` Cloud scheduling is wholly deferred | STALE | Current scheduling inventory | Describe partial adoption and keep broader lid-closed migration as open work. |
| Lines 41-45 | `[architecture]` The deterministic Python backbone should be retained rather than rewritten as agents | CURRENT | Current system inventory, failure analysis, and retrospective decision | Keep as a deliberate non-goal. Remove universal claims about every failure and teach the narrower principle that deterministic orchestration remains appropriate where no judgment is required. |
| Lines 47-51 | `[architecture]` The pinned upstream task tool should not be upgraded yet | CURRENT | Recorded pin rationale, compatibility audit, and current dependency use | Keep the reversible "not now" decision and its exit condition. Do not publish the private pin, backup location, or internal compatibility details. |
| Line 49 | `[count]` Upstream commit distance, change velocity, and feature totals | STALE | Reproducible upstream history as of the publication date | Remove the volatile numbers or date and source them from public upstream history. They are not needed to support the upgrade decision. |
| Line 55 | `[roadmap]` Runtime-editable policy is entirely future work | STALE | Live runtime-editable notification policy | State that this phase has started and identify the remaining scattered policies as the next target. |

### `history.md`

| Location | Claim type and claim | Verdict | Evidence needed and reviewed | Recommended correction |
|---|---|---|---|---|
| Lines 5-20 | `[count]` Monthly metrics through the early-July retrospective | CURRENT | Historical ledgers and retrospective | Label the entire table as a closed snapshot and define each metric. Do not refresh individual cells. |
| Line 42 | `[behavior]` Meetings stopped producing tasks | STALE | Current debrief and task-creation flows | Say generic meeting action extraction was retired, while selected reviewed follow-through may still be staged. |
| Lines 54 and 113-114 | `[status]` Three briefs never switched on or never lived | STALE | Activation history and installed-job state | Preserve the dry-run incident in past tense, then add an activation postscript. Do not claim normal delivery until observed. |
| Lines 60-62 | `[status]` Early July is the current era | STALE | Post-retrospective change history | Freeze the era through the retrospective date and add a compact post-snapshot note. |
| Line 70 | `[status]` Demotion is roadmap, not code | STALE | Live trust-demotion flow | Make it historical and record that demotion later shipped. |
| Line 82 | `[policy]` Every retrospective opens with an activation audit | DESIGNED_NOT_LIVE | Retrospective policy and dark-feature inventory | Describe it as a requirement for the next retrospective until the ritual is observed. |
| Line 90 | `[policy]` The machine-human boundary held as one absolute for five months | STALE | Current autonomy and send-authority controls | Narrow the claim to durable boundaries: human send authority, human certification of relational commitments, and reversible automation. |
| Lines 134-138 | `[roadmap]` Future agenda includes activation and demotion | STALE | Current activation and demotion state | Convert the roadmap into a dated scorecard with done, active, and still-open labels. |
| Lines 141-147 | `[status]` Memory-system origin story | CURRENT | Current architecture and implementation status | Keep as a dated initial-deployment epilogue and link to current capabilities. |

### `sensorium.md`

| Location | Claim type and claim | Verdict | Evidence needed and reviewed | Recommended correction |
|---|---|---|---|---|
| Lines 11-16 and 34-40 | `[architecture]` Sensor inventory includes only the original sources | STALE | Current architecture, job state, and focused tests | Add the live content-diff, messaging, and agent-session sensor classes. Show the unified-messaging adapter as a stub. |
| Lines 17 and 50 | `[security]` Bearer-token storage mechanics | REMOVE_PRIVATE | Receiver security architecture and deployment review | Replace with "the local receiver is authenticated and network-restricted." Remove secret type, storage location, uniqueness claims, and service-configuration detail. |
| Line 64 | `[count]` Fixed scheduled-job count | STALE | Current installed memory-subsystem jobs | Prefer a capability description. If a count is retained, regenerate and date it. |
| Line 64 | `[privacy]` Exact seed dates and counts | REMOVE_PRIVATE | Deployment history | Replace with a general statement that a limited backfill seeded memory before go-live. |
| Line 65 | `[status]` Drive activity sensor is benched | STALE | Current content-diff sensor state | Explain that the noisy first design was replaced by a filtered content-diff sensor. |
| Line 66 | `[status]` Messaging sensors are stubs or lack a source | STALE | Current messaging sensor state | Distinguish the live provider-specific collectors from the remaining stub and deferred provider. |
| Missing | `[architecture]` Typed source locators | CURRENT | Provenance component, emission guard, and focused tests | Add pointer-only provenance. Facts retain supporting event references; copied source bodies do not become locators. |
| Missing | `[behavior]` Daily narrative citations | CURRENT | Citation guard and distiller integration | Add durable fact references and explain that unresolved markers are removed. |
| Missing | `[behavior]` Semantic citation verification | DESIGNED_NOT_LIVE | Current citation guard behavior | Say references are checked for resolvability. Do not claim semantic proof. |
| Lines 19, 37, and 49 | `[retention]` All raw events expire after one fixed period | STALE | Retention classifier and focused tests | Replace with provenance-based classes: externally recoverable events can expire; self-primary events persist. |
| Missing | `[retention]` Locator durability after event pruning | DESIGNED_NOT_LIVE | Source lookup and retention behavior | Do not claim end-to-end re-fetch. Flag long-term locator preservation as follow-up work. |
| Lines 46-51 | `[privacy]` Browser privacy controls | CURRENT | Browser privacy and source-gating tests | Keep, then add messaging privacy separately. |
| Missing | `[privacy]` Messaging deny rules | CURRENT | Shared deny rules and focused tests | State that denied conversations are skipped before history is fetched and only aggregate skip counts are logged. |
| Missing | `[privacy]` Messaging feedback-loop prevention | CURRENT | Collector filters and notification deduplication | Add the boundary: assistant-operated spaces are excluded, bot-authored content is filtered, and repeated notices use stable keys. |
| Lines 28-29 and 39-40 | `[architecture]` Rebuildable full-text retrieval over file memory | CURRENT | Index builder, search behavior, and retrieval tests | Keep. Describe it as ranked full-text retrieval, not semantic or vector search. |
| Line 40 | `[command]` `ask` answers with enforced citations | CURRENT | Retrieval command and focused tests | Narrow to citation instructions plus a printed retrieval-source list. Do not imply answer-level citation validation. |
| Line 40 | `[command]` Empty retrieval avoids a model call | CURRENT | Empty-result test | Keep. Clarify that nonempty but insufficient context still relies on model judgment. |
| Lines 30 and 57 | `[security]` No curator-related write can land outside memory data | STALE | Curator path guard and notification integration | Narrow to memory mutations. Outbound notices use the shared notification service. |
| Line 57 | `[behavior]` Curator archives rather than destroys facts | CURRENT | Curator behavior and focused tests | Keep. |
| Line 58 | `[policy]` Repeated procedures yield skill suggestions, never skill files | CURRENT | Curator behavior and integration tests | Keep. Describe the frequency threshold as policy, not a hard invariant. |

### `war-stories.md`

| Location | Claim type and claim | Verdict | Evidence needed and reviewed | Recommended correction |
|---|---|---|---|---|
| Line 3 | `[privacy]` Replacing direct names makes every remaining detail safe | REMOVE_PRIVATE | Indirect-identification review | Replace with a stronger standard that also generalizes commercially sensitive details and unique sequences. |
| Lines 13-17 | `[security]` Exact outage sequence and credential mechanics | REMOVE_PRIVATE | Current failure-handling architecture | Keep the fail-open lesson and independent health check. Remove timing, credential handling, and alert mechanics. |
| Lines 73-77 | `[privacy]` Specialized client topic and exact interaction sequence | REMOVE_PRIVATE | Duplicate-draft safeguard | Generalize to a complex follow-up and retain only the duplicate-work lesson. |
| Lines 97-101 | `[privacy]` Exact monetary variants and detailed event timing | REMOVE_PRIVATE | Shared task-gate evidence | Replace with equivalent numeric phrasing and remove fine-grained timing. |
| Line 101 | `[architecture]` One gated task entrance shipped | CURRENT | Shared task wrapper and implementation checks | Keep as a current invariant, dated to this audit. |

## Pattern findings

### 1. Snapshot language is the dominant drift pattern

Counts, system age, schedules, job totals, test totals, and words such as "now" or "new" age quickly. The package should use one of three treatments:

- a closed historical snapshot with an as-of date and counting method;
- a current capability description without volatile totals;
- a mechanically regenerated value checked during release.

### 2. Roadmap statements survived after the work shipped

The notification chokepoint, trust demotion, fleet truth, several brief surfaces, Drive content-diff sensing, and messaging sensing all advanced after the retrospective. `evolution.md` and historical incident endings did not move with them.

### 3. Enabled, installed, and observed are treated as synonyms

They are not. A feature can be implemented, installed, enabled, guarded from delivery, or observed in normal production. Public status should state which level has evidence.

### 4. Absolute wording exceeds the evidence

Claims using "all," "always," "never," "zero," or "nothing" often hide a boundary. Examples include credential paths, meeting-generated tasks, citation verification, curator writes, and privacy assurances.

### 5. Exact incident detail creates indirect identification risk

Replacing names is insufficient when a story retains a distinctive subject, amount, timestamp, or behavioral sequence. Public incidents should preserve the failure pattern, consequence class, correction, and principle, while generalizing fingerprints.

### 6. Diagrams lag prose and implementation

The topology, notification flow, task-source diagram, daily schedule, and memory pipeline each omit current components or present a target as live. Diagrams need the same status labels and release checks as prose.

## Required-concept coverage

### Existing claims that need correction

| Concept required for the refresh | Audit result | Public-doc action |
|---|---|---|
| Notification policy chokepoint | CURRENT but described as future work | Rewrite as live shared policy with deterministic fallback. |
| Live briefing surfaces | CURRENT but incomplete | Add the active surfaces and distinguish activation from observed delivery. |
| Trust demotion loop | CURRENT but described as roadmap | Document the evidence-driven demotion branch. |
| Messaging sensors | CURRENT but absent or stale | Add live provider-specific collectors and identify the remaining stub. |
| Drive content-diff sensing | CURRENT but described as benched | Update the incident ending and current sensor inventory. |
| Retention classes | CURRENT but contradicted by a blanket rule | Replace one cutoff for everything with externally recoverable and self-primary classes. |

### Concepts absent from the public docs

Absence is a coverage finding, not a verdict on an existing public claim.

| Concept required for the refresh | Current evidence status | Public-doc action |
|---|---|---|
| Global interrupt ceiling | Current private policy confirms a flood backstop | Explain that the backstop exists without publishing its private setting. |
| Fleet-truth verification | Current canary and installed-job evidence confirm the behavior | Add reconciliation of declared, installed, loaded, and recently exercised jobs. |
| Email obligation tracking | Not established by the completed audit evidence | Hold for human review before making a public claim. |
| Provenance | Current component and focused-test evidence confirm pointer-only provenance | Add typed source locators and fact-to-event support links. |
| Citation guards | Current integration and focused-test evidence confirm resolvability checks only | Document the semantic-verification limit. |
| Privacy deny rules | Current messaging implementation and focused tests confirm pre-fetch denial | Add pre-fetch deny behavior and aggregate-only logging. |
| Feedback-loop prevention | CURRENT but absent | Add excluded assistant spaces, bot filtering, and stable notification keys. |

## Coverage gaps for Tasks 2 through 6

### Task 2: Current system and architecture

- Refresh the `README.md` capability list and date its metrics.
- Update topology, notification, task-source, and daily-rhythm diagrams.
- Add fleet truth and remove retired jobs.
- Generalize authentication and cost claims.

### Task 3: Principles and evolution

- Update incident endings for shipped demotion and content-diff sensing.
- Change future-tense chokepoint and harness language to current state.
- Split shipped work from still-open structured output, desk-skill, and broader cloud-scheduling work.

### Task 4: Memory subsystem

- Refresh the sensor inventory and honest-status section.
- Add provenance, citation boundaries, messaging privacy, retention classes, and feedback-loop prevention.
- Narrow retrieval, source lookup, and curator write-boundary claims to what tests enforce.

### Task 5: Historical narrative and privacy

- Freeze the retrospective as a dated snapshot.
- Add a compact post-snapshot scorecard.
- Generalize identifying incident details and shorten repetitive incident coverage.
- Preserve only durable human-control boundaries as absolutes.

### Task 6: Package consistency and release gate

- Reconcile totals and dates across Markdown and presentation artifacts.
- Remove any public live-demo path that can expose private source content.
- Check every "current," "now," "new," "never," "always," "all," and "zero" claim.
- Verify that designed, enabled, installed, and observed-in-production are labeled separately.
- Run a final indirect-identification and security-detail review.

## Human-review queue

- Confirm the first normal delivery of newly activated briefing surfaces after operating guards clear. Until then, say "enabled," not "observed in normal delivery."
- Decide whether email obligation tracking is a current public capability, a private-only mechanism, or future work. The completed evidence reports do not support a safe public claim.
- Recheck secondary-machine jobs before publishing any cross-machine total.
- Choose one metrics methodology for test counts, transcripts, tasks, messages, scripts, and lines of code.
- Confirm whether any cloud-scheduled workflow has been observed in normal operation rather than merely configured.
- Do not claim semantic citation verification. Current evidence supports reference existence and resolvability only.
- Resolve the long-term provenance gap created when an externally backed event expires before claiming durable source re-fetch.
- Review every historical incident for indirect identifiers after edits, including distinctive amounts, subject matter, timing, and sequences.
- Use only pre-reviewed, anonymized material or a dedicated public corpus for demonstrations.

## Release gate

Before publication:

- every current-state claim has a date or a repeatable verification method;
- every roadmap claim is labeled designed, enabled, installed, or observed;
- every fast-moving total is reconciled across the package;
- every diagram matches the prose status boundary;
- no authentication mechanics, infrastructure details, private identifiers, source content, or identifying incident fingerprints remain;
- no live demonstration can query private memory;
- Markdown validation and whitespace checks pass.
