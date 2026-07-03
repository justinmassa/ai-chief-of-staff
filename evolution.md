# Evolution

Where the system goes next, and (just as deliberately) where it does not. This file is the July 2026 snapshot of that thinking, written after a full-system retro at the 5.5-month mark.

## The scorecard that set the direction

We graded the system against an agent-native lens: can an agent do everything the human can (parity)? Are capabilities exposed as small composable pieces rather than monoliths? Does the system improve without code changes?

**Improvement-over-time is the system's superpower.** The interrupt bar is an editable markdown file. The debrief persona, the digest voice, the suppress criteria: all hot-editable prompts. Every staged item and every human response is logged, and that log has already promoted one item type to full autonomy on evidence (45 approvals, 5 dismissals, zero corrections) and flagged another for demotion (proposals: 0-for-7). The system genuinely gets better between deploys.

**Parity is decent.** The dashboard's buttons and the CLI do the same things; a chat session, a terminal session, and a scheduled job can all operate the desk.

**Granularity and composability are the gaps.** Judgment moved into prompts (good), but *policy* still lives scattered across per-script code (bad): nineteen notification producers with nineteen policies, eight task-creation paths with one gate. That diagnosis writes the roadmap.

## What's next

### 1. Policy chokepoints as the system's primitives

The two fixes here (one shared send function with a per-source policy registry, one gated task-creation wrapper) are not just bug fixes. They are the system's first real *primitives*: `notify(source, content, key)` and `add_task(...)`. Once every current and future actor (the executor, chat sessions, the second machine's agents, scheduled jobs, agents not yet written) goes through those two doors, policy compliance stops being something each component implements and becomes something the system provides. A policy improvement lands everywhere at once, including in code that has never heard of it. Status: the gated task-creation wrapper shipped 2026-07-03 in Wave 1; the notification chokepoint is next up, alongside an email reconciler that will run shadow-first (principle 6).

### 2. Enforcement moves from prompts to harness

The absolute rules (never send email, never push to protected branches, never touch destructive commands) moved from prompt text into the execution harness in Wave 1 (shipped 2026-07-03): settings-level deny rules on the send/reply/forward commands in every automated session's configuration, pre-tool-use hooks as a backstop, and curated tool allowlists per session type; the task executor now runs inside this sandbox. Headless sessions necessarily run with a permission-bypass flag, and we verified that deny rules hold even under that flag, which is precisely what made them worth the migration. Prompt text is no longer the only wall. The sandboxed knowledge-vault bot (read-only allowlist, no bypass, own identity) has graduated from experiment to template.

### 3. Structured outputs for the staging pipeline

The debrief pipeline currently parses staged items out of model prose. That worked, mostly, and "mostly" produced a real bug class: a gate once tested a field the generator never emitted, which quietly turned the check off (in one case routing personal calls through the full work pipeline). Schema-validated structured outputs kill that class: the model fills a typed contract, and a missing field is a loud validation error instead of a silent pass.

### 4. A "desk" skill

Today, operating the system correctly (how to add a task through the gate, how to notify through the chokepoint, where state lives, what the invariants are) is knowledge encoded in instruction files that specific sessions may or may not load. The plan is to package it as a skill: one loadable module that teaches *any* session, on any machine, including future cloud sessions, to operate the desk correctly. Operational knowledge becomes a dependency you declare instead of prose you hope was read.

### 5. Cloud scheduling for the lid-closed problem

Some jobs are hostage to a laptop lid: a 6:30am brief does not run if the laptop slept through it. Scheduled cloud agents are the obvious answer, and a deliberately deferred one: first the digest surfaces have to exist and earn trust locally. Reliability migrations come after behavior is proven, not alongside.

## What we deliberately did not do

This list matters more than the roadmap. Both decisions cut against the ambient excitement of mid-2026, and both were correct on the evidence.

### We did not rewrite the Python backbone as agents

The skeleton (watchers, launchd schedules, ledgers, state files, retry loops) stays plain Python, and this is a considered position, revisited at the retro and kept. The retro's disease list was: policy scattered per-script, fixes not shipping the last mile, deploy drift, thin dedup coverage. Not one of those is "insufficient intelligence." Every failure the war stories document is a *structure* failure, and structure is exactly what boring code is good at. An agent deciding nightly whether to reconcile recordings would be strictly worse than a cron job that always does: less predictable, harder to audit, new failure modes, and nothing gained, because there is no judgment in "it is 3am, run the reconciler." The judgment lives inside the run, where the model already is.

The slogan version: **the system is Claude Code in a trench coat, and the trench coat is load-bearing.** Adding more Claude to the coat does not improve the coat.

### We did not chase the upstream task tool

The task-graph CLI at the desk's core is pinned to a known-good commit of an open-source project. Upstream, that project has since become a fast-moving agent-orchestration platform: nearly 1,800 commits ahead of our pin, no tagged releases, roughly 17 commits a day, much of it agent-written, with a dispatcher, TUI, federation, messaging integrations. An upgrade audit verified our pin is compatible-if-upgraded (every command, flag, and data shape we use survives), and still recommended staying put: the value on offer was three nice-to-haves against a very large unreviewed diff sitting under an hourly production desk, and the platform layer it adds is the layer this system deliberately implements itself (see the daemon war story for what happened when we let an upstream executor run beside ours).

The pin is recorded with its rationale, the working binary is backed up, and a compatibility test harness is kept ready so the decision can be revisited the day upstream ships a feature we actually need. "Not now" is a position with an exit, not a grudge.

### The meta-lesson

The through-line of the roadmap: **make the improvement loop itself cheaper.** The system already improves without code changes via editable prompts and response data. The next phase makes *policy* improve without code changes (registries and ledgers behind chokepoints), and makes *safety* survive model misbehavior (harness-level enforcement). None of that requires new intelligence. It requires the same thing every incident in [war-stories.md](war-stories.md) required: structure that fails loudly, remembers what it did, and has one door where there used to be eight.
