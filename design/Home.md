---
type: index
cssclasses:
  - dashboard
tags:
  - index
---
> [!hero] Untitled Roblox Game
> Sci-fi / SCP roleplay · `= dateformat(date(today), "cccc, d MMMM yyyy")`
>
> [[00 Start Here|📌 Start here]] · [[Inbox|📥 Inbox]] · [[Plans Board|🗂️ Plans board]] · [[Updates Board|🚀 Updates board]] · [[Sessions|🧠 Last session]] · [[README|⚙️ Setup]]

> [!grid]
> > [!stats] 🛰️ Server
> > | Players online | Peak today | Servers | Uptime |
> > | :-: | :-: | :-: | :-: |
> > | `= [[Server Status]].players_online` | `= [[Server Status]].peak_today` | `= [[Server Status]].servers_running` | `= [[Server Status]].uptime` |
> >
> > Version `= [[Server Status]].place_version` · checked `= [[Server Status]].last_checked` · [[Server Status|edit]]
>
> > [!card] ✅ Open tasks
> > ```dataview
> > TASK
> > FROM -"_Templates" AND -"Boards"
> > WHERE !completed
> > GROUP BY file.link
> > LIMIT 12
> > ```
>
> > [!card] 🕘 Recent files
> > ```dataview
> > TABLE WITHOUT ID file.link AS Note, type AS Type
> > FROM -"_Templates"
> > WHERE type != "index"
> > SORT file.mtime DESC
> > LIMIT 8
> > ```

> [!grid]
> > [!card] 🔨 In progress
> > ```dataview
> > TABLE WITHOUT ID file.link AS Note, type AS Type, status AS Status
> > FROM -"_Templates"
> > WHERE contains(list("in-progress", "building", "testing", "learning"), status)
> > SORT updated DESC
> > ```
>
> > [!card] 📥 Inbox
> > ```dataview
> > LIST
> > FROM "00 Inbox"
> > WHERE type != "index"
> > SORT file.ctime DESC
> > ```
>
> > [!card] 📊 Vault
> > ```dataview
> > TABLE WITHOUT ID key AS Type, length(rows) AS Notes
> > FROM -"_Templates"
> > WHERE type AND type != "index"
> > GROUP BY type
> > ```

> [!grid]
> > [!card] 🛠️ Build
> > - [[Systems]]
> > - [[Maps]]
> > - [[Scripts]]
> > - [[Skills]]
> > - [[Rojo setup|Rojo sync]]
>
> > [!card] 🌌 World
> > - [[Lore]]
> > - [[Rules]]
>
> > [!card] 🗺️ Project
> > - [[Plans]]
> > - [[Game Idea]]
> > - [[Updates]]
> > - [[Changelog]]
> > - [[Bugs]]
> > - [[Sessions]]
>
> > [!card] 📚 Library
> > - [[References]]
> > - [[Inbox]]
> > - Graph view: Ctrl/Cmd + G
