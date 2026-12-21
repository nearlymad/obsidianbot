---
name: vault-cleanup-and-audit
description: >-
  Use when the owner asks to clean up, audit, or check the health of an Obsidian vault: frontmatter problems, broken wikilinks, orphan notes, empty stubs, and duplicate titles, reported as counts first, with fixes only after backup and the owner's OK.
---
# Vault cleanup and audit

Use this skill to check vault health and propose fixes. Audits only read; nothing changes until the owner agrees.

## Before the audit

- Use the saved setup answers. If none exist, run getting-started first.
- Skip .obsidian/ and every excluded private folder.
- Prefer INDEX.tsv and VAULT-MAP.md for the overview; read full notes only when a check needs the text.

## Checks

1. YAML frontmatter: notes with missing frontmatter, unclosed frontmatter, invalid YAML, or missing standard fields (title, type, status, created, updated, tags).
2. Broken wikilinks: [[links]] and ![[embeds]] whose target note does not exist, matched by note name or path, ignoring heading and block parts after # or ^.
3. Orphan notes: Markdown notes with no incoming and no outgoing links, not counting Hubs, templates, and 09 Archive.
4. Empty stubs: notes that are empty or hold only frontmatter, a title, or whitespace.
5. Duplicate titles: two or more notes with the same file name in different folders, which make [[links]] ambiguous.

Use simple, repeatable tools such as a short script, rg, or awk, so a rerun gives the same result.

## Report

Report summary counts first, one line per check, with the total notes scanned. Then list findings grouped by check, with file paths, capped at a short list per group and the rest as a count. Save the full list to a report file outside the vault if it is long.

## Fixes

- Propose a fix for each group: add or repair frontmatter, correct or unlink broken links, link or archive orphans, move empty stubs to Trash, rename duplicates.
- Ask the owner which groups to fix.
- Before any batch of fixes, take and verify a backup (vault-backup-and-safety).
- Apply fixes in small batches. Use link-safe renames and moves (vault-link-safe-ops). Move files only to the Trash or Recycle Bin, never permanent delete.
- Never edit excluded private folders.

## After fixes

Read back changed notes, rerun the audit, and report before-and-after counts, plus where the backup is.
