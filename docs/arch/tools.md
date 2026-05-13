# Tools

→ [INDEX](./INDEX.md) | [agents](./agents.md) | [features](./features.md)

Full detail: `src/tools/AGENTS.md`

## Overview

20 tools always on; up to 39 with all config flags enabled.

## Always-On Tools (20)

| Group | Tools |
|-------|-------|
| LSP (6) | `lsp_goto_definition`, `lsp_find_references`, `lsp_symbols`, `lsp_diagnostics`, `lsp_prepare_rename`, `lsp_rename` |
| Search (4) | `grep`, `glob`, `ast_grep_search`, `ast_grep_replace` |
| Sessions (4) | `session_list`, `session_read`, `session_search`, `session_info` |
| Background (2) | `background_output`, `background_cancel` |
| Delegation (2) | `task` (delegate with categories), `call_omo_agent` (explore, librarian) |
| Skills (2) | `skill` (load skill/command), `skill_mcp` (call skill-embedded MCP) |

## Conditional Tools

| Tool(s) | Gate |
|---------|------|
| `look_at` | multimodal-looker not disabled |
| `interactive_bash` | `isInteractiveBashEnabled` (tmux config) |
| `task_create`, `task_get`, `task_list`, `task_update` | `experimental.task_system` |
| `edit` (hashline-edit) | `hashline_edit: true` |
| 12 `team_*` tools | `team_mode.enabled: true` |

## Delegation Categories

`task` routes to specialized models by category:

| Category | Default Model | Domain |
|----------|---------------|--------|
| `visual-engineering` | gemini-3.1-pro high | Frontend, UI/UX |
| `ultrabrain` | gpt-5.5 xhigh | Hard logic / heavy reasoning |
| `deep` | gpt-5.5 medium | Autonomous multi-step |
| `artistry` | gemini-3.1-pro high | Creative work |
| `quick` | gpt-5.4-mini | Trivial changes |
| `unspecified-low` | claude-sonnet-4-6 | Moderate fallback |
| `unspecified-high` | claude-opus-4-7 max | High-effort fallback |
| `writing` | k2p5 → gemini-3-flash | Docs, prose |

User categories extend/override these in config `categories: { ... }`.

## Key Tools

**`task` (delegate-task):** Full delegation with category routing, skill injection, subagent resolution. Source: `src/tools/delegate-task/`.

**`edit` (hashline-edit):** Hash-anchored line edits. Every Read output is tagged with `LINE#ID` (by `hashlineReadEnhancer` hook); edits validated against those hashes. Avoids exact-line-match failures. Boosted Grok Code Fast 1 success rate from 6.7% → 68.3%.

**`interactive_bash`:** Tmux session control. Creates/attaches/kills persistent shell sessions. Gated on tmux availability.

**`skill`:** Load a skill by name (injects it as MCP resource) or run a `/command`. Source: `src/tools/skill/`.

**`skill_mcp`:** Call a tool/resource/prompt from a skill-embedded MCP server. Source: `src/tools/skill-mcp/`.

## Team Tools (when `team_mode.enabled`)

See [features.md](./features.md#team-mode) for the 12 `team_*` tools.
