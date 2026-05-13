# Hooks

→ [INDEX](./INDEX.md) | [agents](./agents.md) | [tools](./tools.md)

Full detail: `src/hooks/AGENTS.md`

## Overview

52 hooks (base), 59 with team-mode. Organized in 5 tiers composed in `src/plugin/hooks/`.

```
createHooks()
  ├─→ createSessionHooks()      — 24 hooks: session lifecycle, model fallback, recovery
  ├─→ createToolGuardHooks()    — 14 hooks (+1 team): pre/post tool execution
  ├─→ createTransformHooks()    — 5 hooks (+2 team): message transformation
  ├─→ createContinuationHooks() — 7 hooks: boulder, compaction, notifications
  └─→ createSkillHooks()        — 2 hooks: skill awareness
```

## Tier 1: Session Hooks (24)

Notable hooks:

| Hook | Purpose |
|------|---------|
| `ralphLoop` | Self-referential dev loop (boulder continuation) |
| `anthropicContextWindowLimitRecovery` | Multi-strategy recovery: truncation, compaction, dedup |
| `modelFallback` | Proactive provider-level fallback before API call |
| `runtimeFallback` | Reactive auto-switch after API error |
| `thinkMode` | Model variant switching for extended thinking |
| `interactiveBashSession` | Tmux session lifecycle for `interactive_bash` tool |
| `autoUpdateChecker` | Check npm for plugin updates on session create |

## Tier 2: Tool Guard Hooks (14)

Notable hooks:

| Hook | Purpose |
|------|---------|
| `commentChecker` | Block AI-slop comment patterns (binary: `@code-yeongyu/comment-checker`) |
| `hashlineReadEnhancer` | Tag every Read output with `LINE#ID` content hashes |
| `writeExistingFileGuard` | Require Read before Write/Edit on existing files |
| `directoryAgentsInjector` | Inject dir-local AGENTS.md into context |
| `rulesInjector` | Conditional rules injection (AGENTS.md, .rules) |
| `tasksTodowriteDisabler` | Disable TodoWrite when Sisyphus task system active |

## Tier 3: Transform Hooks (5)

| Hook | Purpose |
|------|---------|
| `keywordDetector` | Detect `ultrawork`/`search`/`analyze`/`team`; inject mode-specific prompt |
| `claudeCodeHooks` | Claude Code settings.json compatibility |
| `contextInjectorMessagesTransform` | Inject AGENTS.md/README.md into context |
| `thinkingBlockValidator` | Validate thinking block structure |
| `toolPairValidator` | Validate tool call/result pairing |

## Tier 4: Continuation Hooks (7)

| Hook | Purpose |
|------|---------|
| `todoContinuationEnforcer` | **Boulder** — force continuation on incomplete todos |
| `atlasHook` | Master orchestrator for boulder/background sessions |
| `compactionContextInjector` | Re-inject context after compaction |
| `compactionTodoPreserver` | Preserve todos through compaction |
| `unstableAgentBabysitter` | Monitor unstable agent behavior |

## Tier 5: Skill Hooks (2)

| Hook | Purpose |
|------|---------|
| `categorySkillReminder` | Hint to load skills before invoking categories |
| `autoSlashCommand` | Auto-execute matching `/command` from user message |

## Team-Mode Conditional Hooks (+7)

`team-mode-status-injector`, `team-mailbox-injector` (Transform tier), `team-tool-gating` (Tool Guard), plus 4 event handlers in `src/hooks/team-session-events/`.

## Adding a Hook

1. `mkdir src/hooks/{name}` + `index.ts` exporting `createXXXHook(deps)`
2. Register in the right tier composer (`create-*-hooks.ts`)
3. Add name to `src/config/schema/hooks.ts` `HookNameSchema`
4. Cover with co-located `*.test.ts`
