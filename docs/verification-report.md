# Publication check report

Date: 2026-12-09. Scope: the initial specification publication, its local
checking tools and the separately recorded human augmentation update below.
GitHub Actions results identify the published commit separately.

## Executed checks

| Command or review | Observed result |
| --- | --- |
| `uv sync --frozen` | Locked dependency environment resolved and installed successfully |
| `uv run python scripts/check_specs.py --write-register` | Generated traceability from explicit acceptance rows; structural examples passed |
| `uv run python scripts/check_specs.py` | 24 Markdown documents, 168 unique requirements, 116 mapped acceptance cases and 22 structural fixtures checked |
| `uv run ruff check .` | No lint errors |
| `uv run ruff format --check .` | Formatting check passed |
| `uv run pyright` | Strict type check: zero errors and zero warnings |
| Independent product/design and engineering review | Ownership, source authority, replay/erasure, local Stop, plugin output and frontend compatibility corrections incorporated |

The checker verifies local document links/anchors, requirement definition and
coverage, register freshness, strict schema examples and expected failure
categories. It rejects duplicate JSON keys in its own input files and checks UUID
formats explicitly. Unicode title examples use the exact declared whitespace set.

The two schema-valid/domain-invalid examples are intentionally **not executed as
domain tests**. They document why structural validity does not establish semantic
acceptance. At initial publication, all 116 application acceptance cases remained
`not-run`.

## Corrections found during review

- Selected React + Vite + Park UI after checking the supported component path;
  the earlier SvelteKit/Park UI combination had no verified supported path.
- Kept sensitive receipt bodies separately erasable while retaining keyed replay
  fences until the old execution epoch is closed.
- Made local restrictive cue suppression immediate even when a revisioned Stop
  command conflicts; the subsequent state command retains revision checks.
- Distinguished optional rejected receipts from domain/effect mutation rollback.
- Classified arbitrary guest stderr as untrusted output, not diagnostic metadata.
- Kept authority in trusted transport/local-owner context, outside the caller's
  command envelope, and allowed stopping an interrupted focus session.

## Not established

No application compilation, domain state-machine execution, provider mutation,
real-device delivery, rendered accessibility, plugin isolation or clinical
effectiveness was tested. External URL availability is not part of the hermetic
document checker. The primary sources explicitly listed as inspected in the
source audit were checked separately.

## Human augmentation update

The [governing philosophy](../PHILOSOPHY.md) is now linked to two additional
product requirements and five additional acceptance cases. Existing evaluation
and design requirements also cover requested involvement, control and ongoing
support. This changes the specification, not an implemented assistant.

The document checker passed with 25 Markdown files, 170 requirements, 121 mapped
acceptance cases and the existing 22 structural fixtures. Ruff lint and format
checks passed. Pyright reported zero errors and zero warnings. All 121 runtime
cases remain `not-run`; no skill-preservation or capability-improvement outcome
has been measured. Remote checks identify the update's published commit in the
repository Actions history.

## Publication CI

The [initial PR run](https://github.com/gosuda/dalgona-assistant/actions/runs/48184620880)
failed during checkout before specification checks began. The repository uses
SHA-256 Git objects. Checkout now pins a
[SHA-256-aware v6 commit](https://github.com/actions/checkout/tree/d23441a48e516b6c34aea4fa41551a30e30af803)
and selects the triggering PR head or push commit explicitly. A separate step
asserts that the checked-out revision equals that commit before tools run.

PR runs validate the proposed head; a push to `main` validates the merged tree.
The workflow retains a read-only token and does not persist credentials.
Completed remote results are recorded in the
[PR checks](https://github.com/gosuda/dalgona-assistant/pull/1/checks) and repository
Actions history. Workflow configuration alone is not evidence of a passing run.
