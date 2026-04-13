# Research Wiki

A persistent, compounding knowledge base — built and maintained by an LLM agent.

## How It Works

- **You** curate sources, ask questions, guide the analysis
- **The LLM** reads sources, writes summaries, maintains cross-references, files outputs

## Structure

```
raw/          ← Your sources (read-only, immutable)
wiki/         ← LLM-generated pages
schema/       ← Conventions and templates
CLAUDE.md     ← This vault's schema
```

## Workflow

| What | How |
|------|-----|
| Add a source | Drop file in `raw/` → tell me to ingest |
| Ask a question | Ask directly → answer gets filed back |
| Health check | Say "lint" → I'll audit and fix |
| Browse | Open Obsidian → graph view, follow links |

## Key Files

- [[wiki/_overview]] — High-level research synthesis
- [[wiki/index]] — Master catalog of all pages
- [[wiki/log]] — Activity timeline

## Status

- **Sources:** 0
- **Wiki pages:** 3
- **Last activity:** 2026-04-11

---

*Start by adding a source to `raw/` and telling me to ingest it.*
