# Runtime and extensions

Date: 2026-12-09. Status: accepted design direction; implementation gates pending.

## Decision

Agenda is a separate Go application that reuses Dalgona through a restricted
protocol adapter. Add a generic, persisted `AgentPolicy` boundary upstream before
sending personal context. Keep the personal domain, calendar reconciliation,
notification authority and support content in Agenda. Ship first-party modules
and inert content first. Add a supervised WASI preview1/wazero worker only for a
named independent extension.

The normative contracts are [architecture](../spec/architecture.md),
[Dalgona integration](../spec/dalgona-integration.md) and
[plugins](../spec/plugins.md). The [source register](../sources-upstream.md)
distinguishes audited facts from proposed behavior.

## Why this boundary

Dalgona already supplies the model-provider loop, threads, streaming,
interruption, native RPC and execution recovery. Reimplementing these would
create a second agent core to maintain. Its relevant packages are currently
internal to its own Go module, and its two-products decision favors protocol
access across clients. Protocol reuse is the smallest durable public boundary.

The stock daemon carries coding-agent authority. A prompt or client-side tool
filter cannot constrain threadless execution routes, startup services, implicit
file loading, recovery or another caller speaking the same protocol. The new
policy therefore binds before host construction, persists with a thread and is
enforced at every server route. The first policy has no executable tools.
Research tools follow as a separate admitted policy after the boundary is proven.

The personal store cannot be the runtime journal. Tasks must survive runtime
replacement, and personal-data deletion must account for append-only traces.
Agenda keeps minimal model-facing projections and can stop/retire runtime homes
without deleting canonical task state. A dedicated home separates traces but
does not create a same-UID security sandbox.

## Extension decision

Hermes is a useful comparator and already has capability consent, permission-change
consent, optional profile host isolation and typed persistence. The audited
default remains in-process, and its own documentation distinguishes consent from
sandboxing. Agenda's proposed improvement is specific: resource/field-scoped
domain grants, immutable invocation projections, one explicit package identity,
serializable boundaries, and refusal when the required containment is unavailable.
There is no measured performance or security superiority claim.

WASI preview1/wazero fits the first pure scheduling extension without exposing
native process authority. The first ABI accepts a selected snapshot and returns
a proposal. It needs no general network, OAuth, filesystem or mid-invocation host
call. A worker owns compilation, invocation and cache so an expensive artifact
cannot consume the canonical owner's resources outside guest limits. Wazero
limits do not by themselves contain compiler/cache growth or host-function work.

Package version, ABI version, operation schema, state schema and grants change
for different reasons. Keeping them separate makes an update reviewable and
avoids treating a package upgrade as permission to access more data. A signed
artifact establishes provenance; it does not remove runtime admission checks.

## Alternatives rejected

| Alternative | Reason |
| --- | --- |
| Large persona prompt in one Dalgona plugin | Does not establish canonical domain state, deterministic reminder semantics or server authority |
| Extract all internal runtime packages now | Expands upstream change before one external consumer contract is proven |
| Private fork of Dalgona or a fork of Hermes | Adds a separate core maintenance path without resolving Agenda's domain ownership |
| Stock daemon plus client-only allowlist | Other RPC methods, startup and recovery remain outside that check |
| General native/Python/MCP plugin loading | Requires a different proven OS containment contract and is unnecessary for the first extension |
| Compile-only sandbox followed by host recompilation | Reintroduces untrusted resource consumption in the canonical process |
| Model-driven scheduler or notification loop | Makes accepted time/consent behavior depend on inference availability |

## Frontend correction

Select React, Vite and Park UI for the signed static UI bundle. Official Park UI
installation guidance and the inspected website framework registry establish a
React path. There is no verified supported SvelteKit/Park UI path at the inspected
revision. A permissive CLI config value for `svelte` is insufficient evidence of
complete components and integration support. This corrects the earlier planning
composition without claiming that a custom Svelte integration is impossible.

## Consequences and gates

R0 must demonstrate the persisted upstream policy boundary before AI integration.
The deterministic task/calendar loop can proceed independently. G1 admits bounded
research/drafting through trusted brokers after R0. X1 remains deferred until a
real extension justifies its worker, ABI, lifecycle and containment tests.

The cost is two clearly owned processes at the AI boundary and, later, a separate
plugin worker. The benefit is that model/plugin availability does not determine
whether canonical tasks, local focus controls or agreed reminders work. Future
changes must preserve `ARC-001`, `ARC-002`, `DAL-004`, `DAL-005` and `PLG-004`.

Before distribution, record the rights for Dalgona, dependencies and content.
The inspected Dalgona Sustainable Use License is not replaced by this repository's
specification publication. No upstream code or support media is copied here.
