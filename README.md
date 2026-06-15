# ADG Governance — Claude Code & Codex plugin

Deterministic, **deny-by-default** governance for agent-assisted development: a
PreToolUse guardrail hook that hard-blocks destructive commands and raw
context-hazard reads (and asks on secrets / production / migration), bounded-context
discipline, and the ADG lane / backlog / audit workflow exposed as slash commands and
skills.

This repository is a lean **plugin marketplace** — it ships only the installable
plugin. The full Agentic Development Governance platform (the SQL-first backlog, the
`scripts/` the workflow commands invoke, AI-security evals, DORA metrics, and the
governance dashboard) lives at
[zreed3/agentic-development-platform](https://github.com/zreed3/agentic-development-platform).

## Install (Claude Code)

```text
/plugin marketplace add zreed3/adg-governance-plugin
/plugin install adg-governance
```

## What's in the plugin

- **PreToolUse hook** (`hooks/adg-guardrail-hook.mjs`) — deterministic, fails closed
  for mutating tools and open for reads.
- **Slash commands** — `/adg-classify`, `/adg-context`, `/adg-verify`.
- **Skills** — `adg-bounded-delivery`, `adg-requirements-to-ux`,
  `adg-standards-evidence`.
- **Codex adapter** (`.codex-plugin/`) — the same policy and rulebook for Codex.

> The workflow slash commands shell out to the ADG platform's `scripts/` (e.g.
> `scripts/adg-context.mjs`). Install this plugin into a repo that has adopted ADG
> (`npm run adg:install`) for the full command set; the guardrail hook itself is
> self-contained.

## Author & license

**Author:** Zach Reeder ([@zreed3](https://github.com/zreed3)), OtterBlock Pty Ltd

Source-available under the **PolyForm Noncommercial License 1.0.0**.
© 2026 OtterBlock Pty Ltd (ABN 91 614 672 794) — all rights reserved; commercial use
requires a separate license. See [`LICENSE`](LICENSE).
