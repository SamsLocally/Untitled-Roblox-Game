---
type: index
tags:
  - index
---
# Vault setup

This folder (`design/`) is an Obsidian vault: the game's design dashboard. Start at [[Home]].

## 1. Open the vault
1. Install Obsidian from https://obsidian.md.
2. Clone or pull this repo on your PC.
3. In Obsidian: **Open folder as vault**, pick the `design` folder (not the repo root).
4. When asked, choose **Trust author and enable plugins**.

## 2. Install community plugins
Settings, Community plugins, Turn on community plugins, Browse. Install and enable:

| Plugin | Needed for |
| --- | --- |
| **Dataview** | Every tracker table on [[Home]] and the section pages. Without it they show as code blocks. |
| **Kanban** | [[Plans Board]] and [[Updates Board]]. |
| **Obsidian Git** (optional) | Commit and pull from inside Obsidian, so Claude's changes and yours stay in sync. |

Templates, Canvas and Graph view are built in and already switched on.

## 3. How the vault is laid out
Folders are numbered so they sort in a sensible order.

| Folder | What goes in it |
| --- | --- |
| `00 Inbox/` | Anything not sorted yet |
| `01 Plans/` | Roadmaps, milestones, feature plans |
| `02 Systems/` | Gameplay and technical systems |
| `03 Maps/` | Facilities, zones, level layouts |
| `04 Lore/` | World, factions, entities, characters |
| `05 Rules/` | RP rules, team rules, moderation |
| `06 Updates/` | One note per update or release |
| `07 References/` | One note per reference: games, art, audio, video, models, docs, tutorials |
| `08 Skills/` | What you're learning and resources |
| `09 Sessions/` | A log of each working session with Claude |
| `Boards/` | Kanban boards |
| `_Attachments/` | The actual files: `Images/`, `Video/`, `Audio/`, `Models/`, `Docs/` |
| `_Templates/` | Note templates (one per section) |

Each section has an index note (for example [[Systems]]) with a live table of its notes and its open tasks.

## 4. Adding a note
1. Create the note inside the right folder.
2. Command palette (Ctrl/Cmd+P), **Templates: Insert template**, pick the matching template.
3. Fill in the properties at the top. `status` drives the trackers; the allowed values are listed in a comment under the title.
4. Link related notes with `[[Note name]]`. Links are what build the brain map.

## 5. Brain map
- **Graph view** (Ctrl/Cmd+G) is the automatic brain map, coloured by folder. It grows as notes link to each other.
- [[Brain Map.canvas|Brain Map]] is a hand-arranged canvas. Drag notes onto it and draw arrows. Make extra canvases for map layouts.

## 6. Sharing things with Claude
Send Claude links, screenshots, clips or files in the project chat. Claude files each one as a note in `07 References/` (or `00 Inbox/` if it's unclear where it goes), saves the file in `_Attachments/`, and logs the session in `09 Sessions/`. Before new work, Claude reads `CLAUDE.md` at the repo root, [[Home]] and the latest session notes.

Large videos are better linked than uploaded: GitHub rejects files over 100 MB.

## 7. Placeholders
Every `Example ….md` note and the example cards on the boards are placeholders tagged `placeholder`. Delete them once you've added real notes.
