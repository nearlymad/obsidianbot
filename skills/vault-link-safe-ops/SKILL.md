---
name: vault-link-safe-ops
description: >-
  Use when moving or renaming Obsidian notes, maintaining INDEX.tsv, VAULT-MAP.md or a read-only mirror, or making small edits to notes: Obsidian CLI link-safe moves, index-first lookups, surgical edits, and read-back checks.
---
# Vault link-safe operations and low-token index

Use this skill to move or rename notes without breaking links, to keep the low-token index fresh, and to edit notes with small changes.

## Link-safe moves and renames

- Use the Obsidian CLI when available (Obsidian 1.12.7 or later, with Command line interface turned on under Settings, General, and Obsidian running):
  - obsidian move path="Old folder/Note.md" to="New folder/"
  - obsidian rename path="Folder/Note.md" name="New name"
- These update internal links only when "Automatically update internal links" is on in Obsidian's Files and links settings. Check that setting first.
- If the CLI is not available, ask the owner to rename or move the note inside Obsidian with that setting on, or do it in the file manager only after checking which notes link to it and updating those links.
- Never move or rename with plain file commands when other notes may link to the file.
- Moving a whole folder: move its notes one at a time with the CLI, or confirm the owner is fine with the result, then check for broken links.
- After moves, run the broken-link check from vault-cleanup-and-audit on the affected notes.

## INDEX.tsv

INDEX.tsv is a compact tab-separated table, one row per Markdown note, with columns:

rel_path, title, type, status, tags, updated, first_heading, bytes

- Build it with a short script that reads frontmatter and the first heading of each note.
- Leave out .obsidian/, 09 Archive/ if the owner prefers, and every excluded private folder.
- Keep it in the vault root, or outside the vault if the owner prefers.

## VAULT-MAP.md

VAULT-MAP.md is a short summary, about 2 KB: each folder, what it holds, its note count, and its Hub. Keep it short so it is cheap to read.

## Lookup rule

To find notes, search INDEX.tsv first with rg or awk, then open only the one or two notes needed. Do not list or read many notes to find one. If INDEX.tsv is missing or stale, rebuild it once.

## Optional read-only mirror

For cloud-synced vaults, keep an incremental read-only copy of the Markdown notes on the local computer, outside the synced folder, next to INDEX.tsv. Leave out .obsidian/ and excluded private folders. Search the mirror, but always write to the real vault.

## Refresh after writes

After any write, move, rename, or delete, update only the changed rows in INDEX.tsv and the counts in VAULT-MAP.md, and refresh changed mirror files if a mirror exists.

## Surgical edits

- Change only the part needed: append a line, replace one section, set one frontmatter field, or add content under one heading.
- Do not load and rewrite a whole note for a small change.
- Write one change at a time, then read back the changed part to confirm it is correct and nothing else changed.
