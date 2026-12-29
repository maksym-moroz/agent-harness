## Why

<!-- What failure mode, friction, or redundancy does this change address? -->

## Evidence / Ablation Delta

<!-- For new rules or skills: what concrete model failure mode justifies the context cost?
     For removals or trims: what evidence shows current models handle it natively? -->

## Checklist

- [ ] Clean-room: no local `/Users/` or `/home/` paths, employer names, or credentials
- [ ] Updated `CHANGELOG.md` under `## [Unreleased]` if user-facing
- [ ] Verified GNU Stow links only intended files (`AGENTS.md`, `.agents/skills/*`)
