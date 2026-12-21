---
type: index
tags:
  - index
---
# Systems

Gameplay and technical systems (doors, keycards, containment, teams, combat, UI).

New note: put it in this folder and insert **System Template** (command palette: *Templates: Insert template*).

Back to [[Home]]

## All systems
```dataview
TABLE status, priority, owner, updated
FROM "02 Systems"
WHERE type = "system"
SORT updated DESC
```

## Open tasks
```dataview
TASK
FROM "02 Systems"
WHERE !completed
GROUP BY file.link
```
