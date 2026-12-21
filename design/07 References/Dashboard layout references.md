---
type: reference
status: used
category: ui
source: Sam
link: 
tags:
  - reference
created: 2026-12-21
updated: 2026-12-21
---
# Dashboard layout references
Part of [[References]] · Related: [[Home]], [[Server Status]]

<!-- status options: inbox | reviewed | used
     category options: game | art | audio | video | model | doc | tutorial | ui -->

## What's in it
Three screenshots of Obsidian homepage dashboards, shared as the look for [[Home]].
1. **"The Brain drain"**: space wallpaper, big title, search bar and icon row up top. Below: clock and calendar card, a daily-note list, a 4-column task kanban (Backlog, In progress, Waiting, Done), an activity heatmap and a grid of icon link tiles. Purple accent.
2. **"Homepage Dashboard"**: dark navy, a "Welcome back" hero strip with *New note* / *Widget* buttons, then two rows of rounded cards: Today tasks, Recent journals, Calendar, Files search, Projects with status pills, Quick memo, Focus timer. Peach headings, teal accent.
3. **Widget grid (Chinese UI)**: resizable cards with refresh buttons: note statistics as big-number tiles with a folder ranking, a large calendar, recent files, weather, an AI summary card, a folder tree, to-dos, a news feed and embedded web pages.

## Breakdown for Roblox
These are note-taking dashboards, so there's no gameplay. The layout ideas carry over to in-game UI, such as a facility terminal, an admin / staff panel or a team briefing screen.
- **Mechanics:** a terminal that shows live facility state, such as players per team, containment status and alarms, refreshing every few seconds.
- **UI:** a hero header, then a grid of cards, each with a small uppercase title, one job per card, and big-number stat tiles for counts.
- **Layout:** fixed card grid that wraps to fewer columns on small screens (phone players).
- **Style:** dark panels, one accent colour, rounded corners, thin glowing borders. Reference 2 is the closest to a clean sci-fi terminal.
- **Scripting ideas:**
  - Cards: `Frame` + `UICorner` + `UIStroke`, arranged by `UIGridLayout` inside a `ScrollingFrame`.
  - Server fills the state in shared values (attributes on `ReplicatedStorage` or a `RemoteEvent`); the client UI listens and redraws, so players can't fake numbers.
  - Cross-server counts (all servers, not just this one) need `MessagingService` or `MemoryStoreService`.

## Research
- Obsidian has many community plugins that build widget homepages like these (Homepage Dashboard, Enhanced Homepage, Hearth and others). Our [[Home]] uses Dataview + a CSS snippet instead, so it needs no extra plugin.
- Roblox UI modifiers: `UICorner` rounds corners, `UIStroke` draws borders, `UIGridLayout` lays children out in a grid.
- Live player count for the [[Server Status]] card: Roblox's public games API returns a `playing` count per universe, and a public servers list per place. A small script could call these and update the note.

Sources:
- https://create.roblox.com/docs/ui/appearance-modifiers
- https://create.roblox.com/docs/reference/engine/classes/UIGridLayout
- https://community.obsidian.md/plugins/homepage-dashboard
- https://community.obsidian.md/plugins/enhanced-homepage
- https://devforum.roblox.com/t/how-do-i-get-the-total-players-in-a-game-using-the-roblox-api/1497538

## Takeaways for the game
- Use this card-grid look for any in-game terminal or staff panel: dark panels, one accent, rounded cards, big numbers.
- Keep the server as the source of truth for any live numbers the UI shows.
- Reference 2's welcome strip suits a spawn / briefing screen.

## Related systems
- None yet. Link the UI or terminal system note here once it exists.

## Media
![[dashboard-ref-1-brain-drain.png]]
![[dashboard-ref-2-homepage-cards.png]]
![[dashboard-ref-3-widget-grid.png]]
