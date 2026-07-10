# Public AI Chief of Staff Blueprint Refresh

**Date:** July 10, 2026  
**Target:** `justinmassa/ai-chief-of-staff`  
**Source of truth:** the private production repository, used only for factual verification

## Purpose

Turn the public repository into a current, sanitized blueprint for people who want to build a personal AI chief of staff of their own.

The repository will explain the system's logic, boundaries, architecture, operating loops, and build sequence. It will not publish production code, credentials, client information, internal addresses, private filesystem paths, or implementation details that would expose the private system.

## Audience

Friends, collaborators, operators, and technically curious builders who understand the idea of an AI assistant but do not need a clone of the operator's exact setup.

The material should work at two levels:

1. A nontechnical reader can understand what the system does and why it is designed this way.
2. A builder can identify the components, interfaces, guardrails, and recommended order of construction.

## Editorial Direction

The system logic is the main story. Production incidents are supporting evidence, not the organizing structure.

The refreshed repository will:

- Lead with the problem the system solves and the operating model it creates.
- Explain the architecture as a set of reusable layers and loops.
- Separate universal design choices from operator-specific implementation choices.
- Distinguish what is live, what is deliberately constrained, and what remains experimental.
- Treat Sensorium as a first-class subsystem rather than a postscript.
- Give readers a practical, phased path for building a smaller version.
- Preserve only the strongest historical evidence where it clarifies a design decision.

## Repository Structure

### `README.md`

Rewrite as the front door:

- What this is and is not
- The job to be done
- The system in one diagram
- The core operating loops
- The major design choices
- A recommended reading and building path
- A dated, clearly labeled production snapshot

### `architecture.md`

Update and reorganize around reusable system logic:

- Inputs and sensing
- Normalization and event capture
- Context assembly
- Judgment and policy
- Task and action lifecycle
- Human approval boundaries
- Notification and attention management
- Verification, reconciliation, and canaries
- Memory and retrieval
- Deployment and operating cadence

Each section should explain responsibility, inputs, outputs, dependencies, failure behavior, and the human boundary.

### `build-your-own.md` (new)

Add an implementation-neutral build guide:

1. Start with one input and one reversible output.
2. Add a durable ledger before adding more intelligence.
3. Add human review and explicit autonomy tiers.
4. Add reality checks before actions.
5. Centralize task creation and notifications.
6. Add alarms and reconciliation.
7. Add memory only after the operational loop is trustworthy.

For each phase, include the minimum viable components, exit criteria, common failure modes, and what not to build yet. Examples will be generic and based on real system behavior, never invented performance data.

### `sensorium.md`

Substantially update from the early July snapshot:

- Explain why operational memory is different from chat history.
- Show the sense, distill, store, retrieve, and curate loop.
- Describe source-specific sensors without publishing private source identifiers.
- Explain provenance, citations, retention classes, privacy deny rules, and feedback-loop prevention.
- Explain why memory files are authoritative and the search index is disposable.
- Explain empty-result refusal and context-grounded answers.
- Replace the day-one framing with a current, dated status section.

### `design-principles.md`

Tighten and reframe as concise design rules. Reduce incident narratives to short evidence notes. Update roadmap language for capabilities that have since shipped.

### `war-stories.md`

Demote from a primary reading path. Either condense it into a shorter evidence appendix or preserve only the incidents that explain a major architectural boundary. It should not carry the repository's narrative.

### `history.md`

Keep the longitudinal record, but remove stale forward-looking language and make it optional reading rather than a prerequisite.

### `evolution.md`

Replace the stale July 3 roadmap with a clean distinction between:

- Shipped since the original retrospective
- Current experiments
- Deliberate non-goals
- Open design questions

### `deck.html`

Preserve as a presentation artifact. Correct factual drift and privacy issues only. Do not rebuild the deck around the new documentation structure unless required for consistency.

## Public and Private Boundary

The public repository may contain:

- Generic architecture diagrams
- Product and vendor categories
- Sanitized examples
- Rounded or dated aggregate metrics
- Design principles and operating logic
- Real lessons expressed without identifying details

It must not contain:

- Production source code or copyable private prompts
- Credentials, tokens, private URLs, IP addresses, or machine-specific paths
- Client, prospect, contact, or partner-sensitive information
- Private file names, folder structures, IDs, or live configuration values
- Raw transcripts, messages, tasks, memory facts, or operational logs
- Claims not verified against current production behavior

## Accuracy and Verification

The refresh will use a two-pass documentation audit:

1. Verify explicit claims in the public docs against current code, configuration, tests, and current private documentation.
2. Search for related stale patterns after the first false or outdated claim is found.

All counts and metrics will either be recomputed and dated or removed. Designed behavior will be labeled separately from live behavior.

## Writing Standard

- Direct, precise, and readable by a smart non-programmer
- Architecture before anecdotes
- Concrete without exposing private implementation
- Minimal jargon, defined when unavoidable
- No promotional filler, em dashes, or synthetic examples presented as fact
- No claim that a reader can reproduce the exact system from this repository

## Acceptance Criteria

The refresh is complete when:

- A new reader can explain the system's main loops after reading the README.
- A builder can follow `build-your-own.md` without access to the private repository.
- Sensorium is current and understandable as part of the whole system.
- Shipped, experimental, and deliberately excluded capabilities are clearly separated.
- War stories support the logic instead of dominating it.
- Every factual claim has been checked against current production evidence.
- Automated scans find no secrets, private paths, private network details, or named client data.
- All internal links and Mermaid diagrams are valid.
