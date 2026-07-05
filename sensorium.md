# Sensorium: The System Grows Senses

*Added July 4, 2026, one day after the five-month retrospective declared construction season over. The [epilogue in history.md](history.md#epilogue-the-system-grows-senses-july-4) has opinions about that timing; this file explains the organ itself.*

For five months the system only knew what flowed through three pipes: meeting transcripts, the email it was asked to gate, and the task desk. Everything else about the operator's working day (what he read, what changed on his calendar, what he touched, what he browsed) evaporated every night. Sensorium is the memory-extraction organ: passive sensors watching those streams, an append-only event log, a nightly distiller, and durable memory stored as plain files with a query CLI on top. It was built in a day (a second coding agent drafted, the resident assistant reviewed and merged) on the parent system's exact motto: **code for structure, AI for intelligence.** Dumb sensors emit events. All judgment lives in editable prompts. Memory is files, not a database.

## The pipeline

```mermaid
flowchart LR
    subgraph S["Passive sensors (working hours)"]
        E["email"]
        C["calendar deltas"]
        T["meeting transcripts"]
        B["browser extension<br/>(capture tiered per domain)"]
    end
    RCV["loopback-only receiver<br/>(token lives solely in the<br/>installed job definition)"]
    B --> RCV
    LOG[("append-only event log<br/>one JSONL file per source per day<br/>raw retention: 30 days")]
    E --> LOG
    C --> LOG
    T --> LOG
    RCV --> LOG
    LOG --> A["Stage A, nightly:<br/>one compressor per source (mid model)<br/>filters noise, emits candidate facts"]
    A --> SY["Stage B: synthesizer (big model)<br/>dedups facts, writes the day's narrative,<br/>updates entity dossiers,<br/>asks up to 4 gap questions"]
    SY --> MEM[("memory = plain files<br/>daily narratives (markdown)<br/>typed facts (JSONL)<br/>entity dossiers (markdown)")]
    SY --> BRIEF["one line to the morning digest"]
    MEM --> IDX["full-text index<br/>(a cache; rebuilds from the files)"]
    IDX --> CLI["mem CLI:<br/>search / ask (cited) / entity / day"]
    MEM -.-> CUR["weekly curator<br/>(write-guarded to its own data dir;<br/>archives, never deletes)"]
    CUR -.-> MEM
```

The pieces, in the order the data meets them:

- **Sensors are dumb on purpose.** Email (sent plus meaningful received; a model call filters newsletter and receipt noise, not a regex). Calendar *deltas* (added, removed, moved, attendee changes), sensed live because intent signals cannot be reconstructed retroactively. Meeting transcripts, reusing the folder the main pipeline already watches. And the browser, via an extension that can only talk to a loopback receiver on the same machine. Each sensor emits events in one shared schema and does zero interpretation.
- **The event log is append-only and idempotent.** One JSONL file per source per day; every event carries a dedup key, so a sensor re-run writes nothing new. Raw events are pruned at 30 days. The distilled layer persists; the raw sensory feed does not.
- **The distiller runs nightly, in two stages.** Stage A: one compressor per source (mid-tier model, chunked) turns the day's events into candidate facts plus a source summary. Stage B: a synthesizer (big model) merges the candidates with the matched entity dossiers and yesterday's narrative, then writes the day's narrative, deduplicated typed facts (commitment, decision, state change, activity, open loop, preference, answer), dossier updates, and up to four "gap questions" worth a human answer. One summary line lands in the morning digest.
- **Memory is files.** Daily narratives as markdown. Facts as JSONL. One dossier per entity, with a running "current state" section and dated log blocks. The full-text index is a cache that rebuilds from the files at any time: the files are the source of truth, so losing the index costs a rebuild, not memories.
- **The `mem` CLI reads it back.** Search (full text), ask (a model answers over the retrieved facts and cites fact ids), entity, day, health. One behavior worth copying: on zero retrieved facts, `ask` short-circuits and says memory has nothing, without ever calling the model. An empty memory that guesses would be a confident liar; the refusal is a feature, and it is enforced in code, not requested in a prompt.

## Privacy is the architecture, not a setting

This thing watches a person work. That is the point, and it is why the privacy design is load-bearing rather than bolted on:

- **Per-domain capture tiers** for the browser sensor: `full` (page text, trimmed to a small excerpt), `presence` (title and URL only), `fact` (origin only: memory may know "he was at the bank," never what was on the page), `ignore` (nothing at all, not even presence). Unknown domains default to `presence`, not `full`.
- **Financial sites and webmail never capture content**, by tier. **No screenshots, ever.** No keylogging, no form values. Capture also requires sustained visible dwell (about 45 seconds), so a tab flicked past is never sensed at all.
- **Extraction is source-gated.** Page text is read only on `full`-tier pages (plus long-form article pages, which capture a gist). The `fact` and `ignore` tiers never read page content in the first place: what is not captured cannot leak downstream, no matter what later stages do.
- **Raw events stay on local disk**, are never committed anywhere, and are pruned at 30 days.
- **The receiver is loopback-only**, and its bearer token lives solely in the installed job definition: not in the repo, not in a dotfile. The secret exists in exactly one place, the running service's own configuration.
- **The tier table is one editable JSON file.** Changing what the system is allowed to sense is an edit, not a deploy: the same improves-without-deploys property as the interrupt bar.

## Trust carried into the new organ on day one

Five months of trust scars shaped this subsystem before it drew its first breath:

- **The weekly curator is write-guarded in code.** It merges duplicate facts, folds resolved open loops, and refreshes dossiers, and every write path asserts it is inside the memory's own data directory; a test intercepts file-write calls to prove no write can land anywhere else. It archives; it never deletes.
- **Skill candidates are suggestions, never files.** When the curator notices the same procedure three or more times in two weeks, it says so in chat. It cannot create a skill, an automation, or a prompt file. The human gate (the entire career of [principle 1](design-principles.md)) was carried into the new organ on day one, without argument.

## Honest status

Days old. Do not mistake this section for modesty; it is the accurate part.

- Seven scheduled jobs live: the sensors, the nightly distiller, a retention sweep, the weekly curator, and the receiver daemon. A two-week backfill (email and transcripts only) seeded 13 daily narratives, 170 facts, and 75 entity dossiers before go-live.
- **One sensor is already benched.** The drive-activity sensor shipped, sensed garbage, and was unloaded the same day (the second lesson below).
- Two chat-network sensors are stubs awaiting access tokens; a third has no clean local data source yet and stays stubbed.
- The memory begins in late June. Ask it about anything older, or anything that happened in git rather than in email and meetings, and it will tell you it has nothing. That refusal is behaving as designed.

## Two lessons from day one

The retrospective's core finding was that silent failure never leaves; it moves up an abstraction level. The new organ took less than a day to demonstrate it twice.

**1. The timezone that hid a day of email.** A hand-rolled date parse handled numeric timezone offsets but not named zones. Emails whose date headers ended in a zone *name* were silently filed into the folder for the wrong day, and the nightly distiller reads only the folder for the day it is distilling: those events would never have been read by anything, ever. Nothing errored; every exit code was green. It was caught within hours only because the deploy was verified with a real end-to-end run instead of a passing status, which is the deploy-drift lesson ([war story 4](war-stories.md)) back in a new costume. The fix: parse named zones properly, plus a regression test built around the cursed header. The rhyme: a hand-rolled parser that cannot say "I do not understand this" fails silently by design, which is [principle 7](design-principles.md)'s corollary wearing new clothes.

**2. The sensor that mistook the machinery for its operator.** The drive-activity sensor asked the shared drive for everything modified today and got exactly that: the assistant's own automated notes-file writes, compiled build artifacts, spreadsheet backup copies, folder churn. All of it recorded as the operator's activity: one backfilled day produced dozens of junk events and roughly two dozen junk facts about "edits" the human never made. Every noise battle of the first five months was fought at the *output* (what reaches the human); this was the first fought at the *input*, and the stakes are worse there, because garbage sensed becomes garbage remembered, permanently and searchably. The sensor was unloaded the same day and stays benched until it can tell the operator's hand from the machinery's (author and file-type filters before re-enabling). This incident bought the newest design principle: [sense selectively, or remember garbage](design-principles.md).

## Why this is not feature churn

The retrospective closed with "ledgers compound; features depreciate," then declared the next season activation, not construction. One day later, this subsystem existed. We think both statements survive contact: Sensorium is not a feature. It is a ledger, the largest one yet: append-only events in, durable files out, an index that rebuilds from the files. Whether it compounds is the next era's question, and the tests it must pass are the retrospective's own three: does the ledger compound, does it alarm on its own failures, and does the boundary hold.
