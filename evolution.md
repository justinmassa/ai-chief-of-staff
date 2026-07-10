# Evolution

This page records how the system is changing after the July retrospective. It separates implemented capabilities from limited experiments, deliberate non-goals, and open design questions. It is a status register, not a promise of future delivery.

Status is current as of **July 10, 2026**:

- **Shipped:** implemented and confirmed in the current build.
- **Enabled:** installed and turned on, but normal production delivery has not yet been observed.
- **Experiment:** deliberately limited while evidence is collected.
- **Open:** designed or under consideration, but not live.
- **Historical:** true within the dated retrospective, not a current capability claim.

## Shipped since the retrospective

### Shared policy entrances

Task creation and notification now pass through shared policy entrances. Duplicate checks, source policy, repeat suppression, and interruption controls apply centrally instead of being reimplemented by each producer.

### Bidirectional trust adjustment

Human response evidence can move a class of work toward greater autonomy or lower interruption. Demotion is implemented, not future work.

### Safety below the prompt

Absolute execution limits are enforced below prompt text and remain effective for unattended work. Hard boundaries belong in the execution layer.

### Fleet and deployment truth

The system now reconciles what should be running with what is installed, active, and recently exercised. Deployment drift and silent inactivity have explicit health checks.

### Expanded memory sensing and controls

The memory subsystem now includes filtered content-change sensing and live messaging collection. It also has source pointers, retention classes, pre-fetch privacy denial, and feedback-loop controls. Citation checks confirm that references resolve; they do not prove that a citation semantically supports a claim.

### Briefing surfaces enabled

Several briefing surfaces that remained inactive at the retrospective are now installed and enabled. Normal delivery is still subject to an operating guard, so first routine delivery is not yet an observed result.

## Active experiments

### Guarded briefing delivery

**Enabled.** Briefing surfaces remain behind an operating guard until routine delivery is appropriate. The next evidence milestone is successful normal delivery, not configuration.

### Limited always-available scheduling

**Experiment.** Selected scheduling has moved beyond a purely local design, but broader migration and observed reliability remain under evaluation. Configured behavior and normal operation remain separate claims.

### Trust-policy tuning

**Experiment.** Promotion and demotion paths are shipped. Thresholds and category treatment remain operating policy that should change only from reviewed response evidence.

### Procedure-based skill suggestions

**Experiment.** The memory curator may suggest a reusable skill when a procedure repeats. It cannot create a skill or automation.

## Deliberate non-goals

### Do not replace deterministic orchestration with autonomous agents

Schedules, ledgers, retries, and state transitions remain deterministic because they do not require judgment. Models stay inside the loop where interpretation is useful.

### Do not upgrade a stable dependency without a needed capability

The core task tool remains on a reviewed version. Revisit the decision when a required capability justifies the migration and its operational risk.

### Do not delegate external sending or relational certification

The human keeps send authority and decides whether relational commitments are complete. Selective reviewed follow-up can be staged without turning every meeting into machine-created work.

### Do not centralize memory in an opaque store

Durable memory remains inspectable and file-backed. Search infrastructure is derived and replaceable.

## Open design questions

### Structured model output for staging

**Open.** The staging boundary still depends on interpreted model output. A typed, validated contract is designed but not live.

### A portable operating skill

**Open.** Core desk rules still need a loadable, implementation-neutral package so new sessions inherit operating behavior consistently.

### Broader lid-closed reliability

**Open.** The system still needs to determine which proven local workflows merit migration to always-available scheduling after their behavior and notification policy are trusted.

### Remaining scattered policy

**Open.** Task and notification policy are centralized. The next step is to identify decisions still duplicated across components and move only stable rules behind shared interfaces.

### Long-term provenance after retention

**Open.** Current source pointers and retention classes do not prove that every expired event can be re-fetched later. Long-term locator preservation remains unresolved.

### Citation meaning, not only citation existence

**Open.** Current checks confirm that references resolve. Semantic support remains a separate verification problem.

### Activation audit as an observed ritual

**Open.** The next retrospective is required to begin by checking whether prior improvements became active. This is policy until the practice has actually occurred.
