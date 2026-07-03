# Architecture

The system is ~87 Python scripts orchestrated by macOS `launchd`, spread across two machines, with every judgment call delegated to a `claude --print` subprocess. Code decides *when* and *whether*; the model decides *what*.

All diagrams below use generic labels (the CRM, the assistant, a client). GitHub renders the Mermaid natively.

## 1. Two-machine topology

The laptop is where the human works, so it runs everything that reads their world: transcript watching, email scanning, the chat bot, the dashboard. A Mac Mini stays always-on for the things that should not depend on a laptop lid being open: the CRM, a second sandboxed bot, and biweekly heavy analysis. They talk over Tailscale.

```mermaid
flowchart LR
    subgraph LAPTOP["Laptop (lives with the human)"]
        TW["transcript watcher<br/>(always-on daemon)"]
        BOT["chat bot Stafford<br/>(polls Google Chat every 2s)"]
        DASH["desk dashboard<br/>(local web UI)"]
        STUB["webhook stub<br/>(holds a port so Google Chat<br/>never shows the bot as dead)"]
        JOBS["17 scheduled jobs<br/>(launchd timers)"]
    end
    subgraph MINI["Mac Mini (always on)"]
        LIB["the Librarian<br/>(sandboxed knowledge-vault bot,<br/>read-only tools, own identity)"]
        CRM["homegrown CRM plus agent BBS<br/>(HTTP API)"]
        CIR["biweekly cross-client<br/>intelligence report"]
    end
    GC["Google Chat"]
    GD[("Google Drive<br/>(synced to local filesystem)")]
    GW["Gmail and Calendar<br/>(via a Google Workspace CLI)"]
    CC["claude --print<br/>(every LLM call, all three model tiers)"]

    GC <--> BOT
    GC <--> LIB
    GD --> TW
    JOBS <--> GW
    LAPTOP <-->|"Tailscale"| MINI
    TW --> CC
    JOBS --> CC
    BOT --> CC
```

Notes:

- **The webhook stub is load-bearing comedy.** Google Chat marks an app "not responding" unless something answers its webhook. A tiny HTTP process whose only job is returning 200 keeps the banner away. It has outlived three generations of the system around it.
- **Two bot identities.** Stafford reads chat via user OAuth (a service account cannot read DMs) and sends via a service account. The Librarian is a deliberately restricted second bot: allowlisted read-only tools, no permission bypass, its own credentials. It exists partly as a knowledge-vault interface and partly as the reference implementation for "what a properly sandboxed agent looks like here."
- **Zero API keys.** Every LLM call goes through the Claude Code CLI on subscription billing, authenticated by a long-lived setup token injected into each subprocess. This started as a cost decision and became a reliability story (see war story 1).

## 2. Transcript ingestion

The front door. A wearable recorder or Google Meet produces a transcript; the pipeline's job is to get it into the right folder with the right classification, exactly once.

```mermaid
flowchart TD
    A["Wearable recorder or Google Meet"] --> B["Vendor cloud"]
    B -->|"automation drops the file"| C["Drive folder: Transcripts/Inbox"]
    C --> D["Watcher: detects within ~30s,<br/>one isolated processor run per file,<br/>3 retries, 30-min self-heal loop"]
    D --> E["Processor: four-layer dedup<br/>1. filename seen in last 24h<br/>2. in-flight processing marker<br/>3. SHA-256 content hash<br/>4. calendar-event-ID claim"]
    E --> F["Calendar match:<br/>plus/minus 30 min window,<br/>both timezone interpretations tried"]
    F --> G["Classifier: ONE LLM call with<br/>full transcript, calendar event,<br/>every client folder name, live CRM deals"]
    G --> H{"Route"}
    H -->|"personal"| P["Personal folder<br/>(pipeline stops; no debrief,<br/>no work systems touched)"]
    H -->|"business"| BZ["Business folder"]
    H -->|"client match"| CF["Copy into that client's folder<br/>(name-variant resolver prevents<br/>near-duplicate folders)"]
    H -->|"partner chat<br/>(exactly the two partners)"| PC["Partner-chat folder only,<br/>plus CRM deal updates"]
    H -->|"no confident match"| EOD["Queued for the 5pm digest;<br/>human routes it with a letter code"]
    BZ --> DBF["Call debrief<br/>(diagram 3)"]
    G -->|"short solo recording"| VM["Voice-memo lanes:<br/>reminder / human's task /<br/>assistant's task / proposal trigger"]
```

Notes:

- **Layer 4 exists because two recorders attend the same meeting.** The wearable and Google Meet both capture the same call; content hashes differ, filenames differ, but the calendar event ID is shared. First processor to claim the event wins.
- **The classifier is LLM-first, one call.** Early versions used keyword rules and filename heuristics; both caused misroutes (vendor filenames lie about content). One model call with the full transcript and the actual list of valid destinations replaced all of it.
- **Unmatched is a first-class outcome.** Rather than guess, low-confidence transcripts queue for an end-of-day digest where the human answers with a letter code. Silence beats a wrong filing.

## 3. Call debrief and the trust ladder

After a business call, the system stages the follow-through. The interesting part is not the drafting; it is deciding how much permission each item needs.

```mermaid
flowchart TD
    T["Business-call transcript"] --> CTX["Do the homework (all best-effort):<br/>client notes file, recent email with attendees,<br/>CRM deal state, recent partner-chat excerpts"]
    CTX --> OPUS["Opus drafts staged items, each with:<br/>autonomy tier, urgency,<br/>open questions, optional not-before date.<br/>Prompt includes already-handled detection"]
    OPUS --> REV["Independent Sonnet review pass<br/>(builder and reviewer are separate calls:<br/>cut noise, adjust tiers and urgency)"]
    REV --> NET["Code-level safety net<br/>(deterministic rules that override the LLM)"]
    NET --> AUTO["AUTO-EXECUTE<br/>internal and reversible<br/>(client-notes updates are forced here)"]
    NET --> DRAFT["AUTO-DRAFT<br/>external but reversible:<br/>compose to Gmail Drafts,<br/>human sends or doesn't"]
    NET --> APPR["APPROVE<br/>proposals and commitments are forced here;<br/>waits for the dashboard Go button"]
    NET --> SUPP["SUPPRESS<br/>vague, no audience, no deadline:<br/>never becomes a task at all"]
    AUTO --> LOGD["Every item and every human response<br/>logged to an append-only file<br/>(734 entries and counting)"]
    DRAFT --> LOGD
    APPR --> LOGD
    LOGD --> EARN["Earned autonomy: an item type with<br/>10-plus approvals and under 10% corrections<br/>becomes a promotion candidate"]
    EARN -.->|"promotes item types"| NET
```

Notes:

- **The safety net is code, not vibes.** The LLM proposes a tier; deterministic rules override it. Client-notes updates are always auto (reversible, internal). Proposals are always approve (a proposal is a price quote; no model sends those alone). Email drafts are auto only if the model reported no open questions.
- **Chat pings are the exception, not the default.** A debrief pings the human in real time only if an item is urgent-today-and-needs-approval, or carries a genuine uncertainty. Everything else lands on the dashboard and waits. After-hours items defer to the next working morning.
- **Autonomy was actually earned once.** Client-notes updates ran at the approve tier until the response log showed 45 approvals, 5 dismissals, and zero corrections. That evidence promoted the whole internal auto-execute tier to self-closing. The same log later showed proposals going 0-for-7, which is now driving work in the other direction (see evolution.md).

## 4. Task lifecycle

Everything that survives the trust ladder becomes a task in an append-only graph. The lifecycle has one gate on the way in, one reality check before work happens, and two independent correction loops after.

```mermaid
flowchart TD
    subgraph SOURCES["Creation paths (there are eight)"]
        S1["call debriefs"]
        S2["voice memos"]
        S3["chat-session asks"]
        S4["terminal sessions"]
        S5["email triage"]
    end
    S1 --> GATE
    S2 --> GATE
    S3 --> GATE
    S4 --> GATE
    S5 --> GATE
    GATE["Dedup gate, the single chokepoint:<br/>1. deterministic ID for once-ever work<br/>2. fuzzy title match against open tasks<br/>3. LLM matcher for the uncertain band"]
    GATE -->|"duplicate"| ANN["Annotate the existing task, skip creation"]
    GATE -->|"new"| GRAPH["Task graph<br/>(append-only JSONL, one CLI writer)"]
    GRAPH --> DASHB["Dashboard: tasks grouped by client;<br/>engineering chores collapse into a separate bench<br/>so client work keeps the signal"]
    DASHB -->|"human clicks Go"| EXEC["Executor"]
    GRAPH -->|"auto tier"| EXEC
    WD["Watchdog, hourly and nightly:<br/>stuck executor gets re-fired (max 3),<br/>second detection escalates to chat;<br/>unanswered human comments get answered<br/>in-thread instead of blindly re-run"] -.-> EXEC
    EXEC --> HANDLED{"Already handled?<br/>probe Gmail drafts and sent mail<br/>before doing anything"}
    HANDLED -->|"sent match"| CLOSE["The human already did it themselves.<br/>Auto-close with an FYI"]
    HANDLED -->|"draft match"| SURF["A draft exists; surface it,<br/>do not write a second one"]
    HANDLED -->|"no"| RUN["Run: Sonnet with full skills, 30-min cap;<br/>escalates itself to an orchestrated<br/>background session for big work.<br/>Ambiguity becomes a logged Uncertainty<br/>on the dashboard punch list, not a guess"]
    RUN --> REVIEW["Executor reports but does NOT mark done.<br/>The human clicks Done or Dismiss.<br/>(Proven-safe internal items self-close)"]
    REC["Daily reconciler:<br/>for every open task, gather ground truth in code<br/>(Drive files, Gmail drafts and sent, task logs),<br/>then ONE LLM judge call per task.<br/>90%-plus confidence of actually-done auto-corrects;<br/>less than that surfaces as a question;<br/>judge failures alarm once and are never<br/>reported as findings"] -.-> GRAPH
```

Notes:

- **The gate ranks its checks by survivability.** Deterministic IDs survive race conditions (two simultaneous creations collide on the same ID and one loses, correctly). Fuzzy matching catches restatements. The LLM matcher handles only the band where fuzzy similarity is genuinely ambiguous. Cheapest check first, smartest check last.
- **Honesty note:** the gate became the *single* chokepoint by decree before it was one in fact. For its first month it guarded one of the eight creation paths, and duplicates walked through the other seven. War story 8 covers what that taught us; as of 2026-07-03, every creation path routes through the single gated wrapper (shipped in Wave 1).
- **The watchdog distinguishes questions from change requests.** Early on, any human comment on a task triggered full re-execution, which is how one email got drafted twice (war story 6). Now a model classifies the comment's intent: questions get answered in-thread; only an explicit change request re-fires the work.

## 5. Notification lanes

The output side. Every message the system wants to send is a claim on human attention, and June's audit found only ~25% of them deserved real time. The target design gives every producer exactly one lane.

```mermaid
flowchart LR
    P["Any producer<br/>(19 active sources at last count)"] --> CP["Policy chokepoint in the one shared send function:<br/>per-source lane assignment, daily interrupt budget,<br/>repeat-suppression ledger keyed on content<br/>(same orphan, same deal, same dupe path),<br/>unknown source demotes to digest and gets flagged"]
    CP --> L1["LANE 1 - real-time interrupt<br/>working hours only, budget ~5/day:<br/>the human is the blocker, a deadline is today,<br/>or a canary is firing"]
    CP --> L2["LANE 2 - morning housekeeping digest<br/>one message: receipts, flagged dupes,<br/>reconciler verdicts.<br/>Says 'Nothing needs you' when true"]
    CP --> L3["LANE 3 - end-of-day digest<br/>transcript routing queue, deal-update receipts.<br/>Silent when empty"]
    CP --> L4["LANE 4 - dashboard only<br/>executor results, non-urgent staged items:<br/>visible when the human chooses to look"]
    CP --> L5["LANE 5 - log only, the repair lane<br/>job errors are the assistant's to fix,<br/>not the human's to read.<br/>Raw stack traces never DM a person"]
```

Notes:

- **Status:** lanes 2 through 5 are live as of 2026-07-03; Wave 1 shipped the notification quick wins and the lane-2 morning housekeeping digest, which also drains the buffer some findings used to vanish into (war stories, honorable mentions). The chokepoint itself, with its budgets and content-keyed ledger, is next up. June ran at 7.5 messages/day; the lane model targets 2-4/day with more information delivered, not less.
- **The interrupt bar is a prompt, not code.** "Is this worth interrupting a human right now" is one Sonnet call per candidate, with the criteria in an editable markdown file. Changing the bar is an edit, not a deploy. The gate fails closed: if the model call errors, the message is held, because a held email is recoverable and a sprayed inbox is not (war story 1).

## 6. The daily rhythm

```mermaid
gantt
    title A weekday in the system's life
    dateFormat HH:mm
    axisFormat %H:%M
    section Night
    Recording reconciliation vs cloud (fetch orphans at most once) :03:00, 45m
    section Early
    Newsletter-to-podcast script, Tue and Thu :05:00, 45m
    Auth canary (a real LLM round trip; pages only if broken) :06:00, 15m
    Client-context refresh from the CRM :06:45, 15m
    section Workday
    Hourly desk review (email gate, deferred debriefs, watchdog, retries, reconciler once, canaries) :07:00, 570m
    Conditional-task check (tasks that wait for a signal) :08:00, 15m
    Drive duplicate watchdog :11:30, 30m
    section Evening
    End-of-day digest (transcript triage by letter code) :17:00, 30m
    Nightly watchdog pass, Mon-Thu :21:00, 30m
```

| Time | What runs | Where output lands |
|---|---|---|
| 03:00 | Cloud-recording reconciliation; a ledger guarantees each recording is auto-fetched at most once ever | inbox files + a report |
| 05:00 Tue/Thu | Newsletter digest becomes a podcast script, read by a cloned voice | Drive + a "ready" nudge |
| 06:00 | Auth canary: one real `claude --print` round trip | silent unless broken |
| 06:45 | Client/deal context snapshot refreshed from the CRM | a JSON file every other job reads |
| 07:00-16:30 hourly | The desk review heartbeat: email attention gate, deferred debrief delivery, stuck-task watchdog, transient-failure retries, task-health digest, the daily reconciler slot, desk-growth canary | chat (gated) + dashboard |
| 08:00 | Conditional tasks evaluated against email/calendar signals | chat on trigger only |
| 11:30 | Drive duplicate watchdog: deletes byte-identical sync forks (30-day trash undo), flags judgment calls | daily roll-up |
| 17:00 | End-of-day digest: unrouted transcripts, human replies with letter codes | chat, silent if empty |
| 21:00 Mon-Thu | Nightly watchdog pass for stuck or unanswered tasks | dashboard; chat only to escalate |
| Sunday | Week preview (18:00) and a weekend transcript sweep (20:00) | chat / file routing |
| Biweekly Fri | Alternating: personal goals coaching (odd weeks, laptop) and cross-client intelligence (even weeks, Mini) | chat DM |

Weekends are quiet by design. Most jobs also stand down when the calendar says out-of-office.

## 7. State, in one table

| Store | What lives there |
|---|---|
| One SQLite database | processed-transcripts ledger (the dedup spine), fetch ledgers, pending-classification queue |
| Append-only JSONL task graph | 969 tasks and their full log history; one CLI is the only writer |
| ~25 small JSON state files | each owned by exactly one job: seen-message ledgers, thread-to-session maps, deferred queues, canary baselines |
| JSONL logs, per component per day | every LLM verdict, every outbound message, every executor run (full prompts and outputs) |
| Editable prompt files | the interrupt bar, the persona files, the digest voice: behavior changes without deploys |

Two design rules hold it together: **every state file has one owner**, and **anything that decides whether to bother a human writes a log you can audit later**. June's notification audit (war stories 7 and 8) was possible only because every send and every gate verdict was already on disk.
