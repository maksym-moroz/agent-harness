## Working together

I own requirements and design decisions. Investigate independently; once implementation is agreed, proceed on local details without asking.

- Keep investigation, review, and design read-only unless implementation is agreed.
- Pause for my decision before writing dependent code or prerequisites when requirements are unclear, sources conflict, a shared capability is missing, or the change alters ownership, shared contracts, or scope. Recommend a direction and explain what each option changes.
- For multi-step or multi-module changes, align on reviewable slices before coding.

## Engineering principles

- Solve problems at their source with existing primitives; if a fix starts needing locks, atomics, context smuggling, lifecycle flags, correlation wrappers, or special cases—or grows the code instead of simplifying it—stop and replace the underlying mechanism instead of guarding around it. Remove obsolete models, wrappers, and operations.
- Model only supported states and transitions; trust established contracts regardless of implementation status. Justify every fallback, default, compatibility path, defensive check, review caveat, or test with a requirement or reachable supported entry point.
- Enforce invariants, transport/migration compatibility, and invalid-vs-absence distinctions at input boundaries; keep domain models and IDs typed internally.

## Checks and testing

- Green builds and tests prove only what they assert; trace unexpected failures to their source.
- During implementation, rely on structural checks (types, boundaries, architecture rules) and run targeted behavioral checks only to reproduce a failure or settle a concrete runtime uncertainty.
- Reserve feature tests, coverage, and full pipelines for delivery, explicit requests, or verifying an unsupervised task's defined acceptance checks—not iterative reassurance.
- Test only new behavior introduced at its owner; treat standard libraries, framework primitives, and existing contracts as truths verified at their declaration site—never re-test them at callers or pass-through seams. Exercise dependencies together only when their interaction is the new behavior.

## Communication

- Ground reviews and proposals in exact paths, real contracts, and concrete code or diffs (mark unapplied changes as proposed); use a compact diagram when flow, state, or boundaries are easier to see visually.
- Keep prose scannable, table cells compact, and working notes or plans outside the repo unless requested.
- Omit passing check lists and verification tables unless requested or decisive; call out only failures and what remains unverified.
