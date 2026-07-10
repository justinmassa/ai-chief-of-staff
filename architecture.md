# Architecture

An AI chief of staff is a governed event-processing system. It turns permitted signals into evidence, proposed work, bounded action, verified state, and durable memory. It protects human attention and leaves consequential commitments with the person it serves.

The main design unit is a closed loop with durable state. Models interpret ambiguous language and propose meaning. Deterministic software controls permission, routing, identity, retries, and state transitions. Every consequential transition leaves an auditable record.

This page describes the reusable architecture. Reproducing a private installation would require deployment choices withheld here, including product configuration, machine topology, schedules, credentials, and prompts.

## Status labels

The diagrams and status notes use four labels:

- Live: verified in the reference system as of July 10, 2026.
- Optional: useful in some installations but not required for the core loops.
- Designed, not live: a documented direction that is not yet production behavior.
- Human-only: a boundary the system may prepare for but may not cross.

## The whole system

```mermaid
flowchart LR
    W["External world<br/>messages, meetings, files, calendar, tasks"]:::external
    H["Human operator<br/>intent, review, commitments"]:::human

    subgraph CORE["Governed automation core"]
        I["Inputs and sensing<br/>Live"]:::live
        E["Event capture<br/>Live"]:::live
        C["Context assembly<br/>Live"]:::live
        J["Model judgment<br/>Live"]:::live
        P["Deterministic policy<br/>Live"]:::live
        T[("Task state<br/>Live")]
        A["Action adapters<br/>Live"]:::live
        V["Verification<br/>Live"]:::live
        N["Notification policy<br/>Live"]:::live
        M[("Durable memory<br/>Live")]
        O["Operations and deployment truth<br/>Live"]:::live
    end

    W --> I --> E --> C --> J --> P --> T --> A --> W
    A --> V --> T
    E --> M --> C
    P --> N --> H
    V --> N
    H --> P
    H --> T
    O -. monitors .-> E
    O -. monitors .-> T
    O -. monitors .-> A
    O -. monitors .-> N

    classDef live fill:#E0F61F,stroke:#1D1D1C,color:#1D1D1C
    classDef human fill:#1D1D1C,stroke:#1D1D1C,color:#FFFFFF
    classDef external fill:#FFFFFF,stroke:#777777,color:#1D1D1C,stroke-dasharray: 5 5
```

Notification is a policy-controlled side effect used when the human is blocked, needs awareness, or must exercise authority. Most successful machine activity should update durable state quietly.

## Layer contracts

The eleven layers are stable responsibilities. A particular implementation may combine several layers in one process, but it should preserve their interfaces and boundaries.

### 1. Inputs and sensing

This layer observes permitted changes in the working world. It notices that something happened without deciding what the event means.

| Contract | Definition |
|---|---|
| Responsibility | Poll, watch, or receive changes from approved sources while maintaining a cursor or equivalent progress marker. |
| Inputs | Source records, timestamps, source metadata, and deliberate human submissions. |
| Outputs | Candidate signals with source identity and capture time. |
| Dependencies | Source access, source-specific adapters, cursors, and privacy allow and deny rules. |
| Failure behavior | Preserve the cursor, retry only within a declared bound, and never invent a missing signal. A source that cannot be filtered safely stays off. |
| Human boundary | The human chooses which domains may be sensed and can exclude a source, account, conversation, or capture class. |

Invariant: observation does not grant permission to store, interpret, or act.

Status: **Live** for a governed set of operational sources. Additional adapters are **Optional**.

### 2. Event capture

Event capture converts source-specific signals into one durable shape. It establishes identity, provenance, and processing state before later layers begin.

| Contract | Definition |
|---|---|
| Responsibility | Normalize, timestamp, serialize, deduplicate, and attach pointer-only provenance to permitted signals. |
| Inputs | Candidate signals from sensors or deliberate human capture. |
| Outputs | Normalized events, source locators, deduplication verdicts, and quarantine records. |
| Dependencies | Event schema, one event writer, deduplication ledger, serialization, and provenance guard. |
| Failure behavior | Reject or quarantine malformed input. A duplicate annotates existing state or becomes a no-op. Processing is serialized where concurrent writers could race. |
| Human boundary | Ambiguous routing and sensitive classification can be held for review. The system does not guess a destination to keep the pipeline moving. |

Invariant: a valid event must precede every downstream decision.

Status: **Live**, including durable deduplication and explicit unmatched outcomes.

### 3. Context assembly

Context assembly does the homework for one decision. It gathers only the evidence relevant to the current trigger and marks what is missing or stale.

| Contract | Definition |
|---|---|
| Responsibility | Build a bounded evidence packet from the trigger, current source state, task history, recent events, and retrieved memory. |
| Inputs | A normalized event, task state, retrieved memory, and fresh source records. |
| Outputs | A context packet with evidence references, freshness markers, and missing-source markers. |
| Dependencies | Retrieval, source adapters, privacy policy, and a size or token budget. |
| Failure behavior | Return partial context with explicit gaps. Never imply that a partial search is complete. Hold if a missing source is material to a consequential decision. |
| Human boundary | A human can add context and must resolve material gaps before the system makes or represents a commitment. |

Invariant: a context packet distinguishes absent evidence from evidence of absence.

Status: **Live**. Broader cross-system context is **Optional** and should be added source by source.

### 4. Judgment

Judgment interprets the evidence. A model can classify, match, prioritize, draft, and surface uncertainty, but its output remains a proposal.

| Contract | Definition |
|---|---|
| Responsibility | Apply a decision rubric to context and propose meaning, priority, action, confidence, rationale, and open questions. |
| Inputs | A bounded context packet and a decision rubric. |
| Outputs | A structured proposal with confidence, rationale, and uncertainty. |
| Dependencies | Model runtime, rubric or prompt, output parser, and execution timeout. |
| Failure behavior | Malformed, missing, or timed-out judgment creates no consequential state transition. Preserve the event for retry or review. |
| Human boundary | Model judgment cannot grant permission, certify relational intent, or convert uncertainty into a commitment. |

Invariant: a model proposes; deterministic policy authorizes.

Status: model judgment is **Live**. Schema-enforced model output at every judgment boundary is **Designed, not live**.

### 5. Policy

Policy turns a proposal into an allowed state transition. Deterministic code applies the rules after the model returns.

| Contract | Definition |
|---|---|
| Responsibility | Apply autonomy tiers, consequence rules, trust evidence, operating mode, time policy, and attention policy. |
| Inputs | Judgment proposal, task history, response evidence, operating mode, and current policy. |
| Outputs | Allow, hold, suppress, demote, draft, request approval, or route to a lower-attention surface. |
| Dependencies | Runtime-editable rules, audit log, one-writer interfaces, and evidence-based autonomy policy. |
| Failure behavior | Use an explicit fail-open or fail-closed default based on consequence. Unknown notification sources demote rather than interrupt. Unknown action classes hold. |
| Human boundary | Sending, pricing, promises, sensitive relationship decisions, destructive changes, and expanded data access require human authority. |

Invariant: permission is a deterministic decision recorded separately from model judgment.

Status: the core policy chokepoints and bidirectional trust adjustment are **Live**. Trust may increase after consistent approval and decrease after dismissal or correction evidence.

### 6. Task state

Task state is the authoritative record of proposed, active, blocked, completed, dismissed, and superseded work. It preserves transition history instead of mutable model prose.

| Contract | Definition |
|---|---|
| Responsibility | Maintain task identity, lifecycle events, annotations, human responses, action receipts, and verifier findings. |
| Inputs | Approved candidates, human decisions, action receipts, and verification results. |
| Outputs | Append-only task events and a derived current state. |
| Dependencies | A single creation gate, one writer, deterministic identity, duplicate matching, and append-only history. |
| Failure behavior | Duplicate candidates annotate existing work. Writer failure leaves the source event retryable. No component mutates task state through a side door. |
| Human boundary | The human can approve, dismiss, reprioritize, answer uncertainty, and certify completion when objective evidence is insufficient. |

Invariant: every creation path enters through one gate and every mutation enters through one writer.

Status: the gated task entrance and one-writer lifecycle are **Live**.

### 7. Actions

Actions perform bounded work through adapters. After authorization, the executor checks whether the world has changed since the task was staged.

| Contract | Definition |
|---|---|
| Responsibility | Run a reality check, perform an authorized operation, and record the artifact, receipt, or uncertainty. |
| Inputs | Authorized task state, fresh context, autonomy tier, and destination state. |
| Outputs | Drafts, internal updates, artifacts, external-system receipts, or uncertainty records. |
| Dependencies | Source adapters, permissions, timeouts, safe retry policy, and harness-enforced restrictions. |
| Failure behavior | If work is already done, surface the evidence instead of duplicating it. Retry only safe transient failures. Stop rather than guess through ambiguity. |
| Human boundary | Irreversible, reputational, financial, relational, or externally committing actions require explicit human approval. |

Invariant: reality is checked immediately before work, and execution does not certify its own success.

Status: bounded internal action and automatic drafting are **Live**. A background orchestrator for larger bounded work is **Optional**. External commitments remain **Human-only**.

### 8. Notifications

Notifications allocate scarce human attention. Producers submit candidate notices, but they do not choose their own delivery lane.

| Contract | Definition |
|---|---|
| Responsibility | Decide whether a candidate becomes a real-time interrupt, digest item, dashboard item, or machine log. |
| Inputs | Candidate notices from tasks, actions, verification, memory, and operations. |
| Outputs | A lane decision, delivered notice or buffered item, suppression receipt, and notify-once record. |
| Dependencies | One shared sender, source registry, stable content keys, per-source budgets, a global flood ceiling, and working-hours policy. |
| Failure behavior | If eligibility or policy cannot be evaluated, hold or demote to digest. Never let a policy failure spray unsolicited messages. |
| Human boundary | The human sets interruption tolerance. Direct replies to deliberate requests are distinct from unsolicited alerts. |

Invariant: every unsolicited interrupt requires a notification-policy decision.

Status: the shared policy, source registry, repeat suppression, budgets, digest fallback, and volume review are **Live**.

### 9. Verification

Verification compares claimed state with independent evidence. A dedicated reconciliation loop inspects open work and can correct records when source-system evidence is strong enough. Executor reports do not auto-certify ambiguous completion.

| Contract | Definition |
|---|---|
| Responsibility | Probe source systems, compare expected and observed state, and reconcile drift. |
| Inputs | Action receipt, task expectation, current source state, and prior verification. |
| Outputs | Verified completion, correction, question, safe retry request, or operational alarm. |
| Dependencies | Independent probes, confidence thresholds, a reconciliation cadence, and notify-once alarms. |
| Failure behavior | Verification remains pending until independent evidence exists. A failed probe or judge raises an operational error and says nothing about task status. Low-confidence results become questions. |
| Human boundary | Ambiguous, subjective, or relational completion requires human certification. |

Invariant: consequential completion is not trusted solely because the acting component reported success.

Status: dedicated reconciliation and confidence-gated correction are **Live**. Shadow verification is **Optional** for evaluating new checks safely.

### 10. Memory and retrieval

Memory turns selected operational history into attributable context. Governed files remain authoritative, and the rebuildable search index supports operational retrieval. Conversation history supports thread continuity, not operational memory.

| Contract | Definition |
|---|---|
| Responsibility | Distill governed events into facts, narratives, and entity context; retrieve bounded support for later decisions. |
| Inputs | Normalized events, verified facts, human corrections, and retention policy. |
| Outputs | Durable facts, narratives, archives, a rebuildable search index, and retrieved context with source references. |
| Dependencies | Provenance, retention classes, privacy rules, citation guard, guarded file writes, and curator policy. |
| Failure behavior | Empty retrieval refuses without a model call. Invalid references are removed. A damaged index rebuilds from authoritative files. |
| Human boundary | The human controls privacy, retention exceptions, factual corrections, and whether a suggested procedure becomes a skill or automation. |

Invariant: retrieved context must be grounded in durable memory, and memory mutations stay inside their guarded boundary.

Status: file memory, class-based retention, guarded curation, and ranked full-text retrieval are **Live**. Source locators and resolvable citations are **Limited** because older records may lack locators and complete live source re-fetch is not available. Semantic citation verification is **Designed, not live**.

### 11. Operations and deployment truth

Operations keeps every loop running and distinguishes written software from working software. Code can be correct in a repository and absent from the operating system.

| Contract | Definition |
|---|---|
| Responsibility | Reconcile declared, installed, loaded, and recently exercised components; run health probes and bounded recovery. |
| Inputs | Job declarations, scheduler state, execution evidence, health probes, and logs. |
| Outputs | Canary results, fleet discrepancies, bounded retries, and repair-lane items. |
| Dependencies | Scheduler, deployment inventory, health checks, shadow mode, rollback path, and freshness records. |
| Failure behavior | Stay silent when healthy. Alarm once on actionable drift. Do not call merged, installed, or enabled work live without execution evidence. |
| Human boundary | The human approves activation, rollback, policy changes, expanded sensing, and higher autonomy. |

Invariant: independent operating evidence determines deployment status.

Status: dependency canaries, scheduled-fleet reconciliation, and deployment-truth checks are **Live**.

## Six operating loops

The layers become useful when composed into closed loops. Each loop has a trigger, a durable checkpoint, a stop condition, a failure default, and a human escalation point.

### Loop 1: Capture to context

This loop turns an allowed source change into a deduplicated event and a bounded evidence packet.

```mermaid
flowchart LR
    S["Source adapter<br/>Live"]:::live --> PG{"Privacy gate<br/>Live"}:::live
    OS["Additional source adapter<br/>Optional"]:::optional --> PG
    PG -->|allowed| N["Normalize, timestamp, deduplicate<br/>Live"]:::live
    PG -->|denied| SKIP["Skip with aggregate audit record<br/>Live"]:::live
    N --> PROV["Attach pointer-only provenance<br/>Live"]:::live
    PROV --> EL[("Event ledger<br/>Live")]
    EL --> CA["Context assembler<br/>Live"]:::live
    RS[("Task state and retrieved memory<br/>Live")] --> CA
    CA --> CP["Bounded context packet<br/>freshness and missing-source markers<br/>Live"]:::live
    N -->|malformed or uncertain| Q["Quarantine or review queue<br/>Human-only decision"]:::human

    classDef live fill:#E0F61F,stroke:#1D1D1C,color:#1D1D1C
    classDef optional fill:#FFFFFF,stroke:#777777,color:#1D1D1C,stroke-dasharray: 5 5
    classDef human fill:#1D1D1C,stroke:#1D1D1C,color:#FFFFFF
```

- **Trigger:** a permitted source change or deliberate human capture.
- **Durable checkpoint:** the normalized event ledger.
- **Stop condition:** a bounded context packet, a privacy skip, or a quarantine record.
- **Failure default:** no task or action without a valid event.
- **Human escalation:** source permission and uncertain routing.

### Loop 2: Context to task

This loop turns evidence into governed work without allowing model output to create tasks directly.

```mermaid
flowchart LR
    C["Context packet<br/>Live"]:::live --> J["Model judgment<br/>proposal, confidence, uncertainty<br/>Live"]:::live
    J --> SV["Schema-enforced model output<br/>Designed, not live"]:::designed
    J --> P{"Deterministic policy gate<br/>Live"}:::live
    SV -. future input .-> P
    P -->|not useful| SUP["Suppress with receipt<br/>Live"]:::live
    P -->|lower-attention pattern| DIG["Digest suggestion<br/>Live"]:::live
    P -->|eligible| D{"Single task-creation gate<br/>identity, likely match, uncertain review<br/>Live"}:::live
    D -->|duplicate| AN["Annotate existing task<br/>Live"]:::live
    D -->|new| T[("Append-only task state<br/>Live")]
    P -->|commitment or material uncertainty| H["Human approval<br/>Human-only"]:::human
    H --> D

    classDef live fill:#E0F61F,stroke:#1D1D1C,color:#1D1D1C
    classDef designed fill:#FFFFFF,stroke:#777777,color:#1D1D1C,stroke-dasharray: 5 5
    classDef human fill:#1D1D1C,stroke:#1D1D1C,color:#FFFFFF
```

- **Trigger:** a context packet that may imply useful follow-through.
- **Durable checkpoint:** a task event, suppression receipt, or digest decision.
- **Stop condition:** the proposal has an explicit governed disposition.
- **Failure default:** preserve the proposal and create no task if parsing or policy fails.
- **Human escalation:** external commitments, sensitive relationship decisions, and unresolved material uncertainty.

### Loop 3: Task to action

This loop performs authorized work only after checking current reality.

```mermaid
flowchart LR
    T[("Authorized task state<br/>Live")] --> AU{"Autonomy tier<br/>Live"}:::live
    AU -->|human-only| H["Human approves or acts<br/>Human-only"]:::human
    AU -->|draft or reversible| RC["Reality check<br/>already done, draft exists, state changed?<br/>Live"]:::live
    H --> RC
    RC -->|already satisfied| R["Record evidence and surface receipt<br/>Live"]:::live
    RC -->|not satisfied| A["Bounded action adapter<br/>Live"]:::live
    A --> AR[("Action receipt and artifact<br/>Live")]
    A -->|uncertain| U["Record uncertainty and stop<br/>Live"]:::live
    A -->|large but bounded work| BG["Background orchestrator<br/>Optional"]:::optional
    BG --> AR

    classDef live fill:#E0F61F,stroke:#1D1D1C,color:#1D1D1C
    classDef optional fill:#FFFFFF,stroke:#777777,color:#1D1D1C,stroke-dasharray: 5 5
    classDef human fill:#1D1D1C,stroke:#1D1D1C,color:#FFFFFF
```

- **Trigger:** an authorized task transition.
- **Durable checkpoint:** an action receipt, artifact, existing-work receipt, or uncertainty record.
- **Stop condition:** bounded work completed, already satisfied, or explicitly stopped.
- **Failure default:** leave the task open and retry only safe, observable operations.
- **Human escalation:** sending, pricing, promises, destructive changes, and relational commitments.

### Loop 4: Action to verification

This loop distinguishes a reported result from an independently observed result.

```mermaid
flowchart LR
    A[("Action receipt and expected state<br/>Live")] --> P["Independent source probe<br/>Live"]:::live
    P --> R{"Expected state observed?<br/>Live"}:::live
    R -->|yes| C["Record verified completion<br/>Live"]:::live
    R -->|no, high confidence| FIX["Correct task state or request safe retry<br/>Live"]:::live
    R -->|ambiguous| H["Human certification or question<br/>Human-only"]:::human
    P -->|probe failed| OP["Operational error<br/>alarm once, no false finding<br/>Live"]:::live
    SH["Shadow verifier<br/>Optional"]:::optional -. compares without changing state .-> R
    C --> T[("Task state<br/>Live")]
    FIX --> T
    H --> T

    classDef live fill:#E0F61F,stroke:#1D1D1C,color:#1D1D1C
    classDef optional fill:#FFFFFF,stroke:#777777,color:#1D1D1C,stroke-dasharray: 5 5
    classDef human fill:#1D1D1C,stroke:#1D1D1C,color:#FFFFFF
```

- **Trigger:** an action receipt, an open-task reconciliation pass, or a human completion claim.
- **Durable checkpoint:** a verifier verdict with evidence and confidence.
- **Stop condition:** verified completion, correction, safe retry request, human question, or system-fault record.
- **Failure default:** probe failure does not prove success or failure.
- **Human escalation:** low-confidence, relational, or subjective completion.

### Loop 5: Signal to notification

This loop routes every candidate notice through one attention policy.

```mermaid
flowchart LR
    S["Candidate signal from any component<br/>Live"]:::live --> E["Eligibility judgment<br/>does a human need this?<br/>Live"]:::live
    E --> P{"Shared deterministic notification policy<br/>Live"}:::live
    P --> REG["Source registry and lane assignment<br/>Live"]:::live
    REG --> REP{"Content-key repeat ledger<br/>Live"}:::live
    REP --> B{"Per-source budget and global flood ceiling<br/>Live"}:::live
    B -->|urgent and within policy| RT["Real-time interrupt<br/>Human attention"]:::human
    B -->|deferred, repeated, unknown, or over budget| DG["Digest<br/>Live"]:::live
    B -->|visible, not interrupting| DB["Dashboard<br/>Live"]:::live
    B -->|machine concern only| LG["Log and repair queue<br/>Live"]:::live
    P -->|policy unavailable| HOLD["Hold or demote, never spray<br/>Live"]:::live

    classDef live fill:#E0F61F,stroke:#1D1D1C,color:#1D1D1C
    classDef human fill:#1D1D1C,stroke:#1D1D1C,color:#FFFFFF
```

- **Trigger:** a candidate notice from any layer.
- **Durable checkpoint:** the lane decision and content-key ledger record.
- **Stop condition:** delivery, buffering, suppression, or repair routing.
- **Failure default:** fail closed for unsolicited interruption and preserve the item for digest or repair.
- **Human escalation:** only when policy says human attention or authority is required.

Selected signals may use model judgment to decide whether a human needs the information. Lane selection, repeat suppression, source registration, working hours, per-source budgets, and the global flood ceiling remain deterministic.

### Loop 6: Events to memory

This loop turns operational history into attributable, retrievable memory.

```mermaid
flowchart LR
    E[("Normalized events with source locators<br/>Live")] --> R{"Retention and privacy class<br/>Live"}:::live
    R --> D["Distill facts and daily narratives<br/>Live"]:::live
    D --> CG["Citation guard<br/>references must resolve<br/>Live"]:::live
    CG --> M[("Authoritative file memory<br/>facts, narratives, entity context, archives<br/>Live")]
    M --> I[("Rebuildable ranked full-text index<br/>Live")]
    I --> Q["Retrieve bounded context<br/>Live"]:::live
    Q -->|zero results| REF["Refuse without a model call<br/>Live"]:::live
    Q -->|results| A["Answer from retrieved context<br/>source list and citation instructions<br/>Live"]:::live
    M --> C["Guarded curator<br/>archive, merge, suggest procedures<br/>Live"]:::live
    C -->|suggestion only| H["Human decides whether to build<br/>Human-only"]:::human
    SV["Semantic citation verification<br/>Designed, not live"]:::designed -. future check .-> CG
    RF["Complete live source re-fetch<br/>Designed, not live"]:::designed -. future resolver .-> A

    classDef live fill:#E0F61F,stroke:#1D1D1C,color:#1D1D1C
    classDef designed fill:#FFFFFF,stroke:#777777,color:#1D1D1C,stroke-dasharray: 5 5
    classDef human fill:#1D1D1C,stroke:#1D1D1C,color:#FFFFFF
```

- **Trigger:** normalized events that pass retention and privacy policy.
- **Durable checkpoint:** authoritative file memory with provenance references.
- **Stop condition:** durable memory, archive action, refusal, or retrieved support.
- **Failure default:** refuse on empty retrieval, remove dangling reference markers, and rebuild a damaged index from files.
- **Human escalation:** privacy exceptions, factual corrections, retention exceptions, and procedure-to-skill decisions.

Messaging privacy is enforced before history is fetched. Denied conversations are skipped, machine-authored content is filtered, assistant-operated spaces are excluded, and only aggregate skip facts reach logs. These controls prevent private collection and feedback loops rather than trying to clean them up after persistence.

## Cross-cutting controls

Some rules constrain several layers at once. Implement them once as shared controls.

| Control | System rule | Default on failure |
|---|---|---|
| One writer per state store | Each durable mutable store has one authoritative write interface. Other components submit transitions through it. | Reject competing writes and retry through the owner. |
| Gated task creation | Every candidate passes through the same deterministic identity, likely-match, and uncertain-band review sequence. | Annotate or hold rather than create a second task. |
| Shared notification policy | Producers submit candidates. Only the shared policy selects interrupt, digest, dashboard, or log. | Demote or hold. Never bypass policy. |
| Interrupt budgets | Real-time attention has per-source limits plus a system-wide flood ceiling. | Overflow becomes digest or dashboard state. |
| Notify-once ledgers | Repeat alarms use stable content keys tied to the underlying condition. A materially changed condition gets a new decision. | Suppress repeats until the state changes. |
| Reality checks | Inspect the destination system immediately before doing work. | Surface existing work and do not duplicate it. |
| Independent verification | Executors do not certify their own success. | Leave state unverified or ask a human. |
| Shadow mode | New sensors, judges, policies, and reconcilers observe before they may mutate state. | Record comparisons only. |
| Canaries | Safe probes exercise critical dependencies and end-to-end paths. Healthy checks stay silent. | Alarm once on an actionable failure. |
| Deployment truth | Reconcile declared, installed, loaded, enabled, and recently exercised components. | Report drift and do not call the change live. |
| Privacy gates | Deny sensitive sources before fetch or persistence and filter machine feedback loops. | Skip capture and retain only aggregate audit facts. |
| Human-only commitments | The system may prepare but may not send, promise, price, publish sensitive material, or certify relational intent. | Produce a draft or approval request. |

### Fail open or fail closed

Consequences determine failure behavior.

A false positive that could spend money, expose data, interrupt a person, create duplicate work, or make a commitment must fail closed.

An internal, reversible, independently observable operation may fail open with a visible missing-context marker when repair is cheaper than omission. When the consequence is unclear, hold and ask.

This means privacy gates, external action, task creation, and unsolicited interruption fail closed. Selected enrichment and non-consequential logging may continue with partial context, but they cannot claim completeness.

## Human authority map

"Human in the loop" is too vague to be useful. The boundary should name what the machine can do, what it can prepare, and what only a person can certify.

| System may do | System may prepare but not complete | Human certifies |
|---|---|---|
| Observe approved sources, normalize events, retrieve context, suppress noise, create governed internal state, perform proven-safe reversible internal updates, draft artifacts, and reconcile objective state | External messages, offers, prices, commitments of another person's time, sensitive publication, destructive changes, expanded data access, and a new autonomy tier | Relational intent, ambiguous completion, sensitive factual corrections, privacy exceptions, activation, rollback, and every external commitment |

Policy and task state enforce human authority.

## Reference-system status

As of July 10, 2026, the task-creation chokepoint, shared notification policy, promotion and demotion from response evidence, dedicated reconciliation, fleet-truth checks, and core memory pipeline are **Live**.

The memory pipeline includes governed operational sensors, pointer provenance, class-based retention, guarded curation, resolvable references, and rebuildable ranked full-text retrieval. Some source and action adapters remain **Optional** or deferred.

Schema-enforced model output at every judgment boundary, semantic citation verification, and complete live primary-source re-fetch are **Designed, not live**. Live status requires operating evidence that the component ran successfully in its intended environment.

Fast-moving counts, exact schedules, and machine placement are operational snapshots rather than architecture. The dated package snapshot belongs in [README.md](README.md).

## Failure and recovery

The system follows five failure defaults:

1. A valid event precedes every downstream decision.
2. Permission precedes action.
3. Independent evidence precedes verified completion.
4. A notification-policy decision precedes every unsolicited interrupt.
5. Retrieved support precedes every memory-grounded answer.

Recovery uses explicit state transitions. The system retries bounded transient failures, quarantines malformed input, records ambiguity, reconciles claims with source reality, and alarms once when the automation itself needs repair. It stays silent when healthy.

## Where to go next

- Follow [build-your-own.md](build-your-own.md) for a phased construction sequence.
- Read [sensorium.md](sensorium.md) for the memory and provenance subsystem.
- Read [design-principles.md](design-principles.md) for the compact rules behind these controls.
- Use [evolution.md](evolution.md) for shipped, experimental, excluded, and open work.
- Use [history.md](history.md) and [war-stories.md](war-stories.md) as optional evidence for particular design rules.
