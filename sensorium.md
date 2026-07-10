# Sensorium: Memory for an Operational System

An AI chief of staff can remember a conversation and still forget the work.

Chat history preserves what happened inside one exchange. Operational memory must connect what happened across email, calendar changes, meetings, documents, browser activity, messaging, and agent work. Much of that context never becomes a task or a transcript. Without a memory subsystem, it disappears between sessions.

Sensorium turns selected work events into durable, searchable memory. It senses approved sources, filters them before writing, converts their different formats into one event stream, distills the useful parts into plain files, and retrieves only what those files can support. A periodic curator keeps that memory useful without silently rewriting history.

This is not a complete record of a person or an attempt to make every action observable. Selective capture is part of the design. So are refusal, provenance, retention, and human control.

## Memory is not chat history

Chat history serves conversational continuity. It helps an assistant resume a thread, recover recent instructions, and avoid asking the same question twice. Its natural boundary is the conversation that produced it.

Operational memory serves a different job. It must answer questions that cross tools and time:

- What commitment was made, and where did it come from?
- What changed since the last review?
- What is the current state of a relationship, project, or open loop?
- Which source should a person inspect before acting?

That requires more than storing transcripts. The system must decide what to sense, preserve the source trail, separate raw evidence from distilled memory, and decline to answer when retrieval does not support a response.

Sensorium therefore operates as its own subsystem, with its own inputs, files, controls, failure behavior, and maintenance loop.

## The loop, from sensing to curation

```mermaid
flowchart LR
    S["Approved source categories"] --> F["Filter before capture"]
    F --> N["Normalize into append-only events"]
    N --> D["Distill by source, then synthesize"]
    D --> M["Durable file memory"]
    M --> I["Rebuildable full-text index"]
    I --> R["Retrieve relevant context"]
    R --> A["Answer from context or refuse"]
    M --> P["Trace facts and narratives to recorded sources"]
    N --> T["Apply retention by source class"]
    M --> C["Curate, archive, and refresh"]
    C --> M
```

The loop has nine distinct jobs.

1. **Sense.** Source-specific collectors observe approved categories such as email, calendar changes, meeting transcripts, browser activity, document changes, selected messaging, and agent-session summaries. Each collector knows how to read one source. It does not decide what the day meant.

2. **Normalize.** Every accepted observation becomes a small event in a shared shape. Events are append-only and carry a stable deduplication key, so rerunning a collector does not create a second copy of the same observation.

3. **Distill.** A first pass compresses each source separately and removes routine noise. A second pass combines the useful candidates with recent memory, producing a daily narrative, typed facts, entity updates, and a small set of questions where a human answer would close an important gap.

4. **Store.** The durable memory layer uses plain files: daily narratives, structured fact records, entity dossiers, human answers, procedure observations, and archived facts. These files are the authority.

5. **Index.** A ranked full-text index is built from the memory files. It covers narratives, facts, and entity dossiers. The index improves recall speed, but it owns no memory. If it is lost or corrupted, the system rebuilds it from the files.

6. **Retrieve.** Search returns matching memory records. Question answering receives only the retrieved context, not unrestricted access to the rest of the system.

7. **Cite.** Facts retain references to supporting events. Daily narratives point to durable fact records. Retrieval also exposes the records it used so a person can inspect the trail.

8. **Retain.** Raw events follow source-aware retention rules. Events that can be recovered from an external system may expire after the retention window. Events that are themselves the only usable copy are preserved.

9. **Curate.** A periodic curator merges duplicates, closes resolved loops, refreshes current-state summaries, and moves stale records into an archive. It archives evidence rather than destroying it.

These jobs stay separate for a reason. A collector should not infer a commitment. A search index should not become the source of truth. A model should not invent an answer because retrieval returned nothing.

## Files are the authority

Sensorium uses a database only as disposable search infrastructure. Durable memory remains in human-readable or line-oriented files.

That choice creates several useful boundaries:

- A person can inspect, back up, compare, or repair the authoritative memory without a special database tool.
- The search layer can be rebuilt at any time.
- Curation changes the durable files through guarded write paths, not hidden index state.
- A search failure costs convenience, not memory.

The current search layer is ranked full-text retrieval. It is not vector search and does not claim to understand semantic similarity beyond the text it indexes. That narrower design is easier to inspect and rebuild.

## Provenance and what a citation proves

Memory is useful only when a reader can ask, "Why does the system believe this?"

New events carry a typed, pointer-only locator back to their source. The locator contains only the information needed to navigate toward the source. It does not copy the source body. The system accepts only known locator shapes and excludes malformed or oversized locators before persistence.

The trace then works in layers:

```mermaid
flowchart LR
    NR["Narrative reference"] --> F["Durable fact"]
    F --> E["Supporting event"]
    E --> L["Source locator"]
    L --> PS["Primary source or navigation instruction"]
```

Facts retain the events that support them. Daily narratives cite durable fact references. Before a narrative is written, a guard converts temporary references into durable ones and removes any marker that does not resolve to a known fact.

That guard verifies reference existence and resolvability. It does not prove that the source semantically supports every word of the claim. A resolvable citation establishes traceability to a recorded fact, not independent truth.

The source lookup surface has another limit. It can inspect retained local events and show a link or source-specific retrieval instruction. It does not yet perform a complete live re-fetch and semantic comparison for every source. Older events created before provenance support may have no locator. An externally backed event may also expire before its locator is preserved somewhere more durable, which can break the local fact-to-source walk. Long-term locator preservation remains open work.

Question answering has a narrower citation contract than daily narratives. The model is instructed to cite fact references, and the retrieval source list is printed with the answer. Those answer-level citations do not pass through the narrative citation guard.

## Grounded answers and refusal

Retrieval should narrow what the model is allowed to claim.

If a search returns zero records, Sensorium stops before calling a model and reports that memory has nothing on the topic. This is a code-enforced refusal.

If retrieval returns records that still do not answer the question, the model is instructed to answer from the supplied context only and to refuse when that context is insufficient. This second boundary is instruction-governed rather than independently verified.

The distinction matters. Empty-result refusal is deterministic. Judging whether nonempty context is relevant still depends on model behavior. The two boundaries are not equally enforced.

## Privacy begins before the event log

Filtering after capture is too late. By then the sensitive material already exists in the memory pipeline. Sensorium applies source-specific controls before an event is written.

### Browser capture tiers

Browser sensing uses four editable tiers:

- **Full:** store a limited text excerpt and page metadata.
- **Presence:** store that the page was visited without its body text.
- **Origin only:** retain only the broad source category, not the page contents.
- **Ignore:** capture nothing.

Unknown sites default to presence rather than full capture. Sensitive categories do not permit content capture. Ignored pages are not read. Browser sensing excludes screenshots, keystrokes, and form values, and it requires sustained visible attention before recording a visit.

### Messaging deny rules

Selected messaging sources share an editable deny mechanism. A conversation can be excluded by a stable source reference or by a name pattern. Denied conversations are skipped before message history is fetched, so their contents never enter the event log. Operational logs record only aggregate skip counts.

Assistant-operated conversation spaces are excluded by default. Bot-authored messages are filtered, and repeated notices carry stable deduplication keys. These controls keep the system from re-ingesting its own briefs, alerts, and replies as new facts about the world.

### Local capture and retention

Raw events stay in local, uncommitted storage. Retention depends on whether another durable source exists:

- **Externally recoverable events** may be pruned after the configured retention window because the originating system remains the primary record.
- **Self-primary events** persist because the local event is the only usable copy. This class includes captures whose source may disappear, human answers recorded only in Sensorium, and messaging records that do not yet support reliable round-trip retrieval.

Distilled narratives, facts, entity dossiers, and fact archives remain durable file memory.

## Curation without silent history rewriting

Accumulating facts is easy. Keeping them useful is harder.

The curator periodically reviews active memory. It can merge duplicate facts, mark resolved open loops, refresh an entity's current-state summary, and move stale facts into an archive with a reason. Archived facts remain available as evidence.

All memory mutations are code-guarded to the Sensorium data area. Outbound notices use the system's shared notification service, so the write boundary applies to memory changes rather than every side effect of a curator run.

The curator can also notice a repeated procedure and suggest that it may deserve a reusable skill. That is a suggestion only. It cannot create a skill, automation, or prompt file. The frequency threshold is curator policy, not a separate code-level invariant.

## Current status

Status below is current as of **July 10, 2026**. "Live" means implemented and active in the installed subsystem. "Limited" means active behavior with a material boundary. "Experimental" means useful behavior that remains policy-driven or is still being evaluated. "Deliberately disabled" means the component is kept out of the live flow on purpose.

| Source or capability | Status | Current boundary |
|---|---|---|
| Email, calendar deltas, and meeting-transcript sensing | Live | Collectors normalize approved work events; distillation removes routine noise. |
| Tiered browser sensing | Live | Capture depth is source-specific, sensitive categories are restricted, and ignored pages are not read. |
| Cloud-document content diffs | Live | A noisy activity-list design was replaced with filtered capture of substantive changes in supported document types. |
| Provider-specific team messaging | Live | Selected providers are active behind shared pre-fetch deny rules and bot filtering. |
| Agent-session summaries | Live | Compact work summaries enter the event stream; they are not a publication of raw session history. |
| File memory and ranked full-text retrieval | Live | Files are authoritative; the index is a rebuildable cache rather than semantic or vector memory. |
| Empty-result refusal | Live | Zero retrieval stops before a model call. |
| Source locators and narrative fact references | Limited | New records are traceable, but older events may lack locators and semantic support is not independently verified. |
| Primary-source lookup | Limited | It provides locators or retrieval instructions from retained events; complete live re-fetch is not implemented for every source. |
| Nonempty-context refusal and answer citations | Limited | Both rely on model instructions; answer citations are not passed through the narrative citation guard. |
| Procedure-to-skill suggestions | Experimental | The curator may suggest a reusable skill but cannot create one. |
| Unified messaging adapter | Deliberately disabled | The generic adapter remains outside the installed flow until it can run with the required access and privacy controls. |
| Additional enterprise messaging source | Deliberately disabled | Deferred until there is a clean, supportable capture path. |

## The design principle

Sensorium is a controlled memory loop, not a surveillance archive and not a database that happens to contain chat logs.

The reusable pattern is simple: filter before writing, keep raw evidence separate from distilled memory, store authority in inspectable files, treat search as disposable infrastructure, preserve a source trail, refuse unsupported answers, and curate by archiving rather than erasing.

The system becomes more useful as memory compounds. It remains trustworthy only if the boundaries compound with it.
