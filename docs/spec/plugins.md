# Extensions and plugins

Status: normative extension contract; no executable plugin host is implemented.

Ship first-party Go behavior and inert reviewed content before executable
extensions. The first executable use case is a selected-snapshot scheduling
heuristic returning a plan proposal. A marketplace and arbitrary native/Python
execution are outside the initial release.

## Extension kinds

**PLG-001** The host MUST distinguish the following extension kinds. Installing
instructions or content cannot install executable authority. Canonical task
rules, privacy rules, reminder policy and main database migrations remain
first-party code with ordinary review and verification.

| Kind | Admitted behavior | Boundary |
| --- | --- | --- |
| Content pack | Reviewed text, localization, templates, finite support sessions | No code, tool registration, automatic playback or grant |
| Workflow | Bounded composition of already-authorized commands | No privilege expansion or self-activation of revised steps |
| Executable plugin | Scoped input to validated proposal | No canonical database, credential, raw daemon or delivery access |
| Trusted connector | Declared first-party provider integration | Trusted code; a subprocess alone is not a sandbox |
| Model-readable skill | Instructions about available operations | No permission, installation or new executable path |

## Package admission

**PLG-002** Installation MUST bind one explicit package identity, version and
artifact digest. Duplicate identities, ambiguous source precedence and silent
search-path shadowing are errors. Discovery MUST NOT execute code or activate a
package. Provenance/signature verification establishes origin, not safety.

**PLG-003** Before activation, the host MUST validate the manifest, artifact,
supported ABI, required grants, normalized schemas and actual imports/exports
against one another. Unknown required capabilities, undeclared operations,
incompatible versions, digest mismatch or malformed limits refuse activation.
An enabled package cannot silently gain privileges through an update.

### Proposed manifest v1

This is an implementation contract, not an existing SDK format.

| Field | Meaning and validation |
| --- | --- |
| `package_id`, `package_version` | Stable identity and independent semantic package version |
| `artifact_digest` | Digest of the exact admitted artifact |
| `kind`, `runtime` | Explicit extension kind; executable v1 selects `wasi-preview1` |
| `host_abi` | Required version range of the serializable invocation contract |
| `operations` | Unique names, input/output schema IDs and digests, declared effects |
| `required_capabilities` | Named operations and requested resource/field scopes; not self-issued grants |
| `limits` | Finite requested work, size and resource limits within host ceilings |
| `private_state_schema` | Optional independent version; absent for the first stateless fixture |

## Authority and invocation

**PLG-004** The host MUST derive the plugin actor from the admitted package and
invocation. Effective authority is the intersection of the installed declaration,
current host grant and per-invocation scope. The broker rechecks this intersection
at every admission. Guest-provided actor IDs, capability labels or privacy labels
cannot expand it. Sensitive support records and general outbound access are
excluded from the initial executable surface.

| Host operation | Input scope | Output/effect |
| --- | --- | --- |
| `tasks.read_selection` | Explicit task/occurrence IDs, allowed fields, base revisions | Bounded immutable snapshot |
| `calendar.read_free_busy` | Selected calendars, time window and freshness bound | Busy intervals and uncertainty; no hidden shared descriptions |
| `plan.submit_proposal` | Typed delta tied to admitted input revisions | Validated proposal for owner acceptance; no direct calendar write |

These proposed broker operations never expose generic SQL, HTTP, filesystem,
shell or invoke-any-tool entry points. First-party connectors retain credentials
in the host. Dalgona Starlark/MCP cannot become a second plugin route around this
contract.

**PLG-005** Executable ABI v1 MUST use a fresh WASI preview1 guest instance per
invocation under wazero. The first fixture receives one bounded JSON request on
stdin and emits exactly one bounded JSON result on stdout. Stderr is bounded
untrusted execution output; it MUST NOT be persisted or forwarded as diagnostics.
Host diagnostics contain only the allowlisted metadata. Schemas and UTF-8 are
validated at both boundaries. The host
materializes granted snapshots before invocation and admits the returned proposal
after invocation. V1 exposes no mid-invocation application host-call API and no
general egress. A later host-call ABI requires its own versioned contract.

The invocation request contains `invocation_id`, operation/schema identity,
immutable selected input and its revisions. The result is either a schema-valid
proposal or a typed plugin failure. It contains no trusted actor/grant assertion.
Standard I/O is provided by bounded host buffers, not inherited process handles.
No environment, filesystem preopen, socket or host credential is inherited.

**PLG-006** A supervised, killable worker MUST own arbitrary third-party module
compilation, invocation and its compiled cache. The canonical Go owner MUST NOT
recompile an untrusted artifact after a compile-only worker has checked it.
Enforce host resource limits around the worker and guest limits within wazero;
failure to provide the declared containment refuses arbitrary plugin activation.
Until that boundary passes its acceptance cases, only vetted bundled fixtures
may run during development, with that limitation visible.

**PLG-007** Every executable admission MUST have finite, enforced limits for
artifact bytes, compilation CPU/memory/elapsed time, guest linear memory,
execution deadline, input/output/log bytes, module count, cache size/retention,
instance count and concurrency. No absent limit means unlimited. Cache identity
MUST include artifact digest and compatible runtime/ABI configuration; eviction
releases resources. No compilation or guest work runs on the reminder path.

Wazero's memory ceiling and context termination are useful mechanisms, but do not
themselves bound compiler/cache memory or arbitrary host work. The inspected
upstream API and this distinction are recorded in
[sources](../sources-upstream.md#frontend-and-execution-runtime).

**PLG-008** Cancellation, deadline, trap, malformed output or containment failure
MUST discard the guest and return a typed outcome. No partial stdout becomes a
proposal. Host-side parsing and validation also have finite work budgets. A
worker failure MUST NOT terminate the canonical owner or suppress its reminders.
The first plugin fixture is stateless, so invocation retry has no hidden plugin
effect; accepting a returned proposal still uses the application command receipt.

## Lifecycle

**PLG-009** Updates MUST stage and validate a new package before atomic activation.
Keep package, ABI, operation-schema and private-state-schema versions separate.
New required privileges need a new grant. An invocation is pinned to its admitted
artifact and contract; an update cannot substitute code underneath it. State
migrations, if later introduced, run with bounded resources and a recoverable
prior state. Rollback is allowed only with compatible persisted state and does
not undo already admitted external effects.

**PLG-010** Revocation MUST block subsequent projection, proposal and effect
admission, cancel queued work, terminate affected active invocations and remove
their cached projections. Already admitted external work may complete or become
uncertain, which its owner reports separately. Revocation cannot retract data
already disclosed. Content-free diagnostics record package digest, operation,
grant revision, budget outcome and failure class, not private payloads.

**PLG-011** Workflows MUST pin their version, grants, finite step budget and
cancellation state before execution. Every effect uses the normal owner command
contract and stable step identity. Resume MUST NOT replay a completed effect or
adopt an unapproved edited workflow. Model-suggested workflow/skill changes remain
drafts until explicitly activated. Content-pack selection and rendering follow
the exclusions, rights and stop contract in [Mindful](mindful.md), even offline.

## Acceptance cases

All runtime cases remain not run. X1 requires a named real extension and recorded
worker/guest evidence on the declared host.

| Case | Requirements | Scenario | Expected result |
| --- | --- | --- | --- |
| `PLG-A01` | `PLG-001`, `PLG-002` | Inert pack includes executable registration; two sources claim the same package ID | No execution or search-path winner; invalid/ambiguous package refused |
| `PLG-A02` | `PLG-003`, `PLG-004` | Undeclared import, schema/digest mismatch, forged actor and ungranted resource/field | Activation or admission denied before disclosure/effect |
| `PLG-A03` | `PLG-004`, `PLG-005` | Guest attempts environment, file, socket, daemon or sensitive-support access | Only admitted snapshot and bounded standard I/O available |
| `PLG-A04` | `PLG-005`, `PLG-008` | Partial/multiple JSON results, invalid UTF-8, trap and stale output revisions | No partial proposal; typed failure or revision rejection |
| `PLG-A05` | `PLG-006`, `PLG-007`, `PLG-008` | Oversized/malicious artifact, expensive compile, infinite loop, memory growth and cache churn | Worker/guest limits enforced; core survives; reminder path remains responsive |
| `PLG-A06` | `PLG-009` | Mid-invocation update, new privilege and failed future state migration | Existing invocation stays pinned; added access awaits grant; incompatible activation/rollback refused |
| `PLG-A07` | `PLG-010` | Revoke while queued, executing, and immediately before proposal admission | No admission after revocation; guest/projection removed; prior effect outcome reported truthfully |
| `PLG-A08` | `PLG-011` | Resume a workflow after a completed step, change its draft, and exclude cached support content | No duplicate effect or silent version change; excluded content does not play |
