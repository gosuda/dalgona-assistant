# Verification and evidence

The initial publication is a specification release. All application acceptance
cases remain **not run**. Local document and structural-schema checks are a
separate class of evidence.

## Traceability

Each normative document defines unique requirements and a four-column acceptance
table. The generated [requirement register](../spec/requirements.json) maps each
requirement to at least one explicit scenario and expected result. The checker
rejects duplicate definitions, unknown references and uncovered requirements.

The [command schema](../spec/command.schema.json) covers exactly four operations:
task creation, task completion, focus start and focus stop. The
[fixtures](../spec/fixtures/cases.json) include forbidden caller authority,
unknown fields, mismatched targets, invalid revisions and invalid formats.
Two counterexamples deliberately pass structural validation while requiring
domain rejection. This demonstrates the boundary of a schema, not execution
of the owner state machine.

## Required runtime evidence

| Area | Failure class that must be exercised | Relevant contract |
| --- | --- | --- |
| State and command replay | Crash at transaction boundaries, stale revisions, reused keys, restored queues, retired epochs | [Domain](spec/domain.md), [protocol](spec/protocol.md) |
| Calendar | All-day/floating/zoned values, DST, recurrence exceptions, provider races, lost create responses and partial sync | [Calendar](spec/calendar.md) |
| Delivery | Admission versus revocation, unknown outcomes, offline suppression, stale bundles and owner handoff | [Notifications](spec/notifications.md) |
| Focus | Clock jump, suspend, reboot, two offline devices, policy expiry, stop and resume | [Mindful](spec/mindful.md) |
| Support and interaction | Excluded modalities, direct stop, keyboard paths, magnification, Korean input and screen-reader state | [Design](spec/design.md), [Mindful](spec/mindful.md) |
| Privacy | Encrypted bodies, sensitive receipt compaction, provider disclosure, deletion on offline devices and restored backups | [Privacy](spec/privacy.md) |
| Dalgona | Restricted startup, implicit file input, forbidden RPC routes, policy persistence, fork/resume and sidecar mismatch | [Integration](spec/dalgona-integration.md) |
| Plugins | Hostile compile/invoke/cache pressure, broker bypass, schema mismatch and mid-flight revocation | [Plugins](spec/plugins.md) |
| Replacement | Migration, supported everyday editing, conflict recovery and intelligible departure export | [Product](spec/product.md) |

For a runtime case, record implementation revision, platform/device, relevant
dependency versions, fixture or procedure, observed output, pass/fail result
and limitations. A screenshot or successful model conversation alone does not
establish persistence, delivery or authority correctness.

Use real SQLite transactions, controlled clocks, provider fixtures and explicit
barriers around effect admission. Use real supported Android devices for the
mobile gate. Exercise the denied operation itself; checking only a reported
allowlist cannot establish containment.

## Human evaluation

Use compensated formative co-design with varied attention, sensory and
trauma-related needs. Diagnosis disclosure and personal trauma narratives are
not prerequisites. A small pilot can reveal design failures; it does not
establish clinical efficacy.

Measure effort to choose, start, stop and return; unwanted interruption;
correction burden; understanding of pending state; and success using the manual
core. Continuing to focus, declining grounding, retiring a goal and reducing the
day are valid outcomes. Do not optimize attention minutes, streaks or prompts
opened as stand-alone success metrics.

## Current evidence

The [publication check report](verification-report.md) records commands actually
executed for the specification revision. Upstream inspection is recorded in the
[source audit](sources-upstream.md). Release-gate completion must not be inferred
from either document.
