# Log

## [2026-04-19] ingest | OpenClaw + BMAD: How I Ship SaaS with Autonomous AI Coding Agents
- Created `source/openclaw-bmad-shipping-saas-autonomous-agents.md` — YouTube walkthrough combining OpenClaw (agent orchestration) with BMAD method (structured engineering)
- Key integration: native sub-agent approach (extract BMAD role prompts as files) vs failed wrapper approach (token duplication, context overflow)
- 3-layer architecture: public internet (LLM/GitHub/Supabase/Vercel), VPS (OpenClaw), command center (user steering)
- Key findings: use subscription tokens (~10x cheaper), observability via GitHub PRs, run in 2-3hr bursts not 24/7, limit scope to reduce hallucination
- Updated `index.md`

## [2026-04-13] create | concept/agentic-ai.md + concept/context-engineering.md
- Created `concept/agentic-ai.md` — AI autonomy spectrum (L1-L5), agentic loop (perceive → plan → act → evaluate), key evidence from SWE-agent + Codex
- Created `concept/context-engineering.md` — 5 key techniques: progressive disclosure, structured retrieval, bounded search limits, typed context, temporal markers
- Both linked from `concept/harness-engineering.md` (L7 context management)
- Updated `index.md`

## [2026-04-13] ingest | Harness Engineering: Leveraging Codex in an Agent-First World
- Created `source/harness-engineering-codex-agent-first.md` — OpenAI's production data: 1M LOC, 0 human-written, 1500 PRs, 3.5 PRs/engineer/day in 5 months
- Key patterns added to wiki:
  - **AGENTS.md as TOC** (not encyclopedia), structured docs/ as system of record
  - **Ralph Wiggum Loop** — agent reviews, iterates until satisfied, often self-merge
  - **Application legibility** — Chrome DevTools MCP + ephemeral observability stack (LogQL/PromQL/TraceQL)
  - **Enforced invariants via linters** — mechanical enforcement > documentation
  - **Merge philosophy shift** — corrections cheap, waiting expensive
  - **Entropy/garbage collection** — daily golden-principle cleanup agents
  - **End-to-end autonomy threshold** — single prompt → reproduce bug → fix → validate → PR → merge
- Updated `synthesis/apply-harness-engineering.md` with 7 new patterns from Codex production experience
- Updated `concept/harness-engineering.md` — added OpenAI as reference
- Updated `index.md`

## [2026-04-12] query | How to apply harness engineering to coding projects
- Created `synthesis/apply-harness-engineering.md` — full practical guide in English
- 7-layer model, ACI setup (4 components), permission gates, quality gates, workflows
- Quick start checklist + anti-patterns to avoid
- Linked to [[concept/harness-engineering]] and [[source/harness-engineering]]
- Created `source/harness-engineering.md` summary page
- Key takeaway: harness engineering = systems thinking for AI agent environments; model is commodity, harness is product
- Key concept: 64% performance improvement from ACI (Agent-Computer Interface) design alone (SWE-agent paper)
- Integration: created `concept/harness-engineering.md` — connects to [[source/memex]] (shared "environment design" theme)
- Updated `index.md`
- Created `source/memex.md` summary page
- Key takeaway: Bush foresaw personal, associative knowledge stores but couldn't solve the maintenance problem
- Integration: noted connection to "wiki-precursor" concept (concept page not yet created)
- Updated `index.md`

## [2026-04-12] init | LLM Wiki initialized
- Created `CLAUDE.md` schema
- Created `index.md` catalog
- Created `log.md` activity record
- Defined folder structure: `/`, `/raw`, `/raw/assets`, `/templates`