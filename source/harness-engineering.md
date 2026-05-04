---
title: Harness Engineering
type: source
created: 2026-04-12
tags: [ai-agents, harness-engineering, context-engineering, prompt-engineering, agentic-ai]
source: "https://goonnguyen.substack.com/p/harness-engineering-la-gi"
author: "[[Duy /zuey/]]"
published: 2026-04-05
---

# Harness Engineering

**Harness Engineering** là kỹ thuật xây dựng toàn bộ "môi trường" xung quanh một AI model — bao gồm tools, quyền truy cập, bộ nhớ, feedback loops, guardrails, cách quản lý context, và cách handoff giữa các sessions. Thuật ngữ được Mitchell Hashimoto (HashiCorp, Terraform) đặt vào đầu tháng 2/2026.

## Core Principle

> *"Anytime you find an agent makes a mistake, you take the time to engineer a solution such that the agent never makes that mistake again."*

Định nghĩa cốt lõi: **mỗi khi agent mắc lỗi, không cầu nguyện nó làm tốt hơn — xây dựng giải pháp để nó KHÔNG BAO GIỜ mắc lỗi đó nữa.**

## Evolution of AI Engineering

| Phase | Focus | Metaphor |
|-------|-------|----------|
| Prompt Engineering (2022-2024) | "Hỏi AI thế nào cho đúng?" | Writing an email |
| Context Engineering (2025) | "Đưa thông tin gì cho AI?" | Attaching the right files |
| Harness Engineering (2026) | "Hệ sinh thái xung quanh AI vận hành ra sao?" | Designing the entire office |

## Key Insight: Model is Not the Bottleneck

> "The model is what thinks. The harness is what it thinks about." — Rohit Verma

**Cùng một model, cùng compute budget — chỉ thay đổi environment design — hiệu suất tăng 64%.**

Nguồn: [SWE-agent paper](https://arxiv.org/abs/2405.15793) từ Princeton NLP, published NeurIPS 2024.

## Agent-Computer Interface (ACI)

SWL-agent paper giới thiệu ACI — thiết kế interface cho AI agent (tương tự HCI cho con người). 4 components chính:

1. **Search giới hạn kết quả** (max 50 items) — ngăn ngập working memory
2. **File viewer có dòng số** (100 dòng/page) — tiết kiệm working memory
3. **Editor tích hợp linter** — reject syntax errors trước khi apply
4. **Context management** — lịch sử cũ >5 turns nén thành summary 1 dòng

## Anthropic Multi-Agent Architecture

### Version 1 (2025): Initializer + Coding Agent
- Initializer: setup môi trường, tạo feature list JSON, `init.sh`
- Coding Agent: làm từng feature, test, commit, update progress

### Version 2 (3/2026): Planner + Generator + Evaluator
- **Planner**: prompt 1-4 câu → full product spec (ambitious về scope, không đi sâu kỹ thuật)
- **Generator**: build theo sprint, từng feature một (React + Vite + FastAPI + SQLite/PostgreSQL)
- **Evaluator**: Playwright MCP test thật sự, chấm điểm 4 tiêu chí

Kết quả: prompt 1 câu → $9 + 20 phút (solo, không chạy được) vs $200 + 6 giờ (full harness, chạy được + AI features).

## Claude Code Leak (31/3/2026)

Anthropic vô tình leak 512,000 dòng TypeScript của harness Claude Code. Key findings:

- **Memory 3 tầng**: `MEMORY.md` (~200 tokens, index) → topic files (load on-demand) → full session transcripts
- **5 chiến lược context**: MicroCompact → AutoCompact → Full Compact → Session Memory → Truncation
- **3 mô hình subagent**: Fork (shared KV cache), Teammate (mailbox), Worktree (git branch)
- **40+ tools permission-gated riêng**: 23 lớp validation cho bash commands
- **Frustration detection bằng regex**: $0 thắng $0.01 LLM call khi accuracy tương đương
- **$2.5 tỷ ARR**: phần lớn từ harness, không phải model

## ClaudeKit — Harness²

ClaudeKit thêm một lớp harness lên Claude Code:

1. Structured workflows (`/cook` 7 bước, `/fix` 6-8 bước)
2. Persistent state (Plan files + Native Tasks + Hydration Pattern)
3. Quality gates (DAG enforcement)
4. Multi-agent coordination (`/scout`, `/team`)
5. Progressive disclosure (200 tokens → 3K instructions → dynamic resources)

## GoClaw — Enterprise Harness

GoClaw là harness cho production agents ở enterprise scale:
- Agent Teams với shared task board + `blocked_by` dependencies
- 5-layer security, 25+ lifecycle hooks
- 7 channels (Telegram, Messenger, Web, API...)
- 20+ LLM providers (không lock-in)

## Harness vs Context Engineering

Harness Engineering bao gồm Context Engineering +:
- Tool design
- Feedback loops
- State management
- Multi-agent coordination
- Security & permissions
- Verification & testing
- Architecture enforcement

Context Engineering trả lời: **"Agent cần thấy gì?"**
Harness Engineering trả lời: **"Toàn bộ hệ thống vận hành ra sao?"**

## Summary

**Model là thứ suy nghĩ. Harness là thứ mà nó suy nghĩ VỀ. Harness mới là thứ quyết định kết quả cuối cùng.**

Harness engineering = systems thinking áp dụng cho LLM agent environments.

## Source

- [[raw/Harness Engineering là gì]] — bài viết gốc Substack by Duy /zuey/
- [SWE-agent paper](https://arxiv.org/abs/2405.15793)
- [Meta-Harness paper (Stanford, arxiv 2603.28052)](https://arxiv.org/abs/2603.28052)