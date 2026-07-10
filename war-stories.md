# Historical Evidence Appendix

These cases explain why selected design rules exist. Each entry records an observed failure, its structural cause, and the lasting control. Details unrelated to the system lesson have been generalized. This appendix is historical evidence, not a description of current system status.

| Observed failure | Structural cause | Lasting control | Principle |
|---|---|---|---|
| An attention filter passed routine noise when its judgment step was unavailable. | The error path ignored the relative cost and recoverability of holding versus passing an item. | Hold recoverable items, preserve them for later review, and report the component outage independently. | [Choose failure posture from recoverability](design-principles.md#2-choose-failure-posture-from-recoverability) |
| A component outage appeared as many separate human review items. | A system fault was converted into item-level uncertainty. | Suppress item-level output during systemic failure and issue one component health signal. | [Every automation must prove that it is working](design-principles.md#3-every-automation-must-prove-that-it-is-working) |
| Equivalent work re-entered the system through multiple paths. | Identity checks were brittle and policy coverage stopped at one entrance. | Use semantic matching where meaning matters and route every task write through one gate. | [Put policy at one entrance](design-principles.md#5-put-policy-at-one-entrance) |
| Corrected code was not running in the live environment. | Repository state and active deployment state were treated as the same fact. | Reconcile expected, installed, active, and recently exercised state. | [Every automation must prove that it is working](design-principles.md#3-every-automation-must-prove-that-it-is-working) |
| The same queue was processed by two independent executors. | Ownership of state mutation was ambiguous. | Assign one executor to the queue and guard the redundant path from reactivation. | [Put policy at one entrance](design-principles.md#5-put-policy-at-one-entrance) |
| An external deliverable was created more than once. | An open internal record was trusted without checking external reality. | Check current external evidence before creation and execution. | [Verify reality before acting](design-principles.md#4-verify-reality-before-acting) |
| Unresolved findings were announced on every scheduled run. | The producer remembered the finding but not that it had already notified the human. | Track announcements by stable content key and apply an explicit reminder policy. | [Recurring outputs need memory](design-principles.md#6-recurring-outputs-need-memory) |
| Automated activity was recorded as human activity. | Capture happened before source-level noise and feedback were filtered. | Filter before persistence, exclude machine-authored feedback, and retain provenance for accepted events. | [Filter before memory](design-principles.md#10-filter-before-memory-and-preserve-why-a-fact-exists) |

## How to use this appendix

The controls matter because they transferred. The same patterns now govern task creation, notification, deployment verification, and memory. The incidents themselves are not the product.

For current behavior, read the [architecture](architecture.md), [design principles](design-principles.md), and [memory subsystem](sensorium.md). For the closed five-month record, read [history](history.md).
