---
type: index
tags:
  - index
---
# Sessions

One note per working session with Claude: what we did, what was decided, what was added. Claude reads the latest ones before starting new work, so decisions don't get lost between chats.

Back to [[Home]]

## Log
```dataview
TABLE topics, date
FROM "09 Sessions"
WHERE type = "session"
SORT date DESC
```

## Open follow-ups
```dataview
TASK
FROM "09 Sessions"
WHERE !completed
GROUP BY file.link
```
