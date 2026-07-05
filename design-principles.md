# Design Principles

Eleven principles, each bought with a production incident. None of these arrived by foresight; every one was extracted from a failure (the details are in [war-stories.md](war-stories.md), and for the newest, in [sensorium.md](sensorium.md)). They are ordered roughly by how often they turn out to apply to the next thing we build.

---

## 1. Autonomy is earned, not granted

**The principle.** New capabilities start at the lowest trust tier that makes them useful, and they buy promotions with logged evidence, not optimism. The trust ladder has four rungs: auto-execute (internal, reversible), auto-draft (external but reversible: a Gmail draft the human sends), approve (waits for an explicit Go), suppress (never becomes work at all).

**The incident.** Client-notes updates spent weeks at the approve tier, generating a click for every routine "append this meeting summary" item. The response log eventually showed 45 approvals, 5 dismissals, and zero cases where the human added corrective context. That record, and nothing else, promoted the internal auto-execute tier to self-closing. Meanwhile the same log showed proposal-drafting going 0-for-7: seven staged proposals, seven dismissals. Proposals stay pinned at approve forever, and the next iteration demotes them out of task-staging entirely.

**The mechanics.** Every staged item and every human response (go / dismiss / comment) appends to one log file, 734 entries so far. A miner reads it for promotion candidates: 10+ approvals with under 10% correction. The promotion itself is still a human decision. The key property: the system gets more autonomous only along paths where the human has already stopped adding value, and there is a written record of why.

**Corollary.** A promotion loop without a demotion loop is a ratchet. The 0-for-7 discovery is why the demotion side now exists on the roadmap: item types over 50% dismissal get flagged for suppression.

---

## 2. Fail open or fail closed is a per-component decision, decided by the cost of the failure

**The principle.** "Fail open" (on error, let things through) and "fail closed" (on error, hold everything) are both correct, for different components. The deciding question: what does the failure cost, and is it recoverable? Noise you cannot un-send; a held item you can still deliver.

**The incident.** The email attention gate (one model call per candidate email: "is this worth interrupting a human right now?") originally failed open, on the theory that missing an urgent email was the worst case. Then the CLI auth died on a Friday night. Every gate call errored all weekend, the gate silently became a pass-through, and Monday morning the whole inbox sprayed into chat: a project-tool notification, routine client mail, a partner's out-of-office auto-reply. The filter's failure mode was indistinguishable from the filter not existing.

**The fix and the rule that fell out.** The gate now fails closed, because a suppressed email is not lost: it sits safely in the inbox for batch triage. Held is recoverable; sprayed is not. But the debrief *reviewer* pass (a second model that trims staged items) still fails open, because its failure cost is a few extra dashboard rows, and failing closed there would silently discard real follow-through. Same pattern, opposite defaults, both chosen by asking what the error costs.

**Corollary.** Any component that fails closed must also alarm (principle 3), or an outage looks like a very quiet, very healthy system.

---

## 3. Every automation ships with its own alarm

**The principle.** A scheduled job that can fail silently will, and its failure will be invisible precisely because the job's whole purpose was to make something invisible (noise, dupes, drift). So no automation ships without a canary for its own failure mode, and no automation mutates anything silently.

**The incident.** The weekend gate flood (above) went unfixed for two days because it did not read as breakage; it read as annoyance. Nothing in the system knew the gate was down. The same month, a file-watcher died for five days because of a package naming collision, and nothing noticed because the watcher's job was quiet processing. The pattern kept repeating: broken components laundering their failure into noise, or into silence, instead of into an alert.

**The mechanics now.** A daily auth canary does one real LLM round trip and pages if it fails (the entire pipeline shares that auth). The gate sends exactly one "I am down" page and one "recovered" page, deduplicated through a state flag so a weekend outage does not page hourly. The desk has a growth canary (alerts if open tasks jump by 12 in a day or cross 75 total). The duplicate watchdog has a deletion cap alarm. The planned notification chokepoint reports its own weekly volume so noise regressions surface as a trend line.

**Corollary.** Alarms are for systemic failure, never for items. One page saying "the gate is down" is signal; fifteen items each saying "judge LLM call failed" is the failure wearing a to-do list as a costume (war story 3).

---

## 4. Asserted state drifts; verified state does not

**The principle.** A task record is an assertion. The email actually sitting in Sent is the truth. Any system that tracks work for a human will drift from reality, because the human keeps doing things without telling it. Do not trust the record; probe the world.

**The incident.** A task said "propose times for an intro." The human had already made the introduction by email, days earlier. The task fired anyway, and the feedback arrived verbatim in the task log: "I already connected them via email. You should have caught this." The record was open; reality was done.

**The mechanics.** Two loops now compare record to world. Before an executor drafts anything, a handled-check probes current Gmail drafts and sent mail, windowed to the task's lifetime, with a model judging whether an existing message *is* the deliverable (same recipient is not enough; it must be the same deliverable, a rule learned from a wrong-task match at 92% confidence, war story 6). And a daily reconciler walks every open task, gathers ground truth in code (Drive files, Gmail, task logs), and makes one judgment call per task: 90%+ confidence of actually-done auto-corrects the record; anything less becomes a question, not an action.

**Corollary.** Verification must be cheaper than the drift it corrects, which is why ground-truth gathering is deterministic code and only the final judgment is a model call.

---

## 5. Notify-once ledgers: remember what you have already said

**The principle.** Any recurring job that announces findings must keep a ledger of what it has already announced, keyed on content identity, not message text. Without one, every unresolved item gets re-announced on every run, and the human learns to ignore the channel, which destroys the channel for everything else.

**The incident.** The nightly recording-reconciliation job announced "orphaned" cloud recordings that needed a routing decision. The fetch side had a ledger (each recording auto-fetched at most once ever); the *notify* side did not. Result: 12 unresolved orphans were announced 63 times in one month, four of them seven times each. Every message was individually true, and the sum was spam.

**The mechanics.** The ledger pattern is small: a JSON/SQLite map from content key (recording ID, deal ID, task ID, duplicate-path hash) to first-announced timestamp. New key: announce. Known key: silence, or a single "still open, day N" digest line, with one escalation at day 7. The same pattern generalizes to every producer through the notification chokepoint, which also catches the sibling failure: the same alert re-sent an hour apart when a job double-fires, which a five-minute exact-text dedup window cannot see.

**Corollary.** Deduplicate on *what it is about*, not on the message string. Reworded repeats are still repeats.

---

## 6. Shadow first, then active

**The principle.** Anything that will mutate state autonomously runs first in shadow mode: full pipeline, real data, real judgments, zero writes, logged verdicts. It graduates to active only after its shadow record has been reviewed against reality.

**The incident (a success, for once).** The task reconciler (principle 4) was born dangerous: a thing that closes tasks on its own judgment could silently archive real work, and an earlier "did the human already do this?" auto-closer had been disabled for exactly that false-positive behavior. So the reconciler ran in shadow for its first stretch: judging, logging, touching nothing. Its shadow verdicts checked out at 90%+ precision on done-detection, and only then was the mode flag flipped to active. It has since auto-corrected dozens of records and merged duplicate pairs without a single wrongly-closed task surfacing.

**The mechanics.** Shadow mode is a config constant, not a branch. Same code path, one flag gating the writes, so what you validated is what you ship. The graduation evidence is the shadow log itself.

**Corollary.** The inverse move also matters: keep disabled-but-revivable things on disk with a documented re-enable path, and guard the disable with a regression check if the thing was actively harmful (the double-running daemon of war story 5 has a verification script that confirms it stays off).

---

## 7. LLM over regex for anything a human wrote

**The principle.** For parsing, classifying, extracting, or matching unstructured text (transcripts, emails, titles, filenames a vendor invented), reach for a model call before a regex or a string heuristic. Regex is reserved for genuinely structural patterns: timestamps, paths, IDs with guaranteed formats.

**The incident.** The single most expensive bug in the system's history was a string-sanitization mismatch. Recording titles containing "/" were sanitized differently by two delivery paths (one swapped to spaces, one to hyphens), so the reconciliation job never matched them against the processed ledger, judged them orphans forever, and re-fetched and re-processed them nightly. That fed a duplicate flood that took the desk from ~30 open tasks to 94 (war story 2). The companion failure: fuzzy string similarity scored genuine rewordings of the same task at 0.58-0.75, under the 0.78 duplicate threshold, so restatements sailed past a threshold that looked rigorous.

**The mechanics.** Transcript classification is one model call with the full text and the actual list of valid destinations. Task dedup uses string fuzz only as a cheap prefilter; the ambiguous band goes to a model that reads both titles in context. Voice-memo dates ("by Friday") resolve through the model, not a date-parsing library. Cost is managed by tiering: the cheap model for high-volume triage, the mid model wherever judgment has consequences, the big model for synthesis. Accuracy beats per-call cost, because a misclassification's downstream cost (wrong folder, missed follow-through, duplicate work) dwarfs the pennies saved.

**Corollary.** When a string comparison quietly decides something important, it will eventually decide it wrong in a way no one can see. Models fail too, but they fail loudly enough to audit if you log their verdicts (principle 3).

---

## 8. Deny rules at the harness level beat rules in the prompt

**The principle.** A safety rule that lives only in prompt text is a request. A rule enforced by the execution harness (tool allowlists, permission deny rules, sandboxing) is a guarantee. Put the absolute rules (never send email, never touch these commands) in the harness, and let the prompt carry the judgment calls.

**The incident.** The email send ban ("drafts only, a human sends") lived in an instructions file. An audit found that the chat bot's headless sessions launch with settings sources stripped for startup speed, meaning the file containing the ban was never even loaded into the very sessions most likely to be asked "just send it." The wall existed only where nobody was standing. Nothing bad happened; the audit finding was the incident.

**The mechanics.** Headless sessions run with a permission-bypass flag (they must; nobody is present to click approve), which makes prompt-level rules the *only* rules unless the harness has its own. So the enforcement is moving down the stack: settings-level deny rules for the send/reply/forward commands in every automated session's configuration, tool allowlists per session type, and untrusted text (email bodies, transcripts) fenced as data. We verified the load-bearing fact directly: **deny rules hold even when the session runs with the permission bypass flag.** The classification calls that read untrusted text run with all tools disabled outright, so a prompt-injected transcript has nothing to inject into. The sandboxed second bot (read-only allowlist, no bypass flag) is the reference build.

**Corollary.** Ask of every safety rule: "which layer enforces this if the model ignores it?" If the answer is "none," it is a hope, not a rule.

---

## 9. Merged is not deployed

**The principle.** For a system that runs from a working folder (launchd jobs pointing at a checkout), landing a fix on main means nothing until the running folder is actually on main. Deployment state is invisible by default, so it needs its own canary.

**The incident.** The fail-closed gate fix (principle 2) was written, tested, reviewed, and merged, and then the weekend flood happened anyway, because the live folder was parked on a stale side branch and the merged fix had never run. The live folder was found on the wrong branch three times in a single month; the third time was benign only by luck. Each time, every merged improvement since the parking was silently not-live: the system's documented behavior and its actual behavior diverged with no signal.

**The mechanics.** A deploy-drift canary: the hourly heartbeat compares the running folder's HEAD against origin/main and alarms if they diverge for more than a day. Small, dumb, and it closes a failure class that testing cannot catch, because the tests pass on the branch that is not running.

**Corollary.** This is the ops flavor of a broader disease the retro named "the last mile keeps not shipping": fixes built but left behind a dry-run flag, buffers written but never drained. Anything gated on a final flip needs a dated reminder or an alarm on the un-flipped state, or the graveyard grows.

---

## 10. One gated entrance for state creation

**The principle.** If a policy (dedup, validation, tagging) must hold over some store, every write path goes through one gated wrapper. A gate that most writers bypass is decoration. Dedup became a systemic property only when all eight task-creation paths were routed through a single gated entrance; before that, the gate guarded one door of eight, and duplicates walked through the other seven.

**The incident.** The dedup gate shipped after a duplicate flood and worked exactly where it was wired: eight logged dedup catches at the one gated door (call debriefs). But an audit of a persistent "I keep seeing duplicate tasks" complaint found the other seven creation paths (voice memos, chat sessions, terminal sessions, email triage, executor agents, manual adds) writing to the graph raw. Two identical tasks created 39 seconds apart by an interactive session; a task re-created and re-executed a month after the identical work was done; roughly one duplicate a week still reaching the human after all the point fixes. The gate was good; the coverage was the bug.

**The mechanics.** A single creation wrapper (gate check, then create, then annotate) that every path calls: code paths call the function, agent-facing docs and skills instruct sessions to use the wrapper command and never the raw add. Deterministic IDs make the check race-proof for once-ever work; the wrapper also probes reality (principle 4) for email-shaped items at creation, not just at execution. The same shape applies to the notification side: one send function, one policy registry (architecture.md, diagram 5).

**Corollary.** Chokepoints are also where future capability lands for free. When every agent, human, and job creates tasks and sends notifications through two functions, a policy improvement in either is instantly system-wide, including for agents that have not been written yet. Scattered policy is the disease; the chokepoint is both the cure and the extension point.

---

## 11. Sense selectively, or remember garbage

**The principle.** Noise is an input problem, not just an output problem. A system that *remembers* what it senses must be pickier about sensing than an ordinary pipeline is about notifying, because a bad notification costs one glance while a bad memory is permanent, searchable, and load-bearing for every future answer. Filter at the sensor, before anything is written down.

**The incident.** On the memory subsystem's first day ([sensorium.md](sensorium.md)), the drive-activity sensor asked the shared drive for everything modified today and faithfully recorded the machinery as the man: the assistant's own automated notes-file writes, compiled build artifacts, spreadsheet backup copies, folder churn. One backfilled day picked up dozens of junk events and roughly two dozen junk facts about "edits" the human never made. Five months of noise discipline had been aimed at the output side (what reaches the human); this was the first failure on the input side, and the asymmetry was immediately obvious: garbage that reaches an inbox gets skimmed and forgotten, while garbage that reaches memory gets *retrieved*.

**The mechanics.** The browser sensor ships with per-domain capture tiers (full / presence / fact / ignore) and reads page content only where the tier allows; unknown domains default to presence, not full. The email sensor's compressor filters newsletter and receipt noise with a model call before anything becomes a candidate fact. And the failed sensor was benched the same day rather than filtered downstream: it stays off until it can attribute changes to the operator (author and file-type filters), because the cheap place to reject noise is before the ledger, not after.

**Corollary.** For any new sensor, the burden of proof is on capture: ask "what would this pollute?" before "what would this catch?" A sensor you cannot yet filter is a sensor you do not yet run.
