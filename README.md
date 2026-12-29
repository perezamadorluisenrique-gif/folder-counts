# Folder Counts

See how many notes each folder holds, right in the file explorer. The numbers are there as soon as you turn it on.

[![Install free](https://raw.githubusercontent.com/perezamadorluisenrique-gif/folder-counts/main/docs/install-free.svg)](https://obsidian.md/plugins?id=folder-counts)

![The file explorer with a number beside each folder; Projects opens to show its subfolders, then the numbers change to open tasks and to size](https://raw.githubusercontent.com/perezamadorluisenrique-gif/folder-counts/main/docs/cover.gif)

**Start here:** there is nothing to set up. Hover a number to see what is behind it. To count something else, open the settings and change **What to count**.

## Why this one

- **Everything File Explorer Note Count does, and more.** That one only counts files. Here the same numbers can be words, open tasks or size, so you see which project still has work in it. Your settings are copied over the first time.
- **Leave folders out.** Right-click a folder, **Exclude from folder counts**, and it no longer inflates its parents.
- **It never changes your notes** and makes no network requests. The count follows as you create, move and delete.

Free and open source, on desktop and mobile.

By the same author: [35 more free plugins](https://perezamadorluisenrique-gif.github.io/catalog/) and [a small shop](https://plugins.bolsterfy.com/obsidian-plugins?ref=readme-top-folder-counts).

## How the numbers behave

The numbers update by themselves as you create, delete, move and rename
files. Hover a number to see what is behind it, for example
"91 notes in total · 1 directly inside · 3 subfolders".

An open folder hides its own number, since its contents are on screen; **Show
counts on expanded folders** keeps it, as in the picture above.

Works on desktop and mobile.

## Settings

**Counting**

| Setting | Default | What it does |
|---|---|---|
| What to count | Notes | Notes (Markdown files), all files, only the file types you list, the total words of your notes, the open tasks in your notes, or the total size of your files. |
| Extensions | `md` | With "Files with these extensions": the types to count, such as `md, canvas, pdf`. |
| Count everything except these | off | Turns the extension list into a list of types to skip. |
| Include subfolders | on | Count everything below a folder, or only the files directly inside it. |
| Excluded folders | none | One folder per line. Excluded folders get no number and add nothing to their parents. Wildcards work: `Archive/**`, `**/attachments`. |

**Display**

| Setting | Default | What it does |
|---|---|---|
| Show counts on expanded folders | off | An open folder with subfolders hides its number, since its contents are on screen. Turn on to always show it. |
| Hide zero counts | off | Leave empty folders blank. |
| Compact numbers | off | `1.2k` instead of `1234`. Applies to counts and words; sizes are always short (`12 KB`, `3.4 MB`). |
| Vault total in the status bar | off | What the whole vault holds, following what you count: notes, files, words or size. |

Right-click a folder and choose **Exclude from folder counts** to add it to
the excluded list, or **Count this folder again** to take it off.

## Words and sizes

Choose **Words in notes** under "What to count" and each folder shows the
total words of the notes inside it, the way writers track a project. Choose
**Size of files** to see how much space a folder takes, as `12 KB` or
`3.4 MB`. Hover a number for the breakdown, for example
"12400 words in total · 18 notes · 96 KB · 2 subfolders".

How words are counted: front matter, fenced code blocks and `%%comments%%`
are skipped; a link like `[[Note|shown text]]` counts the text you see;
embeds and image links count nothing; each Chinese, Japanese kana or Kanji
character counts as one word.

Words are read from your notes in the background, a few at a time, so a big
vault never stalls Obsidian. Numbers still being counted are shown in italics
and fill in as the reading goes. Each note is read once and remembered until
it changes. Editing a note updates its folder a moment after you pause.
Size mode needs no reading at all.

## Open tasks

Choose **Open tasks in notes** under "What to count" and each folder shows how
many unfinished checkboxes its notes hold (`- [ ]`, `- [/]`, `1. [ ]`). Done
(`x`), cancelled (`-`) and moved (`>`) tasks and empty checkboxes do not count,
and neither do checkboxes inside code blocks, comments or front matter. Handy
for seeing which project folder still has work in it. Notes are read in the
background, like words, and remembered until they change.

## Commands

| Command | What it does |
|---|---|
| Show or hide the counts | Turns the numbers off and on for this session. |
| Recount all folders | Counts again from scratch. You should never need it. |

## Coming from File Explorer Note Count

This plugin does what
[File Explorer Note Count](https://github.com/ozntel/file-explorer-note-count)
does and adds excluded folders, direct-only counts, hiding zeros, compact
numbers, a vault total in the status bar and the tooltip. On first run it
copies that plugin's settings (what to count, the extension filter, "show all
numbers" and the root folder total), and **Settings → Import from File
Explorer Note Count** does it again at any time. Turn the old plugin off, or
each folder will show two numbers.

## How it works

The whole vault is counted in one pass over Obsidian's file tree (no file is
opened or read, except in words mode), then each folder's number is placed in the explorer. Changes
are collected for a moment and counted once, so a sync that brings in a
thousand files costs one recount, not a thousand.

## Styling

Each number is a `.folder-counts-badge` element inside the folder's title.
Folders that have subfolders also carry `.has-subfolders`. A CSS snippet can
restyle them, for example:

```css
.folder-counts-badge { color: var(--text-accent); }
```

## More plugins by Siulved54

Free, like this one:

- **[Explorer Colors Plus](https://obsidian.md/plugins?id=explorer-colors-plus)**: Color files and folders in the file explorer, with a palette, cascading to children, and import from File Color.
- **[Note Mover Rules](https://obsidian.md/plugins?id=note-mover-rules)**: Move notes into folders by ordered rules on tags, properties, titles and paths, with a preview before any bulk move.
- **[Update Radar](https://obsidian.md/plugins?id=update-radar)**: Checks your installed community plugins for updates in the background, shows what changed, and flags the ones that look abandoned.

[All 36 free plugins, with demos](https://perezamadorluisenrique-gif.github.io/catalog/)

### The shop

[![Visit the shop](https://raw.githubusercontent.com/perezamadorluisenrique-gif/folder-counts/main/docs/shop.svg)](https://plugins.bolsterfy.com/obsidian-plugins?ref=readme-folder-counts)

Folder Counts is free and complete: it has no paid version. The shop sells optional extras for some of my other plugins, one payment each, no subscription. [Book Studio Pro](https://plugins.bolsterfy.com/plugins/book-studio-pro?ref=readme-folder-counts) lays out a book ready to print, [Update Radar Pro](https://plugins.bolsterfy.com/plugins/update-radar-pro?ref=readme-folder-counts) takes your plugins back to a day that worked, and there are ready-made vaults for [a book](https://plugins.bolsterfy.com/plugins/kdp-book-vault?ref=readme-folder-counts) or [a thesis](https://plugins.bolsterfy.com/plugins/thesis-report-vault?ref=readme-folder-counts).

The settings tab ends with a short version of this list. It is fixed text: it loads nothing and sends nothing.

Follow new plugins and updates on X: [@luenpereza](https://x.com/luenpereza)

## Languages

**Interface languages:** English, 简体中文, 日本語, 한국어, Español, Deutsch, Français, Português (Brasil) and Русский, following Obsidian's language setting. A translation that reads wrong? [Open an issue](https://github.com/perezamadorluisenrique-gif/folder-counts/issues/new/choose) with the text and what it should say.

## Installation

In Obsidian, open **Settings → Community plugins → Browse** and search for
"Folder Counts".

## License

MIT
