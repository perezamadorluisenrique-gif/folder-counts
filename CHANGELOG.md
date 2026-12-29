# Changelog

The release workflow uses the section named after the version being released
as the release description, so every version needs one. `npm version <x.y.z>`
renames the `Unreleased` heading below to that version.

## 0.4.1

- Settings: a last row in the list of other plugins opens my shop. This plugin stays free and has no paid version.

## 0.4.0

- New "Open tasks in notes" option under "What to count": each folder shows how many unfinished tasks its notes hold. Done, cancelled and moved tasks, code blocks and comments are skipped.

## 0.3.1

- Settings: a link to more plugins, the optional Pro versions and template vaults (opens a web page when clicked).

## 0.3.0

- Interface available in 8 more languages (Simplified Chinese, Japanese, Korean, Spanish, German, French, Brazilian Portuguese and Russian), following Obsidian's language setting.

## 0.2.0

- New "What to count" modes: total words of the notes in a folder (skipping front matter, code blocks and comments, counting each CJK character), and total size of the files (`12 KB`, `3.4 MB`). The hover breakdown and the status-bar total follow the mode.
- Words are read in the background and remembered until a note changes, so large vaults stay responsive.

## 0.1.0

- A number beside every folder in the file explorer: how many notes, files or chosen file types it holds, with or without its subfolders. Hover it for the breakdown.
- Updates by itself on create, delete, move and rename, with one recount per burst of changes.
- Excluded folders (paths or wildcards), from the settings or a folder's right-click menu.
- Options to show counts on expanded folders, hide zeros, use compact numbers (1.2k) and show the vault total in the status bar.
- Imports the settings of File Explorer Note Count on first run.
