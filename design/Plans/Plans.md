---
type: index
tags:
  - index
---
# Plans

Roadmaps, milestones and feature plans.

New note: put it in this folder and insert **Plan Template** (command palette: *Templates: Insert template*).

Back to [[Home]]

## All plans
```dataview
TABLE status, target, updated
FROM "Plans"
WHERE type = "plan"
SORT updated DESC
```

## Open tasks
```dataview
TASK
FROM "Plans"
WHERE !completed
GROUP BY file.link
```
