# An AI Chief of Staff

*or: Claude Code in a trench coat*

This repo documents a personal AI chief of staff that has been running in production for about five and a half months. It supports one partner (me, Justin) at Remix Partners, a two-partner AI consulting firm. The assistant is named Stafford. This is the story of how it is built, the design principles it converged on, and the incidents that taught them.

**There is no code here.** The system itself lives in a private repo with five months of client context woven through it. What is shareable is the architecture and the lessons, which turn out to be the transferable part anyway.

## What it does

- **Processes meeting transcripts.** A wearable voice recorder and Google Meet transcripts land in a Drive folder. Within ~30 seconds a watcher picks each file up, dedups it (four layers), matches it to a calendar event, classifies it with one LLM call, and routes it to the right client folder.
- **Stages follow-through after calls.** For every business call it does its homework first (client notes, recent email with the attendees, CRM deal data, prior partner discussions), then drafts the follow-up items and assigns each one an autonomy tier: do it, draft it, ask first, or say nothing.
- **Drafts email. Never sends it.** Gmail drafts only. Sending is a human act. This is the system's most absolute rule, and the docs below spend real time on how it is enforced.
- **Runs a task desk.** A dependency-aware task graph rendered by a local web dashboard: Go / Pause / Done / Dismiss buttons, an uncertainty punch list, a watchdog for stuck work, and a nightly reconciler that checks recorded state against reality.
- **Talks in chat.** A Google Chat bot that polls every 2 seconds, with one persistent Claude session per thread.
- **Briefs and digests.** End-of-day transcript triage answered with letter codes, a Sunday week preview, biweekly goals coaching, and twice-weekly newsletter-to-podcast scripts read in a cloned voice.
- **Remembers the day.** A newer subsystem (Sensorium) passively senses what the person does across email, calendar, meetings, browsing, and doc edits, then distills it each night into durable, queryable memory: daily narratives, structured facts, and per-entity dossiers you can ask in plain language. See [sensorium.md](sensorium.md).

## The philosophy

**Code for structure, AI for intelligence.** The one-line architecture is: ledger + LLM + skills + markdown = Claude Code in a trench coat. Python, launchd, SQLite, and JSON state files provide the skeleton: watchers, schedules, ledgers, dedup, retries, alarms. Every judgment call (classify this transcript, decide whether this email is worth an interruption, draft this reply, match this task against that one) is a `claude --print` subprocess. There is no agent framework, no vector database, no queue infrastructure. Boring parts stay boring on purpose.

**Human attention is the scarce resource.** The system is not measured by how much it does. It is measured by whether the person it serves sees fewer, better things. Most of the hard engineering documented here (notification lanes, dedup gates, fail-closed filters, notify-once ledgers) exists to defend one person's attention from the system's own enthusiasm.

**The system should improve without deploys.** The behavior that changes most often lives in editable prompt files and accumulating response data, not in code. When the human dismisses or approves staged items, that response is logged; item types that earn consistent approval get promoted to higher autonomy on the evidence.

## The arc

The system did not arrive at this architecture; it crashed into it, across six distinct eras. A two-week big bang built faster than anyone could understand it (by week three the owner had lost the thread of his own system, and said so). March killed most of what January built, including a working feature that lost to a stack of paper post-it notes, and wrote the "constitution" the system still runs on. April decided who decides. May carried peak load with minimum tending, and quietly incubated every flood June had to fight. June turned the system's tools on itself, and July moved policy from nineteen scattered scripts into single chokepoints. Everything architectural designed before the constitution is dead; almost everything after is alive. The full story, with the graveyard table and the theses the evidence forced us to revise, is in [history.md](history.md).

## The numbers (~5.5 months in)

| Metric | Value |
|---|---|
| Python scripts | ~87 |
| Lines of Python | ~34,000 (including tests) |
| Test functions | 456 |
| Meeting transcripts processed | 756 |
| Tasks through the graph | 969 (809 completed) |
| Chat messages sent (all logged) | 1,350 |
| Git commits | 702 |
| Scheduled jobs | 21 on the laptop (4 always-on daemons + 17 on timers), plus 4 on a Mac Mini |
| Model fleet | Opus for heavy synthesis, Sonnet for judgment and execution, Haiku for high-volume triage |
| Marginal LLM cost | $0 (subscription billing via the CLI; zero API-key paths) |

## Reading order

1. **[architecture.md](architecture.md)** - the two-machine topology, the core flows, the trust ladder, and the daily rhythm, as Mermaid diagrams.
2. **[design-principles.md](design-principles.md)** - ten principles, each with the production incident that taught it.
3. **[war-stories.md](war-stories.md)** - eight incidents in detail: what happened, root cause, the fix, the principle. The most useful file in the repo.
4. **[history.md](history.md)** - five months in six eras: the arc, the graveyard of dead architectures, and the theses the evidence revised.
5. **[evolution.md](evolution.md)** - where it goes next, and the things we deliberately did not build.
6. **[sensorium.md](sensorium.md)** - the sensor-and-memory subsystem: passive capture, a nightly two-stage distiller, file-based memory, privacy tiers, and asking your memory in plain language.

## Honest disclosures

- **It breaks.** Regularly, and in instructive ways. That is what war-stories.md is for.
- **Client and contact names are anonymized** throughout ("a client", "Client A"). The stories are real; the placeholders are not real initials.
- **Not everything described is fully shipped.** Where a diagram shows the designed end-state rather than today's state, the text says so. This system has a documented habit of building a fix and then not flipping it live; that habit is itself one of the war stories.
- **This is one system, not advice.** It is tuned to one person's tolerance for risk, noise, and automation. The principles traveled well for us; your constants will differ.
