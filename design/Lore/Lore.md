---
type: index
tags:
  - index
---
# Lore

World, factions, entities, characters, locations and history.

New note: put it in this folder and insert **Lore Template** (command palette: *Templates: Insert template*).

Back to [[Home]]

## All lore
```dataview
TABLE status, category, updated
FROM "Lore"
WHERE type = "lore"
SORT updated DESC
```

## Open tasks
```dataview
TASK
FROM "Lore"
WHERE !completed
GROUP BY file.link
```
