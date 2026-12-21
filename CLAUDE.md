# Claude working notes

Realistic sci-fi / SCP roleplay game for Roblox. Design lives in the Obsidian vault at `design/` (see `design/README.md`).

**Always read `design/00 Start Here.md` before doing anything else.** It holds the current state of the game, what's next, and the rules to follow, including how to file references Sam sends and what to update after every session.

Quick summary of those rules (Start Here wins if they differ):
- Before work: read `design/00 Start Here.md`, `design/Home.md` and the latest note in `design/09 Sessions/`.
- References Sam sends: file under `design/_Attachments/`, make a note in `design/07 References/` from the template, break it down for Roblox, research with sources, add takeaways, link related Systems notes.
- After every session: update `00 Start Here`, `06 Updates/Changelog.md`, `06 Updates/Bugs.md`, and the session log in `09 Sessions/`.

## Code
- Scripts live in `src/` and sync into Studio with Rojo (`default.project.json`, version pinned in `rokit.toml`).
- `src/server` = ServerScriptService.Server, `src/client` = StarterPlayerScripts.Client, `src/shared` = ReplicatedStorage.Shared. Suffixes: `.server.luau` Script, `.client.luau` LocalScript, `.luau` ModuleScript.
- Rojo only owns those three folders. Sam builds everything else (map, models, UI) in Studio.

## Rules
- Keep frontmatter fields (`type`, `status`, `tags`, dates) on every note: Dataview trackers depend on them.
- Don't invent game plans or lore unless Sam asks.
