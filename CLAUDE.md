# Research Wiki — Schema

This vault is a persistent, compounding knowledge base for deep research.
The LLM maintains the wiki; humans curate sources and ask questions.

---

## Directory Structure

```
vault/
├── CLAUDE.md              ← This file. The schema.
├── README.md              ← Entry point: wiki overview + navigation
├── raw/                   ← Immutable sources (read-only)
│   ├── articles/          ← Web-clipped articles (Obsidian Web Clipper)
│   ├── papers/            ← Academic papers, PDFs
│   ├── books/              ← Book chapters, notes
│   └── misc/              ← Mixed sources
├── wiki/                  ← LLM-generated pages (LLM writes; humans read)
│   ├── index.md           ← Master catalog: every page + one-line summary
│   ├── log.md             ← Chronological append-only record
│   ├── _overview.md       ← High-level synthesis of the research domain
│   ├── entities/          ← Entity pages: people, organizations, projects
│   ├── concepts/          ← Concept pages: ideas, methods, frameworks
│   ├── sources/           ← Per-source summary pages (one per raw source)
│   ├── synthesis/         ← Deep dives, comparisons, analyses
│   └── outputs/           ← Generated outputs: slides, charts, tables
└── schema/                ← Optional: conventions, page templates
```

---

## Page Conventions

### Frontmatter (required on every wiki page)

```yaml
---
title: <Page Title>
date: <YYYY-MM-DD>
tags: [tag1, tag2]
sources: [source-id-1, source-id-2]  # references to source summary pages
links: [[entity-name]]               # wikilinks to related pages
---
```

### Page Structure

Every wiki page follows this layout:

```markdown
# <Title>

**Summary:** One sentence capturing the core point.

## Key Points
- ...
- ...

## Details
<Body content>

## Connections
- Related: [[Page Name]]
- Contradicts: [[Page Name]] (note the tension)

## Sources
- [Source Title](source://source-id) — relevant excerpt
```

### Naming Conventions
- **Files**: kebab-case (`attention-mechanism.md`)
- **Pages**: Title Case in content, kebab-case in filenames
- **Source IDs**: slug of source title, e.g. `vaswani-2017-attention` for "Attention Is All You Need"
- **Wikilinks**: `[[page-name]]` — no file extension

---

## Core Operations

### 1. INGEST — Process a new source

Triggered when: user drops a source in `raw/` or clips via Obsidian Web Clipper.

Steps:
1. Read the full source. If it has multiple sections, read them all.
2. Discuss key takeaways with the user (brief conversational exchange).
3. Create `wiki/sources/<source-id>.md` — source summary page.
4. Update `wiki/index.md` — add the new page entry.
5. Update existing pages as needed:
   - Create or update entity/concept pages
   - Add wikilinks to relevant existing pages
   - Flag contradictions if any
6. Append entry to `wiki/log.md`.
7. One ingest touches **10–15 wiki pages** on average.

> **Batch ingest**: If user drops multiple sources at once, process each sequentially
> but skip the discussion step between sources. Same workflow, faster.

### 2. QUERY — Answer a question from the wiki

Triggered when: user asks a question.

Steps:
1. Read `wiki/index.md` to find relevant pages.
2. Read the relevant pages.
3. Synthesize answer with citations (`[Source](source://source-id)`).
4. Deliver answer as requested format.
5. **File valuable outputs back into the wiki** as new pages:
   - Comparisons → `wiki/synthesis/`
   - Deep analyses → `wiki/synthesis/`
   - Charts → `wiki/outputs/`
   - Slides → `wiki/outputs/`
6. Append query entry to `wiki/log.md`.

**Output formats** (ask or infer from context):
- `markdown` — default, a wiki page
- `table` — comparison table in markdown
- `slides` — Marp markdown (add `marp: true` frontmatter)
- `chart` — Python/matplotlib script saved to `wiki/outputs/`
- `canvas` — Obsidian JSON canvas for visual maps

### 3. LINT — Health-check the wiki

Triggered when: user says "lint", "health check", or "cleanup".

Steps:
1. Scan all wiki pages for:
   - Contradictions between pages
   - Stale claims superseded by newer sources
   - Orphan pages (no inbound links)
   - Concepts mentioned but lacking their own page
   - Missing cross-references
   - Data gaps fillable by web search
2. Report findings to user.
3. Ask permission before making fixes.
4. Append lint entry to `wiki/log.md`.

---

## Index Format

`wiki/index.md` — updated on every ingest and significant edit.

```markdown
# Wiki Index

**Total:** N sources | M wiki pages | Last updated: YYYY-MM-DD

## Sources (N)
| Source | Type | Date | Pages |
|--------|------|------|-------|

## Entities (N)
| Entity | Summary | Sources | Links |
|--------|---------|---------|-------|

## Concepts (N)
| Concept | Summary | Sources | Links |
|---------|---------|---------|-------|

## Synthesis (N)
| Page | Summary | Sources |
|------|---------|---------|
```

---

## Log Format

`wiki/log.md` — append-only chronological record.

```
## [YYYY-MM-DD] ingest | <Source Title>
- Source: raw/<path>
- Pages touched: 12
- Notes: <brief user-relevant notes>

## [YYYY-MM-DD] query | <Question summary>
- Pages read: 5
- Output: wiki/synthesis/<page>
- Notes: <if any>

## [YYYY-MM-DD] lint | <brief finding>
- Issues found: N
- Fixes applied: M
```

Parse with: `grep "^## \[" wiki/log.md | tail -10`

---

## Search Strategy (Large Scale)

At large scale (~100+ sources, 500+ pages):
- `wiki/index.md` is the primary navigation (no embedding-based RAG needed)
- Use `grep -r` or Ripgrep for full-text search across the wiki
- For semantic search: use `qmd` (local BM25+vector search) if available
- Obsidian's built-in search is always available to the user

---

## Obsidian Integration Notes

- **Graph view**: User can see the wiki's structure at a glance
- **Web Clipper**: Articles land in `raw/articles/`, filename = page title slug
- **Attachments**: Images downloaded locally to `raw/assets/`
- **Dataview**: Frontmatter enables dynamic queries
- **Marp plugin**: Slides render directly in Obsidian

---

## Human's Job vs. LLM's Job

| Human | LLM |
|-------|-----|
| Curate sources | Read and summarize sources |
| Ask good questions | Maintain cross-references |
| Think about meaning | Update index and log |
| Decide what's important | Flag contradictions |
| Review and explore | File outputs back to wiki |

---

## When in Doubt

1. Prefer **markdown pages** over other formats — they're universal
2. Always **file outputs back** to the wiki — nothing valuable disappears
3. **Over-link** rather than under-link — connections compound
4. **Flag contradictions** rather than silently overwrite
5. Ask the user before making big structural changes
6. Keep `wiki/index.md` and `wiki/log.md` **always current**

---

*Schema version: 1.0 — co-authored with user, 2026-04-11*
