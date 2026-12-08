# Contributing

Read [AGENTS.md](AGENTS.md), the [specification index](docs/README.md), and the
affected contracts before making a change. Start from the concrete failure or
missing behavior. Keep each pull request focused on one behavior or invariant.

Changes to assistance, learning or delegation must apply the
[human augmentation principle](PHILOSOPHY.md). Explain which user-chosen
capability the change serves and how the person can redirect its result.
Preserve chosen support; do not add compulsory practice or generic approvals.

## Specification changes

Define a normative requirement once, using its document's prefix and three
digits in bold. Reference it elsewhere using code formatting. Add or update an
acceptance row with these columns:

| Case | Requirements | Scenario | Expected result |
| --- | --- | --- | --- |
| Prefix-A01 | Referenced identifiers | Input and relevant state | Observable outcome and failure boundary |

Use synthetic examples. Declare authority, input limits, preconditions,
postconditions, recovery and uncertainty where they affect the behavior. Update
dependent documents in the same change. Do not mark planned runtime tests as
executed because the document checker passes.

After reviewing the changed acceptance rows, regenerate the register and run
the complete specification check:

```sh
uv sync --frozen
uv run python scripts/check_specs.py --write-register
uv run python scripts/check_specs.py
uv run ruff check .
uv run ruff format --check .
uv run pyright
```

The register is generated evidence of traceability, not application test
evidence. It intentionally records runtime cases as `not-run`. A future runtime
test system should store results separately, identified by implementation
revision and environment, instead of silently rewriting planned case status.

## Code changes

The initial repository has only specification tooling. Implement a roadmap
slice after its prerequisites are satisfied. Keep a runnable manual core before
adding model dependence. Authentication, authority checks and irreversible
effects stay in the trusted owner; do not pass them to a model or plugin.

Use type annotations in Python, strict types at TypeScript boundaries, explicit
state transitions, typed errors and bounded concurrency. Preserve cancellation,
replay fencing and resource ownership. Add tests that expose a concrete failure,
not assertions that merely repeat the implementation.

Use an imperative commit subject of at most 50 characters and wrap explanatory
body text at 72 characters. Publish a pull request with the problem, changed
behavior, executed verification and remaining limits. Never force-push or amend
published history. Do not bypass repository checks or protections.
