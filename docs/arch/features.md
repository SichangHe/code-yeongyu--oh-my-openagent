# Features

→ [INDEX](./INDEX.md) | [tools](./tools.md) | [hooks](./hooks.md)

Full detail: `src/features/AGENTS.md`

## Module Map

| Module | Complexity | Purpose |
|--------|------------|---------|
| **team-mode** | HIGH | Parallel multi-agent coordination. OFF by default. |
| **background-agent** | HIGH | Task lifecycle, concurrency (5/key), polling, circuit breaker |
| **opencode-skill-loader** | HIGH | 4-scope skill discovery (project > opencode > user > global) |
| **tmux-subagent** | HIGH | Tmux pane management, grid planning, session orchestration |
| **mcp-oauth** | HIGH | OAuth 2.0 + PKCE + DCR for MCP servers |
| **skill-mcp-manager** | HIGH | Tier-3 MCP client lifecycle per session |
| **claude-code-plugin-loader** | MEDIUM | Unified Claude Code plugin discovery |
| **builtin-skills** | LOW–MED | 10 built-in skills (git-master, playwright, team-mode, …) |
| **builtin-commands** | LOW | Command templates (refactor, init-deep, handoff, ulw-loop, …) |
| **claude-tasks** | MEDIUM | Sisyphus task schema + atomic storage + OpenCode todo sync |
| **claude-code-mcp-loader** | MEDIUM | `.mcp.json` parse + env expansion |
| **context-injector** | MEDIUM | AGENTS.md/README.md injection |
| Others | LOW | run-continuation-state, hook-message-injector, boulder-state, task-toast-manager, … |

## Team Mode

`team_mode.enabled: false` by default. Restart OpenCode after enabling.

**12 team_* tools:** `team_create`, `team_delete`, `team_shutdown_request`, `team_approve_shutdown`, `team_reject_shutdown`, `team_send_message`, `team_task_create`, `team_task_list`, `team_task_update`, `team_task_get`, `team_status`, `team_list`.

**Storage:**
```
~/.omo/teams/{name}/
  config.json      — TeamSpec
  state.json       — runtime state (members, sessionIDs, lifecycle)
  mailbox/         — per-recipient .jsonl inbox
  tasklist.jsonl   — shared task list
  worktrees/       — git worktree per member
```

**Eligible members:** sisyphus, atlas, sisyphus-junior. Hephaestus conditional. All read-only agents hard-rejected.

Full detail: `src/features/team-mode/AGENTS.md`

## Background Agent

Task states: `pending → running → completed | error | cancelled | interrupt`.  
Concurrency: 5 tasks per `${providerID}/${modelID}` key (FIFO queue).  
Polling: 3s interval; also detects idle event + 10s stability.

## Built-in Skills

| Skill | Notes |
|-------|-------|
| `git-master` | Atomic commits, rebase, history search (1111 LOC) |
| `playwright` | Browser automation via `@playwright/mcp` |
| `playwright-cli` | Browser automation via CLI |
| `dev-browser` | Persistent page state for dev work |
| `frontend-ui-ux` | Design-first UI guidance |
| `review-work` | 5-agent post-implementation review orchestrator |
| `ai-slop-remover` | Remove AI-generated code smells |
| `team-mode` | Documents 12 team_* tools (gated on `team_mode.enabled`) |

Browser skill selection: config `browser_automation_engine` ∈ `{playwright, playwright-cli, agent-browser}`.

## MCP Architecture (3 tiers)

| Tier | Source | Loader |
|------|--------|--------|
| Tier 1 (built-in) | `src/mcp/` (websearch, context7, grep_app) | always-on |
| Tier 2 (.mcp.json) | `.mcp.json` project file | `claude-code-mcp-loader` |
| Tier 3 (skill-embedded) | MCP config in skill YAML frontmatter | `skill-mcp-manager` |
