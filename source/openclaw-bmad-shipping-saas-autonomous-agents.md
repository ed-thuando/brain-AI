---
title: "OpenClaw + BMAD: How I Ship SaaS with Autonomous AI Coding Agents"
type: source
created: 2026-04-19
tags: [openclaw, bmad, autonomous-agents, saas, ai-engineering, open-source]
---

# OpenClaw + BMAD: How I Ship SaaS with Autonomous AI Coding Agents

## Summary

A walkthrough of combining OpenClaw (long-term agent orchestration) with the BMAD method (structured software engineering) to build and deploy SaaS applications autonomously. Covers architecture, integration approach, failures, and key findings.

## Key Concepts

### OpenClaw
An open-source AI agent platform that:
- Runs sub-agents with shared long-term semantic memory
- Maintains project goals and architecture decisions across sessions
- Has full machine control (run commands, deploy code, browse web)
- Connects to messaging channels (Discord, Telegram) for remote interaction

### BMAD Method
Breakthrough Method of Agile AI-Driven Development — a structured approach mimicking a real engineering team:
- **Roles**: Architect, Product Manager, Scrum Master, Developers, Reviewers
- **Workflow**: Priority first → architecture → sprint planning → coding → review
- Covers architecture, testing, documentation workflows

### Architecture (3 Layers)

1. **Public Internet** (cloud inference layer)
   - LLM inference (subscription tokens, not API keys — ~10x cheaper)
   - GitHub for version control
   - Supabase for backend
   - Vercel for hosting
   - MCP servers and marketing APIs (experimental)

2. **VPS** (where the agent lives)
   - ~$10-20/month, 12GB RAM
   - OpenClaw gateway with file system access
   - Semantic indexing for memory
   - Spawns sub-agents
   - Optional Discord/Telegram integration

3. **Command Center** (user interaction)
   - SSH tunnel to gateway
   - Monitor, review output, steer as needed
   - No heavy compute locally

### Security Setup
- Dedicated accounts for the agent (separate GitHub, Supabase, Vercel)
- Full permissions but scoped to project
- Agent GitHub account commits to private repos; main account invited as admin reviewer
- Gateway should never be publicly exposed without auth

### What Failed (Wrapper Approach)
The naive approach — OpenClaw → Cloud Code CLI → BMAD agents → Cloud Code → back — caused:
- Massive token duplication
- Memory leaks and context overflow
- BMAD master node crashing after ~10 steps

### What Works (Native Sub-Agent Approach)
Extract BMAD role prompts as files that OpenClaw loads natively as sub-agents:
- No wrapper, no extra LLM layer, no token duplication
- Load individual role prompts (architect, scrum master, developer, reviewer) into OpenClaw sub-agents

### Recommended Workflow
1. Human handles initial phase: brainstorming → PRD → architecture → tech choices (~30 min)
2. Hand off to OpenClaw agents: sprint planning → implementation → review
3. Run in 2-3 hour bursts, check output, correct course, continue
4. Once core features (auth, billing, important features) covered, give OpenClaw more freedom

### Key Findings

| Finding | Detail |
|---------|--------|
| **Not fully autonomous** | Works best in bursts; leave it 24/7 without guardrails → hallucinations or loops |
| **Initial framing is everything** | Solid PRD with clear scope, tech choices, acceptance criteria = genuinely impressive output |
| **Use subscription tokens** | Significantly cheaper for sustained usage than API keys |
| **Observability via GitHub** | Agent commits to its own account; review PRs like a junior developer — cleaner than SSH logs |
| **Limit scope** | Same stack (Next.js, Supabase, Vercel) = repetitive patterns = less hallucination |

## Quotes

> "Think of it like onboarding a real developer. The quality of the brief determines the quality of the work."

> "It's not perfect, and it's not magic, but it is a legitimate force multiplier."

## Links

- [Original Video](https://www.youtube.com/watch?v=lXKlFlDFFMc)
- [OpenClaw](https://github.com/openclaw) — open-source agent platform
- [BMAD Method](https://bmad.dev) — actively maintained structured development approach
- [[concept/openclaw]] — the agent platform
- [[concept/bmad-method]] — the structured engineering method
- [[concept/agentic-ai]] — related concept