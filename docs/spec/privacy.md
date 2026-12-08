# Privacy, memory, and erasure contract

Status: normative implementation requirements. Storage, deletion, device, and
provider behavior require runtime evidence before release.

The Go owner controls canonical data, grants, projections, and local erasure.
Each paired device owns its local cache and focus state. External providers own
their retained copies. An action receipt must distinguish these boundaries.
Related contracts: [architecture](architecture.md), [domain](domain.md),
[protocol](protocol.md), [calendar](calendar.md),
[notifications](notifications.md), [Mindful](mindful.md),
[Dalgona integration](dalgona-integration.md), and [plugins](plugins.md).

## Data classes and memory

**PRV-001** The storage inventory must distinguish current domain records,
confirmed memory, model hypotheses, temporary projections, support preferences,
execution payloads, user-facing audit explanations, minimal replay fences,
diagnostics, and backups. Each stored class must identify its owner, purpose,
disclosure route, retention policy, and erasure dependency. A generic conversation
archive must not become the authority for tasks or private personal memory.

**PRV-002** Only explicitly supplied or accepted facts may enter durable
personal memory. Each fact must record its source and revision, acceptance,
purpose, retention, and deletion information. A hypothesis must remain a
hypothesis. Missed tasks, elapsed session time, silence, extension count, and
support preferences must not become diagnoses, motivation claims, health scores,
or employer-monitoring records.

**PRV-003** The interface must distinguish editing a source, forgetting a
remembered fact, deleting selected local records, and requesting provider
deletion. Forgetting a fact must remove its accepted memory and automatic memory
derivatives and prevent automatic re-derivation from known excluded source
fields. If a retained event, artifact, or conversation still contains that
detail, the scope must be stated and its known affected fields excluded from
future model projections until explicitly readmitted. Do not claim semantic
erasure of untracked copies or external provider memory.

**PRV-004** Automatically derived summaries, indexes, snapshots, and proposed
outputs must record source identities, relevant revisions, and an erasure
generation. Editing a source must invalidate affected automatic views. An
independently accepted artifact must not be silently rewritten; show that its
source changed and include it in an explicit erasure scope when requested.
Before committing a delayed model or connector result, recheck source revisions
and erasure generations. A stale job must not recreate deleted information.

## Disclosure and storage

**PRV-005** Model and plugin inputs must be minimal, explicit projections under
current field- and resource-scoped grants. Support records and private
reflections must be excluded by default. Provider selection and data disclosure
must be separate controls; a local database must not imply local inference.
Standing grants may authorize repeated requests within their stated scope, but
a model, retrieved source, or plugin may not enlarge that scope.

**PRV-006** Private preparation, recovery, and support fields must be separate
from shared event fields. Calendar sharing and export must send only selected
visible fields or a generic Busy block. Credentials must remain in the trusted
host or platform credential store and must not enter model context, plugin
projections, support packs, or diagnostic payloads. No diagnosis, trauma history,
or personal reason for declining an event may be required.

**PRV-007** Encrypt personal payloads with a reviewed authenticated-encryption
implementation before writing them to SQLite, so WAL and temporary pages do not
receive plaintext payloads. Keep keys in the platform credential store and use
versioned envelopes with deletion units that permit scoped payload removal.
Do not create a plaintext private-reflection search index. A bounded in-memory
index after unlock is permitted. Document exposed scheduling/index metadata and
the unlocked-account threat boundary; encryption does not make metadata
anonymous or protect against an authorized process holding decrypted data.

**PRV-008** Key loss or an unavailable strict-lock key must fail closed for
content access. The product must provide an explicit encrypted export/recovery
path rather than a silent plaintext fallback. If background reminders use keys
available to the signed-in service, disclose that choice. Generic lock-screen
titles are the default. A stricter lock may withhold private content while
preserving supported content-free timekeeping and local Stop controls.

## Retention and idempotency

**PRV-009** Apply the retention table below. The periods are product defaults,
not research findings. The user may choose a shorter period; longer retention
of optional history or execution content requires an explicit finite policy.
Erasure must remove selected sensitive content earlier than its ordinary expiry.
Retaining a minimal replay fence must never silently retain the full payload.

| Data class | Default retention | Expiry behavior |
| --- | --- | --- |
| Current user-owned tasks, events, artifacts, preferences, and accepted checkpoints | Until user deletion or a chosen object policy | Delete through the scoped erasure workflow |
| Temporary app-owned model projections | While needed for the bounded live request | Purge after completion or cancellation; runtime copies follow their separate rule |
| Previous content versions and full command/result bodies | At most 30 days | Purge encrypted bodies; retain only necessary minimal replay metadata |
| Pending effect payloads | Until resolved, canceled before admission, or the operation's finite validity ends | Purge unneeded bodies; preserve an honest outcome or uncertainty receipt |
| Dalgona trace retention unit | At most 24 hours from unit creation | Stop and retire the unit; new work uses a new unit and cannot extend old content's lifetime |
| Completed personal focus history | Off unless enabled for a stated period | Keep only operational replay protection and independently chosen checkpoints |
| Essential local diagnostic events | At most 7 days | Purge, or erase earlier when their metadata is in scope |
| Off-device diagnostics | Disabled until explicit opt-in | Send only the admitted minimal fields for the stated period |
| Minimal command, delivery, and erasure fences | While required by an active owner-store/device epoch or an unclosed stale-source horizon | Purge only after epoch retirement or verified watermarks make old work inadmissible |
| Backups | An explicit per-backup expiry shown at creation | Expire managed copies and report separately retained exports as outside automatic control |

Any implemented retention extension must identify its purpose and end time. An
uncertain external effect does not justify indefinite retention of an entire
conversation or sensitive request body.

**PRV-010** Separate a command's minimal idempotency receipt from its encrypted
full input, result, and user-facing explanation. The minimal receipt may retain
owner-store epoch, command identity, an account-keyed canonical request digest,
operation kind, outcome code, affected opaque identities/revisions, and necessary
effect references. Use a keyed digest rather than an unkeyed hash of
low-entropy titles or notes. This is linkable account metadata, not anonymous
data. Authenticate and validate epoch authority before returning even a minimal
prior outcome.

**PRV-011** Deleting or expiring a full result must not make an old command
eligible to run again. A retry under a still-valid identity must return the
retained redacted outcome or the protocol's explicit expired/erased-result
outcome. It must never reconstruct erased content or re-execute to recover the
response. Reusing an identity for different content must remain rejected. A
fresh intentional action requires a new valid command, not an automatic retry
with a replacement identity.

**PRV-012** Minimal replay and erasure fences may be removed only after every
accepted replay route is closed. A wall-clock TTL alone is insufficient while
arbitrary offline retries or old backups remain admissible. Retiring an
owner-store or device epoch must reject old queues and restored credentials
before fence removal; a supported watermark alternative must prove the same
property. Erasure of full bodies and retention of necessary metadata must be
reported separately.

**PRV-013** Diagnostics must use an allowlist of operation type, outcome code,
opaque correlation identity, policy version, and necessary bounded timing or
resource measurements. Do not log raw commands, full results, task titles,
event descriptions, support choices, prompts, model output, credentials,
authenticated URLs, or private filesystem paths. User-facing explanations of
what changed and why are separate encrypted content with their own source and
erasure links. They are not a loophole for permanent sensitive audit logs.

## Erasure and external effects

**PRV-014** Before reporting erasure accepted, the owner must record a durable
scope and fence against new retrieval, derivation, and effect admission for that
scope. Cancel not-yet-admitted work and queue required device/provider actions.
Purge selected source bodies, previous versions, full receipts, derived indexes,
cached projections, and queued payloads. Check the fence again when delayed
work returns. Erasure itself must be idempotent and recoverable after a crash.

**PRV-015** An earlier admitted external operation may finish or remain
uncertain. Erasure or revocation must not falsely label it canceled. Keep the
minimal operation identity, target binding, authorization revision, and outcome
needed for bounded reconciliation; erase unneeded sensitive bodies. Never
retransmit an erased or expired request merely to discover whether it previously
succeeded. Deleting a local mirror must not delete the provider object without
that separately requested authority.

**PRV-016** Erasure receipts must report completed local work, pending offline
devices, pending or denied provider operations, uncertain admitted effects, and
backup expiry separately. An offline device's cached text, installed alarms,
and focus history remain unverified until acknowledgement. Epoch revocation or
preinstalled policy expiry can stop future admitted work under that authority;
it does not prove the device received a command or erased bytes. Do not report
"deleted everywhere" while a required acknowledgement is missing.

**PRV-017** Source synchronization and restoration must honor erasure fences.
A deleted or forgotten field must not reappear automatically from a stale
provider snapshot, old device bundle, rebuilt index, or restored backup.
Distinguish a local exclusion from an authorized provider deletion. An explicit
new import may readmit data only after a scope preview; it must not silently
replay archived external writes. A restore without a current epoch or deletion
watermark must remain quarantined until reconciled or deliberately established
as a new reviewed import.

## Dalgona traces, exports, and boundaries

**PRV-018** Treat Dalgona's append-only source journal as a retained copy of
admitted prompts and outputs. Deleting an app mirror or database row must not be
reported as trace erasure. Use isolated retention units; on relevant deletion,
stop and retire affected homes as complete units without rewriting a live
journal. Do not copy an old trace into a new home to extend its lifetime. A fresh
request may use only a newly admitted current projection under the source and
erasure checks above. Personal memory must remain in Agenda so retirement does
not remove canonical task state. SQLite record encryption does not encrypt runtime files;
the deployment inventory must state their actual at-rest protection. A claim
that all personal content is encrypted at rest requires protection for those
files too.

**PRV-019** A complete Agenda archive must preserve supported user data and
meaning without exporting live credentials or enabling archived queues on
import. It must identify format/version, scope, source mappings, fidelity limits,
and pending outcome records. Managed encrypted backups must carry an epoch and
deletion watermark. User-retained exports, SSD remnants, and provider copies are
outside any promise of immediate physical erasure. The interface must state
those limits instead of treating local deletion as a provider request.

**PRV-020** Revocation must block later disclosure and effect admissions and
remove affected cached projections. Earlier authorized disclosure cannot be
retracted locally. Consent to one provider, routine, or connector must not
authorize unrelated secondary use, automatic training, analytics, or a broader
personal profile. Any off-device diagnostic opt-in must identify the destination,
fields, purpose, and retention and remain revocable.

## Scope and erasure outcomes

| Requested action | Preconditions | Required postcondition | Remaining boundary |
| --- | --- | --- | --- |
| Correct a source | Owner authority and current revision | New canonical value; automatic derivatives invalidated; independent accepted artifacts marked source-changed | Old versions follow retention unless explicitly erased |
| Forget a memory | Identified fact and known dependency scope | Accepted memory and automatic derivatives removed; known source fields excluded from new model projections | Retained original records and independent copies are disclosed |
| Erase locally | Resolved scope and durable erasure fence | Selected local payloads and pending admissions removed; replay protection preserved or epoch retired | Offline/provider/backup work remains separately reported |
| Delete from provider | Specific provider rights and explicit operation scope | Queued external deletion with acknowledged, denied, or uncertain outcome | Provider retention is not controlled by local SQLite deletion |
| Retry an erased command | Valid authenticated identity and epoch | Redacted known outcome or explicit unavailable-result status | No payload reconstruction or replay |
| Restore old backup | Current epoch and deletion watermark, or an explicit reviewed import | Deleted data cannot silently regain authority | Unknown history stays quarantined; old effects stay disabled |

An erasure job progresses through fenced, locally purged, and externally
reconciled work. Its receipt is a set of per-owner outcomes, not one optimistic
success flag. If a phase fails, preserve the fence and report the incomplete
phase. New jobs must not bypass it while recovery is pending.

## Acceptance examples

All cases remain pending until executed against a real implementation.

| Case | Requirements | Scenario | Expected result |
| --- | --- | --- | --- |
| PRV-A01 | `PRV-001`, `PRV-002` | Inspect stores after a task is missed and a focus cue ignored | Data classes have explicit purposes; no accepted diagnosis or motivation claim is created |
| PRV-A02 | `PRV-003`, `PRV-004` | Forget a remembered detail while its source event remains; then rerun summarization | Memory is removed; retained source scope is visible; known excluded fields are not re-derived |
| PRV-A03 | `PRV-004`, `PRV-014` | Erase a source while a model response is in flight | The delayed response cannot commit a derivative that crosses the new erasure generation |
| PRV-A04 | `PRV-005`, `PRV-006` | Research with selected tasks while sharing a Busy block | Model and outgoing calendar fields omit ungranted support records, private notes, and credentials |
| PRV-A05 | `PRV-007`, `PRV-008` | Inspect SQLite/WAL and lock the content key | No plaintext sensitive payload or search copy; unavailable keys cause no plaintext fallback |
| PRV-A06 | `PRV-009`, `PRV-013` | Expire full execution bodies and diagnostic logs | Bodies and logs expire under separate policies; user audit text does not survive in a diagnostic loophole |
| PRV-A07 | `PRV-010`, `PRV-011` | Retry the same command after its full result was erased | A minimal redacted outcome or explicit erased-result status returns without execution or content reconstruction |
| PRV-A08 | `PRV-010`, `PRV-012` | Try low-entropy payload guessing and replay from an old retired epoch | Unkeyed payload fingerprints are absent; the old epoch is rejected before fences are removed |
| PRV-A09 | `PRV-014`, `PRV-015` | Crash during deletion after a provider request was admitted | The durable fence survives; local purge resumes; the admitted request remains honestly acknowledged or uncertain |
| PRV-A10 | `PRV-016` | Erase while a paired phone is offline | Local completion and pending phone erasure are separate; expiry is not reported as byte deletion |
| PRV-A11 | `PRV-017`, `PRV-019` | Restore an old backup and reconnect a stale provider mirror | Deleted data and archived effects do not reactivate; unresolved restore state remains quarantined |
| PRV-A12 | `PRV-018` | Delete private material included in a Dalgona run | Affected runtime homes are stopped and retired; mirror deletion alone is not accepted as success |
| PRV-A13 | `PRV-019` | Export and inspect a complete archive | Supported meaning and pending outcomes are present; live credentials and executable queued writes are absent |
| PRV-A14 | `PRV-020` | Revoke a connector and diagnostic opt-in during pending work | Later admissions stop, cached projections are removed, and earlier disclosure is not falsely described as retracted |
| PRV-A15 | `PRV-009`, `PRV-018` | Keep submitting new work near an old trace unit's expiry | New work uses a new unit and cannot extend the old unit's lifetime |

## Evidence boundary

[Upstream evidence](../sources-upstream.md) records Dalgona journal authority.
[Primary sources](../sources.md) record relevant platform and product evidence.
The retention periods, encrypted record design, erasure generations, and fence
contracts above are Agenda design decisions. They must be verified in code and
must not be presented as guarantees already provided by Dalgona or a provider.
