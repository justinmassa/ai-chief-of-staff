# Sensorium

*The memory-extraction organ the chief of staff was missing.*

The system in [architecture.md](architecture.md) solved *access* to a person's work streams. It could see transcripts, email, and calendar, and it acted on them well. What it could not do was *remember*. It extracted tasks ("follow up with a client on Friday") but not durable recall facts ("told that client I would send the revised statement of work by Friday", "spent three days circling one acquisition thesis before dropping it"). And it was blind to everything that never passes through a transcript or an email: what got read in a browser, what got edited in a shared document, the reasoning that stayed in the person's head.

Sensorium is the subsystem that closes that gap. It passively senses what the person actually does across a day, distills the raw stream into durable memory once a night, and exposes that memory back to any agent session through a small query tool. Same philosophy as the rest of the system: **code for structure, AI for intelligence.** Dumb sensors provide the plumbing; a nightly two-stage model pipeline provides the judgment; the memory itself is plain files on disk, not a database.

It began as a reaction to a screen-recording work-journal app. That app's *mechanism* was wrong for this system (it records the screen and has no API to build on), but its *insight* was right: sense the real workday and turn it into something you can recall weeks later. Sensorium keeps the insight and throws away the screen recorder. No screenshots, ever.

## The shape of it

```mermaid
flowchart LR
    subgraph SENSORS["Sensors (dumb, atomic)"]
        EM["email"]
        CAL["calendar"]
        TR["meeting transcripts"]
        CH["browser (extension +<br/>loopback receiver)"]
        DR["shared-doc edits"]
        MSG["messaging"]
        HU["you (answers to<br/>gap questions)"]
    end
    LOG[("Append-only event log<br/>JSONL, one file per day per source")]
    subgraph DISTILL["Nightly distiller (two stages)"]
        SA["Stage A: compressors<br/>(cheap model, one per source)"]
        SB["Stage B: synthesizer<br/>(strong model, one call)"]
    end
    subgraph MEM["Memory (files on disk)"]
        NAR["daily narratives"]
        FCT["durable facts"]
        ENT["entity dossiers<br/>(people / companies / projects)"]
        Q["open questions"]
    end
    IDX[("FTS index<br/>(rebuildable)")]
    RECALL["mem tool:<br/>search / ask / entity / day"]
    BRIEF["morning brief +<br/>agent sessions"]

    EM --> LOG
    CAL --> LOG
    TR --> LOG
    CH --> LOG
    DR --> LOG
    MSG --> LOG
    HU --> LOG
    LOG --> SA --> SB
    SB --> NAR
    SB --> FCT
    SB --> ENT
    SB --> Q
    FCT --> IDX
    NAR --> IDX
    ENT --> IDX
    IDX --> RECALL
    RECALL --> BRIEF
    Q -->|"asked in chat"| HU
```

The whole thing is a subpackage of the chief of staff, not a separate program. That was a deliberate call: it reuses the parent system's battle-tested helpers (the LLM subprocess wrapper, the chat notifier, the Drive writer, the morning-brief appender) instead of rebuilding any of that plumbing. It runs as its own set of `launchd` jobs alongside the existing ones, adds no new runtime dependencies, and keeps all of its data local.

## 1. Sensors: capture, do not interpret

Every sensor does exactly four things: poll one source, normalize what it finds into a shared event shape, append those events to disk, and write a heartbeat. Zero judgment. The question "what counts as signal?" is answered later, by a prompt, never by sensor code. This is the same granularity discipline the parent system learned the hard way (see [design-principles.md](design-principles.md), principle 7: an LLM decides what a human wrote means, not a regex).

An event is one line of JSON:

```json
{
  "id": "evt_...",
  "ts": "2026-07-04T14:32:11-05:00",
  "source": "chrome",
  "kind": "page_visit",
  "title": "a roll-up thesis for a sector I was researching",
  "content": "up to roughly 1500 characters of extracted text",
  "url": "https://example.com/...",
  "entities": [],
  "tier": "full",
  "meta": { "dedup_key": "...", "dwell_ms": 312000 }
}
```

Events are append-only and partitioned by day and by source (`events/<date>/<source>.jsonl`). Every sensor is safe to re-run: appends dedupe on both the event id and a source-defined idempotency key, so a sensor that fires twice writes each event once. Sensors deliberately leave the `entities` list empty; deciding who and what an event is *about* is the distiller's job, not the sensor's.

The sensors, and what each notices:

- **Email** turns each day's sent and received mail into events (sender, subject, snippet, a trimmed body). It does no filtering; the compressor decides later what is noise.
- **Calendar** is delta-based. It snapshots a rolling window of upcoming events and diffs against the previous snapshot, so what it records is *change* (a meeting added, moved, cancelled, or a new attendee), which is the part that carries intent.
- **Meeting transcripts** picks up newly landed transcript files and emits one event per meeting.
- **Browser** is the interesting one, covered in its own section below.
- **Shared-document edits** reconstructs work on cloud docs from their revision history rather than from the browser, so a document the person actually edited registers even if the browser sensor missed the tab.
- **Messaging** covers chat platforms, where the design gets genuinely messy (see "the parts that resisted" below).
- **You** is the human channel: answers the person types back in response to the distiller's questions become events too, and feed the same night's distillation.

Each sensor writes a heartbeat on every successful run. The distiller reads those heartbeats and complains loudly if a sensor has gone quiet, because an automation that fails silently will, and its failure is invisible precisely because its whole job was to run in the background (principle 3 in the parent system: every automation ships with its own alarm).

## 2. The distiller: two stages, cheap then strong

Once a night, the distiller turns a day of raw events into durable memory. It runs in two stages, and the split is the whole point.

```mermaid
flowchart TD
    START["Nightly run for one day"] --> DRAIN["Drain any answers you typed back<br/>into events first, so your narration<br/>feeds tonight's distillation"]
    DRAIN --> CHUNK["Group the day's events by source"]
    CHUNK --> A1["Stage A compressor: email<br/>(cheap model)"]
    CHUNK --> A2["Stage A compressor: transcripts<br/>(cheap model)"]
    CHUNK --> A3["Stage A compressor: browser<br/>(cheap model)"]
    CHUNK --> A4["... one compressor per source"]
    A1 --> CAND["Candidate facts + a short<br/>per-source summary"]
    A2 --> CAND
    A3 --> CAND
    A4 --> CAND
    CAND --> B["Stage B synthesizer (strong model, ONE call):<br/>all candidates + matched entity dossiers<br/>+ yesterday's narrative + open questions"]
    B --> OUT["One structured document:<br/>deduped facts, the daily narrative,<br/>entity updates, up to a few gap questions,<br/>observed repeated procedures"]
    OUT --> WRITE["Code validates and writes the files"]
    WRITE --> BRIEF["Post a one-line summary into<br/>the morning brief"]
    WRITE --> ASK["Post any gap questions to chat"]
    WRITE --> ALARM["If a sensor is stale, or the run<br/>failed, page once. Never silently."]
```

**Stage A, the compressors, run cheap and in parallel.** For each source that had events today, the day's events are chunked and handed to a cheap model with a per-source prompt. Each compressor returns two things: a handful of candidate facts worth remembering weeks from now, and a few lines of plain-prose summary. The prompts encode what matters per source; the email compressor, for instance, is told that most received mail is noise and most sent mail matters, and to extract commitments (with their deadlines), decisions, relationship state-changes, and open loops, while ignoring newsletters and receipts. Because each compressor sees only one source and only its own chunk, this stage is cheap, parallelizable, and easy to reason about.

**Stage B, the synthesizer, runs once, on the strong model, with the whole picture.** It receives every Stage-A candidate, plus the dossiers of any entities those candidates mention, plus yesterday's narrative, plus the currently-open questions. In a single call it produces one structured document: the final deduplicated facts, a first-person daily narrative (the "what did I actually do today" view), updates to each touched entity, a small number of high-value gap questions, and a list of any repeated procedures it noticed. Code then validates that document and writes the files. The strong model is spent exactly once per night, where the cross-source synthesis actually needs it; everything upstream of it is done cheaply.

This mirrors a tiering rule the parent system arrived at independently: the cheap model for high-volume triage, the strong model where judgment has real downstream consequences. Getting a fact wrong here means a wrong memory surfaced later, so the synthesis step earns the strong model.

## 3. The memory: files are the truth

Sensorium's memory is not a database. It is a directory of markdown and JSONL files that a human can open and read and a person can hand-edit, and that any agent can grep. There is a SQLite full-text index too, but the index is disposable: it is rebuilt from the files, and if it were deleted nothing of value would be lost. Files are the source of truth; the index is a convenience. This is the same "files are the interface" discipline that runs through the rest of the system.

Three kinds of memory come out of each night:

- **Facts** are the ground truth. Each is one plain past-tense sentence with the names, dates, and amounts intact, tagged with a type (commitment, decision, state-change, activity, preference, answer, open-loop), the entities it involves, the source events it came from, and a confidence level. "Told a client I would send the revised statement of work by a specific date" is a fact. Facts are what you trust.
- **Narratives** are the color. One markdown file per day, a few hundred words in the first person, narrating the flow and emphasis of the day. Useful for texture; not the source of truth. When a narrative and a fact disagree, the fact wins.
- **Entity dossiers** are living documents, one per person, company, or project. Each has a "current state" block that gets rewritten every time the entity is touched, and a dated log underneath it. The night's log block for a given date replaces itself on a re-run rather than duplicating, so the dossier stays idempotent. Over weeks, a dossier accumulates the whole arc of a relationship: a client's dossier will carry the story of a deal from first contact through each meeting, assembled one night at a time.

There is also a set of open questions and a small feedstock file of observed procedures (more on both below). Raw events are kept for a limited retention window and then swept; the distilled facts, narratives, and entities are what persist. Nothing leaves the local machine.

## 4. The human channel: a "why" sensor

Sensors can capture *what* happened. They cannot capture *why*. Some of the most valuable memory (a decision reversed, a big unexplained block of focus, a deal that went quiet on purpose) lives only in the person's head. So the distiller is allowed to ask.

When the synthesizer hits a genuine gap (an apparent decision it cannot pin down, a large block of time it cannot explain), it may emit a small number of gap questions per night, and only when the payoff is high. Those questions post to chat with short ids. The person answers in the normal chat thread; a one-line command records the answer, which drops a file that the *next* night's distiller drains back in as a fact. Questions the person ignores expire after a few days. The rule is that this channel is never a nag: a strict daily cap, a high bar for asking, and automatic expiry, because a "why" sensor that pesters gets muted, and a muted channel is worse than none.

## 5. The browser sensor and the privacy tiers

Passive browser capture is where the privacy design has to be explicit, so it is worth its own section.

First, Google-native work needs no browser capture at all: document edits are reconstructed from revision history, and mail and calendar are already covered by their own sensors. Everything else is handled by a tiny browser extension talking to a small local receiver that listens only on the loopback interface (never exposed to the network) and requires a bearer token. The extension tracks how long a page is actually visible and, past a dwell threshold, extracts a bounded amount of text and posts it to the receiver.

The heart of it is a per-domain tier model, driven by a single editable config file, so tuning privacy is a one-file edit and not a code change:

| Tier | What is captured | For |
|---|---|---|
| **full** | title, url, and a bounded slice of page text | work domains where content is the point (docs, code hosting, professional networks) |
| **presence** | title and url only, no body text | the default for any unknown domain |
| **fact** | origin and dwell time only, never any text | financial and banking domains: the memory records "spent time in a banking app", never a number or a line of content |
| **ignore** | nothing at all | entertainment and personal domains |

Financial and personal domains never have their content captured, by construction. Unknown domains fall to presence, the conservative default, rather than full. There are no screenshots, no keylogging, and no form values, anywhere. The tier for financial sites deliberately records only that time was spent there, which is a good litmus test for the whole design: the memory can know you were working in a banking app for twenty minutes without knowing a single figure you looked at.

The extension also fails closed: if it cannot reach the receiver to learn a domain's tier, it captures nothing rather than guessing generously. Held-back capture is recoverable; over-capture is not.

## 6. Recall: ask your memory

All of this is only worth building if the memory is easy to get back out. Recall is a small command-line tool with a handful of verbs, and it is wrapped as a skill so that any agent session (a chat, a terminal, a scheduled job) can query the memory the same way.

- **search** runs a full-text query and returns compact rows: kind, id, date, snippet.
- **ask** is the natural-language front door. It retrieves the matching facts and narratives, then asks the model to answer *only from that retrieved context*, with citations back to specific fact ids. If nothing matches, it says so plainly ("memory has nothing on this") rather than inventing an answer. Asking "what did I promise a given client?" returns the answer grounded in the actual commitment facts, each cited.
- **entity** prints a dossier: a person's, a company's, or a project's current state plus its dated history.
- **day** prints a date's narrative.

Grounding recall strictly in retrieved facts, and citing them, is the design guard against a memory system's worst failure mode: confidently recalling something that never happened. If it is not in the facts, `ask` will not say it.

The distiller also posts a one-line summary into the existing morning brief every night ("yesterday: N events distilled into M facts across K entities"), so the memory surfaces where the person already looks, without adding another thing to check.

## 7. The weekly curator

Left alone, a memory that only ever appends gets worse over time: duplicate facts pile up, resolved open-loops stay open, entity "current state" blocks drift out of date. So once a week a curator runs on the strong model. It reads the recent facts and all the entity dossiers and proposes consolidations: merge duplicate facts, fold resolved open-loops shut, refresh each entity's current-state summary, and archive facts that have stopped mattering.

Two safety properties matter here. First, the curator never deletes: facts it retires are *moved* to an archive with a reason attached, never dropped, so a wrong consolidation is always recoverable. Second, and enforced in code rather than trusted to the prompt, the curator can write nothing outside the memory directory. That constraint has a test asserting it, because "prefer a smaller, truer memory" is only safe if "smaller" can never reach past the memory store.

The curator also does one speculative thing, described next.

## 8. Suggesting skills, never building them

Each night the synthesizer notes any repeated procedures it observed (a sequence of steps the person did more than once). The curator aggregates these over a rolling window, and when some procedure has recurred enough times, it posts a suggestion to chat: "this looks like a repeatable procedure; here is an outline; want it as a skill?"

The hard rule, load-bearing and deliberate: **the system suggests skills, it never creates them.** A suggestion is a chat message with an outline. It is never a file written to disk. Turning a suggestion into an actual skill is always a human decision. This is drawn from an autonomous-agent design that lets a system mint its own procedural skills over time, adapted with a human kept firmly on the create step. Autonomy here is earned the same way it is everywhere else in this system (principle 1): the memory can propose, but a person decides what becomes a permanent capability.

## The parts that resisted

In the spirit of the rest of this repo, the honest disclosures.

**Messaging is the dangling thread.** Some chat platforms expose a clean local read path; others require a provisioned token that a headless background job cannot easily obtain, or an on-machine helper app that is awkward to drive from a scheduled job. Those sources shipped as heartbeating stubs: they announce themselves as "no source, skipped" in the staleness report rather than pretending to work. A stub that is honest about being a stub is better than a sensor that silently captures nothing.

**Not every source that captures a lot captures the right thing.** An early version of the shared-document sensor pulled *every* modification to a shared drive, which on a busy day meant it was mostly logging automated writes, build artifacts, and backup files rather than anything the person actually did. It inflated one day's memory with a pile of junk. The sensor was pulled back out of the nightly run until it could be filtered down to genuinely human-authored edits. The lesson is an old one restated: capture volume is not capture value.

**A time-parsing bug proved why you verify a real run.** The email sensor mis-parsed one uncommon date-header format, which sent those events into a day-bucket the distiller never reads, and dropped them silently. Nothing errored; the emails simply vanished from memory. It was caught only by watching an actual night's run against reality rather than trusting green tests, which is the same "verify a real run before believing it" discipline the parent system's deploy-drift story teaches (principle 9: merged is not deployed, and by extension, passing is not proven).

## Where it sits

Sensorium is one organ of the larger system, not a replacement for it. The chief of staff still processes transcripts, stages follow-through, drafts email, and runs the desk. Sensorium adds the thing that was missing underneath all of that: a memory that accumulates, that can be asked, and that gets a little truer every week without a single line of code changing. The trench coat learned to remember.
