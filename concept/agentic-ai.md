---
title: Agentic AI
type: concept
created: 2026-04-13
tags: [ai-agents, autonomy, planning, orchestration]
---

# Agentic AI

**Agentic AI** = AI systems that autonomously plan, execute, and iterate on multi-step tasks toward a goal — without step-by-step human instruction at each step.

## Core Distinction

| Traditional AI | Agentic AI |
|----------------|------------|
| Responds to single prompt | Plans multi-step sequence |
| One-shot completion | Iterates based on feedback |
| Human drives each step | AI drives execution, human steers goal |
| Stateless | Stateful across tool calls |

## Key Characteristics

**Autonomy spectrum:**

```
Reactive → Tool-using → Goal-directed → Fully autonomous
```

Most current "AI agents" sit at tool-using to early goal-directed. True full autonomy (like OpenAI's Codex experiment) requires significant harness investment.

**Classical signs of agentic behavior:**
- Uses tools sequentially to accomplish a goal
- Maintains state across tool calls
- Can recover from errors mid-task
- Iterates based on intermediate results
-knows when to stop and report

## Key Papers / Evidence

| System | Result | Harness Contribution |
|--------|--------|----------------------|
| SWE-agent (Princeton) | 64% improvement from ACI design alone | Tool design matters more than model |
| OpenAI Codex (2026) | 1M LOC, 0 human-written lines in 5 months | Full agentic autonomy with right harness |
| Anthropic multi-agent | $9 fails → $200 succeeds with full harness | Harness multiplies AI capability |

## Agentic Loop

```
1. Perceive → 2. Plan → 3. Act → 4. Evaluate → repeat
```

**Perceive:** Gather context (read files, run commands, query tools)
**Plan:** Decide next action based on goal + current state
**Act:** Execute tool call(s)
**Evaluate:** Check if action brought closer to goal

The loop continues until goal is reached or human intervenes.

## Relationship to Harness Engineering

Harness Engineering is the **prerequisite** for agentic AI to work reliably.

Without harness:
- Agent drifts, loses context
- Errors compound
- No recovery mechanism
- Throughput gains evaporate

With harness:
- Agents work for hours unattended
- Errors caught early
- Corrections cheap
- Compound intelligence possible

## Levels of Agentic Capability

| Level | Description | Example |
|-------|-------------|---------|
| L1 | Single tool use | "Search for X" |
| L2 | Multi tool, linear | "Read file, then edit line Y" |
| L3 | Goal-directed with loops | "Fix bug" — reproduces, fixes, verifies |
| L4 | Multi-agent coordination | Scout + Implement + Review team |
| L5 | End-to-end with self-correction | "Build feature X" → spec → impl → test → PR |

OpenAI Codex reached L5 for code tasks with significant harness investment.

## Anti-Patterns

**Agentic AI fails when:**
- Goal is underspecified (agent optimizes for wrong thing)
- Environment is opaque (can't see what it's building)
- No feedback loop (errors go undetected)
- Human over-steers (kills agent autonomy benefit)
- Context overflow (agent loses track of goal)

## Related

- [[concept/harness-engineering]] — the environment design that makes agents reliable
- [[concept/context-engineering]] — what information to provide to agents
- [[source/harness-engineering-codex-agent-first]] — OpenAI's agentic AI production results
- [[source/swe-agent]] — Princeton's SWE-agent paper on agentic coding
