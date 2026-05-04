---
title: BMAD Method
type: concept
created: 2026-04-19
tags: [bmad, autonomous-agents, software-engineering, structured-development]
---

# BMAD Method

**Breakthrough Method of Agile AI-Driven Development** — a structured approach to AI-assisted software engineering that mimics how a real engineering team operates.

## Overview

BMAD assigns distinct roles to AI agents:
- **Architect** — defines system architecture
- **Product Manager** — defines requirements and priorities
- **Scrum Master** — manages sprints and workflow
- **Developers** — implement features
- **Reviewers** — review and validate code

## Workflow

1. **Priority first** — determine what matters most
2. **Architecture** — design the system structure
3. **Sprint planning** — plan iterations
4. **Coding** — implement with structured prompts
5. **Review** — validate output quality

## Key Features

- Actively maintained, not abandoned
- Covers architecture, testing, documentation workflows
- **BMAD PRD documents** serve as the governance layer — give agents strong directional guidance accessible through long-term memory
- Works best when humans handle initial 2-3 steps (brainstorming → PRD → architecture → tech choices), then hand off to agents

## Integration with OpenClaw

BMAD role prompts can be extracted as files and loaded natively as OpenClaw sub-agents — no wrapper, no extra LLM layer, no token duplication.

> "The quality of the brief determines the quality of the work."

## Sources

- [[source/openclaw-bmad-shipping-saas-autonomous-agents]]

## Links

- [[concept/agentic-ai]] — related autonomy concepts