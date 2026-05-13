# Agents

→ [INDEX](./INDEX.md) | [hooks](./hooks.md) | [tools](./tools.md)

Full detail: `src/agents/AGENTS.md`

## 11 Agents

| Agent | Mode | Default Model | Role |
|-------|------|---------------|------|
| **Sisyphus** | primary | claude-opus-4-7 max | Main orchestrator; plans, delegates, drives to completion. Uses extended thinking (32k budget). |
| **Hephaestus** | primary | gpt-5.5 medium | GPT-native autonomous deep worker. GPT-only provider. |
| **Prometheus** | primary | claude-opus-4-7 max | Interview-based strategic planner. Markdown-only writes. |
| **Atlas** | primary | claude-sonnet-4-6 | Todo-list orchestrator; executes Prometheus plans. |
| **Oracle** | subagent | gpt-5.5 high | Read-only architecture consultant. Denied: write, edit, task, call_omo_agent. |
| **Librarian** | subagent | gpt-5.4-mini-fast | External docs/code search. Read-only. |
| **Explore** | subagent | gpt-5.4-mini-fast | Fast codebase grep. Read-only. |
| **Metis** | subagent | claude-sonnet-4-6 | Gap analyzer; reviews Prometheus plans pre-execution. |
| **Momus** | subagent | gpt-5.5 xhigh | Ruthless plan reviewer. Denied: write, edit, task. |
| **Multimodal-Looker** | subagent | gpt-5.5 medium | Vision/PDF analysis. Denied: all tools except read. |
| **Sisyphus-Junior** | subagent | claude-sonnet-4-6 | Category-spawned executor; receives tasks from Atlas. |

## Mode

- **primary** — uses user's UI-selected model.
- **subagent** — has own model fallback chain; ignores UI selection.

## Model Fallback

Each agent has a fallback chain tried in order when the primary is unavailable. E.g., Sisyphus: `claude-opus-4-7 max → kimi-k2.6 → k2p5 → kimi-k2.5 → gpt-5.5 medium → glm-5`.

Full chains: `src/shared/model-requirements.ts` `MODEL_REQUIREMENTS`.

## Team Mode Eligibility

- **Eligible** (can be team members): sisyphus, atlas, sisyphus-junior.
- **Conditional**: hephaestus (needs `teammate: "allow"` permission).
- **Hard-reject**: oracle, librarian, explore, multimodal-looker, metis, momus, prometheus.

## Factory Pattern

```typescript
const createXXXAgent: AgentFactory = (model: string) => ({
  instructions: "...",
  model,
  temperature: 0.1,
})
createXXXAgent.mode = "subagent"
```

10 agents registered via `agentSources` in `src/agents/builtin-agents.ts`. Prometheus is special-cased: built by `src/plugin-handlers/prometheus-agent-config-builder.ts`.

## Model-Specific Variants

Each agent with significant model-specific prompt differences has variant files:

```
src/agents/sisyphus/default.ts, gemini.ts, gpt-5-4.ts, gpt-5-5.ts, kimi-k2-6.ts
src/agents/hephaestus/gpt.ts, gpt-5-3-codex.ts, gpt-5-4.ts, gpt-5-5.ts
src/agents/atlas/default.ts, gemini.ts, gpt.ts, kimi.ts, opus-4-7.ts
src/agents/prometheus/system-prompt.ts, gemini.ts, gpt.ts
src/agents/sisyphus-junior/default.ts, gemini.ts, gpt.ts, gpt-5-3-codex.ts, gpt-5-4.ts, gpt-5-5.ts, kimi-k2-6.ts
```
