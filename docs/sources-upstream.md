# Upstream audit and technical evidence

Checked: 2026-12-09. These are source observations, not runtime tests of Agenda.
Pinned revisions make the observations reproducible; they are not dependency
locks or evidence that the proposed policy/plugin implementation exists.

## Revision check and drift

| Repository | Planning audit pin | Rechecked default `main` | Result |
| --- | --- | --- | --- |
| [Dalgona](https://github.com/gosuda/dalgona) | `79b6ac8c91e8a8bdf4c6c9dfc9fd3da99602ada9` | Same commit | No source drift at this check |
| [Hermes](https://github.com/NousResearch/hermes-agent) | `ef18c9bd0d58dfdc48ad62bc48b04f69ef73dbff` | `86d67aef2540590c4bf9ab9a79d359ded11d89fb` | 40 commits ahead; 96 changed files in the comparison |

Default-branch metadata and commit endpoints were checked before interpreting
the sources. Dalgona's inspected commit timestamp is 2026-12-08 06:01:55 UTC;
Hermes' rechecked commit timestamp is 2026-12-08 22:27:30 UTC.

The [Hermes comparison](https://github.com/NousResearch/hermes-agent/compare/ef18c9bd0d58dfdc48ad62bc48b04f69ef73dbff...86d67aef2540590c4bf9ab9a79d359ded11d89fb)
changes desktop surfaces and other areas including Vercel authentication/terminal
integration and tooling. It does not change the inspected plugin isolation,
capability, host, developer-contract or cron delivery/occurrence files. Current
isolation, consent and developer documentation were also read at the new pin.
This is a scoped drift check, not a full audit of those 40 commits.

## Dalgona

All Dalgona links below use commit
`79b6ac8c91e8a8bdf4c6c9dfc9fd3da99602ada9`.

| Evidence | Source | Observation used by this specification |
| --- | --- | --- |
| Module and boundary | [Go module](https://github.com/gosuda/dalgona/blob/79b6ac8c91e8a8bdf4c6c9dfc9fd3da99602ada9/go.mod#L1), [two-products decision](https://github.com/gosuda/dalgona/blob/79b6ac8c91e8a8bdf4c6c9dfc9fd3da99602ada9/docs/dal/decisions/two-products.md) | Relevant implementation is under `internal/`; use protocol rather than assuming a public SDK |
| Host seams | [Types](https://github.com/gosuda/dalgona/blob/79b6ac8c91e8a8bdf4c6c9dfc9fd3da99602ada9/internal/dal/agent/types.go#L94-L145), [thread assembly](https://github.com/gosuda/dalgona/blob/79b6ac8c91e8a8bdf4c6c9dfc9fd3da99602ada9/internal/dal/agent/thread.go#L179-L194) | Internal exact-tool/system override seams exist; they are not the proposed RPC policy contract |
| Start and recovery | [Host](https://github.com/gosuda/dalgona/blob/79b6ac8c91e8a8bdf4c6c9dfc9fd3da99602ada9/internal/dal/agent/host.go#L278-L372), [RPC start](https://github.com/gosuda/dalgona/blob/79b6ac8c91e8a8bdf4c6c9dfc9fd3da99602ada9/internal/dal/rpcserver/thread.go#L230-L336) | Thread creation requires cwd; this path has no Git prerequisite. Stock RPC does not expose exact tools/system binding |
| Composition | [Application](https://github.com/gosuda/dalgona/blob/79b6ac8c91e8a8bdf4c6c9dfc9fd3da99602ada9/internal/dal/app/app.go), [battery startup](https://github.com/gosuda/dalgona/blob/79b6ac8c91e8a8bdf4c6c9dfc9fd3da99602ada9/internal/dalgona/battery/battery.go#L63-L104) | Startup may load extensions and services before threads; `MemorySource` is a type seam without default app binding |
| Tool/approval defaults | [Default tools](https://github.com/gosuda/dalgona/blob/79b6ac8c91e8a8bdf4c6c9dfc9fd3da99602ada9/internal/dal/app/app.go#L178-L190), [approval stages](https://github.com/gosuda/dalgona/blob/79b6ac8c91e8a8bdf4c6c9dfc9fd3da99602ada9/internal/dal/agent/gate_stages.go), [protocol](https://github.com/gosuda/dalgona/blob/79b6ac8c91e8a8bdf4c6c9dfc9fd3da99602ada9/docs/dal/spec/protocol.md) | Coding tools and direct execution require a stronger boundary than approval settings; `read-only` compatibility maps to workspace-write |
| Implicit input I/O | [Input preparation](https://github.com/gosuda/dalgona/blob/79b6ac8c91e8a8bdf4c6c9dfc9fd3da99602ada9/internal/dal/agent/entry.go#L66-L118), [mentions](https://github.com/gosuda/dalgona/blob/79b6ac8c91e8a8bdf4c6c9dfc9fd3da99602ada9/internal/dal/agent/prompt/mentions.go), [image loading](https://github.com/gosuda/dalgona/blob/79b6ac8c91e8a8bdf4c6c9dfc9fd3da99602ada9/internal/dal/rpcserver/image.go) | Empty tool lists alone do not disable file mention or local-image reads |
| Native RPC | [Constants/errors](https://github.com/gosuda/dalgona/blob/79b6ac8c91e8a8bdf4c6c9dfc9fd3da99602ada9/internal/dal/rpc/native.go#L13-L62), [capabilities](https://github.com/gosuda/dalgona/blob/79b6ac8c91e8a8bdf4c6c9dfc9fd3da99602ada9/internal/dal/rpcserver/capabilities.go) | Version 1, ordered delivery, capability negotiation and typed outcomes exist |
| Local transport/lifecycle | [Daemon specification](https://github.com/gosuda/dalgona/blob/79b6ac8c91e8a8bdf4c6c9dfc9fd3da99602ada9/docs/dalgona/spec/daemon.md) | Home/socket permissions, peer checks, executable identity and recovery exist; same-UID isolation is explicitly not guaranteed |
| Execution persistence | [Journal specification](https://github.com/gosuda/dalgona/blob/79b6ac8c91e8a8bdf4c6c9dfc9fd3da99602ada9/docs/dal/spec/journal.md) | JSONL is authoritative; derived-mirror deletion does not erase runtime source data |
| Scripts and MCP | [Starlark](https://github.com/gosuda/dalgona/blob/79b6ac8c91e8a8bdf4c6c9dfc9fd3da99602ada9/docs/dal/spec/starlark.md), [MCP](https://github.com/gosuda/dalgona/blob/79b6ac8c91e8a8bdf4c6c9dfc9fd3da99602ada9/docs/dalgona/spec/mcp.md) | Existing extensibility is useful but not Agenda's proposed resource/field grant boundary |
| Product-domain mismatch | [Todo tool](https://github.com/gosuda/dalgona/blob/79b6ac8c91e8a8bdf4c6c9dfc9fd3da99602ada9/internal/dal/tool/todo/todo.go), [Daltoki](https://github.com/gosuda/dalgona/blob/79b6ac8c91e8a8bdf4c6c9dfc9fd3da99602ada9/docs/dalgona/spec/daltoki.md), [notifications](https://github.com/gosuda/dalgona/blob/79b6ac8c91e8a8bdf4c6c9dfc9fd3da99602ada9/internal/dalgona/gui/platform/notification.go) | Thread plans, coding jobs and turn alerts do not implement native tasks/calendars or agreed reminder rules |
| Rights and contribution gates | [License](https://github.com/gosuda/dalgona/blob/79b6ac8c91e8a8bdf4c6c9dfc9fd3da99602ada9/LICENSE.md), [instructions](https://github.com/gosuda/dalgona/blob/79b6ac8c91e8a8bdf4c6c9dfc9fd3da99602ada9/AGENTS.md), [contribution contract](https://github.com/gosuda/dalgona/blob/79b6ac8c91e8a8bdf4c6c9dfc9fd3da99602ada9/CONTRIBUTE.md), [review contract](https://github.com/gosuda/dalgona/blob/79b6ac8c91e8a8bdf4c6c9dfc9fd3da99602ada9/REVIEW.md) | Sustainable Use License and upstream verification obligations must remain explicit |

`AgentPolicy`, `agentPolicyV1`, `dalgona/agentPolicy/list` and
`dalgona/thread/startWithPolicy` are Agenda's proposed additions. Source evidence
does not establish their existence or correctness.

## Hermes

The links below use rechecked commit
`86d67aef2540590c4bf9ab9a79d359ded11d89fb`; the corresponding files are unchanged
from the earlier audit pin.

| Evidence | Source | Observation used |
| --- | --- | --- |
| Isolation selection | [Plugin isolation](https://github.com/NousResearch/hermes-agent/blob/86d67aef2540590c4bf9ab9a79d359ded11d89fb/hermes_cli/plugin_isolation.py#L1-L16), [mode/launcher](https://github.com/NousResearch/hermes-agent/blob/86d67aef2540590c4bf9ab9a79d359ded11d89fb/hermes_cli/plugin_isolation.py#L105-L142) | In-process default; optional profile host and external launcher support already exist |
| Host boundary | [Plugin host](https://github.com/NousResearch/hermes-agent/blob/86d67aef2540590c4bf9ab9a79d359ded11d89fb/hermes_cli/plugin_host.py) | Hermes has an actual subprocess host, not only a proposed isolation concept |
| Consent and API contracts | [Capability implementation](https://github.com/NousResearch/hermes-agent/blob/86d67aef2540590c4bf9ab9a79d359ded11d89fb/hermes_cli/plugin_capabilities.py), [developer guide](https://github.com/NousResearch/hermes-agent/blob/86d67aef2540590c4bf9ab9a79d359ded11d89fb/website/docs/developer-guide/plugins/index.md) | Capability/change consent, API restrictions and typed persistence exist; consent is explicitly distinct from sandboxing |
| Durable delivery | [Queue](https://github.com/NousResearch/hermes-agent/blob/86d67aef2540590c4bf9ab9a79d359ded11d89fb/cron/delivery_queue.py), [occurrences](https://github.com/NousResearch/hermes-agent/blob/86d67aef2540590c4bf9ab9a79d359ded11d89fb/cron/occurrences.py) | Durable delivery/uncertain-outcome handling is relevant prior art; it does not establish Agenda's mobile behavior |
| Contribution and rights | [Instructions](https://github.com/NousResearch/hermes-agent/blob/86d67aef2540590c4bf9ab9a79d359ded11d89fb/AGENTS.md), [plugin instructions](https://github.com/NousResearch/hermes-agent/blob/86d67aef2540590c4bf9ab9a79d359ded11d89fb/plugins/AGENTS.md), [license](https://github.com/NousResearch/hermes-agent/blob/86d67aef2540590c4bf9ab9a79d359ded11d89fb/LICENSE) | Keep comparator claims and any future reuse tied to actual upstream contracts |

Agenda's plugin design is a proposed fit for its smaller authority surface. No
benchmark or independent containment assessment establishes that it outperforms
Hermes.

## Frontend and execution runtime

| Reference | Inspected evidence | Design implication |
| --- | --- | --- |
| Park UI | [Official installation](https://park-ui.com/docs/installation), [framework registry at `102769cc91a9d36753dbc5893c74b7954b495efe`](https://github.com/chakra-ui/park-ui/blob/102769cc91a9d36753dbc5893c74b7954b495efe/website/src/lib/frameworks.ts#L1-L2), [component tree](https://github.com/chakra-ui/park-ui/tree/102769cc91a9d36753dbc5893c74b7954b495efe/components) | Official setup/website paths include React and Solid; inspected components do not establish a Svelte path |
| Permissive config is insufficient | [Park UI CLI config](https://github.com/chakra-ui/park-ui/blob/102769cc91a9d36753dbc5893c74b7954b495efe/packages/cli/src/utils/config.ts#L13-L31) | The schema accepts `svelte`, but that alone does not demonstrate supported components or integration |
| SvelteKit | [Official introduction](https://svelte.dev/docs/kit/introduction) | SvelteKit uses Svelte; no verified supported SvelteKit/Park UI composition was established by this check |
| wazero | [Runtime configuration at `403749ff39e0dfbbee107d16f784595c16dfcae2`](https://github.com/wazero/wazero/blob/403749ff39e0dfbbee107d16f784595c16dfcae2/config.go#L55-L170), [module configuration](https://github.com/wazero/wazero/blob/403749ff39e0dfbbee107d16f784595c16dfcae2/config.go#L470-L529) | Memory limits, context termination and explicit module configuration are available mechanisms; worker, cache and broker bounds remain Agenda requirements |

The frontend selection is React, Vite and Park UI. The absence of a verified
SvelteKit/Park UI path is not a claim that a custom integration is impossible.
Website documentation is dated evidence; commit links pin inspected code.

## Verification boundary

Performed: upstream metadata/head reads, scoped commit comparison, relevant
source/document inspection, and local contract review. No Dalgona policy code,
Agenda application, provider integration, mobile alarm path or hostile plugin
test was implemented or run. Later implementation must recheck the affected
upstream seams, select actual dependency releases and record runtime evidence
against [verification](verification.md).
