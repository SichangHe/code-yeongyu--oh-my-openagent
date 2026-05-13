# Oh My OpenAgent — Architecture Index

**oh-my-openagent** is an OpenCode plugin that extends a single AI coding agent into a multi-model orchestrated team. It wraps OpenCode's plugin API with 11 specialized agents, ~52 lifecycle hooks, 20–39 tools, and optional Team Mode for parallel multi-agent sessions.

## Navigation Map

```
INDEX (here)
├── agents.md         — 11 agents: identity, model, fallback chains
├── hooks.md          — ~52 hooks across 5 tiers
├── tools.md          — 20–39 tools (config-gated)
├── features.md       — 20 feature modules
├── cli.md            — CLI commands: install, run, doctor, mcp-oauth
├── config.md         — Zod v4 config schema, loading pipeline
└── plugin.md         — Plugin entry, 10 OpenCode handlers, init flow
```

## What Does It Do

User types `ultrawork` → **IntentGate** (keyword-detector hook) classifies intent → **Sisyphus** orchestrates → delegates to specialized agents/categories → results accumulated → continues until done.

### Key capabilities over vanilla OpenCode/Claude Code

| Capability | Description |
|------------|-------------|
| Multi-model routing | Categories (`visual-engineering`, `ultrabrain`, `deep`, …) auto-select optimal model |
| Agent specialization | 11 agents with distinct prompts, tool restrictions, model chains |
| Parallel background tasks | `background_output`/`background_cancel`; up to 5 per provider/model key |
| Team Mode | `team_create` spawns real parallel sessions with shared mailbox + tasklist |
| Hashline edit | `LINE#ID` hash-anchored edits; avoids exact-line-match failures |
| LSP tools | `lsp_goto_definition`, `lsp_find_references`, `lsp_rename`, `lsp_diagnostics`, … |
| Skills with MCPs | Each skill brings scoped MCP servers; context window stays clean |
| Boulder/Ralph Loop | `todoContinuationEnforcer` forces completion on incomplete todos |
| 52 hooks | Comment checker, error recovery, context injection, keyword detection, compaction, … |

## High-Level Architecture

```
OpenCode
  └── plugin: oh-my-openagent (src/index.ts)
        ├── 10 OpenCode hook handlers (src/plugin/plugin-interface.ts)
        │     ├── config  — 6-phase agent/tool/MCP/command config pipeline
        │     ├── tool    — 20–39 registered tools
        │     ├── chat.message / chat.params / chat.headers
        │     ├── event   — session lifecycle, openclaw, runtime fallback
        │     ├── tool.execute.before/after
        │     └── experimental.chat.messages.transform / session.compacting
        ├── 5-tier hooks (src/plugin/hooks/)
        │     Session → ToolGuard → Transform → Continuation → Skill
        ├── ToolRegistry (src/plugin/tool-registry.ts)
        └── Managers: TmuxSession, Background, SkillMcp, ConfigHandler
```

## Entry Points

| File | Role |
|------|------|
| `src/index.ts` | Plugin entry, 7-step init |
| `src/AGENTS.md` | Full source-level reference (generated) |
| `bin/oh-my-opencode.js` | CLI binary shim |
| `docs/guide/overview.md` | User-facing overview |
| `docs/guide/orchestration.md` | Agent collaboration deep dive |
| `docs/reference/configuration.md` | Config reference |

## Subdirectory AGENTS.md Index

Every major directory has a generated `AGENTS.md` with full detail. Start here for code navigation:

| Subsystem | AGENTS.md |
|-----------|-----------|
| Root source | `src/AGENTS.md` |
| Agents | `src/agents/AGENTS.md` |
| Hooks | `src/hooks/AGENTS.md` |
| Tools | `src/tools/AGENTS.md` |
| Features | `src/features/AGENTS.md` |
| CLI | `src/cli/AGENTS.md` |
| Config schema | `src/config/AGENTS.md` |
| Plugin layer | `src/plugin/AGENTS.md` |
| Plugin handlers | `src/plugin-handlers/AGENTS.md` |
| Shared utilities | `src/shared/AGENTS.md` |
| Team mode | `src/features/team-mode/AGENTS.md` |
| Background agent | `src/features/background-agent/AGENTS.md` |
| Built-in skills | `src/features/builtin-skills/AGENTS.md` |
| OpenClaw | `src/openclaw/AGENTS.md` |
