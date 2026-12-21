---
type: index
tags:
  - index
---
# Maps

Facilities, zones and level layouts. Pair each map note with a Canvas for its layout.

New note: put it in this folder and insert **Map Template** (command palette: *Templates: Insert template*).

Back to [[Home]]

## All maps
```dataview
TABLE status, zone, updated
FROM "03 Maps"
WHERE type = "map"
SORT updated DESC
```

## Open tasks
```dataview
TASK
FROM "03 Maps"
WHERE !completed
GROUP BY file.link
```
