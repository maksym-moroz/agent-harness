# Contributing

Thank you for contributing to `agent-harness`.

## Empirical Ablation Bar

Every instruction in `AGENTS.md` and every curated skill spends context tokens on every relevant session:

1. **Justify additions with a real failure mode:** Propose a new rule or skill only when current frontier models demonstrably fail without it on realistic tasks.
2. **Prefer deletion over workarounds:** When models internalize a rule natively, trim or remove it instead of keeping defensive prose.
3. **Keep Stow boundaries clean:** Root `AGENTS.md` is the stowed global instruction file. Repository contribution guidance lives here, never inside `AGENTS.md`. Any new non-stowed root file must be listed in `.stow-local-ignore`.

## Clean-Room Hygiene

All instructions, skills, templates, examples, and scripts must be strictly clean-room:

- Never commit proprietary code, employer/client names, internal hostnames, credentials, or local `/Users/` or `/home/` paths.
- Use generic, synthetic examples in skill templates and tests.

## Repository Conventions

This repository adopts a focused set of four conventions:

1. **Conventional Commits (`v1.0.0`)** — Every commit and squash-merge PR title uses `<type>(<optional-scope>)[!]: <short imperative summary>` with closed types `feat`, `fix`, `docs`, `refactor`, `test`, `ci`, `chore`.
2. **Keep a Changelog (`v1.1.0`)** — Record user-facing changes under `## [Unreleased]` in [`CHANGELOG.md`](./CHANGELOG.md) using `Added`, `Changed`, `Deprecated`, `Removed`, `Fixed`, `Security`.
3. **OpenSSF Scorecard & Supply-Chain Hygiene** — Pin GitHub Actions to full 40-character commit SHAs with trailing version comments, declare least-privilege `permissions:`, set `persist-credentials: false` on checkout, and keep `.github/dependabot.yml` active.
4. **Agent-Safe Conventional Comments** — Use the narrowed labels `issue (blocking):`, `chore (blocking):`, `suggestion (non-blocking):`, and `question (non-blocking):`. Every blocking comment must cite concrete evidence (file:line, broken invariant, or ablation result), agents must verify claims before editing, and single-model LLM findings are non-blocking until confirmed by deterministic CI or a human reviewer.

## Local Verification

Before opening a pull request, verify clean GNU Stow linking against a temporary target:

```sh
TMP_ROOT=$(mktemp -d)
mkdir -p "$TMP_ROOT/dotfiles" "$TMP_ROOT/home"
ln -s "$PWD" "$TMP_ROOT/dotfiles/agent-harness"
stow --verbose=2 --dir="$TMP_ROOT/dotfiles" --target="$TMP_ROOT/home" agent-harness
ls -la "$TMP_ROOT/home"
rm -rf "$TMP_ROOT"
```

Licensed under `MIT`. Contributions are submitted under the same license.
