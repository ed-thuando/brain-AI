---
title: Harness Engineering
type: concept
created: 2026-04-12
tags: [ai-agents, engineering, systems-design]
---

# Harness Engineering

**Harness Engineering** là discipline xây dựng toàn bộ hệ sinh thái xung quanh một AI model — thiết kế environment để agent hoạt động đúng, hiệu quả, và an toàn.

## Core Distinction

- **Model** = thứ suy nghĩ
- **Harness** = thứ mà model suy nghĩ VỀ

> "Getting that distinction right is the entire game." — Rohit Verma

## Key Principle

Mỗi khi agent mắc lỗi → không cầu nguyện → xây dựng giải pháp để nó **không bao giờ** mắc lỗi đó nữa.

## Taxonomy (7 Layers)

| Layer | Focus | Example |
|-------|-------|---------|
| L1 | Human oversight | Approve, review, steer |
| L2 | High-level skills | `/plan`, `/review` |
| L3 | Structured workflows | `/cook` + hydration |
| L4 | Persistent state | Native Tasks, Plan files |
| L5 | Multi-agent | `/team`, `/scout` |
| L6 | Skills architecture | Tool system |
| L7 | Core harness | Context mgmt, Tools, Sessions |

## Contrast with Related Terms

**Prompt Engineering** → "Hỏi AI thế nào cho đúng?"
**Context Engineering** → "Đưa thông tin gì cho AI?"
**Harness Engineering** → "Toàn bộ hệ thống vận hành ra sao?"

Context Engineering là tập con của Harness Engineering (the most generous reading), hoặc ngược lại depending on who you ask.

## Evidence

- **SWE-agent (Princeton NLP)**: 64% performance improvement from ACI design alone
- **Claude Code leak**: $2.5B ARR, majority from harness not model
- **Anthropic multi-agent**: $9 solo (fails) → $200 full harness (succeeds with AI features)

## Applications

- [[source/harness-engineering]] — full breakdown từ Substack
- [[source/harness-engineering-codex-agent-first]] — OpenAI's 5-month production experiment: 1M LOC, 0 human-written lines, 3.5 PRs/engineer/day
- [[concept/memex]] — Bush's 1945 precursor vision
- Claude Code internal architecture (leaked 3/2026)
- ClaudeKit (harness²)
- GoClaw (enterprise harness)

## Related Concepts

- [[concept/context-engineering]] — designing what information AI sees (L7: context management)
- [[concept/agentic-ai]] — AI systems that autonomously plan and execute multi-step tasks
- [[concept/swe-agent]] — (not yet created)