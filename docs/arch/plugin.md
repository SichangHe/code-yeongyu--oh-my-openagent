# Plugin Layer

→ [INDEX](./INDEX.md) | [config](./config.md) | [hooks](./hooks.md) | [tools](./tools.md)

Full detail: `src/plugin/AGENTS.md`, `src/plugin-handlers/AGENTS.md`

## Entry: `src/index.ts`

Default export: `pluginModule: PluginModule` with `{ id, server }`. OpenCode loads it via the plugin registry.

## 7-Step Initialization

```
serverPlugin(input, options)
  1. installAgentSortShim()        # canonical agent ordering (patches Array.prototype.sort)
  2. initConfigContext()           # detect opencode-vs-openagent config layout
  3. detectExternalSkillPlugin()   # warn if conflicting plugin loaded
  4. injectServerAuthIntoClient()  # wire auth headers into shared SDK client
  5. loadPluginConfig()            # JSONC parse → merge → Zod validate → migrate
  6a. initializeOpenClaw()         # if openclaw config present
  6b. checkTeamModeDependencies()  # if team_mode.enabled
  7. createManagers/Tools/Hooks/PluginInterface
```

## 10 OpenCode Hook Handlers

| Handler | OpenCode Hook | Purpose |
|---------|---------------|---------|
| `config` | `config` | 6-phase pipeline: provider → plugin-components → agents → tools → MCPs → commands |
| `tool` | `tool` | 20–39 registered tools |
| `chat.message` | `chat.message` | First-message setup, keyword detection |
| `chat.params` | `chat.params` | Effort, think mode, runtime fallback override |
| `chat.headers` | `chat.headers` | Copilot `x-initiator` header injection |
| `event` | `event` | Session lifecycle, openclaw dispatch, runtime fallback |
| `tool.execute.before` | `tool.execute.before` | Pre-tool guards |
| `tool.execute.after` | `tool.execute.after` | Post-tool hooks |
| `experimental.chat.messages.transform` | transform | Context injection, validation, keyword detection |
| `experimental.session.compacting` | compacting | Context + todo preservation |

Wired in `src/plugin/plugin-interface.ts` — the **only** layer talking directly to OpenCode's Plugin API.

## Config Loading Pipeline (6 phases, `src/plugin-handlers/`)

```
Phase 1: provider-config-handler       — populate provider models
Phase 2: plugin-component-handler      — load agents, skills, commands, MCPs from plugins
Phase 3: agent-config-handler          — build agent configs (incl. Prometheus special-case)
Phase 4: tool-config-handler           — register tools + set permissions
Phase 5: mcp-config-handler            — wire MCP servers (tier 1 + 2 + 3)
Phase 6: command-config-handler        — register slash commands
```

## Hook Composition

```
createHooks()
  createSessionHooks()      → 24 session hooks
  createToolGuardHooks()    → 14 (+1 team) tool guard hooks
  createTransformHooks()    → 5 (+2 team) transform hooks
  createContinuationHooks() → 7 continuation hooks
  createSkillHooks()        → 2 skill hooks
```

See [hooks.md](./hooks.md) for full hook catalog.

## Tool Registry

`src/plugin/tool-registry.ts`: always-on tools spread directly; conditional tools gate-spread. Full catalog: [tools.md](./tools.md).

## OpenClaw

Bidirectional external integration (Discord/Telegram/HTTP/shell). Starts reply-listener daemon if configured. Source: `src/openclaw/`. Full detail: `src/openclaw/AGENTS.md`.
