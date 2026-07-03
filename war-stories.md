# War Stories

Eight production incidents from five and a half months of operation, told honestly. Client and contact names are replaced with placeholders ("a client", "Client A"); everything else is as it happened. Each story ends with the principle it paid for (numbered references are to [design-principles.md](design-principles.md)).

A theme worth noticing before the details: almost every incident here is some flavor of *a component failing in a way that did not look like failure*. Very little in this list is a model being dumb. Most of it is plumbing being silent.

One more thing to know going in: these stories cluster in the later months of the system's life, and not because the early months were healthier. The early system failed constantly; it just could not *see* its own failures, so they produced quiet data loss instead of postmortems (its biggest early outage ran for two days before a human noticed, and no artifact of it survives beyond a fix commit). The stories concentrate exactly where detection got good enough to generate them. For the five-month arc that explains that shift, era by era, see [history.md](history.md).

---

## 1. The weekend the filter turned itself off

**What happened.** The system's email attention gate asks one model call per candidate email: "is this worth interrupting a human right now?" It had been working well for weeks, correctly suppressing auto-replies and routine mail. Then, one Monday morning, a partner's out-of-office auto-reply pinged the phone. Then a project-tool notification. Then routine client mail. The whole inbox was spraying into chat, exactly the noise the gate existed to kill.

**Root cause.** The shared CLI auth had expired on Friday evening. Every LLM call in the pipeline had been failing with a 401 all weekend. The gate's error handler failed *open*: on any error it returned "SURFACE." A dead login had silently turned the filter into a pass-through. Worse, the failure was invisible-as-a-failure: it read as annoyance, not breakage, so nothing about it demanded a fix. The gate criteria were fine; the gate was simply not running.

**The fix.** Three separate hardening changes came out of one dead login. The gate now fails closed: on any error, suppress, because a held email is not lost (it stays in the inbox for batch triage) but a sprayed channel cannot be un-sprayed. Held emails are not marked processed, so a healthy run after recovery can still surface a genuinely urgent one. A gate-down alarm pages exactly once when every gate call in a cycle errors, and once on recovery, deduplicated through a state flag. And the root cause got its own fix: headless jobs moved from the interactive keychain login to a long-lived OAuth token, with a daily auth canary doing one real round trip and paging the moment the pipeline's shared auth dies.

**The principle.** Fail open or fail closed is a per-component decision, decided by what failure costs (#2). And anything that fails quiet must alarm, or an outage looks like a healthy, peaceful system (#3).

---

## 2. The nightly clone factory

**What happened.** Over about two weeks, the task desk grew from ~30 open tasks to 94, with heavy duplication. Every night around 3am, the same handful of meetings would get re-processed, re-debriefed, and re-staged as fresh follow-up tasks. The human-facing symptom was a desk full of near-identical work items, several stale, some already done.

**Root cause.** Two compounding failures. First, the nightly reconciliation job matched cloud recordings against the processed ledger *by raw title*, and titles containing "/" were sanitized differently by each delivery path (one automation swapped slashes to spaces, the direct fetch swapped them to hyphens). Those recordings never matched, were judged "orphans" forever, and were re-fetched and re-processed nightly, about eight per night. Re-fetched transcripts had no calendar match, so their staged items carried no client, and the dedup gate's clientless branch quietly declined to check them at all. Fuzzy title similarity scored genuine rewordings of the same task at 0.58-0.75, under the 0.78 duplicate threshold. Second, a task-runner daemon had just been correctly disabled (story 5), which removed the only autonomous queue-drainer: inflow continued while outflow stopped.

**The fix.** Normalized filename matching. A fetch ledger guaranteeing each recording is auto-fetched at most once, ever, with a repeat appearance escalating as an alert instead of a re-fetch. The dedup gate learned to check clientless items against recent staged tasks with a model matcher for the ambiguous band. The processor now deletes inbox files on already-processed skips. And a desk-growth canary alarms if open tasks jump by 12 in a day or cross 75 total, so the *next* flood announces itself. The desk was manually cleaned from 94 to 58 open tasks, with an audit note on every closure and a backup of the graph taken first.

**The principle.** When a string comparison quietly decides something important, it will eventually decide wrong in a way nobody can see (#7). Ledgers beat retries (#5). And floods need canaries because humans normalize gradual noise (#3).

---

## 3. The to-do list that was actually a stack trace

**What happened.** During the same weekend auth outage as story 1, the daily task reconciler ran its check of every open task. Monday's output: fifteen items at the human, each politely asking "please confirm whether this task is actually done." Every single line, read closely, said the same thing: "judge LLM call failed."

**Root cause.** The reconciler's per-task judge threw on every call (the 401 again). Each exception was swallowed into a safe-looking "unknown" verdict, and the policy for unknown-on-active-work was "surface it for human confirmation." Individually defensible; in aggregate, a broken component had laundered its own failure into a fifteen-item human decision queue. It checked nothing, and then delegated its confusion to a person, formatted as diligence.

**The fix.** A thrown judge call is now flagged as a system fault, distinct from a genuine "unknown" verdict, and system faults are counted but never surfaced as findings. The reconciler stands down entirely when the auth canary already knows auth is dead (the canary owns that alarm; no point running a judge with no judgment available). And if auth looks healthy but every judge call still fails, one JUDGE-DOWN alarm fires, never a list.

**The principle.** Alarms are for systems; questions are for humans; never dress the first as the second (#3). A failure that arrives formatted as work is the most expensive kind of noise, because the human has to *do* something with each unit of it.

---

## 4. The fix that wasn't running

**What happened.** The fail-closed gate fix from story 1 was written, tested, code-reviewed, merged to main, and celebrated. The next duplicate-adjacent flood happened anyway: a housekeeping job DM'd two dozen raw file paths, a quarter of them pure bookkeeping noise, in exactly the format a merged fix was supposed to have killed.

**Root cause.** The system runs from a working folder that launchd jobs point at. That folder was parked on a stale side branch, so everything merged to main since the parking (including the gate fail-closed fix and the reconciler abort-and-alarm) had simply never run. Documented behavior and actual behavior had diverged with zero signal. Audits found the live folder on the wrong branch three separate times in one month; the third occasion happened to be benign, which is not the same as safe.

**The fix.** Immediately: move the live folder back to main, which retroactively "shipped" two major fixes that had been merged and dormant. Structurally: a deploy-drift canary in the hourly heartbeat that compares the running folder's HEAD against origin/main and alarms on divergence older than a day. Testing cannot catch this class, because the tests pass beautifully on the branch that is not running.

**The principle.** Merged is not deployed (#9). Deployment state is invisible by default and needs its own canary like everything else (#3).

---

## 5. The task that ran 113 times

**What happened.** The task-graph tool ships with an optional coordinator daemon that auto-assigns ready tasks to agents. It ran alongside the system's own executor for a while, mostly unnoticed. An audit of the graph's history found 134 double-run incidents, including one modest folder-verification task that had been spawned *one hundred and thirteen times*.

**Root cause.** Two executors, one queue, no coordination. The system's own executor fires on explicit triggers (a Go click, an auto-tier item, a watchdog re-fire) and records its work in task logs. The daemon knew nothing of any of that; it just saw "ready" tasks and cheerfully assigned them, again and again. Neither executor was wrong by its own lights. The system was wrong by construction.

**The fix.** Disable the daemon: auto-assign off in config, service stopped, and (because the daemon is not launchd-managed) a verification script that checks it *stays* off, run as a regression guard. The graph's config disable is defense-in-depth against someone starting the service by hand.

**The principle.** One writer per resource; one executor per queue. And a disable is an assertion, so guard it with its own check (#6, corollary). This incident is also why the desk later tolerated a duplicate flood (story 2): the daemon's removal took the only autonomous queue-drainer with it, which was still the right call.

---

## 6. The email that got drafted twice

**What happened.** A follow-up email to a client (a nuanced answer to a niche tax question) got drafted. Good draft, correct content, sitting in Gmail Drafts awaiting a human send, exactly as designed. Then it got drafted again. Two near-identical drafts to the same person, either of which might get sent, each unaware of the other.

**Root cause.** A chain of three. First, email-draft tasks are never marked done by the executor (the human sends the mail themselves, so the task waits), which means they stay re-fireable. Second, the human left a comment on the task, an innocent question ("what did you learn about the discount structure?"), and the watchdog's only response path for an unanswered comment was *re-running the entire task*, which produced draft number two. Third, and most alarming in the postmortem: the daily reconciler had matched the first draft against the *wrong task* (same recipient, different deliverable) and closed that one at 92% stated confidence.

**The fix.** One shared primitive, reused everywhere: an "already handled?" check that probes current Gmail drafts and sent mail, windowed to the task's lifetime, with a model judging whether an existing message is this task's deliverable. The executor now runs it before drafting anything (a sent match auto-closes the task; a draft match surfaces instead of duplicating). The watchdog now classifies comment intent first: questions get answered in-thread; only an explicit change request re-fires work, and even that re-fire passes the pre-draft check. The reconciler's judge was tightened to require a deliverable-level topical match: same recipient is not evidence.

**The principle.** Asserted state drifts; verified state does not (#4). Check reality before acting, at every entrance to action, not just the one where the bug happened last time.

---

## 7. Twelve orphans, announced sixty-three times

**What happened.** Each night, the recording-reconciliation job reported cloud recordings that needed a human routing decision. Useful, in principle. In one month, those nightly reports announced 12 distinct unresolved recordings a combined 63 times: four of them seven times each. The information content of a month's worth of messages was one screen's worth of list.

**Root cause.** The job's *fetch* side had a ledger (story 2's fix: each recording auto-fetched at most once, ever). The *notify* side had no ledger at all: every run re-listed everything currently unresolved. Nothing was wrong with any individual message; each was accurate. The failure was the absence of memory: the job had no concept of "I already told you this."

**The fix.** A notify-once ledger, the same pattern as the fetch ledger, keyed on recording ID: announce a new orphan once, then silence, with a single escalation at day seven. Generalizing that pattern (content-keyed repeat suppression for every message source, inside one send-function chokepoint) is the centerpiece of the notification redesign in [architecture.md](architecture.md), diagram 5. This one is told with humility: the ledger was designed after a month of spam, and the audit that quantified the 63 announcements is what got it prioritized.

**The principle.** Notify-once ledgers (#5). A channel's value is set by its worst regular sender, and repetition trains the reader to skim, which taxes every other message in the channel.

---

## 8. One email, six tasks

**What happened.** A client sent one email that needed a reply. Over the following nine days, the system created six separate tasks to draft that reply, with titles differing only in details like "$4K" versus "$4,000." Several got done (some more than once), a couple got abandoned. The human's standing complaint, "I keep seeing duplicate tasks," survived four separate dedup fixes, so a full audit went looking for why.

**Root cause.** The dedup gate worked, and that was the problem: it worked exactly where it was wired, which was one of *eight* task-creation paths (call debriefs). Voice-memo lanes, chat-session asks, interactive terminal sessions, the email-triage skill, executor-spawned agents, and manual adds all wrote to the graph raw. The audit's greatest hits: two byte-identical tasks created 39 seconds apart by an interactive session (no gate on that door); a folder-setup task re-created and re-executed a month after the identical work was completed, because done work is invisible to a gate that only checks *open* tasks; and a scheduling task that fired after the human had already handled the thing by email, because nothing probed reality at creation time. Roughly one duplicate a week was still reaching the human after all the point fixes: the gate had eight logged catches at its one door, while the daily sweep had merged exactly two pairs, ever.

**The fix (shipped 2026-07-03).** One gated entrance: a single creation wrapper that every path calls, converting dedup from a per-path feature into a system property. Full-open-set matching inside the gate (fifty-odd open task titles fit in one model prompt; no more tag-and-recency scoping that structurally hides most candidates from comparison). A reality probe at creation for email-shaped items, reusing story 6's handled-check. And matching against recently-*done* work, so completed tasks can say "already did that" instead of being politely invisible.

**The principle.** One gated entrance for state creation (#10). A gate that most writers bypass is decoration, and coverage, not cleverness, is what makes a policy real.

---

## Honorable mentions

Three smaller ones, kept short because each is one lesson wide:

- **The package-name collision.** A watcher script silently died for five days because of a naming collision with the pip package `watchdog`. Nothing paged, because the watcher's whole job was quiet processing, and quiet is what failure looked like too. This incident predates, and largely explains, the current "every automation ships with its own alarm" reflex (#3).
- **The roll-up black hole.** A noisy notifier was fixed by routing its findings into a daily roll-up buffer for a morning digest. The digest renderer was never built. Findings, including two items that genuinely needed a decision, accumulated invisibly in a JSON file for days. Noise successfully eliminated; signal, unfortunately, also eliminated. Fixing a channel by pointing it at a void is not fixing the channel (#9's "last mile" corollary).
- **The self-test that outlived its own funeral.** A temporary self-test heartbeat was added with a comment: remove after a stamped date. It kept firing for six days past its own expiry, a dozen pings of pure process chatter, until an audit found the corpse still standing. Expiry comments are hopes; expiry *checks* are code (#8's corollary, applied to the small stuff).
