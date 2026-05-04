# LLM Wiki Schema

This wiki is a persistent, compounding knowledge base maintained by an LLM agent.
The human curates sources, asks questions, and directs exploration. The LLM does all
maintenance work — summarizing, cross-referencing, filing, and bookkeeping.

---

## Architecture

### Layers

1. **Raw Sources** (`/raw`) — Immutable source documents (articles, papers, notes).
   The LLM reads them but never modifies them.

2. **Wiki** (`/`) — LLM-generated markdown pages. The LLM owns this layer entirely.
   Creates pages, updates on ingest, maintains cross-references, keeps consistency.

3. **Schema** (this file) — Conventions, structure, and workflows.

### Directories

```
/                   # Wiki pages (entities, concepts, syntheses, sources)
/raw                # Source documents (immutable)
/raw/assets         # Downloaded images from sources
/templates          # Page templates
```

---

## Page Types

| Type | Purpose | Naming |
|------|---------|--------|
| `Entity` | People, places, things | `entity/name.md` |
| `Concept` | Ideas, theories, frameworks | `concept/name.md` |
| `Source` | Summary of a raw document | `source/title-slug.md` |
| `Synthesis` | Analysis drawing from multiple sources | `synthesis/name.md` |
| `Log` | Append-only activity record | `log.md` |
| `Index` | Content catalog | `index.md` |

---

## Ingest Workflow

When a new source is added to `/raw`:

1. **Read** the source in full
2. **Discuss** key takeaways with the human
3. **Write** a source summary page (`source/title-slug.md`)
4. **Update** `index.md` with the new page
5. **Integrate** — update relevant entity/concept pages; flag contradictions
6. **Log** the ingest in `log.md` with timestamp

A single source may touch 10-15 wiki pages.

---

## Query Workflow

1. Read `index.md` to find relevant pages
2. Drill into relevant pages
3. Synthesize answer with citations
4. If the answer is valuable, write it back to the wiki as a new page

---

## Lint Workflow

Periodically (or on request), health-check the wiki:
- Contradictions between pages
- Stale claims superseded by newer sources
- Orphan pages with no inbound links
- Concepts mentioned but lacking their own page
- Missing cross-references
- Data gaps that could be filled

---

## Page Format

```markdown
---
title: Page Title
type: entity|concept|source|synthesis
created: YYYY-MM-DD
tags: [tag1, tag2]
---

# Page Title

Content here.

## Sources
- [[source-slug]] — citation

## Links
- [[entity/name]] — related entity
- [[concept/name]] — related concept
```

---

## Index Format

```markdown
# Index

## Entities
- [[entity/name]] — one-line summary

## Concepts
- [[concept/name]] — one-line summary

## Sources
- [[source/title-slug]] — one-line summary

## Syntheses
- [[synthesis/name]] — one-line summary
```

---

## Log Format

Append-only, newest first:

```markdown
## [YYYY-MM-DD] ingest | Source Title
- Action taken
- Pages updated

## [YYYY-MM-DD] query | Question summary
- Answered with [[page]]
```

---

## Conventions

- Never modify raw sources
- Cross-reference liberally — links are the value
- Flag contradictions explicitly with `> [!contradiction]`
- Use frontmatter on all pages (title, type, created, tags)
- When in doubt, write it out — pages are cheap
- Log everything; the timeline is valuable context

---

## This Schema

This schema is a living document. Update it as the wiki evolves and new conventions emerge.