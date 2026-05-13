# CLI

→ [INDEX](./INDEX.md) | [config](./config.md) | [plugin](./plugin.md)

Full detail: `src/cli/AGENTS.md`

## Commands

| Command | Purpose |
|---------|---------|
| `install` | Interactive or non-interactive setup: provider selection → config gen → plugin registration |
| `run <message>` | Non-interactive session launcher; agent resolution: flag → env → config → Sisyphus |
| `doctor` | 4-category health checks: System, Config, Tools, Models |
| `mcp-oauth login/logout/status` | OAuth token management (PKCE) for MCP servers |
| `get-local-version` | Installed vs npm latest version |
| `refresh-model-capabilities` | Refresh models.dev cache |

## Doctor Checks

| Category | Validates |
|----------|-----------|
| System | Binary found, version ≥ 1.0.150, plugin registered, version match |
| Config | JSONC validity, Zod schema, model override syntax |
| Tools | AST-Grep, comment-checker, LSP servers, GH CLI, MCP servers |
| Models | Cache exists, model resolution, agent/category overrides, availability |

## Config Manager (`src/cli/config-manager/`)

20 utilities for plugin registration, provider config generation, JSONC operations, npm dist-tag detection, opencode binary detection.

## Install Flow

1. Detect available providers (OpenAI, Anthropic, Google, …)
2. Generate optimal model assignments per provider availability
3. Write `.opencode/oh-my-openagent.jsonc`
4. Register plugin in OpenCode settings

## Entry

`src/cli/index.ts` → `runCli()` in `cli-program.ts` (Commander.js).
