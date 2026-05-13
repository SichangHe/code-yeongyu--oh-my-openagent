# Config

→ [INDEX](./INDEX.md) | [cli](./cli.md) | [plugin](./plugin.md)

Full detail: `src/config/AGENTS.md`

## Config File Location

- User: `~/.config/opencode/oh-my-openagent.jsonc` (legacy: `oh-my-opencode.jsonc`)
- Project: `.opencode/oh-my-openagent.jsonc` (walks up to `$HOME`)
- Schema: `assets/oh-my-opencode.schema.json` (auto-generated from Zod)

## Loading Pipeline

```
1. Parse user config
2. Walk project configs (from CWD up to $HOME)
3. Deep merge: agents/categories/claude_code use recursive merge;
   disabled_*: Set union; others: override
4. Zod safeParse → apply defaults
5. migrateConfigFile() — idempotent via _migrations + timestamped backups
```

## Key Config Fields

```jsonc
{
  "$schema": "...",
  "agents": {
    "sisyphus": { "model": "anthropic/claude-opus-4-7", "variant": "max" },
    "hephaestus": { "model": "openai/gpt-5.5", "variant": "medium" }
  },
  "categories": {
    "visual-engineering": { "model": "google/gemini-3.1-pro", "variant": "high" },
    "ultrabrain": { "model": "openai/gpt-5.5", "variant": "xhigh" }
  },
  "hashline_edit": false,          // enable hashline LINE#ID edit tool
  "team_mode": { "enabled": false }, // see features.md#team-mode
  "experimental": {
    "task_system": false,           // enable task_create/task_get/task_list/task_update
  },
  "disabled_hooks": [],            // hook names from HookNameSchema
  "disabled_tools": [],
  "disabled_agents": []
}
```

## Schema System

32 Zod v4 schema files in `src/config/schema/`. Compiled to `assets/oh-my-opencode.schema.json` via `script/build-schema.ts`.

Notable files:
- `src/config/schema/agent-names.ts` — `BuiltinAgentNameSchema` enum
- `src/config/schema/hooks.ts` — `HookNameSchema` (53 values)
- `src/config/schema/team-mode.ts` — full team mode config schema

## Model Override Syntax

```jsonc
{ "model": "provider/model-id", "variant": "high" }
```

Variants: `max`, `xhigh`, `high`, `medium`, `fast`, `mini`, etc. Provider-specific.
