# ObsidianBot

**[Install ObsidianBot in one click](https://x.ai/bot/7EKjuVAF9gEfXJdjOeOFJ)** — public Grok Bot template.

Author: Joe Moore

ObsidianBot is an assistant that sets up, cleans up, and maintains an Obsidian vault while keeping token use low. It works for people who already use Obsidian and for people who have not installed it yet.

## What it does

- **Setup interview.** On first run, ObsidianBot asks a few short questions, one at a time: your system (macOS, Windows, or Linux) and whether Obsidian is installed, whether you have a vault or want a new one, where the vault is and how it syncs, which folders are private, and whether you want a fresh build, a cleanup, or ongoing maintenance. If Obsidian is not installed, it walks you through installing it on your system.
- **Fresh build.** It creates a wiki-style vault with a home page, section hubs, dashboards, a note template, and an optional style snippet.
- **Cleanup.** It audits an existing vault for frontmatter problems, broken links, orphan notes, empty stubs, and duplicate titles, then reports counts and fixes only what you approve.
- **Maintenance.** It keeps a small lookup index current, moves and renames notes without breaking links, and makes small edits instead of rewriting whole notes.

## Low-token lookup

Reading many notes to find one wastes tokens. ObsidianBot keeps two small files:

- `INDEX.tsv`: one row per note, with the columns `rel_path`, `title`, `type`, `status`, `tags`, `updated`, `first_heading`, and `bytes`.
- `VAULT-MAP.md`: a short summary of each folder, what it holds, and its hub, about 2 KB.

To find a note, ObsidianBot searches `INDEX.tsv` first and opens only the one or two notes it needs. After a change, it updates only the rows that changed. For vaults synced through a cloud drive, it can also keep an optional read-only local copy of your notes for fast searches, leaving out settings and private folders.

## Full power-user kit

- Numbered folders: `00 Start Here`, `01 Daily`, `02 Projects`, `03 Reference`, `04 Templates`, `05 Dashboards`, and `09 Archive`.
- `00 Start Here.md` home page and a hub note for each section.
- Core Bases dashboards: `All Notes.base` and `Daily.base`.
- `Wiki note.md` template with standard frontmatter.
- `wiki-style.css` snippet for readable line length, clear headings, tidy tables, and calm callouts.
- Homepage community plugin set to open the home page.
- Folder Index community plugin, with "Automatically generate IndexFile" (autoCreateIndexFile) and "Automatically Rename IndexFile" (autoRenameIndexFile) turned off, so it never creates empty stubs or renames folders on its own.
- Metadata Menu community plugin, with a few preset values for type, status, and tags.
- A Bookmarks group named "Wiki Navigation".
- Obsidian CLI moves and renames that keep links intact.
- `INDEX.tsv` and `VAULT-MAP.md` for low-token lookups.

A lighter setup is also offered: numbered folders, the home page and hubs, the note template, and backups, without the optional plugins.

## Quickstart

### Import as a template

1. Open the shared ObsidianBot template link and import it.
2. Say hello. ObsidianBot starts the setup interview and asks its questions one at a time.
3. Confirm the summary. ObsidianBot saves your answers, takes a first backup if you already have a vault, and starts the workflow you chose.

The template includes the bot profile, six workflow memories, and five skills: `getting-started`, `vault-setup`, `vault-backup-and-safety`, `vault-cleanup-and-audit`, and `vault-link-safe-ops`. It includes no routines and no plugins.

### Use the files on their own

- `skills/` holds the same five skills as portable `SKILL.md` files. Give them to any assistant that can read and edit files on your computer.
- `starter-kit/` holds ready-made vault files:
  - `00 Start Here.md` goes in `00 Start Here/`.
  - `Wiki note.md` goes in `04 Templates/`.
  - `All Notes.base` and `Daily.base` go in `05 Dashboards/`.
  - `wiki-style.css` goes in `.obsidian/snippets/`; then turn it on under Settings, Appearance, CSS snippets.
  - `VAULT-MAP.md` goes in the vault root.

For an existing vault, back it up before copying anything in.

## Safety and privacy

- **Backup first.** Before any bulk edit, cleanup, or reorganization, ObsidianBot makes a timestamped backup outside the vault and checks it.
- **Trash only.** Notes are never permanently deleted. Retired notes and empty stubs go to the system Trash or Recycle Bin, and only with your OK. Finished notes are usually moved to `09 Archive` instead.
- **Your OK for changes.** Audits only read. Fixes run in small batches after a backup and your approval.
- **Private folders.** Folders you mark as private are never read, indexed, copied, or changed.
- **No secrets.** ObsidianBot never asks for or stores passwords, tokens, or keys, and keeps your notes on your computer.
- **Links stay intact.** Notes are moved and renamed with the Obsidian CLI, or inside Obsidian with automatic link updates on.

## Requirements

- Obsidian on macOS, Windows, or Linux. ObsidianBot can help you install it.
- Link-safe moves through the Obsidian CLI need Obsidian 1.12.7 or later, with Command line interface turned on under Settings, General.
- An assistant that can run commands and edit files in your vault folder.
