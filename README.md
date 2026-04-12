# Ancient Egypt Wiki

A personal knowledge base for researching Ancient Egyptian civilization, built using the [LLM Wiki](https://github.com/charlesrwest/llm-wiki) pattern.

## Structure

```
.
├── AGENTS.md          # Wiki schema and conventions
├── README.md          # This file
├── raw/               # Source documents (immutable)
│   ├── articles/      # Web articles, blog posts
│   ├── papers/        # Academic papers
│   ├── books/         # Book excerpts and chapters
│   └── assets/        # Images, diagrams
└── wiki/              # LLM-generated knowledge base
    ├── index.md       # Master catalog
    ├── log.md         # Activity chronology
    ├── overview.md    # Landing page
    ├── periods/       # Historical periods
    ├── pharaohs/      # Individual rulers
    ├── religion/      # Gods, myths, beliefs
    ├── culture/       # Daily life, society
    ├── architecture/  # Pyramids, temples, tombs
    ├── sites/         # Archaeological locations
    └── concepts/      # Cross-cutting themes
```

## How It Works

This wiki uses an LLM (that's me!) as the primary maintainer:

1. **You** curate sources and ask questions
2. **LLM** reads sources, extracts knowledge, maintains cross-references
3. **Wiki** grows as a compounding, interlinked knowledge base

### Adding Sources

Drop files into `raw/` and tell the LLM to ingest them:

```
User: "Ingest the article about pyramid construction"
LLM:  Reads → Discusses → Creates summary page → 
      Updates entity pages → Cross-references → 
      Commits to git
```

### Asking Questions

Query the accumulated knowledge:

```
User: "Compare Old and New Kingdom burial practices"
LLM:  Searches wiki → Synthesizes answer → 
      May create answer page → Commits
```

### Browsing

Open the `wiki/` folder in [Obsidian](https://obsidian.md) for:
- Graph view of connections
- Wiki-link navigation
- Full-text search
- YAML frontmatter queries (with Dataview plugin)

## Research Focus

**Time span:** c. 6000 BCE - 30 BCE  
**Geography:** Nile Valley, Nubia, Egyptian empire  
**Themes:** Religion, politics, architecture, culture, daily life

## Conventions

See `AGENTS.md` for detailed schema:
- File naming: kebab-case, pharaohs as `[name]-[dynasty].md`
- Cross-references: `[[page-name]]` wiki-links
- Frontmatter: YAML with title, category, dates, tags
- Sources cited with `[^1]` footnotes

## Version Control

This wiki is tracked in git. The LLM automatically commits changes after:
- Source ingestion
- Query responses (if answer pages created)
- Maintenance/linting

```bash
git log --oneline
```

## Getting Started

1. Clone this repo
2. Open `wiki/` in Obsidian
3. Add your first source to `raw/`
4. Start a conversation with your LLM agent

## License

Personal research wiki - content is for educational purposes.
