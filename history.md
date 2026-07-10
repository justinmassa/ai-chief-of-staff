# Five Months, Six Eras

This is a historical record of the system from its start through **July 3, 2026**. It explains how the current design emerged, but it does not describe current capability. Read the [README](README.md), [architecture](architecture.md), and [evolution](evolution.md) pages for present behavior.

The aggregate table below is a closed snapshot. Its values are preserved so the retrospective remains internally consistent. Changes after the snapshot appear only in the epilogue.

## How to read this archive

The retrospective was reconstructed from repository history, archived design records, and the ledgers the system kept about itself. Detailed operating notes began later than the system, so repository history was necessary to avoid a recency-biased account.

In the table:

- **Commits** are repository commits dated within the month.
- **Files added or deleted** are tracked-file changes recorded by repository history.
- **Transcripts processed** are completed transcript-ledger entries.
- **Tasks created** are task-graph records; the graph did not exist in the first two months.
- **Chat messages sent** are retained outbound-message records.
- **Commits touching tests** are commits that changed the test tree, not the number of tests.

January covers 14 days from the system's start. July covers July 1 through July 3.

## Snapshot through July 3, 2026

| | Jan | Feb | Mar | Apr | May | Jun | Jul 1-3 |
|---|---|---|---|---|---|---|---|
| Commits | **192** | 77 | 153 | 118 | **73** | 85 | 15 |
| Files added / deleted | +155 / -10 | +40 / -26 | +106 / **-58** | +20 / -8 | +35 / -4 | +79 / -2 | +29 / -1 |
| Transcripts processed | 77 | 144 | 98 | 121 | 155 | 155 | 6 |
| Tasks created in the graph | - | - | - | 188 | **409** | 339 | 40 |
| Chat messages sent | 105 | 187 | **317** | 293 | 213 | 224 | 13 |
| Commits touching tests | 0 | 1 | 5 | 0 | **30** | **41** | 7 |

Three shapes matter. The build peak and usage peak were months apart. The message peak came before the strongest noise controls. Test discipline arrived late, then made later structural work safer.

## The six eras

### Era 0: big bang and sprawl (January 18 to March 6)

The system began as a transcript processor and commitments tracker, then expanded rapidly into multiple interfaces, task stores, synchronization paths, content pipelines, and agent coordination. It accumulated capabilities faster than one person could hold the architecture in mind.

February shifted from building to operating. Calendar-first transcript routing and the first batched digest appeared, but the underlying system still had overlapping stores and unclear ownership. The next era was a reduction, not another expansion.

### Era 1: kill it until it fits (March 7 to March 31)

March had the message peak and the largest deletion wave. A queue-and-heartbeat delivery system lasted only a few weeks. The original agent runtime was retired after repeated session and control problems. Plain scheduled jobs, a persistent conversational interface, and one dependency-aware task graph replaced it.

Generic action-item extraction from meetings was retired. Paper remained the personal record for commitments. A later selective debrief flow could stage a small number of reviewed follow-ups from work calls, which preserved the human boundary without treating every meeting as a task source.

The durable doctrine emerged here: stage work before executing it, and earn autonomy from observed evidence.

### Era 2: deciding who decides (April)

The dashboard became a view over the task graph rather than another state store. The first attention contract separated urgent triage from work that could wait. Tiered autonomy added deterministic floors the model could not override.

Model use also moved to a flat-rate production path, removing per-call cost as the main design constraint. A watchdog made silent task failure an explicit fault. The system also began skipping planned phases deliberately instead of treating every design as an obligation to build.

### Era 3: peak load, minimum tending (May)

Usage peaked while build activity reached its lowest full month. The system carried more work with less tending, which looked like maturity and also hid accumulating debt.

A second executor was quietly processing the same queue. A title-matching flaw began reintroducing completed inputs. Three successor briefs were designed, installed, and scheduled, but remained in dry-run through the July 3 snapshot. They were enabled after the retrospective. First normal delivery was still pending while an operating guard remained in place.

An automatic archiver was disabled after it inferred completion from weak signals. Manual review returned for that class of work.

### Era 4: the system turns its tools on itself (June)

June became the reliability program. The duplicate executor was disabled. Attention filtering reduced routine interruptions. Component health checks, task reconciliation, and notification memory appeared after failures showed that quiet components could be broken without looking broken.

The new problem was that reliability machinery produced its own noise. That moved the design question from improving individual producers to centralizing policy for every producer.

### Era 5: policy centralization begins (through July 3)

The third full-system retrospective exposed duplicated policy, unverified deployment state, and inactive delivery paths. Work completed by the snapshot established one gated task entrance and the first wave of execution safeguards.

Several related controls shipped after the snapshot. They belong in the epilogue rather than being folded backward into the historical era.

## What the evidence changed

### Trust follows verification

Trust contracted where the system inferred state and expanded where it verified state. At the July 3 snapshot, the trust loop could promote but not demote. The demotion path shipped later and now routes repeatedly rejected work toward lower-interruption treatment.

### Silent failure moved rather than disappeared

Early failures were processes that stopped. Later failures were features that ran but delivered nowhere, deployed code that was not active, or controls that quietly received the wrong input. The clearest sustained improvement was detection latency.

### Death became limbo

Early architectures were removed quickly. Later work was more likely to stall behind a dry-run or final activation step. A stable substrate reduced churn but did not guarantee that the last mile shipped.

### Retrospectives drove improvement but struggled with activation

Each full-system retrospective produced the next build wave. The next retrospective is required to open with an activation audit of the previous round. That is current policy, not yet observed history.

### Build-load divergence was an early warning

Low build activity was not automatically calm. When usage rose while tending fell, hidden debt accumulated. The relationship between load and maintenance mattered more than either count alone.

### Removed features revealed the human boundary

The durable boundary was narrower than "meetings stay human." The human retained external send authority and certification of relational commitments. Automation expanded where work was reversible or supported by direct evidence.

## The historical graveyard

The graveyard records discarded architectures and trust boundaries. Dates are in 2026. Names and implementation details are generalized.

| What | Born | Ended | Lived | Why |
|---|---|---|---|---|
| Original agent persona and runtime | Jan 18 | Mar 28 | 69 days | Session control, narration, and threading problems outweighed the value. |
| Commitments database | Jan 18 | Mar 31 | 72 days | The task graph became the sole task system. |
| First commitment interface | Jan 19 | Feb 21 | 33 days | Replaced by a second tracker. |
| Second tracker interface | Feb 3 | Mar 28 | 53 days | Replaced by the task graph and dashboard. |
| Two-way commitment synchronization | Jan 19 | Mar 28 | 68 days | The duplicate task stores were removed. |
| Missed-job catch-up process | Jan 18 | Mar 28 | 69 days | Each job became responsible for its own schedule. |
| Notification queue | Feb 25 | Mar 7 | 10 days | Replaced by a larger queue-and-heartbeat design. |
| Queue-and-heartbeat desk | Mar 7 | Mar 28 | 21 days | The simplified architecture removed the queue and orchestration layer. |
| Proactive calendar blocking | Mar 19 | Mar 28 | 9 days | It was unreliable and created noise. |
| First agent message board | Jan 25 | Mar 16 | 50 days | Replaced by a simpler shared service. |
| Keyword classification waterfall | Jan 26 | Mar 16 | several weeks | One model call with full context proved more reliable. |
| Generic meeting commitment extraction | Jan 18 | Mar 19 | 60 days | It worked, but crossed the preferred human boundary. |
| Original daily brief | Mar 9 | May 1 | 53 days | A rename left it unscheduled without an alarm. |
| Three successor briefing surfaces | May 2 | historical dry-run | through snapshot | Dry-run through July 3; enabled after the snapshot; first normal delivery pending. |
| Staleness auto-archiver | May 3 | May 15 | 12 days | It guessed at completion from time signals. |
| Second queue executor | Mar 28 | Jun 4 | 68 days | Ambiguous ownership caused repeated work. |
| Temporary self-test heartbeat | May 22 | Jun 11 | 20 days | It outlived its intended expiry and became noise. |

## What compounded

Ledgers and single paths became more valuable over time. The outbound-message record later made the notification audit possible. The response record supported evidence-based trust changes. The processed-input ledger supported stronger duplicate prevention. One send path and one task path became the foundations for system-wide policy.

Features depreciated. Durable records and controlled entrances compounded.

## Epilogue: what changed after the snapshot

**Shipped.** Notification policy moved behind a shared entrance. Trust demotion became active. Fleet and deployment verification expanded. The memory subsystem gained filtered sensing, stronger provenance, and additional privacy controls.

**Enabled, not yet observed in normal delivery.** The successor briefing surfaces were turned on but remained subject to an operating guard.

**Still open.** Broader activation discipline, remaining health-check gaps, structured staging output, long-term provenance after retention, and continued review of the human boundary.

Sensorium began as an initial deployment immediately after the snapshot. Its current capabilities belong on the [memory page](sensorium.md), not in this historical record. Current status belongs in [evolution](evolution.md); current operating structure belongs in [architecture](architecture.md).
