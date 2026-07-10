# An AI Chief of Staff

This repository documents a working personal AI chief of staff as a public blueprint. It explains the system's architecture, operating loops, human boundaries, and build sequence.

It does not contain the private production code, prompts, credentials, live configuration, or working data. You cannot clone this repository and reproduce the system. You can use it to understand the design and build a smaller version that fits your own work.

## The job to be done

The job is not to answer prompts. It is to turn a noisy working day into a small, reviewable set of useful actions without taking control away from the person it serves.

That requires the system to do six things well:

1. Notice new information without capturing everything.
2. Assemble enough context to judge what the information means.
3. Stage useful work at the right level of autonomy.
4. Protect human attention by choosing where and when output appears.
5. Check its records against the real world before acting or declaring work complete.
6. Preserve useful memory with enough provenance to show where it came from.

The central constraint is human attention. More automation is useful only when it produces fewer decisions, fewer duplicates, and fewer surprises for the human.

## The system in one diagram

```mermaid
flowchart LR
    subgraph WORLD["The working world"]
        INPUTS["meetings, email, calendar,<br/>messages, documents, browser activity"]
        REALITY["source systems<br/>and completed work"]
    end

    CAPTURE["1. Capture<br/>normalize and deduplicate"]
    LEDGER[("durable ledgers")]
    CONTEXT["2. Context and judgment<br/>assemble evidence, then classify"]
    POLICY["3. Policy and autonomy<br/>execute, draft, approve, or suppress"]
    WORK["tasks, internal updates,<br/>drafts, briefs"]
    ATTENTION["4. Attention gate<br/>interrupt, digest, dashboard, or log"]
    VERIFY["5. Verification<br/>reality checks, reconciliation, canaries"]
    MEMORY["6. Memory<br/>distill, store, retrieve, cite"]
    HUMAN["human review and final authority"]

    INPUTS --> CAPTURE --> LEDGER
    LEDGER --> CONTEXT --> POLICY --> WORK
    WORK --> ATTENTION --> HUMAN
    REALITY --> VERIFY
    WORK --> VERIFY
    VERIFY -->|"correct state or ask"| LEDGER
    VERIFY -->|"system alarms"| ATTENTION
    LEDGER --> MEMORY --> CONTEXT
    HUMAN -->|"responses become evidence"| LEDGER
```

Plain code owns the structure: schedules, schemas, ledgers, retries, permissions, and hard policy. Models handle judgment: classification, matching, drafting, review, and synthesis. The human retains authority over relational commitments and irreversible actions.

## Six operating loops

### 1. Capture: turn inputs into durable events

Sensors and watchers notice changes in source systems, normalize them into a shared shape, assign stable content keys, and append them to a ledger. Deduplication happens before downstream work begins.

The system treats "unmatched" and "not confident" as valid outcomes. An input that cannot be routed safely waits for human review instead of being filed by guesswork. A sensor that cannot separate human activity from machine churn stays off until it can.

The output of this loop is evidence, not a conclusion.

### 2. Context and judgment: do the homework before deciding

When an event may require action, the system gathers relevant context from current source systems and durable records. Code retrieves the evidence. A model judges what the evidence means.

This division matters. Models are useful for reading human language, matching reworded items, and drafting. They are poor substitutes for clocks, ledgers, access controls, or proof that a file or message exists.

Judgment calls are logged so later human responses can improve policy in both directions. Repeated approval can support more autonomy. Repeated dismissal can move an item type out of the task queue and into a lower-attention surface.

### 3. Task and action: stage work through explicit trust tiers

Useful follow-through enters one of four tiers:

- **Auto-execute:** internal and reversible work.
- **Auto-draft:** external work prepared for a human to send or publish.
- **Approve:** work that waits for explicit permission.
- **Suppress:** vague, low-value, or unsupported work that should not become a task.

Deterministic rules can override a model's proposed tier. The model may recommend an action, but the execution harness enforces absolute boundaries.

Every task enters through one gated path. That gate checks stable identities first, then likely text matches, then uses a model only for the ambiguous cases. The task record is append-only, and one writer owns it.

### 4. Attention: route output instead of spraying it

Every outgoing message passes through one notification policy. The policy assigns a lane, applies per-source limits, suppresses repeated content, and sends unknown sources to a digest until they have an explicit policy.

The available surfaces have different costs:

- A real-time interruption is reserved for a human blocker, a near deadline, or a systemic alarm.
- Digests batch items that deserve awareness but not interruption.
- The dashboard holds work until the human chooses to look.
- Logs hold repair details that belong to the system, not the person.

The model may judge whether a candidate message is worth attention. Code still enforces working hours, repeat suppression, source registration, and volume limits.

### 5. Verification: compare records with reality

A task record is an assertion. The source system is the truth.

Before producing work, the system checks whether the deliverable already exists. A matching draft is surfaced instead of recreated. A completed external action can close or correct the internal record. Matching requires the same deliverable, not merely the same recipient or similar title.

Independent reconciliation repeats that check across open work. Code gathers ground truth; a model judges ambiguous evidence. High-confidence corrections can update the record. Lower-confidence cases become questions. Model failures become system faults, never a list of chores for the human.

Canaries watch the operating system itself. They check shared dependencies, deployment state, scheduled-job truth, and growth patterns. Healthy canaries stay silent.

### 6. Memory: distill operations into retrievable context

The memory subsystem extends the same architecture over time:

1. Source-specific sensors emit normalized events.
2. Compressors filter noise and propose facts.
3. A synthesizer writes daily narratives, typed facts, and entity dossiers.
4. Durable files remain authoritative.
5. A rebuildable full-text index supports retrieval.
6. Retrieved context feeds later judgment.

Each new event carries a pointer-only source locator. Facts retain the event identifiers that support them, and narratives cite durable fact identifiers. Citation markers are checked for resolvability, but semantic support remains model-judged. A citation provides traceability to a recorded fact, not independent proof.

Retention follows provenance. Externally recoverable events can expire after a retention window. Self-primary captures remain because deleting them would destroy the only usable record. Privacy rules filter at capture time, including capture tiers, source denylists, machine-authored message filtering, and feedback-loop exclusions.

When retrieval returns nothing, the system refuses without calling a model. When retrieval returns material that may still be insufficient, refusal remains a model-governed behavior. The distinction is explicit.

## The human boundary

The machine receives reversible work and evidence-backed decisions. The human keeps the acts that create relational or irreversible consequences.

In the current system:

- External communications can be drafted automatically, but a human sends them.
- External commitments and consequential proposals require review.
- Personal commitments remain human-held unless they are deliberately delegated.
- Low-confidence classification becomes a question or a queue, not a guess.
- New autonomy is earned from logged outcomes and can be taken away when the evidence changes.
- Absolute restrictions live in the execution harness, not only in prompts.

These are product choices, not temporary safety rails. A different operator may draw the line elsewhere, but the line should be explicit before the system acts.

## Technology choices

The reusable architecture is independent of any one vendor. The current installation uses deliberately ordinary components:

- Plain Python for watchers, schedules, ledgers, retries, and policy enforcement.
- Native scheduled services on local computers for recurring and always-on work.
- SQLite, JSONL, JSON, and Markdown for durable state.
- Subscription-authenticated model sessions for classification, matching, drafting, review, and synthesis. The active production path has no metered model API usage.
- A local dashboard, chat, digests, and draft folders as human-facing surfaces.
- Ranked full-text search over file-based memory. The index is disposable; the files are not.
- A second always-on computer for selected work that should not depend on the primary computer being awake.

There is no general agent framework, vector database, or queue platform at the center. Those technologies are deliberately **excluded** from the current architecture. The system uses intelligence where interpretation is required and simple machinery everywhere else.

## Current snapshot as of July 10, 2026

The numbers below are rounded, dated, and expected to change. They come from repository, ledger, and installed-service inventories checked for this release.

Status terms are deliberate: **live** means verified in the operating system; **experimental** means installed or enabled but still being evaluated; **excluded** means intentionally outside the architecture; and **historical** means true only for a dated earlier snapshot.

| Measure | Rounded snapshot |
|---|---:|
| Top-level automation scripts | about 100 |
| Tracked implementation lines | about 66,000 across about 230 files |
| Source-level test functions | about 1,600 |
| Processed meeting transcripts | about 760 |
| Tasks recorded in the graph | about 980 |
| Retained outbound-message records | about 1,400 |
| Private production-repository commits | about 770 |
| Loaded scheduled services on the primary computer | about 40 |
| Registered notification sources | more than 50 |

The task-creation gate, notification policy chokepoint, bidirectional trust adjustment, daily fleet-truth check, and memory pipeline are **live**.

Several briefing surfaces are **experimental**: they are installed and enabled, but had not yet been observed in normal post-activation delivery when this snapshot was taken. One scheduled briefing was also installed but date-gated before its first send. Schema-validated model output and broader migration away from laptop-dependent scheduling remain **designed, not live**. Earlier counts and operating states elsewhere in the repository are **historical snapshots**, not current totals.

## How to use this repository

If you want to understand the system:

1. Start here for the operating model.
2. Read [architecture.md](architecture.md) for component responsibilities, interfaces, failure behavior, and human boundaries.
3. Read [design-principles.md](design-principles.md) for the rules that govern new work.
4. Read [sensorium.md](sensorium.md) for the memory and provenance subsystem.
5. Use [evolution.md](evolution.md) to separate shipped capabilities, experiments, deliberate non-goals, and open questions.

If you want to build one:

1. Follow [build-your-own.md](build-your-own.md) in order.
2. Start with one reversible input-output loop.
3. Do not add memory until the operational loop has a ledger, human boundary, reality checks, and alarms.

[history.md](history.md) and [war-stories.md](war-stories.md) are optional evidence. They explain how particular design rules were learned, but they are not prerequisites for understanding the architecture.

## Honest limitations

- This is one production system tuned to one person's work, risk tolerance, and attention budget. It is evidence, not a universal template.
- The public repository documents the architecture but does not publish enough private implementation detail to reproduce the exact system.
- Several workflows still depend on a primary computer being awake. Moving more schedules to an always-on environment remains incomplete.
- Installed and enabled do not always mean observed in normal production. The dated snapshot calls out workflows whose first post-activation delivery was still pending.
- Citation references are checked for existence, not for semantic truth. The source helper can resolve retained event locators and provide navigation instructions, but it does not re-fetch and independently verify every source.
- Provenance is not yet durable end to end after every externally backed raw event expires. Long-term locator preservation remains open work.
- Empty retrieval is rejected in code. Insufficient but nonempty retrieval is still governed by model instructions.
- Memory is selective by design. Denied sources, uncaptured history, and filtered noise will not be available later.
- The system still breaks. Its strongest reliability property is that failures are increasingly detected, contained, and made auditable.
