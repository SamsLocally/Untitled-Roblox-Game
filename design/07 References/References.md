---
type: index
tags:
  - index
---
# References

Inspiration and reference material: games, art, sounds, videos, models, docs, tutorials.
Files themselves live in `_Attachments/`; each reference note describes one item and embeds it.

New note: put it in this folder and insert **Reference Template** (command palette: *Templates: Insert template*).

Back to [[Home]]

## By category
```dataview
TABLE rows.file.link AS Reference, rows.status AS Status, rows.source AS Source
FROM "07 References"
WHERE type = "reference"
GROUP BY category AS Category
SORT Category ASC
```

## Open tasks
```dataview
TASK
FROM "07 References"
WHERE !completed
GROUP BY file.link
```
