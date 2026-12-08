# Implementation roadmap

These work packages define dependency gates. No calendar delivery date is
promised before the runtime, Android and provider integration spikes are
measured. All application work packages are pending at initial publication.

## Sequence

| Package | Deliverable | Prerequisites | Completion evidence |
| --- | --- | --- | --- |
| P0 | Product vocabulary, prototype, provider compatibility matrix and content-review plan | Specifications | Participants understand task/block/event differences and quiet/stop controls |
| C1 | Canonical task/goal/artifact state, revisioned commands, encrypted store, outbox and recovery | P0 | Manual core works without a model; transaction/replay cases pass |
| K1 | Native calendars, work blocks, recurrence/exceptions and all schedule views | C1 | Time and instance identity cases pass; direct editing is accessible |
| N1 | Deterministic reminder admission, quiet policy, uncertainty and event-change handling | C1, K1 for calendar cases | Controlled clock/crash/revocation tests, with no false delivery claims |
| M1 | Android pairing, finite schedule coverage, offline intent and native actions | N1, K1 | Recorded real-device reboot, permission, offline and owner-handoff results |
| S1 | Finite reviewed support content, exclusions, stop/skip and load reduction | P0, C1 | Content rights/reviewer records and offline interruption tests |
| F1 | Device-owned Focus sessions and Mindful boundaries | M1, N1, S1 | Clock/reset/retry/quiet cases pass; support is voluntary |
| I1 | Selected Google Calendar reads and resumable source mirror | K1, grants | Page/token reset, deletion and source-freshness cases pass |
| I2 | Bounded provider writes, supported instance edits, invitation/response handling and reminder migration | I1, N1 | Lost response, version conflict, partial application and account change cases pass |
| Q1 | Task/iCalendar migration and full Agenda archive | C1, K1 | Supported round trips and repeated import preserve intent; unsupported data is reported |
| R0 | Upstream server-enforced Dalgona policy and restricted RPC | Pinned upstream review | Startup, implicit input, route, resume/fork and retention cases pass |
| A1 | Bounded AI capture, decomposition, schedule proposals and checkpoints | R0, C1, K1 | Invalid or stale output cannot mutate state; no model outage harms the manual core |
| G1 | Granted public research, cited artifacts and drafting | R0, C1, artifact contracts | Untrusted sources cannot expand authority; retrieval failures remain visible |
| X1 | One real bounded WASI extension | Stable contracts and a named independent need | Compilation, invocation, cache and broker remain contained under adversarial guests |

C1 can advance while R0 is developed. Dalgona-assisted work waits for R0.
Research and drafting are independent of the task/calendar replacement gate.
X1 is not on the first useful release's critical path.

Human augmentation applies across these packages through `PROD-016`,
`PROD-017` and `PROD-018`. P0 covers assistance choices and correction paths;
later gates must exercise the behavior of the features they introduce. More
automation does not waive those requirements or authorize withdrawing support.

## Release gates

| Gate | Required packages | Allowed claim |
| --- | --- | --- |
| B0: manual daily-use pilot | C1, K1, N1, M1, S1 | The declared native daily loop can be evaluated without AI |
| B1: task/calendar replacement | B0, F1, I2, Q1 | Participants can run the published supported workflows in Agenda, with explicit provider and offline limits |
| B2: general personal-agent beta | B1, R0, A1, G1 | Research, drafting and planning add useful agency without increasing unwanted interruption or correction burden |

Read-only free/busy alone cannot pass B1. A timer demonstration alone cannot
pass F1. A prompt or client-side tool filter cannot pass R0. A sandbox label or
signature alone cannot pass X1.

## First implementation slices

1. Implement the generic R0 policy contract upstream, separately from Agenda's
   domain. Recheck the pinned integration seams before changing Dalgona.
2. Implement task capture, revisioned completion, receipt replay and recovery in
   C1 with a model stub. The UI must expose durable acceptance and conflicts.
3. Add one native appointment and its private preparation block through K1/N1.
4. Prove Android admission, suppression and bounded coverage before broader
   reminder rollout. Add local Focus ownership and reviewed support after that.
5. Integrate selected provider reads, then versioned writes and migration.

Each slice ends in an observable user behavior and its failure cases. Do not
start a marketplace, general browser automation, multi-user collaboration or
unbounded agent swarm as a dependency of these slices.

## Rollout and recovery

Enable capabilities explicitly. Keep Mindful optional. Add adaptive cues only
after a separate evidence and interruption-budget decision. A plugin update
cannot silently enable new authority.

Pin runtime and policy versions. An incompatible Dalgona update disables AI
assistance while deterministic functions continue. Database migrations require
verified backups, encrypted restoration and replay-epoch handling. Application
rollback cannot retract a provider write or notification already admitted.

Packaging also requires a recorded project license, upstream distribution
rights, platform support, content reviewers and operational support ownership.
These are named release gates rather than assumptions that disappear at launch.
