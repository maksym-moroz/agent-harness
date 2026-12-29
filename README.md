# agent-harness

Minimal, empirically ablated global instructions (`AGENTS.md`) and curated agent skills designed to work across Codex, Claude Code, and Antigravity.

## Philosophy

Every instruction in this repository must earn its context budget against current frontier models. Rules that models already follow natively get trimmed or removed; rules that still prevent real failure modes stay short and concrete.

## Usage

### Standalone symlink

```sh
ln -s /path/to/agent-harness/AGENTS.md "$HOME/AGENTS.md"
ln -s "$HOME/AGENTS.md" "$HOME/.claude/CLAUDE.md"
ln -s "$HOME/AGENTS.md" "$HOME/.codex/AGENTS.md"
ln -s "$HOME/AGENTS.md" "$HOME/.gemini/GEMINI.md"
```

### As a GNU Stow package (or git submodule inside private dotfiles)

Mount this repository inside your dotfiles root and stow it alongside private configs. [`.stow-local-ignore`](./.stow-local-ignore) ensures only `AGENTS.md` (and `.agents/skills/` as skills graduate) are linked into `$HOME`:

```sh
stow --dir="$HOME/.dotfiles" --target="$HOME" agent-harness
```

## Governance

- Contribution standards and ablation bar: [`CONTRIBUTING.md`](./CONTRIBUTING.md)
- Threat model and vulnerability reporting: [`SECURITY.md`](./SECURITY.md)
- Change history: [`CHANGELOG.md`](./CHANGELOG.md)
