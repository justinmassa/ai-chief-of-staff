# Public AI Chief of Staff Blueprint Refresh Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Turn the public repository into a current, sanitized, logic-first blueprint that helps readers understand and build their own AI chief of staff.

**Architecture:** Preserve the repository as a documentation-only artifact. Verify claims against the private production repository, then rewrite the public material around reusable system layers, operating loops, human boundaries, and a phased build path. Historical incidents remain only as short evidence for design decisions.

**Tech Stack:** Markdown, Mermaid, a dependency-free HTML presentation, Git, shell-based link and privacy validation

## Global Constraints

- The private production repository is read-only source material.
- No production source code, private prompts, credentials, private URLs, IP addresses, machine paths, client names, raw tasks, raw messages, memory facts, or operational logs may cross into the public repository.
- No synthetic data may be presented as real system evidence.
- Metrics must be recomputed and dated, rounded and dated, or removed.
- Architecture and system logic lead; incidents are supporting evidence only.
- No em dashes.
- Designed, live, experimental, and deliberately excluded behavior must be labeled separately.
- Use generic component names where a private product or identity is not necessary to understanding.

---

### Task 1: Current-State Documentation Audit

**Files:**
- Create: `docs/audits/2026-07-10-public-docs-audit.md`
- Read: `README.md`
- Read: `architecture.md`
- Read: `design-principles.md`
- Read: `evolution.md`
- Read: `history.md`
- Read: `sensorium.md`
- Read: `war-stories.md`
- Read: private production code and documentation without modifying them

**Interfaces:**
- Consumes: public documentation at commit `b14b243` and current private production state
- Produces: a sanitized claim inventory with verdicts `CURRENT`, `STALE`, `DESIGNED_NOT_LIVE`, or `REMOVE_PRIVATE`; a coverage-gap list for Tasks 2 through 6

- [ ] **Step 1: Extract verifiable claims from every public Markdown document**

Record file, line, claim, claim type, and evidence needed. Cover counts, schedules, live-status statements, command behavior, privacy rules, storage claims, model routing, and roadmap statements.

- [ ] **Step 2: Verify each claim against current evidence**

Use current code, configuration, tests, and live-status documentation in the private repository. Do not copy secret values or identifying content into the report.

- [ ] **Step 3: Expand patterns from every stale claim**

Search all public documents for the same kind of claim, including dates, counts, words such as `planned`, `next`, `stub`, `days old`, `not live`, and named schedules.

- [ ] **Step 4: Inventory missing current concepts**

At minimum verify coverage of the notification policy chokepoint, global interrupt ceiling, fleet-truth verification, live briefing surfaces, demotion loop, email obligation tracking, Sensorium messaging sensors, Drive content-diff sensing, provenance, citation guards, privacy deny rules, retention classes, and feedback-loop prevention.

- [ ] **Step 5: Write the audit report**

Include an executive summary, false or stale claims with sanitized evidence, pattern findings, missing concepts, and a human-review queue for any behavior that cannot be verified safely.

- [ ] **Step 6: Validate and commit**

Run:

```bash
rg -n 'PLACEHOLDER|\x{2014}|/Users/|100\.[0-9]+\.' docs/audits/2026-07-10-public-docs-audit.md
git diff --check
```

Expected: no unsafe matches and no whitespace errors.

Commit:

```bash
git add docs/audits/2026-07-10-public-docs-audit.md
git commit -m "docs: audit public blueprint claims"
```

---

### Task 2: Rewrite the Front Door and Add the Builder Path

**Files:**
- Modify: `README.md`
- Create: `build-your-own.md`
- Read: `docs/audits/2026-07-10-public-docs-audit.md`

**Interfaces:**
- Consumes: verified current-state claims and coverage gaps from Task 1
- Produces: the public repository's primary explanation and a phased implementation-neutral build path

- [ ] **Step 1: Rewrite `README.md` around the system logic**

Use this section order: what this is, the job to be done, system overview diagram, six operating loops, human boundary, technology choices, current dated snapshot, how to use this repository, honest limitations.

- [ ] **Step 2: Create `build-your-own.md`**

Use seven phases: reversible input/output loop; durable ledger; human review and autonomy tiers; reality checks; policy chokepoints; alarms and reconciliation; memory and provenance. For every phase include goal, minimum components, exit criteria, common failure modes, and what not to build yet.

- [ ] **Step 3: Check voice and internal consistency**

Remove retrospective framing from the primary reading path. Define jargon once. Keep examples generic and grounded in real production behavior.

- [ ] **Step 4: Validate and commit**

Run:

```bash
git diff --check
rg -n 'war stor|incident|scar tissue' README.md build-your-own.md
```

Expected: no whitespace errors; incident language appears only where it supports a design rule.

Commit:

```bash
git add README.md build-your-own.md
git commit -m "docs: add logic-first blueprint and build path"
```

---

### Task 3: Rebuild the Architecture Around Reusable Layers

**Files:**
- Modify: `architecture.md`
- Read: `README.md`
- Read: `build-your-own.md`
- Read: `docs/audits/2026-07-10-public-docs-audit.md`

**Interfaces:**
- Consumes: the public vocabulary established in Task 2
- Produces: the authoritative public architecture description referenced by every other document

- [ ] **Step 1: Define the system layers**

Explain inputs, event capture, context assembly, judgment, policy, task state, actions, notifications, verification, memory, and operations. For each layer name its responsibility, inputs, outputs, failure behavior, and human boundary.

- [ ] **Step 2: Define the six operating loops**

Document capture-to-context, context-to-task, task-to-action, action-to-verification, signal-to-notification, and events-to-memory. Use generic Mermaid diagrams and label live versus optional components.

- [ ] **Step 3: Explain cross-cutting controls**

Cover one-writer rules, gated task creation, notification policy, interrupt budgets, notify-once ledgers, fail-open versus fail-closed decisions, shadow mode, canaries, deployment truth, privacy gates, and human-only external commitments.

- [ ] **Step 4: Validate Mermaid syntax and links**

Run a fenced-block count and link check. Confirm every opened Mermaid fence closes and every relative Markdown link resolves.

- [ ] **Step 5: Commit**

```bash
git add architecture.md
git commit -m "docs: rebuild architecture around system logic"
```

---

### Task 4: Rewrite Sensorium as a First-Class Memory Subsystem

**Files:**
- Modify: `sensorium.md`
- Read: private `sensorium/README.md`, code, tests, current architecture, and provenance documentation
- Read: `architecture.md`

**Interfaces:**
- Consumes: architecture vocabulary from Task 3 and verified Sensorium evidence from Task 1
- Produces: a current, sanitized explanation of sensing, distillation, storage, retrieval, provenance, privacy, and curation

- [ ] **Step 1: Replace the day-one framing**

Open with the memory problem: operational systems lose context that never becomes a task or transcript. Explain why memory is not chat history.

- [ ] **Step 2: Explain the full memory loop**

Document sense, normalize, distill, store, index, retrieve, cite, retain, and curate. Explain files as authority and the full-text index as disposable infrastructure.

- [ ] **Step 3: Explain provenance and citation behavior**

Describe durable source locators, fact identifiers, narrative citations, dangling-citation rejection, retention classes, and context-only answering without exposing private schemas or source IDs.

- [ ] **Step 4: Explain privacy and feedback-loop controls**

Cover capture tiers, deny rules, source-level filtering, local raw storage, retention, self-generated-content exclusion, messaging-space deny rules, and why sensors should filter before writing.

- [ ] **Step 5: Add a dated status table**

Classify source categories and capabilities as live, limited, experimental, or deliberately disabled. Avoid exact private schedules and credential locations.

- [ ] **Step 6: Validate and commit**

```bash
git diff --check
rg -n 'days old|stub|awaiting access tokens|/Users/|token_[a-z]+\.json|spaces/' sensorium.md
```

Expected: no stale day-one language and no private identifiers.

Commit:

```bash
git add sensorium.md
git commit -m "docs: update Sensorium memory architecture"
```

---

### Task 5: Reframe Principles, History, Evolution, and Evidence

**Files:**
- Modify: `design-principles.md`
- Modify: `evolution.md`
- Modify: `history.md`
- Modify: `war-stories.md`

**Interfaces:**
- Consumes: authoritative current descriptions from Tasks 2 through 4
- Produces: concise supporting documents that no longer dominate or contradict the architecture

- [ ] **Step 1: Tighten `design-principles.md`**

Give each principle a short rule, why it exists, how to implement it, and a brief evidence note. Update capabilities that moved from roadmap to live.

- [ ] **Step 2: Replace `evolution.md` roadmap drift**

Organize into shipped since the retrospective, active experiments, deliberate non-goals, and open design questions.

- [ ] **Step 3: Update `history.md`**

Preserve the six-era record and quantitative history, but label it as historical. Replace stale July-forward language with a short epilogue that points to the current architecture and Sensorium.

- [ ] **Step 4: Condense `war-stories.md` into an evidence appendix**

Retain only the incidents that explain durable system rules. Use a compact format: observed failure, structural cause, lasting control. Remove it from the primary reading path.

- [ ] **Step 5: Validate and commit**

```bash
git diff --check
rg -n 'next up|roadmap|days old|not implemented|stubbed|future structural work' design-principles.md evolution.md history.md war-stories.md
```

Expected: every forward-looking statement is current and explicitly classified.

Commit:

```bash
git add design-principles.md evolution.md history.md war-stories.md
git commit -m "docs: align principles and supporting evidence"
```

---

### Task 6: Align the Presentation Artifact

**Files:**
- Modify only if needed: `deck.html`
- Read: all updated Markdown documents

**Interfaces:**
- Consumes: final verified metrics and terminology
- Produces: a presentation artifact with no factual or privacy contradiction

- [ ] **Step 1: Audit visible slide copy and presenter notes**

Check counts, dates, status claims, Sensorium wording, private names, and any claim that code or secrets are present.

- [ ] **Step 2: Make factual corrections only**

Preserve visual design and narrative. Do not rebuild the deck unless a contradiction cannot be fixed locally.

- [ ] **Step 3: Validate and commit if changed**

```bash
git diff --check
rg -n '/Users/|100\.[0-9]+\.|token|Client [A-Z]' deck.html
```

Expected: no private paths, networks, credentials, or client placeholders that resemble real identifiers.

If changed:

```bash
git add deck.html
git commit -m "docs: align presentation with current blueprint"
```

---

### Task 7: Final Accuracy, Privacy, and Fresh-Eyes Verification

**Files:**
- Review: every tracked file
- Modify: any file with a verified issue

**Interfaces:**
- Consumes: the complete rewritten public repository
- Produces: a clean, internally consistent, sanitized final tree

- [ ] **Step 1: Re-run the two-pass documentation audit**

Verify all modified claims, then expand searches from every remaining mismatch.

- [ ] **Step 2: Run the privacy scan**

Search tracked files for secret patterns, private paths, private network addresses, credential filenames, client names from the private system, and copied production identifiers. Review matches without printing secret values.

- [ ] **Step 3: Run structural validation**

Check relative links, Markdown fences, Mermaid fences, duplicate headings, HTML structure, whitespace, and repository status.

- [ ] **Step 4: Run the rewriter final pass**

Check point, structure, sentence quality, AI-writing patterns, em dashes, jargon, promotional language, and voice consistency across documents.

- [ ] **Step 5: Run fresh-eyes review**

Review every changed file for privacy leaks, stale logic, misleading reproducibility claims, contradictions, and missing human boundaries. Fix findings immediately and repeat validation.

- [ ] **Step 6: Commit final fixes**

```bash
git add README.md architecture.md build-your-own.md design-principles.md evolution.md history.md sensorium.md war-stories.md deck.html docs/audits/2026-07-10-public-docs-audit.md
git commit -m "docs: finalize sanitized public blueprint"
```

Skip the commit if no files changed in final verification.
