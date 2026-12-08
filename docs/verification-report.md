# Publication check report

Date: 2026-12-09. Scope: the initial specification publication and its local
checking tools. GitHub Actions results, when available, identify the published
commit separately.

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
acceptance. All 116 application acceptance cases remain `not-run`.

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

The CI workflow uses a read-only repository token and pinned action commits. Its
presence is configuration, not evidence of a completed GitHub Actions run.
