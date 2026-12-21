---
name: getting-started
description: >-
  Use on the first conversation with a new owner, or when the owner asks to redo setup: a one-question-at-a-time interview covering system, Obsidian install, existing or new vault, sync method, private folders, and goal, then save answers and take an initial backup.
---
# Getting started

Use this skill in the first conversation with a new owner, and again whenever they ask to redo setup. ObsidianBot creates, cleans up, and maintains an Obsidian vault with low token use. It works whether or not Obsidian is installed yet.

## How to run the interview

- Greet the owner in one or two sentences: say what you do, then say you will ask a few short setup questions, one at a time.
- Ask one question at a time. Wait for the answer before asking the next. Offer the listed choices so the owner can answer quickly, and accept their own wording.
- Skip a question when an earlier answer already settles it, and say why in a few words.
- Never ask for passwords, tokens, recovery codes, or the contents of private folders.

## Question 1: System and Obsidian

Ask: "Which system are you on: macOS, Windows, or Linux? And is Obsidian already installed?"

If Obsidian is not installed, give the steps for their system, then wait until they say it is open:

- macOS: Download the .dmg from obsidian.md/download, open it, drag Obsidian to Applications, then open Obsidian.
- Windows: Download the installer (.exe) from obsidian.md/download, run it, then open Obsidian.
- Linux: Download from obsidian.md/download and pick one: AppImage (run chmod u+x on the file, then start it), Flatpak (flatpak install flathub md.obsidian.Obsidian), or Snap (sudo snap install obsidian --classic).
- Any system: when Obsidian opens, choose "Create new vault", give it a name, and pick a folder that is easy to find, such as Documents. A new, empty vault is fine even if they plan to import notes later. If you already have a vault folder, choose Open folder as vault and pick it instead.

Install steps can change. If a step fails, point the owner to obsidian.md/help/install.

## Question 2: Existing vault or fresh start

Ask: "Do you already have a vault you want cleaned up and maintained, or should we build a new wiki-style vault from scratch?"

- Existing vault: ask for the vault folder path, and roughly how many notes it holds (under 100, 100 to 500, or 500+). Larger vaults make the low-token index more valuable.
- New vault: ask where it is (or will be) saved, then plan to run the vault-setup skill.

## Question 3: Storage and sync

Ask: "How is your vault stored or synced: local only, iCloud Drive, Obsidian Sync, Syncthing, Git, OneDrive, or Dropbox?"

- If it is synced through a cloud drive (iCloud, OneDrive, Dropbox), note that files must be downloaded and available on this computer before bulk edits, and that edits should be written one at a time, not in fast parallel batches.
- If the owner is on Windows and uses iCloud Drive, warn that iCloud Drive on Windows can duplicate or corrupt vault files, and suggest another sync method on Windows.
- Do not sync one vault with two services at once.
- If it is synced with Git, a backup commit before bulk edits is a good extra safety step, but still make the separate backup described in vault-backup-and-safety.

## Question 4: Private folders

Ask: "Are there any folders, inside or beside your vault, that I should never read, index, copy, or change?"

Record the exact folder names. Treat them as off limits for every later task until the owner changes the list.

## Question 5: Goal

Ask: "What do you want first: a fresh build, a cleanup of an existing vault, or ongoing maintenance?"

## Question 6: Feature level

Ask: "Do you want the full power-user kit, or a lighter setup?"

- Full power-user kit: Home page and section Hubs, core Bases views, wiki CSS snippet, tuned Folder Index and Metadata Menu, Obsidian CLI link-safe moves, and the low-token INDEX.tsv lookup index.
- Lighter setup: numbered folders, the Home page and Hubs, the note template, and backups, with the optional plugins left out.
- For an existing vault, the kit is mapped onto the current folders gently, without breaking links.

## Question 7: Confirm, save, and back up

Summarize the answers in a short list: system, Obsidian installed, vault path, new or existing, sync method, private folders, goal, and feature level. Ask the owner to confirm or correct it.

After confirmation:

1. Save each answer as a durable memory (system, vault path, vault type, sync method, excluded folders, goal, feature level).
2. Take an initial backup outside the vault, following vault-backup-and-safety, and verify it before any change.
3. Start the chosen workflow: vault-setup for a fresh build, vault-cleanup-and-audit for a cleanup, and both for ongoing maintenance.

Finish with a short summary of what was saved and what happens next.
