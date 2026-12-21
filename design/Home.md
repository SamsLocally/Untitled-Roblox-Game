---
type: index
tags:
  - index
---
# Game Dashboard

> Working title: *Untitled Roblox Game*. Sci-fi / SCP roleplay.

## Sections
| Build | World | Project |
| --- | --- | --- |
| [[Systems]] | [[Lore]] | [[Plans]] |
| [[Maps]] | [[Rules]] | [[Updates]] |
| [[Skills]] | [[References]] | [[Brain Map.canvas\|Brain Map]] |

**Boards:** [[Plans Board]] · [[Updates Board]]

## In progress
```dataview
TABLE type, status, updated
FROM -"_Templates"
WHERE contains(list("in-progress", "building", "testing", "learning"), status)
SORT updated DESC
```

## Recently changed
```dataview
TABLE type, status
FROM -"_Templates"
WHERE type != "index"
SORT file.mtime DESC
LIMIT 10
```

## Open tasks (whole vault)
```dataview
TASK
FROM -"_Templates" AND -"Boards"
WHERE !completed
GROUP BY file.link
```

## Notes by type
```dataview
TABLE length(rows) AS Count
FROM -"_Templates"
WHERE type AND type != "index"
GROUP BY type
```
