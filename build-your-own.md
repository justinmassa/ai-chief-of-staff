# Build Your Own AI Chief of Staff

A useful AI chief of staff is a control system, not a chatbot. It senses a limited part of the world, records what happened, applies policy, stages work, checks reality, and asks for human judgment at defined boundaries.

Build those properties in order. Each phase below should leave you with a useful smaller system. Do not proceed because the demo looks impressive. Proceed when the current loop is observable, reversible, and trustworthy.

## A few terms

- **Event:** a normalized record that something happened in a source system.
- **Ledger:** a durable record of events, decisions, outputs, and human responses.
- **Source of truth:** the external place where reality can be checked, such as a draft folder, sent folder, calendar, or document store.
- **Policy chokepoint:** the one function or service every write of a given kind must pass through.
- **Canary:** a small check that proves a dependency or automation is actually working.

## Phase 1: One input, one reversible output

### Goal

Build one closed loop that saves real effort without creating external consequences on its own.

Good first loops include:

- A meeting transcript becomes a proposed internal follow-up.
- A selected message becomes a reply draft that a human may send.
- A deliberate voice note becomes a proposed internal task.

Choose one. A reversible output can be rejected or deleted without affecting another person.

### Minimum components

- One input connector, watcher, or scheduled poll.
- A small normalized input record with source, time, and content identity.
- One model call with only the context needed for the decision.
- One output writer that can create a draft or internal proposal, never a send.
- A visible run log with success, refusal, and error states.
- A manual off switch.

### Exit criteria

- A human can trace an output back to the input that caused it.
- Rejecting the output leaves the outside world unchanged.
- A failed model call produces a visible failure, not a plausible default output.
- The loop has an explicit "nothing to do" result.
- The human can stop the loop without editing code.

### Common failure modes

- Starting with a broad inbox or document-store trigger that has no noise boundary.
- Giving the model too little context, then treating its guess as a decision.
- Writing directly to an external channel because the model sounded confident.
- Treating model prose as durable state.
- Building chat, a persona, or an elaborate interface before the loop produces useful work.

### What not to build yet

Do not add more input sources, autonomous sending, a task graph, multi-agent orchestration, or long-term memory. One narrow loop is enough to expose the first real design problems.

## Phase 2: A durable ledger

### Goal

Make the loop remember what it received, decided, produced, and already reported. Restarts and retries should not create duplicate work.

### Minimum components

- An append-only event record.
- A stable event identity and a separate content key for deduplication.
- A pointer back to the source system rather than a copied private body where possible.
- Processing states such as received, started, completed, refused, and failed.
- A link from each output to its source event and decision.
- A response log for human approvals, dismissals, corrections, and comments.
- One writer for each store, plus a backup and restore procedure.

Keep separate ledgers for separate promises. "I fetched this" and "I told the human about this" are different facts.

### Exit criteria

- Replaying the same input does not create a second output.
- A crash between receipt and completion can recover without guessing.
- Every output has a visible chain back to its source event.
- Current state can be rebuilt from the record rather than inferred from log text.
- The system can answer, "Have I already done this?" and "Have I already said this?" separately.

### Common failure modes

- Using filenames, message wording, or titles as the only identity.
- Overwriting current state without preserving the decisions that produced it.
- Letting multiple processes write the same file or queue.
- Combining fetch, process, and notify state in one boolean.
- Retrying forever because no durable record says the work already happened.

### What not to build yet

Do not add semantic search, a memory database, dashboards with their own state, or model-driven policy learning. The ledger is the product of this phase.

## Phase 3: Human review and autonomy tiers

### Goal

Make the human boundary explicit. The system should know what it may do, what it may draft, what needs approval, and what should disappear.

### Minimum components

- A staged-item schema with the proposed deliverable, audience, urgency, reversibility, open questions, and supporting evidence.
- Four tiers: auto-execute, auto-draft, approve, and suppress.
- Deterministic tier floors and ceilings for consequential actions.
- Harness-level denies or tool allowlists for absolute restrictions.
- A review surface with approve, dismiss, and comment actions.
- An append-only response log.
- A policy review process that can both promote and demote item types.

The model proposes. Policy decides. The human remains the authority where the consequences cross the declared boundary.

### Exit criteria

- Every proposed item lands in a named tier for a stated reason.
- The system cannot cross an absolute boundary even if the model ignores its prompt.
- Vague items with no clear audience, evidence, or next action can be suppressed before becoming tasks.
- Human responses are recorded in a form that can support later policy review.
- The review process includes a path to reduce autonomy when dismissal or correction patterns worsen.

### Common failure modes

- Treating prompt text as enforcement.
- Making approval the default for everything and creating a second inbox.
- Promoting autonomy without a demotion path.
- Confusing model confidence with reversibility.
- Allowing a polished draft to hide unresolved questions.

### What not to build yet

Do not automate irreversible actions, automatic policy promotion, relational commitments, or unrestricted tool use. Do not tune for fewer clicks until the response log shows which clicks add no value.

## Phase 4: Reality checks before action

### Goal

Stop trusting the internal record as proof. Check the real world before creating, executing, or closing work.

### Minimum components

- A pre-action "already handled?" check against the relevant source of truth.
- Deterministic evidence gathering from draft, sent, calendar, document, or task systems.
- A deliverable-level matcher for ambiguous cases.
- Separate outcomes for completed, draft exists, not found, uncertain, and system error.
- A reconciler that compares open records with reality.
- Shadow mode that runs the reconciler's full logic without mutating state.

Use code to gather evidence and a model only for the ambiguous judgment. A shared recipient or similar title is not proof that two deliverables are the same.

### Exit criteria

- Existing drafts or completed work are surfaced instead of recreated.
- A source-system match requires evidence about the deliverable itself.
- Uncertain evidence becomes a question, not an automatic correction.
- A model or connector failure becomes a system fault, not a human confirmation task.
- Shadow verdicts have been compared with reality before state mutation is enabled.

### Common failure modes

- Assuming an open task means the work is still open.
- Inferring completion from age, recipient, or status labels.
- Running a reality check only after a duplicate has already been created.
- Auto-closing from a model verdict before shadow review.
- Formatting judge failures as a list of questions for the human.

### What not to build yet

Do not add broad auto-archiving, universal connectors, or autonomous correction across every store. Start with the source of truth for your one loop and expand only when each new probe has clear evidence rules.

## Phase 5: Policy chokepoints

### Goal

Make important policies systemic. Every task creation and every notification should pass through one gated interface.

### Minimum components

For task creation:

- One task-creation interface that every human, job, and agent must use.
- A stable identity check for once-ever work.
- A cheap similarity prefilter.
- A model matcher only for the ambiguous band.
- An annotate-existing outcome that preserves new context without creating a duplicate.

For notifications:

- One notification interface.
- A registry that maps each source to an attention lane.
- Content-key repeat suppression.
- Per-source limits and a system-wide flood backstop.
- Digest routing for lower-priority and unknown sources.
- Separate human-facing, dashboard, and repair-log surfaces.

### Exit criteria

- A repository search and tests show no remaining raw task-write or message-send bypasses.
- New producers cannot emit until they use the shared interface.
- Rewording a message does not bypass repeat suppression.
- Unknown notification sources fall to a safe, low-attention lane.
- A policy change at the chokepoint affects all producers without editing each one.

### Common failure modes

- Building a good gate in front of only one creation path.
- Deduplicating exact text instead of the thing the message is about.
- Giving each producer its own urgency rules.
- Sending raw repair output to a person.
- Adding more producers faster than the shared interfaces gain coverage.

### What not to build yet

Do not build bespoke gates per workflow, a complex message broker, or adaptive notification optimization. Coverage and one-door enforcement matter more than sophistication.

## Phase 6: Alarms and reconciliation

### Goal

Make silent failure visible without turning every fault into human work. Prove that the system is running, deployed, and telling the truth about its own state.

### Minimum components

- A canary for each shared dependency that can silently disable multiple workflows.
- Heartbeat or freshness checks for scheduled and always-on jobs.
- A fleet-truth check that compares declared, installed, loaded, and recently exercised jobs.
- Deployment-state verification separate from tests and merge status.
- One system-fault path that aggregates repeated component errors.
- Recovery notices that fire once.
- A repair lane for logs and machine-owned remediation.
- Periodic reconciliation between ledger state and source-system reality.

### Exit criteria

- A deliberately broken shared dependency produces one useful alarm.
- A missing or unloaded job is detected even when no user-facing item is lost immediately.
- Healthy checks stay silent.
- Repeated per-item failures collapse into one system fault.
- Recovery is recorded and announced once.
- A merged but inactive change can be distinguished from a live deployment.
- Reconciliation changes are logged and reversible.

### Common failure modes

- Trusting a job to report its own absence.
- Treating passing tests or a merged branch as proof of deployment.
- Allowing fail-closed behavior without an alarm.
- Turning each failed item into a human task.
- Leaving dry-run flags, temporary jobs, or buffers with no activation check.
- Paging on healthy state until the human learns to ignore the channel.

### What not to build yet

Do not start with a general observability platform or broad autonomous repair. Simple canaries, freshness records, and one repair lane are enough to expose the real failure classes first.

## Phase 7: Memory and provenance

### Goal

Add operational memory only after the action loop can be trusted. Memory should preserve useful context without capturing everything or inventing answers.

### Minimum components

- Source-specific sensors with explicit capture rules and denylists.
- An append-only event schema with stable identity and typed, pointer-only source locators.
- Input filters that reject noise before it enters durable memory.
- A distillation pass that produces typed facts, daily narratives, and entity dossiers.
- Durable file-based memory as the authority.
- A rebuildable ranked full-text index as a cache.
- Fact identifiers and resolvable narrative citations.
- Retention classes based on whether the source can be recovered elsewhere.
- Feedback-loop prevention that excludes the assistant's own outputs and machine-authored messages.
- Retrieval that refuses in code when no context is found.
- A curator that can archive and consolidate memory inside a guarded boundary but cannot create automations or skills.

### Exit criteria

- A retrieved answer shows which durable facts and retained events informed it.
- Citation markers that do not resolve are rejected or removed.
- An empty retrieval result returns a refusal without a model call.
- Deleting the search index and rebuilding it loses no authoritative memory.
- Denied sources are skipped before their content is fetched or persisted.
- Self-primary events remain available; externally recoverable events follow the declared retention window.
- The system's own notifications cannot return as evidence about the outside world.

### Common failure modes

- Capturing everything and trying to filter after memory has been written.
- Treating a vector or full-text index as the source of truth.
- Treating a resolvable citation as proof that the narrative claim is true.
- Pruning every raw event on the same schedule regardless of provenance.
- Adding memory before deduplication, review, and alarms work.
- Letting assistant output feed back into sensors as new facts.
- Allowing a curator to build new behavior from observed patterns without human review.

### What not to build yet

Do not claim semantic citation verification, automatic live source re-fetch, complete personal history, autonomous skill creation, or universal cross-system memory. Build honest retrieval over a narrow, governed corpus.

## The build order is the design

The sequence is deliberate:

1. A reversible loop proves there is useful work.
2. A ledger makes the loop durable.
3. Trust tiers define who decides.
4. Reality checks prevent duplicate and stale work.
5. Chokepoints make policy universal.
6. Alarms make failure visible.
7. Memory compounds only after the underlying operations deserve to be remembered.

If an earlier phase is still unreliable, adding a later phase amplifies the problem. A broader assistant is not a substitute for a smaller system that can explain what it saw, what it decided, what it did, and how it knows.
