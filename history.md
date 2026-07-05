# Five Months, Six Eras

*The longitudinal story: how the system in [architecture.md](architecture.md) got that way.*

The rest of this repo describes the system as it stands and the incidents that shaped it. This file is the time axis: five and a half months compressed into six eras, with the monthly numbers, a graveyard of dead architectures, and the theses that had to be revised once the evidence was actually read.

A confession up front, because it explains why this file exists. The first draft of our five-month retrospective read as "last month's diseases, cured." Not because the last month was special, but because **the repo's own memory is recency-biased by construction**: the changelog was only split out of the instructions file in late April, so its detailed entries start in June, and January through May live almost entirely in git history and archived design docs. Any retrospective that reads the obvious artifacts inherits the newest month's framing mechanically. Justin caught the bias; this is the corrected version, built from the complete commit history, the archived design paper trail, and metrics computed from the ledgers the system kept about itself. A system that logs everything can be audited into honesty later. That principle paid for this file.

## The numbers, month by month

All computed from the system's own ledgers, none estimated. January is 14 days (the system was born January 18); July is 3 days.

| | Jan | Feb | Mar | Apr | May | Jun | Jul 1-3 |
|---|---|---|---|---|---|---|---|
| Commits | **192** | 77 | 153 | 118 | **73** | 85 | 15 |
| Files added / deleted | +155 / -10 | +40 / -26 | +106 / **-58** | +20 / -8 | +35 / -4 | +79 / -2 | +29 / -1 |
| Transcripts processed | 77 | 144 | 98 | 121 | 155 | 155 | 6 |
| Tasks created in the graph | - | - | - | 188 | **409** | 339 | 40 |
| Chat messages sent | 105 | 187 | **317** | 293 | 213 | 224 | 13 |
| Commits touching tests/ | 0 | 1 | 5 | 0 | **30** | **41** | 7 |

(The task graph did not exist until late March; earlier eras tracked work in systems that are now in the graveyard below.)

Three shapes worth noticing before the narrative. The build peak (January) and the usage peak (May) are four months apart. The message peak (March) is two eras before the noise fixes. And tests arrive in month four of five. Every one of those lags is a story.

## The six eras

### Era 0: the big bang and the sprawl (Jan 18 to Mar 6)

Born as a transcript processor plus a commitments tracker, and then 192 commits in the first 14 days: a tracker web UI, assign-to-the-model delegation with a human review modal, two-way CRM sync, a desktop to-do app, a podcast pipeline, voice task capture, a proposal-drafting pipeline, and an agent message board. All of it under API-billing cost panic (week one contains a commit titled "CRITICAL: Switch from Opus to Sonnet to cut costs ~80%"), and with the notification firehose designed in on purpose (also week one: "Add GChat notifications to all cron jobs"). Trust burned for the first time in week two: hallucinated task completions, answered days later by a duplicate-work prevention system. The assistant's original persona was Clawdette, running on an off-the-shelf open-source agent runtime.

By February the system mostly *ran* instead of being built (77 commits, the quietest month), consolidated by one 36-commit mega-day that shipped the calendar-first transcript pipeline and the first end-of-day batching. And February 8 produced the defining artifact of the era, from the owner:

> "TBH, I am not fully aware of the commitments v. transcript processor v to do system... I am not quite sure how to advise you here."

Three weeks in, the system had outgrown its owner's mental model. He was being asked to advise on an architecture he could no longer hold in his head, and to his credit he said so instead of nodding along. Everything in the next two eras is the work of winning that back.

### Era 1: kill it until it fits (Mar 7 to Mar 31)

March holds the all-time message peak (317), the biggest deletion wave (58 files removed), and every decision that still governs the system. It opened with the largest single-day architecture ever built here: Clawdette's Desk, a queue-and-heartbeat delivery system meant to batch and prioritize every message with calendar awareness. It lived 21 days. Meanwhile the agent runtime spent the month fighting its operator (session breakage, uncontrollable narration, threading bugs, escalating workarounds), until March 19, when Justin typed the shutdown: "first can you disable Clawdette? let's stop her from whirling."

That same day carries the clearest human-machine boundary decision of the five months. Meetings stopped producing tasks. The feature that extracted action items from meeting transcripts *worked*; it was deleted anyway, 26 days after its most sophisticated version shipped, because the physical stack of post-it notes on Justin's desk was the better meeting record, and the machine's version of it competed with his own memory of what he had promised. Voice memos became the delegation channel instead: if he wants the machine to do something after a meeting, he says so into a recorder on the walk out. The code was fine. The boundary was wrong. That distinction (deleting working features because the *line* was drawn badly, not because the build was) recurs enough to earn its own thesis below.

Nine days later, the constitution. A redesign doc ordered the persona, her runtime, the queue, the heartbeat, and "all the orchestration complexity" killed; eight scripts died in one commit. What replaced them: the Stafford identity, a chat bot that is one persistent CLI session per thread, plain scheduled jobs that own their own schedules, and a dependency-aware task graph as the sole task system. Three days after that came the doctrine the next three months actually followed, five principles of which two did all the work: **stage, don't execute** and **earn autonomy over time**.

### Era 2: deciding who decides (April)

Elaboration, not invention, and nearly everything April built is still load-bearing. The dashboard became a pure window onto the task graph, holding no state of its own. The first attention contract was written: chat is for triage and urgent items only; the dashboard is for everything else. April 5 was the densest single day in the history: tiered autonomy shipped (the trust ladder in [architecture.md](architecture.md), with code-level floors the model cannot override), and every LLM call migrated from API billing to the subscription CLI. That second one mattered more than it sounds: it is the day marginal cost stopped being a design force. January's cost apparatus (usage logs, a weekly spend report) quietly stopped mattering, a whole subsystem obsoleted by a billing change. Mid-month, the watchdog declared silent failure unacceptable: no task fails silently; every task either completes or a human hears about it within two hours. And late April produced the first sign of scope discipline: an eight-phase redesign that shipped with three of its own phases deliberately skipped, and documented as skipped.

### Era 3: peak load, minimum tending (May)

The month every retrospective under-weights, and the most instructive. Usage peaked: 409 tasks created (the all-time high) and 155 transcripts (tied for the top). Build hit its floor: 73 commits, the lowest full month ever. The system carried its heaviest month while barely being touched. That is the moment it became infrastructure.

It is also the month that incubated everything June suffered. A coordinator daemon that ships with the task-graph tool was quietly double-executing work all month (134 double-runs; one folder-check task was spawned 113 times). A title-matching bug in the nightly recording reconciliation began re-fetching the same recordings every night in late May. And the month's flagship additions (a morning brief, a pre-meeting brief, a Friday priorities audit, all inspired by research into what elite human chiefs of staff actually do) were designed, built, installed, scheduled, and never switched on: all three were still behind a dry-run flag at the July retro, having never sent a single message. Combined with the old daily brief being accidentally unscheduled in a May 3 rename, the net effect is that Justin has had no morning brief of any kind for two months, and nothing alarmed, because the failure mode of a job that never fires is silence. May 15 is trust contraction #1: an auto-archiver that guessed at whether stale tasks were already done was disabled after 12 days, for guessing wrong. Justin took manual dismissal of stale work back, permanently.

### Era 4: the system turns its tools on itself (June)

The reliability program. The daemon was disabled (one queue, one executor, plus a regression check that verifies it *stays* off). Six reliability fixes shipped in a single day. The email attention gate cut desk pushes roughly in half, suppressing 78% of candidate emails. The auth-outage weekend ([war stories](war-stories.md) 1 and 3) converted three failure modes into three structural fixes and two standing canaries. And the month's irony gives the era its name: June's *new* noise was produced by the reliability machinery itself. The recording reconciler, the task reconciler, the watchdog, and the duplicate-file watchdog together sent 58 of the month's 224 messages. Each generation of fixes created the next class of noise. That observation, quantified from the message log, is what set up era 5.

### Era 5: policy centralization (July, and counting)

The third full-system retrospective (the first two ran April 1 and May 2) fanned out seven parallel audits and then shipped the findings in waves. Two security holes were closed: a dashboard reachable from beyond the machine it serves, with buttons that execute work; and transcript text (words strangers effectively wrote) able to reach a tool-holding session unsandboxed. And the era's signature move happened three times in one week: **policy moved from the many to the one.** Task creation now goes through one gated entrance instead of eight ungated doors. Notifications go through one chokepoint with per-source lanes, budgets, and repeat-suppression, instead of nineteen producers with nineteen policies. Deployment state got one canary. None of it would have been possible without an accident of January's habits: there was already a single send function and a single task CLI to stand the chokepoints on.

## What the evidence did to the theses

We came into the five-month retro carrying comfortable narratives. Reading the actual history revised most of them.

### 1. Trust moved along one line: inference versus verification

Trust expanded and contracted repeatedly over five months, but not randomly. Every contraction happened where the machine was *inferring* state: the staleness archiver guessing a task was done from time signals; the daemon assuming "ready" meant "unclaimed." Every promotion happened where the machine was *verifying* state: an executor reporting work it actually completed; a sent email sitting in the Sent folder; 45 logged approvals with zero corrections. July continued the same line in a new dimension: more autonomy, less privilege (the auto tier now runs inside an allowlist sandbox rather than with blanket permissions). The unfinished half: the promotion loop never learned to demote. Proposal drafting went 0-for-7 and stayed in the queue anyway; the demotion side of the ratchet is roadmap, not code ([evolution.md](evolution.md)).

### 2. Silent failure never left; it moved up an abstraction level

The comfortable story was maturation: a silent-failure era, then a runaway-repetition era, then a noise era, each cured in turn. The evidence does not support it. Silent failure never went away; it climbed. Early it was scripts that did not run: a broken email monitor, a crashed pipeline. Later it was features that ran but delivered nowhere: briefs firing nightly behind a dry-run flag, findings routed into a roll-up buffer no renderer ever drained, the live folder running a stale branch while fixes merged to main, a filtering gate comparing against a data field the upstream generator never emitted (dormant since March, found in July). **What actually improved was detection latency.** March's total pipeline outage ran two days before a human noticed; June's auth outage got a same-weekend diagnosis and two new canaries. The constant disease across all five months is the system not checking its own work; the eras differ only in which subsystem went unchecked. This is why "every automation ships with its own alarm" ([principle 3](design-principles.md)) is the closest thing this repo has to a law of physics.

### 3. Death was replaced by limbo

Everything architectural designed before the March 28 constitution is dead; the mean lifespan of a killed architecture was about seven weeks. Almost everything designed after March 31 is alive. That looks like maturity, and partly is. But the failure mode did not disappear; it changed shape. Post-constitution designs stopped dying and started **stalling**: three jobs installed but never taken out of dry-run, two specs written and never built, one approved design never implemented, a buffer draining nowhere for ten days. The constitution fixed *what to build on*. Nothing yet enforces *building through to activation*. The last mile is now the failure mode.

### 4. The monthly retro is the improvement engine, and it has a known defect

Each full-system retrospective (April, May, July) produced the next month's build wave, and that cadence is the most reliable process pattern in the whole history. The defect: retro output stalls at exactly the last mile described above. The May retro's three flagship jobs (designed, built, installed, never activated) are the canonical case. The fix is procedural and now standing policy: **every retro opens with an activation audit of the previous retro's output.** "Did the last round of improvements actually go live?" is the first question, not an afterthought.

### 5. Low-commit months are debt months, not calm months

February (77 commits) preceded the March identity crisis. May (73 commits, at peak load) incubated the daemon and refetch floods. The dangerous signal is *divergence*: usage climbing while tending falls, not either number alone. A quiet month in the commit log while the task counter sets records is not a system that has stabilized; it is a system accruing interest.

### 6. Deleted features are decisions, and the most stable design input in the system

Post-its over extraction (March). Manual dismissal over auto-archiving (May). Goals coaching held at biweekly instead of daily (deliberate, standing). The send button, never delegated (always). Each removal marks the same boundary, held consistently for five months: **the machine gets what is reversible or evidence-verified; the human keeps what is relational, or what certifies done-ness from knowledge only he has.** Any future feature that crosses this line should expect to be removed, working or not. In five months of churn, no design input has proven more stable than the list of things the owner took back.

## The graveyard

First-class evidence, not a footnote. Dates are 2026; names of tasks and clients are omitted per the repo's anonymization rule.

| What | Born | Killed | Lived | Why (the short version) |
|---|---|---|---|---|
| Clawdette, the original persona | Jan 18 | Mar 28 | 69 days | her runtime fought its operator daily; identity reset to Stafford |
| The off-the-shelf agent runtime under her | pre-birth | Mar 28 | - | max-turns failures, uncontrollable narration, session breakage, threading bugs |
| The commitments database (task store #1) | Jan 18 | Mar 31 | 72 days | the task graph became the sole task system |
| Commitment tracker v1 (web UI + desktop to-do app) | Jan 19 | Feb 21 | 33 days | replaced by tracker v2 |
| Tracker v2, the "post-it" web app (task store #2) | Feb 3 | Mar 28 | 53 days | replaced by the task graph and its dashboard |
| Two-way CRM sync for commitments | Jan 19 | Mar 28 | 68 days | nothing left to sync once the trackers died |
| The missed-job catchup script | Jan 18 | Mar 28 | 69 days | replaced by "each job owns its own schedule" |
| A notification queue | Feb 25 | Mar 7 | 10 days | superseded by the queue-and-heartbeat desk the same week |
| Clawdette's Desk (queue + heartbeat delivery) | Mar 7 | Mar 28 | 21 days | the constitution killed the queue, the heartbeat, and the orchestration |
| Proactive calendar blocking | Mar 19 | Mar 28 | 9 days | "never worked reliably," and it was noise |
| The Drive-folder agent message board | Jan 25 | Mar 16 | 50 days | migrated to an HTTP board on the always-on machine |
| The keyword classification waterfall (learned mappings, website lookups) | Jan 26 | Feb 21 / Mar 16 | 3-7 weeks | two classifier redesigns; one LLM call with full context won |
| Meeting commitment extraction | Jan 18 | Mar 19 | 60 days | working feature, wrong boundary: the paper post-it stack won |
| A real-time email ledger | concept only | never built | 0 days | abandoned for a batch email-triage skill |
| The 6:15am daily brief | Mar 9 | May 1 | 53 days | accidentally unscheduled in a rename; nothing alarmed |
| Its three successors (morning, pre-meeting, Friday briefs) | May 2 | never lived | - | behind a dry-run flag through July 3; zero messages ever sent |
| The staleness auto-archiver | May 3 | May 15 | 12 days | guessed at done-ness from time signals; archived work that was not done |
| Lifecycle expired-tagging | Apr 26 | May 15 | 19 days | same decision, same day, same reason |
| The task-graph coordinator daemon | Mar 28 | Jun 4 | 68 days | 134 double-runs; one folder-check task spawned 113 times |
| A stricter chat-filter cascade | May 3 | Jun 11 | 39 days | never actually enabled; replaced outright by the attention gate |
| A temporary self-test heartbeat | May 22 | Jun 11 | 20 days | outlived its own stamped expiry by six days, pinging all the way |

How to read it: the graveyard clusters at three culls (February 21, the pipeline redesign; March 28, the constitution, eight scripts in one commit; May 15, the trust pullback) plus June 4 (the daemon). The early mortality was not random churn; it was the search for the right substrate, five task stores in ten weeks until storage ("where tasks live") got separated from agency ("who acts on them"). And nothing has been killed since June 4: July deleted dead code but retired no living system. Whether that is maturity or the next debt quietly accruing is exactly the kind of question this file exists to keep asking.

## What compounded

The mirror image of the graveyard: the things that got *more* valuable every month.

The flagship arc is a logging habit from week one. The outbound message log was created in January so the persona could see what she had already sent. That same file later diagnosed June's noise problem, graded July's audit (which judged roughly 45% of June's messages pure noise), and now feeds the volume canary. Its sibling decision, one send path through one function, made from day one for convenience rather than foresight, is the only reason a one-file notification chokepoint was possible 158 days later.

Same shape everywhere. The staged-item response log (born March 31) paid for June's evidence-based autonomy promotion and every precision statistic in the retro. The processed-transcripts ledger (day one) underwrites every dedup layer built since. Prompts-as-editable-files, a January habit, matured into runtime-editable policy. And the test suite, which arrived embarrassingly late (zero test commits in April), compounded fastest of all: May and June's test discipline is why July could refactor the notification path in an afternoon without fear.

**The pattern: ledgers and single paths compound; features depreciate.** Every feature in the graveyard was depreciating from the day it shipped. Every ledger got more valuable every day it ran. If you keep one sentence from this file, keep that one.

## What the next five months inherit

1. **Activation discipline.** Definition-of-done now includes "live, or explicitly killed." Every future retro opens by auditing the previous retro's activations, and the current limbo inventory (the briefs, the unbuilt specs) gets a live-or-kill decision rather than another month of dry-run.
2. **Make trust bidirectional.** Ship the demotion loop. Proposals are the test case: 0-for-7 should have demoted itself months ago.
3. **Canary coverage as a standing question.** Each existing canary closed a specific hole after it burned. Invert it: every retro asks *which subsystem currently has no alarm*. That list is the next outage.
4. **Watch build-load divergence monthly.** The May signature (usage up, tending down) is detectable in week one, not week five.
5. **Guard the boundary.** The desk stays curated, the send button stays human, the post-its stay paper. These are not defaults awaiting revisiting; they are the product.
6. **Keep the retro cadence, and feed it the right memory.** Git and the archived design docs are the only honest witnesses to the early months. The changelog's memory starts in June; the system's does not.

## Epilogue: the system grows senses (July 4)

Implication #1 up there declared the next season activation, not construction. It lasted one day. On July 4 an entire new subsystem was built and deployed: [Sensorium](sensorium.md), a sensor-and-memory layer (passive sensors, an append-only event log, a nightly distiller, durable narratives, facts, and entity dossiers, and a query CLI that cites its sources and refuses to guess on an empty result).

Honest accounting: the letter of the thesis was falsified in 24 hours; the spirit was vindicated. This is not feature churn. It is "ledgers compound; features depreciate" executed at the largest possible scale: the system's first ledger of the operator's days themselves. And it arrived pre-shaped by five months of scars, without argument: memory is files, not a black box; the curator's write-guard is enforced in code and tests, not prose; skill candidates are suggestions in chat, never files (the human gate, carried into the new organ on day one). It also generated fresh silent-failure specimens on schedule, plus one genuinely new lesson about *input* noise; both are told in [sensorium.md](sensorium.md).

The next retrospective should treat this as era 6's opening move and judge it by this document's own tests: does the ledger compound, does it alarm on its own failures, and does the boundary hold.
