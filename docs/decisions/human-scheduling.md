# Decision: a human schedule with voluntary focus support

Status: accepted design direction; implementation and runtime acceptance remain
pending.

Normative contracts: [product](../spec/product.md),
[design](../spec/design.md), [Mindful](../spec/mindful.md),
[privacy](../spec/privacy.md), [calendar](../spec/calendar.md), and
[notifications](../spec/notifications.md). Evidence is recorded in
[primary sources](../sources.md). This decision defines no additional requirement
identifiers.

## Context

Agenda is a general personal agent. It should investigate questions, draft useful
artifacts, remember accepted context, and carry out authorized routines. Its
schedule must also be sufficiently complete to replace the declared daily task
and calendar workflows. A conversational overlay cannot satisfy that ownership
or migration promise.

The intended users have varied attention, sensory, transition, and available
capacity. Some identify as autistic, have ADHD, or have trauma-related needs.
Those identities do not determine a single preferred density, reminder cadence,
or body-focused practice. Asking people to maintain a complex assistant can
become another burden, especially when a day changes unexpectedly.

## Decision

Agenda will own native tasks, events, and private time blocks through its
deterministic domain core. It will preserve provider and organizer authority for
connected records. Conversation proposes work and produces editable artifacts;
it is not the only way to edit a task or event. The core remains useful without
inference.

The main navigation is Today, Conversations, Plans, and Library. Plans contains
Schedule, Tasks, Goals, and Routines. The same schedule has day, week, month, and
list views. Today presents a lower-density route back to the chosen next action
and genuine commitments. This gives complex planning a home without forcing
every visit through the whole backlog.

The schedule represents optional preparation, travel, transition, and protected
recovery as real time blocks. Estimates come from the user or an accepted
template. The scheduler protects source authority, commitments, availability,
and pinned time, then minimizes unwanted changes before improving placement.
It does not treat every empty interval as available labor. A bounded heuristic
reports unplaced work rather than claiming to prove infeasibility.

Direct disruption commands produce a reviewable smaller plan. The user need not
justify reduced capacity. Explicit grants can permit bounded movement of private
flexible blocks without repeated approvals; they cannot silently authorize
shared event changes or outward messages.

Mindful provides deliberately chosen focus boundaries and a route to wrap-up,
resumption, silent rest, or reviewed grounding. It measures elapsed session time
under declared clock rules, not concentration or a health state. Useful deep
focus may continue. No response never creates authority to intervene.

A live focus session belongs to its initiating device because immediate pause
and stop must work without the host. Host synchronization records history; it
must not replay live cues. This narrow ownership exception does not give the
device independent authority over shared calendars or canonical host tasks.

## Alternatives rejected

| Alternative | Reason |
| --- | --- |
| A chat agent that only reads calendar free/busy | Cannot replace ordinary event editing, migration, recurrence, or conflict recovery |
| One task/date field for intentions and appointments | Confuses deadlines with reservations and risks moving the wrong promise |
| A scheduler that maximizes calendar occupancy | Uses time and recovery the user did not offer and increases unnecessary plan changes |
| A diagnosis-specific interface bundle | Imposes assumptions where independent preferences are required |
| Passive hyperfocus or PTSD-state classification | Adds unvalidated inference and surveillance without being needed for chosen-boundary support |
| Mandatory breaks or grounding after silence | Treats missing response data as permission and makes support coercive |
| Full execution receipts retained forever for debugging | Creates hidden sensitive history; minimal replay fences can preserve safety without the full content |

## Evidence and inference

W3C cognitive guidance supports user-controlled reminders, limited interruption,
and short critical paths. WCAG supplies the separate conformance target. NICE
environmental guidance supports attention to sensory differences. SAMHSA informs
transparency, collaboration, and voice and choice. WHO offers self-help grounding
references, while participatory autistic-burnout research informs the emphasis
on demands and support needs.

These sources do not validate Agenda, establish a correct number of tasks or
minutes between check-ins, or show that the product prevents burnout or treats
ADHD, autism, or PTSD. Review finite content and its rights separately. Evaluate
the product hypotheses with representative users rather than substituting
citations for usability evidence.

## Consequences

The replacement release has real calendar work: native records, recurrence and
exceptions, source identity, the first bidirectional provider, migration reports,
pending-state handling, and a usable exit. A read-only integration remains useful
but cannot close that gate. The public compatibility matrix limits the claim
without making unsupported data disappear.

The initial provider is selected Google Calendar access for the Android pilot.
Native calendars work independently. Additional providers and organization-wide
administration remain separate releases. Research and drafting form a parallel
general-agent track rather than a prerequisite for manual schedule use.

Individual preferences, quiet rules, private annotations, and direct exits are
ordinary product controls. Their accessibility must be tested. Privacy requires
more than keeping the main database local: provider disclosure, agent traces,
encrypted receipts, offline caches, retained exports, and replay protection all
have explicit owners and limits.

The first interface uses React, Vite, and Park UI as recorded in the design
contract. A signed local bundle owns the Android bridge. Framework choice does
not establish accessible behavior or mobile delivery reliability.

## Review triggers

Revisit this decision if representative users cannot complete declared workflows
without repairing them in another application, if the schedule produces more
correction burden than useful assistance, or if focus cues create unwanted
interruption. Expand automation only after correcting the affected boundary.

A new provider, shared administration, live focus transfer, or passive activity
signal requires its own concrete authority and verification decision. It must
not be slipped into an existing permission as a routine enhancement.
