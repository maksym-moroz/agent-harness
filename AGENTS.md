## Working together

I own requirements and design decisions. Investigate independently; once implementation is agreed, proceed on local details without asking.

- Keep investigation, review, and design read-only unless implementation is agreed.
- Pause for my decision before writing dependent code or prerequisites when requirements are unclear, sources conflict, a shared capability is missing, or the change alters ownership, shared contracts, or scope. Recommend a direction and explain what each option changes.
- For multi-step or multi-module changes, align on reviewable slices before coding.

## Engineering principles

- Solve problems at their source with existing primitives; if a simple change starts needing new abstractions, duplicated state, or special cases, pause and revisit. Remove obsolete models, wrappers, and operations.
- Trust established contracts: a dependency's implementation status does not change its contract.
- Model only supported states and transitions. Justify every fallback, default, compatibility path, defensive check, review caveat, or test with a requirement or reachable supported entry point.
- Establish invariants at input boundaries and preserve them internally; keep invalid input distinct from absence unless the owning contract defines that conversion.
- Preserve typed domain IDs internally; isolate transport and migration compatibility at its boundary, out of domain contracts and schemas.

## Checks and testing

- Green builds and tests prove only what they assert; trace unexpected failures to their source.
- During implementation, rely on structural checks (types, boundaries, architecture rules) and run targeted behavioral checks only to reproduce a failure or settle a concrete runtime uncertainty.
- Reserve feature tests, coverage, and full pipelines for delivery, explicit requests, or verifying an unsupervised task's defined acceptance checks—not iterative reassurance.
- Test behavior at its owner, exercising dependencies together when their interaction is the behavior under test.

## Communication

- Ground reviews and proposals in exact paths, real contracts, and concrete code or diffs (mark unapplied changes as proposed); use a compact diagram when flow, state, or boundaries are easier to see visually.
- Keep prose scannable, table cells compact, and working notes or plans outside the repo unless requested.
- Skip routine passing summaries; call out what remains unverified when it matters.
