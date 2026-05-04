---
title: Applying Harness Engineering to Coding Projects
type: synthesis
created: 2026-04-12
tags: [harness-engineering, coding, workflow, guide]
---

# Applying Harness Engineering to Coding Projects

This is a practical guide for applying harness engineering principles to your own coding projects. Based on learnings from SWE-agent, Anthropic's multi-agent architecture, and Claude Code's leaked harness design.

---

## The Core Mindset Shift

**Before:** Prompt better, use a stronger model, pray.
**After:** Design the entire system around the agent so it cannot fail.

> "Anytime you find an agent makes a mistake, you take the time to engineer a solution such that the agent never makes that mistake again."

---

## The 7-Layer Harness Model

Apply these layers progressively. Start at the top (L1) and work down.

| Layer | What to Build | Start Here? |
|-------|--------------|-------------|
| **L7 — Core Harness** | Context management, tool permissions, session boundaries | Yes |
| **L6 — Tool System** | Structured tools with explicit permissions and validation | Yes |
| **L5 — Multi-Agent** | Parallel research, team coordination | Later |
| **L4 — Persistent State** | Plan files, task tracking across sessions | Soon |
| **L3 — Structured Workflows** | Step-by-step processes the agent follows | Soon |
| **L2 — Skills/Hooks** | High-level commands (`/plan`, `/review`, `/cook`) | Later |
| **L1 — Human Oversight** | Approval gates, review checkpoints | Always |

---

## Step-by-Step Implementation

### Step 1: Set Up Your Memory System (L7)

Claude Code's 3-tier memory works. Implement it for your project:

**Tier 1 — Memory Index** (`MEMORY.md`, ~200 tokens)
```
- [Project name](file.md) — one-line hook
- [Recent feature](file.md) — context
```
Always loaded. The agent uses this to find relevant knowledge.

**Tier 2 — Topic Files**
Load on-demand when the agent needs deep context on a specific area.

**Tier 3 — Session Transcripts**
Searchable full history of all conversations. Prune old ones.

Create a `MEMORY.md` in your project root:
```markdown
# Memory

## Project
<!-- project overview, tech stack, architecture -->

## Recent
<!-- links to recent work -->

## Conventions
<!-- coding standards, patterns, rules -->
```

### Step 2: Design Your Agent-Computer Interface (ACI)

SWE-agent's 4 ACI components apply to any coding agent:

**a) Limit search results**
- Max 50 results from any search operation
- If exceeded: prompt refine query before continuing
- Prevents context overflow

**b) File viewer with line numbers**
- Show ~100 lines at a time (the "Goldilocks" number)
- Prepend line numbers to every line
- Agent can reference lines directly without counting
- Navigate by line number rather than scrolling

**c) Editor with integrated linting**
- After every edit, run linter automatically
- Reject syntax errors before applying the change
- Return clear error messages

**d) Context history management**
- Older than 5 turns: compress to 1-line summary
- Agent knows what it did without being buried in history

### Step 3: Implement Permission Gates (L6)

Model decides what it wants to do. Tool system decides what's allowed.

```typescript
// Example: Bash command permission layers
const bashPermission = {
  allowed: ['git', 'npm', 'node', 'mkdir', 'rm'],
  validationLayers: 23,  // like Claude Code
  requireApproval: ['rm -rf', 'curl | sh', 'sudo'],
}
```

**Key principle:** Permission = separate from model intent.

For each tool in your harness:
- What can it access?
- What validation does it run?
- What requires human approval?
- What's explicitly forbidden?

### Step 4: Build Quality Gates (L3 → L4)

Don't let the agent skip steps or declare victory early.

**Enforce a DAG of tasks:**
```json
{
  "features": [
    { "id": "auth", "passes": false, "blocked_by": [] },
    { "id": "dashboard", "passes": false, "blocked_by": ["auth"] },
    { "id": "api", "passes": false, "blocked_by": ["auth"] }
  ]
}
```

- Agent must complete a task and pass its tests before marking `passes: true`
- `blocked_by` prevents parallel tasks from starting before dependencies complete
- JSON format empirically resists accidental overwriting by the model

**Use a progress file** (`claude-progress.txt` or similar):
- Track what's done, what's in progress, what's blocked
- Agent reads this at the start of every session
- Never assumes "done" without checking

### Step 5: Create Structured Workflows (L3)

Define explicit processes for common tasks.

**Example: Fix bug workflow**
1. Reproduce the bug (agent writes test that fails)
2. Identify root cause (read relevant code)
3. Implement fix (make change)
4. Verify (run test, must pass)
5. Check for regressions (run related tests)
6. Commit (with clear message)

**Example: Add feature workflow**
1. Clarify requirements (ask human questions)
2. Write spec (markdown, with acceptance criteria)
3. Implement (follow DAG, one feature at a time)
4. Test (unit + integration)
5. Update progress file
6. Commit

Each step is a checkpoint. The agent cannot skip.

### Step 6: Set Up Multi-Agent Coordination (L5)

For large projects, use multiple agents for parallel work.

**Scout pattern** — research in parallel:
- Agent A: explore existing codebase structure
- Agent B: research external libraries/APIs
- Agent C: check for similar implementations
- All report back to parent agent

**Teammate pattern** — structured collaboration:
- Each sub-agent has a mailbox
- Communicate via structured messages
- Parent agent coordinates

**Worktree pattern** — isolation:
- Each agent works on a git branch
- Merge when done
- Prevents interference

### Step 7: Add Frustration Detection (L7)

Detect when things go wrong early.

```typescript
const frustrationPatterns = [
  'wtf', 'so frustrating', 'this is broken',
  'it\'s not working', 'why isn\'t this',
  'i\'ve tried everything'
];

// If match found in user message:
// - Slow down, be more methodical
// - Explain what you're doing step by step
// - Offer to restart from known good state
```

This costs $0 in LLM calls. Regex accuracy ≈ LLM accuracy for this task.

---

## Quick Start Checklist

Start here — these give the biggest ROI immediately:

- [ ] **Create `MEMORY.md`** in your project root (~200 tokens)
- [ ] **Configure your editor tool** to show line numbers
- [ ] **Set a max search results limit** (50 works for SWE-agent)
- [ ] **Add lint after every edit** — reject on error
- [ ] **Compress old context** — history > 5 turns → 1 line summary
- [ ] **Create a progress file** — track what's done vs blocked
- [ ] **Set permission gates** on destructive commands
- [ ] **Define 3 workflows** for your most common tasks (fix bug, add feature, refactor)

---

## New Patterns from Codex Production Experience

### 1. AGENTS.md = Table of Contents, Not Encyclopedia

A giant `AGENTS.md` fails because context crowds out the task, everything "important" means nothing is, it rots instantly, and it's hard to verify.

**Pattern from OpenAI:**
- `AGENTS.md` is ~100 lines, serves as **map** (not encyclopedia)
- Structured `docs/` directory is the real system of record
- Enforced mechanically: linters + CI validate freshness, cross-links, structure
- A recurring "doc-gardening" agent scans stale docs and opens fix-up PRs

```
docs/
├── design-docs/
├── exec-plans/
│   ├── active/
│   ├── completed/
│   └── tech-debt-tracker.md
├── generated/
├── product-specs/
├── references/
├── DESIGN.md, FRONTEND.md, PLANS.md, ...
```

### 2. Ralph Wiggum Loop — Agent Review Iteration

Agent reviews its own changes, requests additional agent reviews (local + cloud), responds to feedback, iterates until all reviewers satisfied — then often squash-merges its own PR.

**Process:**
1. Codex reviews its own changes locally
2. Requests specific agent reviews (local + cloud)
3. Responds to any human or agent feedback
4. Iterates until all agent reviewers satisfied
5. Codex uses standard dev tools (`gh`, scripts, embedded skills) — no human copy-paste

### 3. Application Legibility — Codex Drives the App Directly

**Chrome DevTools Protocol integration:**
- App bootable per git worktree → Codex runs one instance per change
- Codex snapshots DOM before/after, observes runtime events, applies fixes, restarts, validates in loop

**Ephemeral observability stack:**
- Logs, metrics, traces exposed to Codex via local stack (Vector → Victoria Logs/Metrics/Traces)
- Each worktree has isolated app + logs + metrics → torn down after task
- Codex queries with LogQL, PromQL, TraceQL
- Prompts become tractable: "ensure startup completes < 800ms"

### 4. Enforced Invariants via Linters — Not Documentation

Architecture enforced mechanically, not by convention:

```
Layered domain architecture:
Types → Config → Repo → Service → Runtime → UI
Providers (single interface for cross-cutting: auth, connectors, telemetry)
```

**Enforcement:**
- Custom linters (generated by Codex itself)
- Structural tests
- "Taste invariants": structured logging, naming conventions, file size limits
- Error messages designed to inject remediation instructions into agent context

**Why:** Constraints are what allow speed without decay. This architecture is usually postponed until hundreds of engineers. With coding agents, it's an early prerequisite.

### 5. Merge Philosophy Shift — Corrections Are Cheap

In a system where agent throughput >> human attention:

| Traditional | Agent-First |
|-------------|-------------|
| Blocking merge gates | Minimal blocking gates |
| Long-lived PRs | Short-lived PRs |
| Block on test flakes | Follow-up runs |
| Waiting is cheap | Waiting is expensive |

**This requires trust** — in low-throughput environments, this would be irresponsible. In high-throughput agent environments, it's the right tradeoff.

### 6. Entropy / Garbage Collection Pattern

**Problem:** Codex replicates patterns that exist in the repo — even suboptimal ones. Over time = drift.

**Solution:** "Golden principles" + recurring cleanup agents.

Example golden principles:
1. Prefer shared utility packages over hand-rolled helpers (invariants centralized)
2. Don't probe data "YOLO-style" — validate boundaries or use typed SDKs

**Cadence:** Background Codex tasks scan for deviations, update quality grades, open targeted refactoring PRs daily. Most reviewed in <1 minute, automerged.

**Mental model:** Technical debt = high-interest loan. Pay continuously in small increments. Don't let it compound.

### 7. End-to-End Autonomy Threshold

Given a single prompt, Codex can now:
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

## Anti-Patterns to Avoid

1. **"Declare victory early"** — agent sees some code and says "done" without verifying
   - Fix: mandatory test passes before `passes: true`

2. **Context overflow** — too much information fills the window
   - Fix: strict pagination, compress old history, limit search results

3. **Silent failures** — errors get swallowed
   - Fix: linter-integrated editor, explicit error messages, quality gates

4. **Single-agent bottleneck** — one agent tries to do everything
   - Fix: multi-agent architecture for research vs implementation

5. **No state persistence** — agent forgets everything between sessions
   - Fix: MEMORY.md + progress file + session transcripts

---

## Tools That Support This

- **Claude Code** — built-in memory, hooks, tools, sessions
- **ClaudeKit** — adds workflow scaffolding (`/cook`, `/fix`, `/plan`)
- **GoClaw** — enterprise multi-agent with security layers
- **SWE-agent** — open source reference implementation of ACI
- **qmd** — local search for your codebase (LLM can query it)

---

## The Meta Pattern

The name of the game:
1. Define what "done" looks like (DAG, tests, progress file)
2. Never let the agent skip verification
3. When a mistake happens: fix the harness, not the model
4. Build memory and context management like it's 2026

The model will make mistakes. Your harness determines whether those mistakes become $9 failures or $200 successes.

---

## Related

- [[concept/harness-engineering]] — theory and principles
- [[source/harness-engineering]] — source article by Duy /zuey/
- [[source/harness-engineering-codex-agent-first]] — OpenAI's 5-month production experiment: 1M LOC, 0 human-written lines, 3.5 PRs/engineer/day
- [[source/swe-agent]] — (not yet created) — Princeton NLP paper