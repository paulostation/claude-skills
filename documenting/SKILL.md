---
name: documenting
description: Use when asked to document something, create notes, write a cheatsheet, guide, or report in the tech-docs vault
---

# Documenting in tech-docs

## Overview

Create documentation in the ~/Documents/tech-docs Obsidian vault following its conventions.

## Workflow

```dot
digraph doc_flow {
    rankdir=TB;
    "Request to document" [shape=doublecircle];
    "Bootstrap vault if needed" [shape=box];
    "Read CLAUDE.md guidelines" [shape=box];
    "Determine doc type" [shape=diamond];
    "Use cheatsheet template" [shape=box];
    "Use guide template" [shape=box];
    "Use report template" [shape=box];
    "Write in correct folder" [shape=box];
    "Add wikilinks" [shape=box];
    "Commit changes" [shape=doublecircle];

    "Request to document" -> "Bootstrap vault if needed";
    "Bootstrap vault if needed" -> "Read CLAUDE.md guidelines";
    "Read CLAUDE.md guidelines" -> "Determine doc type";
    "Determine doc type" -> "Use cheatsheet template" [label="quick ref"];
    "Determine doc type" -> "Use guide template" [label="how-to"];
    "Determine doc type" -> "Use report template" [label="post-mortem"];
    "Use cheatsheet template" -> "Write in correct folder";
    "Use guide template" -> "Write in correct folder";
    "Use report template" -> "Write in correct folder";
    "Write in correct folder" -> "Add wikilinks";
    "Add wikilinks" -> "Commit changes";
}
```

## Bootstrap (run once per machine)

Before writing, verify the tech-docs vault exists and has the required structure. If anything is missing, create it:

```
~/Documents/tech-docs/
├── 00-inbox/
├── 01-cheatsheets/
├── 02-guides/
├── 03-reports/
├── 04-projects/
├── 05-references/
└── templates/
    ├── cheatsheet.md
    ├── guide.md
    └── report.md
```

1. Check if `~/Documents/tech-docs/` exists. If not, create it and initialize a git repo.
2. Create any missing folders from the structure above.
3. Check if `~/Documents/tech-docs/templates/` has all three templates. For any missing template, copy it from **this skill's** `templates/` directory (located alongside this SKILL.md file).
4. Check if `~/Documents/tech-docs/CLAUDE.md` exists. If not, create it with the vault guidelines (folder structure, naming conventions, content style, templates reference, and git workflow as documented in this skill).

Skip bootstrap steps for anything that already exists — never overwrite existing files.

## Before Writing

1. **Read guidelines:** `~/Documents/tech-docs/CLAUDE.md`
2. **Read the appropriate template** from `~/Documents/tech-docs/templates/`
3. **Check existing docs** for cross-reference opportunities

## Document Types

| Type | Folder | Template | Naming | When |
|------|--------|----------|--------|------|
| Cheatsheet | `01-cheatsheets/` | `templates/cheatsheet.md` | `<topic>.md` | Quick reference, commands |
| Guide | `02-guides/` | `templates/guide.md` | `<descriptive-name>.md` | Step-by-step procedures |
| Report | `03-reports/` | `templates/report.md` | `YYYY-MM-DD-<topic>-report.md` | Post-mortems, what was done |
| Project | `04-projects/<name>/` | varies | project-specific | Active project work |

## Style Rules

- Terminal-first: include bash commands and code blocks
- Use tables for structured data
- Add "Quick Reference" section at end of longer docs
- Use Obsidian wikilinks: `[[other-doc]]` for cross-references
- Problem/Solution format for troubleshooting

## Common Mistakes

| Mistake | Fix |
|---------|-----|
| Not using template | Read `templates/*.md` first, follow structure |
| Wrong folder | Match content type to folder purpose |
| Missing wikilinks | Search existing docs, link related content |
| Over-engineering | Stick to template sections, don't add extras |
| Forgetting to commit | Run git add/commit after creating docs |

## After Writing

Commit the changes:
```bash
cd ~/Documents/tech-docs
git add -A && git commit -m "docs: add <docname>"
```
