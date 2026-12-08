# Sources and evidence limits

Access date: 2026-12-09. Repository facts are pinned in the
[upstream audit](sources-upstream.md). External design guidance informs choices;
it does not establish efficacy, implementation completeness or conformity of
this proposed application.

## Accessibility and support

| ID | Primary source | Use and limit |
| --- | --- | --- |
| A1 | [W3C: Provide Reminders](https://www.w3.org/WAI/WCAG2/supplemental/patterns/o7p07-reminders/) | User-requested and adjustable reminders; supplemental cognitive accessibility guidance |
| A2 | [W3C: Limit Interruptions](https://www.w3.org/WAI/WCAG2/supplemental/patterns/o5p01-minimal-interruptions/) | Control over interrupting content and presentation |
| A3 | [W3C: Make Short Critical Paths](https://www.w3.org/WAI/WCAG2/supplemental/patterns/o5p02-short-paths/) | Direct routes for essential actions |
| A4 | [NICE CG142: recommendations](https://www.nice.org.uk/guidance/cg142/chapter/recommendations) | Individual sensory/environmental needs; not a UI efficacy study |
| A5 | [Raymaker et al., 2020: Defining Autistic Burnout](https://pdxscholar.library.pdx.edu/socwork_fac/378/) | Participatory qualitative research; does not validate a prediction score |
| A6 | [WHO: Doing What Matters in Times of Stress](https://www.who.int/publications/i/item/9789240003927) | Reviewed self-help reference; media rights and product efficacy remain separate |
| A7 | [W3C: WCAG 2.2](https://www.w3.org/TR/WCAG22/) | AA web target; actual conformance needs implementation assessment |
| A8 | [SAMHSA: Trauma-Informed Approaches](https://www.samhsa.gov/mental-health/trauma-violence/trauma-informed-approaches-programs) | Safety, transparency, voice and choice as design inputs |

## Technical contracts

| ID | Primary source | Use |
| --- | --- | --- |
| T1 | [Android: exact alarm permission behavior](https://developer.android.com/about/versions/14/changes/schedule-exact-alarms) | Permission and capability limits |
| T2 | [Android: scheduling alarms](https://developer.android.com/develop/background-work/services/alarms) | Native alarm behavior and supported delivery choices |
| T3 | [wazero runtime configuration](https://github.com/wazero/wazero/blob/403749ff39e0dfbbee107d16f784595c16dfcae2/config.go) and [documentation](https://wazero.io/docs/) | Proposed WASI runtime; recheck the pinned contract before implementation |
| T4 | [RFC 5545: iCalendar](https://www.rfc-editor.org/rfc/rfc5545.html) | Date/time kinds, event boundaries, recurrence and instance identity |
| T5 | [Google Calendar: synchronization](https://developers.google.com/workspace/calendar/api/guides/sync) | Incremental sync, token invalidation and deletion handling |
| T6 | [Google Calendar: resource versions](https://developers.google.com/workspace/calendar/api/guides/version-resources) | Conditional updates and insertion distinction |
| T7 | [Google Calendar: recurring events](https://developers.google.com/workspace/calendar/api/guides/recurringevents) | Stable instance identity and following-instance edits |
| T8 | [Park UI: installation](https://park-ui.com/docs/installation) | Verified React/Solid setup paths; see pinned frontend evidence in the upstream audit |
| T9 | [Vite: getting started](https://vite.dev/guide/) | Static client bundle/tooling choice |
| T10 | [JSON Schema Draft 2020-12](https://json-schema.org/draft/2020-12/json-schema-core) | Structural example validation; not authority or state validation |
| T11 | [RFC 8785: JSON canonicalization](https://www.rfc-editor.org/rfc/rfc8785.html) | Canonical command representation for the proposed keyed digest |

## Evidence discipline

An upstream audit only establishes the inspected revision and paths. A later
release must recheck relevant changes. A protocol operation named in this
repository is proposed unless the integration document explicitly identifies an
existing upstream operation.

Do not copy exercises, media or code merely because their source is linked.
Record provenance and applicable rights when introducing a distributable asset.
Do not use a clinical or accessibility source to claim that Agenda has been
tested on a particular population.
