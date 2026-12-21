---
type: index
tags:
  - index
---
# Inbox

Anything not sorted yet: links, screenshots, clips, ideas from chat. Drop it here, then move it into the right section (usually [[References]]) and set its `status`.

Back to [[Home]]

## Waiting to be sorted
```dataview
TABLE file.ctime AS Added
FROM "00 Inbox"
WHERE type != "index"
SORT file.ctime DESC
```
