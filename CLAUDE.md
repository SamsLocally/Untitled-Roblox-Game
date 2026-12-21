# Claude working notes

Realistic sci-fi / SCP roleplay game for Roblox. Design lives in the Obsidian vault at `design/` (see `design/README.md`).

## Before starting work
1. Read `design/Home.md`.
2. Read the three most recent notes in `design/09 Sessions/` for past decisions and open follow-ups.
3. Read the section index notes relevant to the task.

## When Sam shares something (link, image, video, file, idea)
- Save the file under `design/_Attachments/<Images|Video|Audio|Models|Docs>/`. Link large videos (over ~50 MB) instead of committing them.
- Create a note from `design/_Templates/` in the matching section. Resources go to `design/07 References/` with `category` set. If unclear, put it in `design/00 Inbox/`.
- Link the new note to related notes with `[[...]]`.

## At the end of a session
- Add or update `design/09 Sessions/YYYY-MM-DD.md` from the Session template: what we worked on, decisions, what was added, follow-ups.

## Code
- Scripts live in `src/` and sync into Studio with Rojo (`default.project.json`, version pinned in `rokit.toml`).
- `src/server` = ServerScriptService.Server, `src/client` = StarterPlayerScripts.Client, `src/shared` = ReplicatedStorage.Shared. Suffixes: `.server.luau` Script, `.client.luau` LocalScript, `.luau` ModuleScript.
- Rojo only owns those three folders. Sam builds everything else (map, models, UI) in Studio.

## Rules
- Keep frontmatter fields (`type`, `status`, `tags`, dates) on every note: Dataview trackers depend on them.
- Don't invent game plans or lore unless Sam asks.
