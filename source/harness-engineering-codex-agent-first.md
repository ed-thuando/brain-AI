---
title: "Harness Engineering: Leveraging Codex in an Agent-First World"
type: source
created: 2026-04-13
tags: [harness-engineering, ai-agents, openai, codex, agentic-ai]
source: https://openai.com/index/harness-engineering/
author:
  - Ryan Lopopolo
published: 2026-03-11
description: "OpenAI's 5-month experiment building a production product with 0 manually-written lines of code. ~1M lines, 1500 PRs, 3.5 PRs/engineer/day."
---

# Harness Engineering: Leveraging Codex in an Agent-First World

## tl;dr

OpenAI built a real production product (internal daily users + external alpha testers) with **~1 million lines of code** and **0 lines of human-written code** in 5 months. ~1,500 PRs merged by 3 engineers → 3.5 PRs/engineer/day. Throughput *increased* as team grew to 7 engineers.

**Core insight:** Humans steer. Agents execute. Human job = design environments, specify intent, build feedback loops.

---

## Key Numbers

| Metric | Value |
|--------|-------|
| Lines of code | ~1M |
| PRs merged | ~1,500 |
| Engineering team | 3 → 7 |
| PRs/engineer/day | 3.5 |
| Single Codex run duration | Up to 6 hours |
| Time vs manual coding | ~1/10th |

---

## The Core Shift

**Before:** Engineer writes code.
**After:** Engineer designs the system so Codex can write code reliably.

Every time Codex fails, the fix is never "try harder." The human asks: *"what capability is missing, and how do we make it both legible and enforceable for the agent?"*

---

## Practical Patterns

### 1. AGENTS.md = Table of Contents, Not Encyclopedia

A giant `AGENTS.md` fails predictably:
- Context crowds out task
- Everything "important" = nothing is
- Rot instant → stale rules pile up
- Hard to verify → drift inevitable

**Instead:** `AGENTS.md` is ~100 lines, serves as map with pointers to deeper sources.

```
docs/
├── design-docs/
│   ├── index.md
│   ├── core-beliefs.md
│   └── ...
├── exec-plans/
│   ├── active/
│   ├── completed/
│   └── tech-debt-tracker.md
├── generated/
│   └── db-schema.md
├── product-specs/
│   ├── index.md
│   ├── new-user-onboarding.md
│   └── ...
├── references/
│   ├── design-system-reference-llms.txt
│   ├── nixpacks-llms.txt
│   └── ...
├── DESIGN.md
├── FRONTEND.md
├── PLANS.md
├── PRODUCT_SENSE.md
├── QUALITY_SCORE.md
├── RELIABILITY.md
└── SECURITY.md
```

**Enforced mechanically:** Linters + CI validate knowledge base is up to date, cross-linked, structured correctly. A recurring "doc-gardening" agent scans for stale docs and opens fix-up PRs.

### 2. Ralph Wiggum Loop (Agent Review Iteration)

For every PR:
1. Codex reviews its own changes locally
2. Requests additional agent reviews (local + cloud)
3. Responds to feedback
4. Iterates until all agent reviewers satisfied
5. Codex uses standard dev tools (`gh`, scripts, embedded skills) to gather context — no human copy-paste

### 3. Application Legibility — Codex Drives the App

**Chrome DevTools Protocol integration:**
- App bootable per git worktree → Codex launches one instance per change
- Codex snapshots DOM before/after triggering UI paths
- Observes runtime events, applies fixes, restarts, validates in a loop

**Ephemeral observability stack:**
- Logs, metrics, traces exposed to Codex via local stack
- Each worktree has isolated app + logs + metrics
- Torn down after task complete
- Codex queries with LogQL, PromQL, TraceQL
- Prompts become tractable: "ensure startup completes < 800ms", "no span in these 4 critical journeys exceeds 2s"

### 4. Layered Domain Architecture — Enforced, Not Documented

Each business domain divided into fixed layers with **mechanically enforced** dependency directions:

```
Types → Config → Repo → Service → Runtime → UI
```

Cross-cutting concerns (auth, connectors, telemetry, feature flags) enter through a single explicit interface: **Providers**.

**Enforcement:**
- Custom linters (Codex-generated)
- Structural tests
- "Taste invariants": structured logging, naming conventions, file size limits

**Why this matters:** This architecture is usually postponed until hundreds of engineers. With coding agents, it's an early prerequisite — constraints enable speed without decay.

### 5. Merge Philosophy — Corrections Are Cheap

- Minimal blocking merge gates
- Short-lived PRs
- Test flakes → follow-up runs rather than blocking
- In a system where agent throughput >> human attention, **waiting is expensive**

This is irresponsible in low-throughput environments. In high-throughput agent environments, it's the right tradeoff.

### 6. Entropy / Garbage Collection

**Problem:** Codex replicates patterns — including suboptimal ones. Over time = drift.

**Solution:** "Golden principles" + recurring cleanup agents.

Example principles:
1. Prefer shared utility packages over hand-rolled helpers (invariants centralized)
2. Don't probe data "YOLO-style" — validate boundaries or use typed SDKs

On regular cadence: background Codex tasks scan for deviations, update quality grades, open targeted refactoring PRs. Most automerged after <1 minute review.

**Technical debt = high-interest loan:** Pay continuously in small increments. Don't let it compound.

### 7. End-to-End Autonomy Threshold

Codex can now, given a single prompt:
1. Validate current codebase state
2. Reproduce reported bug
3. Record video of failure
4. Implement fix
5. Validate fix by driving the app
6. Record video of resolution
7. Open PR
8. Respond to agent + human feedback
9. Detect and remediate build failures
10. Escalate only when judgment required
11. Merge change

---

## Key Insights

### What Codex Can't See, Doesn't Exist

From the agent's perspective, anything not accessible in-context while running **doesn't exist**. Google Docs, Slack threads, tacit human knowledge — all invisible.

**Implication:** Code optimized for Codex's ability to reason about it (agent legibility), not human aesthetic preferences.

### Knowledge Must Be Repository-Local

Knowledge that lives externally (Google Docs, chat) must be encoded into the codebase as markdown to be discoverable by agents. The Slack discussion that aligned the team on an architectural pattern? If not in-repo, it's invisible to Codex.

### Where Constraints Matter

**Central:** boundaries, correctness, reproducibility → enforced centrally.
**Local:** within boundaries, allow agents (or teams) freedom in expression.

This mirrors large engineering platform organizations.

---

## Philosophy: Why This Matters

**The discipline shows up in scaffolding, not code.** The tooling, abstractions, and feedback loops that keep the codebase coherent are increasingly important as agents take on larger portions of the software lifecycle.

The most difficult challenges center on designing:
- Environments
- Feedback loops
- Control systems

These help agents accomplish the goal: **build and maintain complex, reliable software at scale**.

---

## Sources

- [[source/harness-engineering]] — Mitchell Hashimoto's original term
- [[concept/harness-engineering]] — theory + 7-layer taxonomy

## Links

- [[synthesis/apply-harness-engineering]] — practical guide incorporating these patterns
