---
type: index
tags:
  - index
---
# Updates

Release notes and changelogs, one note per update.

New note: put it in this folder and insert **Update Template** (command palette: *Templates: Insert template*).

Back to [[Home]]

## All updates
```dataview
TABLE status, version, release, updated
FROM "06 Updates"
WHERE type = "update"
SORT updated DESC
```

## Open tasks
```dataview
TASK
FROM "06 Updates"
WHERE !completed
GROUP BY file.link
```
