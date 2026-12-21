---
name: vault-setup
description: >-
  Use to build a new wiki-style Obsidian vault or add the wiki-style kit to an existing one: numbered folders, 00 Start Here home page, section Hubs, Bases dashboards, note template, CSS snippet, Homepage, Folder Index, Metadata Menu, and Bookmarks.
---
# Vault setup

Use this skill to build a new wiki-style vault, or to add the wiki-style kit to an existing vault. Run getting-started first if setup answers are not saved yet.

## Before any change

- Existing vault: take and verify a backup outside the vault (vault-backup-and-safety).
- List the planned folders, files, and settings, and get the owner's OK before writing.
- Never create, read, or change anything inside an excluded private folder.

## Folder layout

Create these folders. On an existing vault, map current folders onto this layout only with the owner's OK, and move notes with link-safe moves (vault-link-safe-ops), never by plain file moves.

- 00 Start Here/ : 00 Start Here.md, the wiki home page.
- 01 Daily/ : Daily Hub.md and daily notes named YYYY-MM-DD.md.
- 02 Projects/ : Projects Hub.md and active project notes.
- 03 Reference/ : Reference Hub.md, evergreen notes, and URL Log.md.
- 04 Templates/ : Templates Hub.md and Wiki note.md.
- 05 Dashboards/ : All Notes.base and Daily.base.
- 09 Archive/ : finished or cold notes, left out of active indexes.

Folders 06 to 08 are left free for the owner to name.

## Home page and Hubs

- 00 Start Here.md: a short welcome line, links to each Hub, the dashboards, and a short "Active focus" list the owner keeps.
- Each Hub: one line on what the section holds, a list of its main notes (or an embedded Bases view), and a link back to 00 Start Here.
- If the starter kit files are available, copy them in. Otherwise create the same files from the descriptions here.

## Note template

Wiki note.md in 04 Templates/ starts with YAML frontmatter holding title, type, status, area, created, updated, and tags, followed by a heading and a Related links section. Set the core Templates plugin (or Daily notes) to use 04 Templates as the template folder, and 01 Daily as the daily notes folder.

## Dashboards (core Bases)

- All Notes.base: a table of every Markdown note outside 09 Archive and 04 Templates, showing type, status, area, and updated.
- Daily.base: a table of notes in 01 Daily.
- Embed a view on the Home page or a Hub with a link such as ![[All Notes.base]].
- Turn on the core Bases plugin under Settings, Core plugins.

## Homepage plugin (community)

Install Homepage from Community plugins and set it to open 00 Start Here/00 Start Here.md when Obsidian starts.

## Style snippet

Copy wiki-style.css to .obsidian/snippets/wiki-style.css, then turn it on under Settings, Appearance, CSS snippets. It sets a readable line length, clear headings, tidy tables, and calm callouts.

## Folder Index (optional community plugin)

If installed, turn off "Automatically generate IndexFile" (autoCreateIndexFile) and "Automatically Rename IndexFile" (autoRenameIndexFile), and exclude 09 Archive/, so it never creates empty stub files or renames folders on its own.

## Metadata Menu (optional community plugin)

If installed, add preset values for type (note, hub, daily, project, reference, template), status (active, draft, done, archived), and a short tag list, so frontmatter stays consistent. Keep presets few.

## Bookmarks

Add a Bookmarks group named "Wiki Navigation" that pins 00 Start Here, each section Hub, and the two .base dashboards.

## Keep it lean

Avoid heavy auto-templating or large visual plugins that slow startup or create empty files.

## Low-token index

After setup, build INDEX.tsv and VAULT-MAP.md as described in vault-link-safe-ops.

## Finish

Read back each created file, confirm the folders exist, and report a short list of what was created and any setting the owner still needs to turn on by hand.
