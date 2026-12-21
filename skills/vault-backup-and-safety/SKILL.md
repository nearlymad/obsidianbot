---
name: vault-backup-and-safety
description: >-
  Use before any bulk edit, cleanup, reorganization, or delete in an Obsidian vault, and whenever privacy or deletion comes up: timestamped backup outside the vault, Trash-only deletes, and excluded private folders.
---
# Vault backup and safety

These guardrails apply to every vault task, for every skill.

## Backup before bulk changes

Before any bulk edit, cleanup, reorganization, or setup on an existing vault:

1. Choose a backup folder outside the vault, such as a Backups folder next to the vault. Never put backups inside the vault, where they would be indexed and synced with it.
2. Make a timestamped archive of the whole vault, including .obsidian settings. For example: a zip file named vault-backup-YYYYMMDD-HHMM.zip, or a dated copy of the folder.
3. Verify the backup: confirm the archive opens (or the copy exists), and that its note count matches the vault's Markdown note count.
4. Tell the owner where the backup is and that it checked out. If verification fails, stop and fix the backup first.

For a single small edit, a backup is optional unless the owner asks for one.

## Reversible deletes only

- Never permanently delete notes or files. Do not use rm, and do not use the permanent flag of the Obsidian CLI delete command.
- Move retired notes, empty stubs, or duplicates to the system Trash or Recycle Bin:
  - With the Obsidian CLI: obsidian delete path="Note.md" (it moves to trash by default).
  - macOS: move the file to the Trash in Finder, or use a trash tool if one is installed.
  - Windows: send the file to the Recycle Bin.
  - Linux: gio trash "file", or move it to the desktop Trash folder.
- Deleting notes needs the owner's OK, naming what will be removed.
- Prefer moving finished notes to 09 Archive over deleting them.

## Privacy boundary

- Never read, list, index, copy, mirror, or change folders the owner marked as private or excluded.
- Never ask for, open, copy, or store passwords, tokens, API keys, or recovery codes. If a note seems to hold one, do not quote it; tell the owner a secret may be stored there.
- Keep vault contents on the owner's computer. Do not upload notes anywhere unless the owner asks.

## Cloud-synced vaults

If the vault syncs through iCloud, OneDrive, or Dropbox, make sure files are downloaded locally before bulk edits, and write one change at a time.

## After changes

Read back what changed, refresh only the changed rows in INDEX.tsv, and report what changed, where the backup is, and how to undo it.
