# Repository contract

This repository defines **Agenda**, the Dalgona personal assistant. The initial
publication contains specifications and their validation tooling. It does not
contain an implemented assistant or evidence of clinical efficacy.

## Work rules

- Read `README.md` and `docs/README.md` before changing a contract.
- Apply `PHILOSOPHY.md`: expand human agency and capability, honor the requested
  involvement, and preserve chosen assistance without compulsory practice.
- Treat `docs/spec/` as normative. Decisions explain why; sources record evidence.
- Keep requirements explicit, uniquely identified and linked to acceptance cases.
- State aggregate ownership, preconditions, postconditions and failure outcomes.
- Preserve separate task, event, time-block, delivery and focus-session identities.
- Models and extensions propose changes. Trusted owners enforce authority.
- Do not change source evidence into a claim of implemented or tested behavior.
- Put no personal histories, credentials, private workspace paths or user profiles
  in public documents, fixtures or diagnostics.
- Use synthetic examples. Do not copy third-party code or support media without
  the appropriate rights.
- Use plain English, concrete decisions and bounded scope. Prefer a named
  invariant to a general warning or speculative framework.
- Update affected cross-references and verification entries in the same change.
- Run the documented specification checks. Runtime acceptance remains pending
  until a real implementation and its evidence exist.
- Keep commits focused. Never force-push or amend published history.

## Implementation direction

The selected core is Go. Validate untrusted data at the boundary, keep errors
typed, propagate context, bound concurrency and make cancellation observable.
Prefer immutable values and narrow interfaces at real substitution boundaries.
Use strict TypeScript at web boundaries, with explicit data unions and validated
wire input. The client framework decision is recorded in the design specification.
Python specification tools use type annotations, pathlib and uv.

Application implementation requires its own concrete task. A documentation
change cannot declare the upstream Dalgona policy boundary, mobile reliability,
plugin containment or support-content review complete.
