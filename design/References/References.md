---
type: index
tags:
  - index
---
# References

Inspiration and reference material: games, art, sounds, videos.

New note: put it in this folder and insert **Reference Template** (command palette: *Templates: Insert template*).

Back to [[Home]]

## All references
```dataview
TABLE status, source, updated
FROM "References"
WHERE type = "reference"
SORT updated DESC
```

## Open tasks
```dataview
TASK
FROM "References"
WHERE !completed
GROUP BY file.link
```
