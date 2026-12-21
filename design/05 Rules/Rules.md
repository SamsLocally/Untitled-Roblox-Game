---
type: index
tags:
  - index
---
# Rules

RP rules, team rules, moderation and server guidelines.

New note: put it in this folder and insert **Rule Template** (command palette: *Templates: Insert template*).

Back to [[Home]]

## All rules
```dataview
TABLE status, category, updated
FROM "05 Rules"
WHERE type = "rule"
SORT updated DESC
```

## Open tasks
```dataview
TASK
FROM "05 Rules"
WHERE !completed
GROUP BY file.link
```
