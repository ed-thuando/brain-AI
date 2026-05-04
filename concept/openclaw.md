---
title: OpenClaw
type: concept
created: 2026-04-19
tags: [openclaw, autonomous-agents, agent-orchestration, open-source, memory]
---

# OpenClaw

Open-source AI agent platform for long-term agent orchestration. Think of it as a supervisor that runs sub-agents, maintains long-term semantic memory, browses the web, manages files, and connects to tools.

## Key Capabilities

- **Long-term semantic memory** — remembers project goals, architecture decisions, past mistakes across sessions and days (unlike context-window-limited chat sessions)
- **Full machine control** — runs commands, deploys code, accesses file system
- **Sub-agent spawning** — creates and manages child agents
- **Tool integrations** — Discord, Telegram, custom channels
- **Web browsing** — researches, checks logs, acts autonomously

## Architecture (in OpenClaw + BMAD setup)

1. **VPS layer** — OpenClaw runs on a cheap VPS (~12GB RAM) with gateway access
2. **Semantic indexing** — memory layer for project context
3. **Sub-agents** — spawned to handle specific BMAD roles

## Integration with BMAD

The naive approach (OpenClaw → Cloud Code CLI → BMAD → back) causes token duplication and memory overflow. The working approach:

- Extract BMAD role prompts as files
- Load them natively as OpenClaw sub-agents
- No wrapper layer, no token duplication

## Security Notes

> "OpenCLO is far from being secure and many bridges are already being exploited."

Security hardening guide and deployment scripts are available from community contributors.

## Sources

- [[source/openclaw-bmad-shipping-saas-autonomous-agents]]

## Links

- [[concept/agentic-ai]] — related autonomy concepts
- [[concept/bmad-method]] — the structured engineering method used with OpenClaw