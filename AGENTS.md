# AGENTS.md - Ancient Egypt Wiki Schema

## Wiki Purpose

This is a personal knowledge base for researching Ancient Egypt across all time periods. The wiki accumulates knowledge from sources and maintains persistent, interlinked pages that compound over time.

## Directory Structure

```
wiki/
├── index.md          # Master catalog of all pages
├── log.md            # Chronological activity log
├── overview.md       # Landing page / current synthesis
├── periods/          # Historical periods
│   ├── predynastic.md
│   ├── old-kingdom.md
│   ├── middle-kingdom.md
│   ├── new-kingdom.md
│   └── ...
├── pharaohs/         # Individual rulers (file naming: [name]-[dynasty].md)
│   ├── khufu-iv.md
│   ├── hatshepsut-xviii.md
│   └── ...
├── religion/         # Gods, myths, beliefs, rituals
│   ├── gods/
│   ├── afterlife.md
│   └── creation-myths.md
├── culture/          # Daily life, society, art, writing
│   ├── hieroglyphs.md
│   ├── daily-life.md
│   └── art-styles.md
├── architecture/     # Buildings, construction, engineering
│   ├── pyramids.md
│   ├── temples.md
│   └── construction-techniques.md
├── sites/            # Archaeological locations
│   ├── giza.md
│   ├── valley-of-kings.md
│   └── karnak.md
└── concepts/         # Cross-cutting concepts and comparisons
    ├── mummification.md
    ├── dynasties.md
    └── chronology.md
```

## Page Conventions

### File Naming
- Use kebab-case (lowercase with hyphens)
- Pharaohs: `[name]-[roman-dynasty].md` (e.g., `ramses-ii-xix.md`)
- Periods: `[period-name].md`
- Concepts: `[concept-name].md`

### Frontmatter Template
```yaml
---
title: [Page Title]
category: [periods|pharaohs|religion|culture|architecture|sites|concepts|sources]
date_created: YYYY-MM-DD
date_updated: YYYY-MM-DD
source_count: [number]
tags: [relevant, tags]
---
```

### Cross-Reference Format
Use Obsidian wiki-links: `[[page-name]]`
- Link to pharaohs: `[[khufu-iv]]`
- Link to periods: `[[old-kingdom]]`
- Link to gods: `[[osiris]]`, `[[ra]]`
- Link to sites: `[[giza]]`

## Workflows

### 1. Source Ingestion

When user adds a source to `raw/`:

1. **Read and analyze** the source completely
2. **Discuss key findings** with user - what to emphasize
3. **Create source summary page** in `wiki/sources/[filename].md` with:
   - Full citation
   - Key takeaways
   - Entities mentioned (with links)
   - How it relates to existing knowledge
4. **Update relevant entity pages** - add new info, note contradictions
5. **Update concept pages** - integrate new insights
6. **Update index.md** - add new page entries
7. **Append to log.md** - record the ingest activity
8. **Commit to git** - atomic commit with descriptive message

### 2. Query Response

When user asks a question:

1. **Search wiki** - read index.md first, then relevant pages
2. **Synthesize answer** - cite specific wiki pages
3. **Create answer page** - if valuable, file as `wiki/answers/[question-slug].md`
4. **Cross-reference** - link to related pages
5. **Update index.md** - add answer page if created

### 3. Wiki Maintenance (Lint)

Periodically run health checks:

- **Contradictions** - flag conflicting claims between pages
- **Stale claims** - note when new sources supersede old info
- **Orphan pages** - pages with no inbound links
- **Missing pages** - important concepts mentioned but not created
- **Broken links** - wiki-links to non-existent pages
- **Gaps** - suggest new sources or questions to investigate

## Content Guidelines

### Writing Style
- Factual and encyclopedic tone
- Cite sources using `[^1]` style footnotes
- Include dates (BCE) where known
- Note uncertainty: "possibly", "likely", "according to..."
- Distinguish established fact from scholarly debate

### Key Categories

**Periods to track:**
- Predynastic (c. 6000-3150 BCE)
- Early Dynastic (3150-2686 BCE)
- Old Kingdom (2686-2181 BCE)
- First Intermediate (2181-2055 BCE)
- Middle Kingdom (2055-1650 BCE)
- Second Intermediate (1650-1550 BCE)
- New Kingdom (1550-1077 BCE)
- Third Intermediate (1069-664 BCE)
- Late Period (664-332 BCE)
- Ptolemaic (332-30 BCE)

**Major Themes to develop:**
- Political evolution and dynastic changes
- Religious beliefs and practices
- Monumental architecture
- Social structure and daily life
- Writing systems and literature
- Foreign relations and trade
- Archaeological discoveries

## Special Files

### index.md
Master catalog organized by category. Each entry:
```markdown
### [Category]
- [[page-name]] - One-line summary
  - Sources: [count] | Updated: [date]
```

### log.md
Append-only chronology. Format:
```markdown
## [YYYY-MM-DD] [type] | [Title]
- Description of activity
- Pages created/modified: [list]
```

Types: `ingest`, `query`, `lint`, `create`, `update`

## Git Commit Workflow

This wiki is tracked in git. **ALWAYS commit changes atomically after completing wiki operations.**

### When to Commit

- After **source ingestion** - include source name and key entities
- After **query responses** - if answer pages were created
- After **maintenance/linting** - summarize changes made

### Commit Message Format

```
[type]: Brief description

- Details of changes
- Pages created/modified
```

Types:
- `ingest` - New source processed
- `query` - Answer to user question
- `update` - Page modifications
- `lint` - Maintenance fixes
- `create` - New wiki structure

### Example Commits

```
ingest: Add pyramid construction article by Lehner

- Created wiki/sources/lehner-pyramid-construction.md
- Updated [[pyramids]] with construction timeline
- Updated [[khufu-iv]] with builder details
- Added 3 new cross-references
```

```
query: Compare Old vs New Kingdom burial practices

- Created wiki/answers/burial-practices-comparison.md
- Updated [[afterlife]] with period distinctions
- Updated index.md with new answer page
```

### Safety Rules

- Never commit credentials (`.env`, API keys)
- Never force push to main
- Never amend pushed commits
- Review diff before committing sensitive files

## Tips

- Prefer linking over duplicating information
- Update pages when new sources provide additional context
- Note contradictions between sources explicitly
- Use Obsidian graph view to see connections
- Keep source files immutable - all synthesis goes in wiki/
- Images: store in `raw/assets/`, reference in wiki pages
