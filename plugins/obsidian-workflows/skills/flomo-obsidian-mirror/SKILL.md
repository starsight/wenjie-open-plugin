---
name: flomo-obsidian-mirror
description: Mirror flomo HTML exports into an Obsidian vault as a backup and search layer while preserving flomo as the source of truth. Use when Codex is asked to plan, import, regenerate, audit, or troubleshoot flomo-to-Obsidian mirror files, attachments, tag-grouped Markdown, import ledgers, or review reports.
---

# Flomo Obsidian Mirror

## Overview

Use this skill to keep flomo exports mirrored into Obsidian without turning Obsidian into the primary editing surface. Prefer repeatable regeneration, clear audit files, and conservative file changes over hand-edited mirror notes.

## Operating Principles

- Treat flomo as the source of truth unless the user explicitly asks to migrate ownership into Obsidian.
- Treat Obsidian as a backup and retrieval layer: mirror content, preserve attachments, and make search convenient.
- Start with a read-only plan when the user is discussing integration or changing import rules.
- Keep mirror output pure by default. Do not add local annotation or supplement sections unless the user asks for them.
- Prefer timestamp-only memo IDs for flomo exports when timestamps are unique. Do not add content hashes unless duplicates force a new strategy or the user asks for one.
- Use structured parsing for exported HTML when available. Avoid fragile line-based parsing of memo content.
- Preserve original export files under a raw area before generating derived Markdown.
- Regenerate derived files from the importer instead of manually editing generated mirror notes.

## Recommended Vault Shape

Use this layout unless the current vault already has a compatible convention:

```text
flomo/
  raw/                 # immutable export backup, including original attachment tree
  by-tag/              # generated tag-aggregated Markdown mirror files
  index/               # import config, rules, ledger, and review reports
  scripts/             # repeatable import or audit scripts owned by the vault
```

Useful control files:

- `flomo/index/import-config.json` records executed import settings.
- `flomo/index/tag-rules.md` explains tag mapping and grouping rules.
- `flomo/index/import-ledger.csv` gives per-memo audit evidence.
- `flomo/index/need-review.md`, `duplicate-time.md`, and `missing-attachments.md` capture follow-up work.

## Import Workflow

1. Inspect the export and existing vault state before editing.
2. Identify memo containers, timestamps, content blocks, tags, and attachment references from the export structure.
3. Copy the original export and attachment tree into `flomo/raw/`.
4. Generate stable memo UIDs from timestamps, usually `YYYYMMDD-HHmmss`.
5. Generate tag-aggregated Markdown under `flomo/by-tag/`.
6. Rewrite image and attachment links so they resolve from generated Markdown back to `flomo/raw/`.
7. Write or update index files that explain rules, audit imported memos, and list anything needing review.
8. Validate counts, duplicate timestamps, missing attachments, and Markdown link resolution before reporting success.

## Existing-Vault Checks

When operating in an established vault, search first for:

```bash
rg -n "flomo|import-ledger|tag-rules|missing-attachments|duplicate-time" .
rg --files | rg '(^|/)flomo/'
```

If the vault already has `flomo/scripts/import_flomo.py`, prefer using or carefully updating that script over writing one-off importer code elsewhere.

## Reporting

When finished, summarize:

- how many memos were parsed and generated;
- whether timestamp IDs were unique;
- where raw exports, generated mirrors, and review reports live;
- any missing attachments or manual review items;
- whether Obsidian remains a mirror rather than the source of truth.
