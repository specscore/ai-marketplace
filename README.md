# SpecsCore AI Marketplace

Marketplace for first-party AI plugins aligned with the [SpecsCore](https://specscore.org) standard and [SpecsCore Studio](https://specscore.studio). Claude Code and Codex consume this marketplace directly; the individual plugins also install into Gemini CLI, GitHub Copilot CLI, and Cursor (see [Other agents](#other-agents)).

> **Plugins vs CLIs.** This marketplace indexes AI-agent **plugins** — skill bundles that teach agents how to use the SpecsCore CLI and the SpecsCore Studio workflow. The CLI binaries themselves are separate; see [`specscore.org/install`](https://specscore.org/install) for the install matrix.

## Install

### Claude Code

Add this marketplace to Claude Code once:

```
/plugin marketplace add specscore/ai-marketplace
```

Then install any plugin from it:

```
/plugin install specscore@specscore
/plugin install specstudio@specscore
```

### Codex

This repo includes Codex marketplace metadata at [`.agents/plugins/marketplace.json`](./.agents/plugins/marketplace.json), which references each plugin repo directly (no vendored copies). Add this marketplace to Codex once:

```
codex plugin marketplace add specscore/ai-marketplace
```

Then enable the plugins you want from Codex's plugin directory. Codex has no `codex plugin add` subcommand; installation happens through the plugin directory after the marketplace is added. The Codex marketplace currently lists `specscore` and `specstudio`.

> **Note — `ref: "main"` is intentional.** The `git-subdir` sources pin Codex to each plugin's `main` branch rather than to a release tag. Only releasable changes land on `main`, so Codex always tracks a shippable tip and picks up updates automatically without a per-release `ref` bump here. The `<name>--v<version>` tags remain as release markers (and for Claude Code's resolver); switch a `ref` to a tag only if you need Codex pinned to a specific release.

### Other agents

Gemini CLI, GitHub Copilot CLI, and Cursor have no marketplace concept — install each plugin straight from its own repository:

| Agent | `specscore` | `specstudio` |
|---|---|---|
| Gemini CLI | `gemini extensions install https://github.com/specscore/ai-plugin-specscore` | `gemini extensions install https://github.com/specscore/specstudio-skills` |
| GitHub Copilot CLI | `copilot plugin install specscore/ai-plugin-specscore` | `copilot plugin install specscore/specstudio-skills` |
| Cursor | copy the repo's `skills/` into `.cursor/skills/` | copy the repo's `skills/` into `.cursor/skills/` |

Each plugin repo's README documents the exact per-agent install commands.

## Plugins

| Plugin | Claude Code | Codex | Repository |
|---|---|---|---|
| `specscore` | `/plugin install specscore@specscore` | from plugin directory | [`specscore/ai-plugin-specscore`](https://github.com/specscore/ai-plugin-specscore) |
| `specstudio` | `/plugin install specstudio@specscore` | from plugin directory | [`specscore/specstudio-skills`](https://github.com/specscore/specstudio-skills) |

## Plugin details

### `specscore`

Wraps the [`specscore` CLI](https://github.com/specscore/specscore-cli) as agent skills. Teaches AI agents how to use `specscore` for spec navigation, linting, and lifecycle operations. Thin, neutral CLI wrapper — composable with any orchestrator runtime and any opinionated workflow layered on top.

### `specstudio`

**SpecsCore Studio** is the first-party authoring surface for SpecsCore. The `specstudio` plugin delivers the spec-driven development workflow — ideate, design, plan, build, verify, recap, review, ship — as an AI-agent skills bundle. Distributed from [`specscore/specstudio-skills`](https://github.com/specscore/specstudio-skills). Skill identifiers use the `specstudio:*` prefix (e.g., `specstudio:ideate`, `specstudio:specify`).

The web editor counterpart of SpecsCore Studio lives at [`specscore.studio`](https://specscore.studio).

## Why a separate marketplace

This marketplace is the canonical home for first-party SpecsCore plugins — symmetric with [`specscore.org`](https://specscore.org) (the standard) and [`specscore.studio`](https://specscore.studio) (the editor). Hosting under `@specscore` keeps the brand stack consistent: SpecsCore-aligned tooling lives at the SpecsCore namespace.

The broader [`sneat-co/ai-marketplace`](https://github.com/sneat-co/ai-marketplace) is a multi-project meta-index for other tooling published by the same author (Synchestra orchestrator, datatug, ingitdb). The two marketplaces are complementary; SpecsCore plugins live here.

## Contributing

This marketplace currently lists first-party plugins only. If you've built a third-party SpecsCore-aligned plugin and want it indexed here, [open an issue](https://github.com/specscore/ai-marketplace/issues) — third-party plugins may be accepted once the SpecsCore ecosystem has multiple independent implementors. Until then, Claude Code and Codex support multiple marketplaces per user, so publishing your own is the simplest path.

## License

MIT — see [LICENSE](LICENSE).
