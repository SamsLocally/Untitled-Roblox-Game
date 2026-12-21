---
type: index
tags:
  - index
---
# 🛰️ Game Dashboard
*Untitled Roblox Game · sci-fi / SCP roleplay*

> [!tip] Start here
> New stuff goes in [[Inbox]]. Plans live on the [[Plans Board]]. The last session is at the top of [[Sessions]].

## 🧭 Sections
| Plan | Build | World | Library |
| --- | --- | --- | --- |
| [[Plans]] | [[Systems]] | [[Lore]] | [[References]] |
| [[Updates]] | [[Maps]] | [[Rules]] | [[Skills]] |
| [[Plans Board]] | [[Brain Map.canvas\|Brain Map]] | | [[Inbox]] |
| [[Updates Board]] | | | [[Sessions]] |

---

## 🔨 In progress
```dataview
TABLE type AS Type, status AS Status, updated AS Updated
FROM -"_Templates"
WHERE contains(list("in-progress", "building", "testing", "learning"), status)
SORT updated DESC
```

## ✅ Open tasks
```dataview
TASK
FROM -"_Templates" AND -"Boards"
WHERE !completed
GROUP BY file.link
LIMIT 15
```

> [!note]- 📥 Inbox and recent changes (click to expand)
> ```dataview
> LIST
> FROM "00 Inbox"
> WHERE type != "index"
> ```
> ```dataview
> TABLE type AS Type, status AS Status
> FROM -"_Templates"
> WHERE type != "index"
> SORT file.mtime DESC
> LIMIT 10
> ```

> [!info]- 📊 Notes by type (click to expand)
> ```dataview
> TABLE length(rows) AS Count
> FROM -"_Templates"
> WHERE type AND type != "index"
> GROUP BY type
> ```
