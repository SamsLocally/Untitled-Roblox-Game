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

Templates and Graph view are built in and already switched on.

Then turn on the dashboard style: Settings, Appearance, CSS snippets, switch on **dashboard**. Without it, [[Home]] still works but shows plain boxes instead of cards.

## 3. How the vault is laid out
Folders are numbered so they sort in a sensible order.

| Folder | What goes in it |
| --- | --- |
| `00 Start Here` | What the game is, what's done, what's next, and the rules Claude follows. Read first. |
| `00 Inbox/` | Anything not sorted yet, plus a quick-ideas list |
| `01 Plans/` | [[Game Idea]], roadmaps, milestones, feature plans |
| `02 Systems/` | Gameplay and technical systems |
| `03 Maps/` | Facilities, zones, level layouts |
| `04 Lore/` | World, factions, entities, characters |
| `05 Rules/` | RP rules, team rules, moderation |
| `06 Updates/` | One note per release, plus [[Changelog]] and [[Bugs]] |
| `07 References/` | One note per reference: games, art, audio, video, models, docs, tutorials |
| `08 Skills/` | What you're learning and resources |
| `09 Sessions/` | A log of each working session with Claude |
| `10 Scripts/` | One note per script or module, linked to its system |
| `Boards/` | Kanban boards |
| `_Attachments/` | The actual files: `Images/`, `Video/`, `Audio/`, `Models/`, `Docs/` |
| `_Templates/` | Note templates (one per section) |

[[Server Status]] holds the server numbers shown on Home (placeholders for now).

Each section has an index note (for example [[Systems]]) with a live table of its notes and its open tasks.

## 4. Adding a note
1. Create the note inside the right folder.
2. Command palette (Ctrl/Cmd+P), **Templates: Insert template**, pick the matching template.
3. Fill in the properties at the top. `status` drives the trackers; the allowed values are listed in a comment under the title.
4. Link related notes with `[[Note name]]`. Links are what build the brain map.

## 5. Brain map (connections)
**Graph view** (Ctrl/Cmd+G) is the brain map. It draws a line for every `[[wiki link]]` between notes, coloured by folder.

Every template starts with `Part of [[Section]] · Related:`. Fill in *Related* with links to other notes (for example a system note links the maps and rules it touches) and the graph connects them. For one note's neighbourhood, open the note and use *Open local graph*.

## 6. Sharing things with Claude
Send Claude links, screenshots, clips or files in the project chat. Claude files each one as a note in `07 References/` (or `00 Inbox/` if it's unclear where it goes), saves the file in `_Attachments/`, and logs the session in `09 Sessions/`. Each reference note also gets a breakdown of how it would work in Roblox, research with sources, and takeaways. The full rules are in [[00 Start Here]], which Claude reads first in every chat.

Large videos are better linked than uploaded: GitHub rejects files over 100 MB.

## 7. Code and Rojo
Game scripts live in `src/` at the repo root, not in this vault. Rojo syncs them into Studio. Install and daily steps: [[Rojo setup]].

## 8. Placeholders
Every `Example ….md` note and the example cards on the boards are placeholders tagged `placeholder`. Delete them once you've added real notes.
