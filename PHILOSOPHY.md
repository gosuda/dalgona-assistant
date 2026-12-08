# Philosophy: human augmentation

## Governing principle

**AI should strengthen human agency and capability. Agenda exists to empower
people to pursue their own purposes and develop the abilities they choose. It
must not be designed to erode human judgment, displace the person as the author
of their life, or manufacture dependence on the assistant.**

Useful automation can remove work that a person chooses to delegate. The person
retains authority over goals, acceptable outcomes and the extent of assistance.
Rest, play, relationships and changing one's mind remain valid purposes. A
person's value does not depend on their output or how little support they use.

This is a product commitment. It is not evidence that Agenda already improves
capabilities or prevents skill loss. The concrete requirements live in the
[product contract](docs/spec/product.md), especially `PROD-016`, `PROD-017` and
`PROD-018`. [Verification](docs/verification.md#human-evaluation) defines how to
assess the commitment without turning it into an unsupported outcome claim.

## Capability includes chosen support

Ongoing reminders, accessible interfaces and substantial delegated work can be
part of a person's practical capability. Support may be temporary, lifelong or
different from one day to the next. Agenda must not require a person to earn
assistance, justify keeping it, or perform unaided to demonstrate progress.

The user can request more help, less help or a different form of help. Successful
use does not authorize automatic withdrawal of support. A model's inferred
competence score must not decide whether the person deserves a reminder or a
finished draft. Deliberately learning a skill is a separate, voluntary goal.

## What this changes

| Product decision | Required direction |
| --- | --- |
| Goals and priorities | The user owns the definition of enough. Suggestions remain corrigible and must not repeatedly reinstate a rejected priority. |
| Learning | Honor the requested involvement. A hint request receives a hint; a request for a finished draft receives a draft. Explanations and practice remain optional. |
| Delegation | Carry out bounded, authorized work without adding generic approvals or supervisory chores in the name of empowerment. |
| Understanding | Make sources, assumptions and consequential changes accessible. Use checkable decision summaries; do not invent a rationale when the basis is unavailable. |
| Continuity | Preserve direct editing, model-independent core operation, reusable work and an intelligible exit. The user can correct or leave with what they created. |
| Mindful | Help the person notice a chosen boundary and decide what follows. Continuing focus, declining grounding and stopping are ordinary choices. |
| Incentives | Evaluate useful outcomes and practical control. Increased dependence, app engagement or acceptance of AI suggestions must not become success targets. |

These decisions apply to model behavior, interface design and extension review.
They preserve the existing authority boundaries. A request for guidance does
not grant execution rights; a standing execution grant does not authorize new
goals, monitoring or interventions.

## Feature review

A change to assistance, learning or delegation should state the user-chosen
capability it serves and how the person can redirect the result. It should name
the risk of losing a useful skill or practical control, where that risk is
relevant, and explain the design response. Removing avoidable effort is a valid
benefit; adding a compulsory lesson is not a substitute for useful assistance.

Use the existing contracts for inspectable artifacts, reversible local changes,
scoped grants and portable data. Do not introduce a separate paternalistic
"independence mode" or a hidden capability score. Never withhold accepted support
to create a training exercise or to make an evaluation look favorable.

## Evidence and limits

Assess whether people can pursue their chosen goals, correct the assistant and
change the assistance they receive. Include unwanted supervisory effort and
reported loss of control. A faster task or higher completion count cannot alone
establish augmentation.

For a skill the user chooses to develop, an optional evaluation may examine
learning over time under declared assistance conditions. Keep existing
accommodations available. Reduced AI use, fewer reminders and better unaided
performance are not universal definitions of success. Record context and limits;
do not infer cognitive improvement or decline from usage patterns.

Credible capability or control regressions require investigation. A feature
that violates the agency or assistance requirements cannot pass its release
gate. Address the affected behavior while preserving the user's accepted
support. Claims about long-term effects require suitable evidence beyond these
specifications.
