---
title: Context Engineering
type: concept
created: 2026-04-13
tags: [ai-agents, context, prompting, information-design]
---

# Context Engineering

**Context Engineering** = discipline of designing what information an AI model sees, in what order, with what structure — to maximize the quality and reliability of its output.

## Core Distinction

| Term | Focus | Question |
|------|-------|----------|
| Prompt Engineering | *How* to ask | "What words do I use?" |
| Context Engineering | *What* to show | "What does the model see?" |
| Harness Engineering | *System* design | "How does the whole system work?" |

Context Engineering is the most granular layer — it's what you put in the prompt, the retrieved context, the tool outputs. Harness Engineering is the broader system that context engineering happens within.

## The Problem: Context is Finite and Noisy

LLMs have finite context windows. Not all context is equal. The challenge is:

1. **What to include** — relevant signal vs noise
2. **How to structure it** — order, grouping, formatting
3. **When to refresh it** — stale context = bad output
4. **How much to include** — overflow degrades quality

## Key Techniques

### 1. Progressive Disclosure

Don't dump everything upfront. Start with small, stable entry point. Reveal more as agent needs it.

**Example (from OpenAI Codex):**
- `AGENTS.md` = ~100 line map → full docs = deep system of record
- Agent reads map first → digs into relevant sections on demand

### 2. Structured Retrieval

Unstructured context is hard for models to use. Structure it:

```markdown
BAD:  "the auth system is complex and has many parts"
GOOD: "Auth flow: 1. Login → 2. Token refresh → 3. Logout. Key files: auth/token.go, auth/middleware.go"
```

### 3. Bounded Search Limits

Set explicit limits to prevent context overflow:

| Context Type | SWE-agent Limit | Rationale |
|--------------|-----------------|-----------|
| Search results | Max 50 | Prevents context flood |
| File lines shown | ~100 per view | Goldilocks principle |
| History turns compressed | > 5 → 1 line | Preserves trajectory, not noise |

### 4. Type-Systemmed Context

Use types/schemas instead of prose where possible:

```typescript
// Prose — ambiguous
"The user object has id, email, and profile fields sometimes"

// Typed — precise
type User = { id: string; email: string; profile: Profile | null }
```

SWE-agent found that enforcing parsing at boundaries (not validating after) dramatically improves reliability.

### 5. Temporal Context Management

Context ages. Build in freshness signals:

```
[File: auth.go — modified 2h ago]
[File: auth.go — modified 3 days ago — STALE]
```

Codex tracks which files changed recently and uses that to prioritize context.

## Context vs Memory

| Concept | What it is | Lifespan |
|---------|------------|----------|
| Context | What's in the current window | Session |
| Memory | What's stored between sessions | Persistent |

**Good context engineering** reduces the need for complex memory systems — if the right information is always retrievable and well-structured, the agent doesn't need to remember as much.

## Relationship to Other Concepts

- [[concept/harness-engineering]] — Context Engineering is a subset (L7: context management layer)
- [[concept/agentic-ai]] — Agents need good context to plan and act reliably
- [[synthesis/apply-harness-engineering]] — ACI design is context engineering applied to agent tools

## Evidence

| Finding | Source |
|---------|--------|
| 64% performance improvement from ACI design (including context) | SWE-agent |
| AGENTS.md as TOC outperforms giant instruction files | OpenAI Codex |
| Bounded search + structured retrieval dramatically reduces errors | SWE-agent |
| Typed context > prose context for reliability | General ML wisdom |

## Anti-Patterns

**Context engineering fails when:**
- Everything is "important" → model can't prioritize
- Giant instruction files → context drowns the actual task
- No structure → model has to infer what's relevant
- Static context → stale information guides wrong behavior
- No retrieval discipline → context window fills with noise

## Practical Application

When designing context for an agent:

1. **What does it need to know to start?** → minimal entry point
2. **What will it need to know later?** → structured retrieval paths
3. **What should it never need to know?** → don't include
4. **How will it find things?** → explicit navigation (not search everything)
5. **How will it know context is stale?** → temporal markers
