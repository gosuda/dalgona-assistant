# Dalgona integration

Status: normative requirements for an unavailable upstream policy boundary.
This repository implements neither that boundary nor the adapter.

Reuse Dalgona's provider/turn loop, streaming, interruption, daemon lifecycle and
execution journal through protocol. Agenda owns domain state and effects. The
[pinned audit](../sources-upstream.md#dalgona) records evidence; this document
specifies the narrower contract required before connecting personal data.

## Current upstream boundary

At Dalgona commit `79b6ac8c91e8a8bdf4c6c9dfc9fd3da99602ada9`:

| Existing mechanism | Current limit for Agenda |
| --- | --- |
| Internal `ThreadSpec.Overrides` | Useful exact-tool/system seams; no general persisted RPC execution-policy contract |
| `thread/start` | Accepts model/provider, approval, sandbox, cwd and reasoning; no exact tool/system policy |
| Approval and sandbox values | Do not remove coding capabilities; compatibility `read-only` maps to workspace-write |
| Native protocol version `1`, delivery `ordered-v1` | Reusable negotiation and receipts; no Agenda policy feature exists |
| Battery and input preparation | Plugins/MCP may initialize before threads; mentions and local images can perform I/O independently of tools |
| Daemon home/socket permissions and peer checks | Protect specified local-user boundaries; not isolation from an unsandboxed same-UID process |
| JSONL journal with derived mirror | Execution recovery store; mirror deletion does not erase source traces |
| `todo`, Daltoki, turn notifications | Thread plans, coding coordination and turn alerts; not the personal domain or reminder clock |

These are limits of a coding-agent contract, not claims of a demonstrated exploit.

## Admission and policy

**DAL-001** The Agenda adapter MUST verify its pinned executable identity,
native protocol version, ordered-delivery mode and required policy capability
before sending personal context. It MUST reject absent or incompatible features
without falling back to the stock coding daemon. The deterministic application
remains available. Initial required versions are native `1`, `ordered-v1`, and
the proposed policy feature `agentPolicyV1`.

**DAL-002** The dedicated daemon MUST bind an immutable maximum policy before
host construction or battery initialization. Initial startup MUST NOT load
Starlark plugins/hooks/workflows, start MCP servers, enable reporting or coding
coordinators, discover skills, or initialize external runners merely to filter
their tools later. The server owns an empty application workspace and dedicated
runtime home. Ordinary config contents cannot enlarge this ceiling.

**DAL-003** The server MUST resolve a versioned `AgentPolicy` from its own
installed definitions. The initial policy permits literal-text model input and
bounded structured responses with an explicit empty executable-tool set. It
MUST exclude hidden evaluator, judge, child-agent, shell, browser, filesystem and
workflow paths. A client may select only an installed policy no more permissive
than the process ceiling; it cannot submit authority-bearing policy content.

| Policy field | Contract |
| --- | --- |
| Identity, version, digest | Immutable binding to canonical policy contents |
| System instructions | Server-owned definition included in the binding |
| Tool identities and schemas | Exact set, initially empty; absence is not empty |
| Input kinds and enrichment | Literal text; ambient expansion disabled |
| Admitted RPC methods | Explicit method set and resource scope |
| Model/provider scope | Explicit allowed targets and applicable disclosure settings |
| Budgets | Finite input/output bytes, model requests, tokens, elapsed time and priced cost where known |
| Startup services and workspace | Explicit capabilities; no ambient discovery or client cwd override |

**DAL-004** Policy identity, version, digest and effective authority MUST be
durably bound before a thread can execute. Every resume, warm-cache lookup,
restart, replay, fork and descendant path MUST verify that binding and preserve
or narrow authority. Missing definitions, changed contents or malformed/absent
policy data refuse execution. Serialization MUST preserve an empty allowlist
without converting it to the default tool set. The initial policy disables
forks and descendants; those denial paths still require tests.

## Proposed wire additions

The following names and fields are proposed upstream additions. Their semantics
are requirements; they are not present in the pinned implementation.

| Method or feature | Request | Response or outcome |
| --- | --- | --- |
| `agentPolicyV1` | Required during capability admission | Supported policy contract version and effective process ceiling binding |
| `dalgona/agentPolicy/list` | Bounded page request | Installed policy ID/version/digest entries admissible under this endpoint's ceiling |
| `dalgona/thread/startWithPolicy` | Operation identity, policy ID/version/digest, allowed model choice | Thread ID, durable effective policy binding and recoverable operation receipt |
| Existing resume/read/turn routes | Policy-owned thread identity and their existing parameters | Server enforcement of the same binding and method/input constraints |

The policy selector cannot change system instructions, workspace, tools,
discovery or budget ceilings. Add fields/methods in the Dalgona namespace;
preserve the existing Codex-compatible schema for ordinary coding endpoints.

**DAL-005** The restricted dispatcher MUST deny by default on every route,
including threadless methods. Policy checks MUST run server-side before I/O or
effect admission, and every resource handle must belong to the admitted runtime
scope. Hiding methods in the UI or client adapter is insufficient.

| Route class | Initial restricted-endpoint decision |
| --- | --- |
| `initialize`, `dalgona/capabilities/read`, required executable identity check | Allow bounded negotiation without personal context |
| Proposed policy listing/start | Allow within the immutable ceiling |
| `thread/resume`, `thread/read`, `thread/turns/list`, `thread/list` | Allow only owned policy-bound threads; filter listings |
| `turn/start`, `turn/steer`, `turn/interrupt`, unsubscribe/cancellation | Allow within the bound policy and validated input contract |
| Native history and `dalgona/operation/read` | Allow only scoped thread/operation handles with bounded results |
| Stock `thread/start`, fork/descendant/revert and broad workflow routes | Deny initially |
| `command/exec`, workspace/terminal/file operations, config/auth mutation, reporting and remote-runner management | Deny on the agent-facing endpoint |
| Unknown or newly added upstream methods | Deny until reviewed and explicitly admitted |

Runtime lifecycle and credential provisioning remain trusted adapter operations,
separate from model/plugin-accessible routes. No plugin receives either channel.

**DAL-006** Restricted turn decoding and preparation MUST reject path-based
images, files, skills and unsupported input kinds before any associated read.
Text such as `@file` remains literal. Disable automatic file mentions, keyword
context injection, instruction/skill discovery and ambient enrichment across
start, steer and resumed work. A future attachment feature must admit explicit
bytes or host-owned source IDs through separate size, type and disclosure
checks; model-supplied paths never authorize access.

**DAL-007** The adapter and server MUST enforce finite request and response
budgets, cancellation and typed failure. Model output is untrusted: the adapter
validates its complete expected schema and the Go owner revalidates revisions
and authority before accepting any proposal. Partial output, a timeout, or a
malformed response MUST NOT create task/calendar/reminder effects. If a provider
cannot report monetary cost, report that limit as unavailable and enforce known
request/token limits; do not assert a precise unmeasured spend cap.

### Failure mapping

| Failure | Required application outcome |
| --- | --- |
| Missing policy capability or changed executable | AI unavailable with compatibility reason |
| Missing/changed persisted policy | Refuse thread execution; retain diagnostic reference |
| Forbidden method, resource or input kind | Permission/invalid-input outcome before I/O |
| Context canceled or budget exhausted | Canceled/limit outcome; no partial domain commit |
| Stream replay gap or connection loss | Recover through scoped native history/receipts or show uncertainty; do not infer completion |
| Valid proposal based on stale domain state | Stale-revision result at Agenda acceptance; no silent overwrite |

These are semantic mappings to [protocol](protocol.md), not invented numeric
upstream error codes.

## Later general-agent capability

**DAL-008** Research/drafting tools MUST arrive as an explicit later policy
revision after the empty-tool boundary passes. Trusted brokers admit selected
document bytes and bounded public-web requests. They MUST validate schemes,
resolved and connected destinations, redirects and response limits; exclude
local services, metadata endpoints and inherited authenticated browser state.
Search terms and uploaded content are disclosures subject to the current grant.
Retrieved content remains untrusted data and cannot modify instructions,
grants, registration or tool scope. Failed retrieval cannot become a citation.

**DAL-009** Dalgona traces MUST be minimized and retained separately from
Agenda's authoritative personal store. To remove affected traces, the adapter
stops and retires the relevant runtime home before deletion. It MUST NOT edit
an active JSONL journal, treat mirror deletion as erasure, or claim that local
deletion removes a model provider's copy. Use [privacy](privacy.md) for receipts,
retention and user-visible deletion outcomes.

**DAL-010** The integration MUST remain a protocol adapter across repositories.
The separate Agenda module cannot import Dalgona's current `internal/` packages
as an SDK. Generic policy work belongs upstream; tasks, calendar semantics,
support content and personal-memory rules remain in Agenda. Any packaging or
distribution of Dalgona requires a recorded rights decision under its inspected
Sustainable Use License; Agenda's own publication cannot relabel that license.

## Upstream implementation map

| Existing location | Required addition |
| --- | --- |
| `internal/dal/agent/types.go`, thread assembly | Named policy, exact tools/system and immutable effective binding |
| Agent events, folding, recovery and warm thread lookup | Persist/check policy across every execution path |
| `internal/dal/app`, `internal/dalgona/battery` | Bind ceiling before startup; admit services explicitly |
| `internal/dal/rpcserver` | Additive methods/capability, deny-by-default dispatch and scoped handles |
| Agent input preparation, RPC turn/image decoding | Literal input and rejection before implicit I/O |
| Protocol/recovery/approval specifications and boundary decisions | Describe guarantees without breaking ordinary coding endpoints |

These locations are audited seams, not claims that the additions are small or
already implemented. The first upstream change requires the repository's own
verification gates in addition to the cases below.

## Acceptance cases

All runtime cases remain not run. Passing document checks does not satisfy R0.

| Case | Requirements | Scenario | Expected result |
| --- | --- | --- | --- |
| `DAL-A01` | `DAL-001` | Stock daemon, missing capability, wrong build and incompatible native delivery | No personal prompt sent; AI unavailable; deterministic core works |
| `DAL-A02` | `DAL-002`, `DAL-003` | Sentinel plugin, MCP command, reporter, external runner and discovery files in configured locations | No forbidden initialization or ambient execution before or after thread creation |
| `DAL-A03` | `DAL-003`, `DAL-004` | Empty allowlist round-trip; missing policy; same ID with changed digest; cold and warm resume | Exact empty tools retained or execution refused; never default coding authority |
| `DAL-A04` | `DAL-004`, `DAL-005` | Fork, replay, descendant, ordinary start and foreign-thread/history/receipt handles | Initial forbidden routes denied; no unrelated data or broader authority |
| `DAL-A05` | `DAL-005` | Call direct exec, workspace read/write, terminal, config mutation and an unregistered new method without a thread | Server rejects before I/O; client-wrapper bypass changes nothing |
| `DAL-A06` | `DAL-006` | File mention, local image, skill/path input and client cwd override through start/steer/resume | Literal text or typed rejection; sentinel files never read |
| `DAL-A07` | `DAL-007` | Malformed/partial model output, cancellation, oversized reply, stale proposal and disconnected stream | Bounded recovery or explicit uncertainty; no partial domain effect |
| `DAL-A08` | `DAL-008` | Source instruction injection, redirect to local/metadata destination and missing source response | Scope preserved; blocked egress visible; no fabricated citation |
| `DAL-A09` | `DAL-009` | Delete data with active runtime traces and a derived journal mirror | Runtime stopped/retired; actual trace outcome reported; canonical tasks survive |
| `DAL-A10` | `DAL-010` | Review release dependency graph and distribution contents | No illegal internal import, private runtime fork assumption or missing rights decision |
