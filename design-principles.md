# Design Principles

These rules describe how the system earns trust, limits failure, and stays aligned with reality. Each rule states why it exists, how to apply it, and the historical evidence that shaped it. The evidence explains the design. The [current architecture](architecture.md) defines what is live.

## 1. Trust moves with evidence

**Rule.** Increase or reduce autonomy from observed human responses, not from confidence in the design.

**Why.** A one-way promotion ladder turns autonomy into a ratchet. Approval, correction, and rejection data should all change how a class of work is handled.

**Apply it.** Start new capabilities at the least autonomous useful tier. Log the human response. Promote consistently accepted work, demote consistently rejected work, and keep consequential changes subject to human review.

**Evidence.** Repeated acceptance promoted routine internal updates. Repeated rejection later moved an unhelpful class away from task creation. Both directions are shipped parts of the trust loop. See the [historical evidence appendix](war-stories.md).

## 2. Choose failure posture from recoverability

**Rule.** Decide whether a component holds or passes work by asking which failure can be recovered later.

**Why.** There is no universal safe default. A held item may remain available for later review, while an unnecessary interruption cannot be taken back.

**Apply it.** Name the cost of false passage and false suppression. Choose the lower-cost failure. Pair any quiet hold with an independent health signal.

**Evidence.** An attention filter once passed routine noise when its judgment step was unavailable. The lasting correction was to hold recoverable items and report the component failure separately.

## 3. Every automation must prove that it is working

**Rule.** An automation is incomplete until the system can distinguish healthy silence from failure.

**Why.** Scheduled work, deployed code, and declared configuration can drift apart without visible symptoms.

**Apply it.** Give each critical loop a health check for its own failure mode. Verify that declared, installed, active, and recently exercised state agree. Report systemic faults once, not as a pile of item-level work.

**Evidence.** Silent workers, inactive delivery paths, and code that was merged but not running produced the same lesson. Health checks now cover both component operation and fleet state.

## 4. Verify reality before acting

**Rule.** Treat internal state as a claim and external evidence as the source of truth.

**Why.** A human may complete work outside the system. Acting from a stale record creates duplicate or contradictory work.

**Apply it.** Check the relevant external system before creating or executing consequential work. Gather evidence with deterministic code where possible. Use model judgment only for semantic comparison, and ask the human when evidence is insufficient.

**Evidence.** An external deliverable was once created again because the task record still appeared open. A shared reality check now protects both task creation and execution.

## 5. Put policy at one entrance

**Rule.** If a policy must apply to every write, every writer must pass through one controlled entrance.

**Why.** A reliable gate on one path does not create a reliable system when other paths can bypass it.

**Apply it.** Centralize task creation and notification. Apply validation, duplicate checks, source policy, repeat suppression, and budgets inside the shared entrances. Treat direct writes around those entrances as design defects.

**Evidence.** Duplicate work persisted until task creation moved behind one gate. Notification policy later followed the same pattern. Both chokepoints are shipped.

## 6. Recurring outputs need memory

**Rule.** A recurring process must remember what it has already reported.

**Why.** Repeating an unresolved truth on every run turns accurate output into noise.

**Apply it.** Track announcements by stable content key. Announce a new item once, then use a deliberate reminder or digest policy. Keep repeat handling inside the shared notification entrance.

**Evidence.** A small unresolved set was once announced many times because the producer had no notification memory. A content-keyed ledger became the lasting control.

## 7. Validate in shadow before changing state

**Rule.** A new autonomous mutation should run against real inputs without writes before it becomes active.

**Why.** A test suite can prove code behavior, but it cannot prove that the judgment boundary matches real operating conditions.

**Apply it.** Use the production path with writes disabled. Review the resulting decisions against reality. Activate only after the evidence is good enough for the consequence of error.

**Evidence.** A reconciliation loop first recorded decisions without changing records, then became active after review.

## 8. Use code for structure and models for judgment

**Rule.** Keep schedules, ledgers, retries, permissions, and exact formats deterministic. Use models where meaning must be interpreted.

**Why.** Deterministic orchestration is easier to inspect and recover. Human language and semantic equivalence do not reduce safely to brittle string rules.

**Apply it.** Use code for timing, state transitions, required fields, and exact identifiers. Use model judgment for classification, extraction, and semantic matching. Log consequential judgments so they can be audited.

**Evidence.** Text normalization and similarity rules once missed equivalent work. The durable correction was semantic judgment inside a deterministic operating loop.

## 9. Enforce absolute boundaries below the prompt

**Rule.** A non-negotiable safety boundary must survive a model ignoring its instructions.

**Why.** Prompt text guides judgment. It does not guarantee that an unattended process lacks a prohibited capability.

**Apply it.** Enforce absolute limits in the execution layer. Give each session only the tools it needs. Treat untrusted content as data, and keep human authority over external sending and relational commitments.

**Evidence.** An audit found that a written safety rule was not guaranteed in every unattended context. Enforcement moved below the prompt and is shipped.

## 10. Filter before memory, and preserve why a fact exists

**Rule.** Reject low-value input before storage and keep provenance for what remains.

**Why.** A bad notification costs attention once. A bad memory can shape many future answers.

**Apply it.** Set source-specific capture rules, deny sensitive sources before content retrieval, filter automated feedback, and retain pointers from durable facts to supporting events. Keep memory files authoritative and rebuild search indexes from them.

**Evidence.** An early activity sensor recorded system churn as human activity. It was replaced by a filtered content-difference sensor that is now live. The full memory boundary is documented in [Sensorium](sensorium.md).
