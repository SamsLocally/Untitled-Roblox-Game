---
type: index
tags:
  - index
---
# Skills

Things you're learning: Luau, Blender, lighting, UI, and links to what helped.

New note: put it in this folder and insert **Skill Template** (command palette: *Templates: Insert template*).

Back to [[Home]]

## All skills
```dataview
TABLE status, area, updated
FROM "08 Skills"
WHERE type = "skill"
SORT updated DESC
```

## Open tasks
```dataview
TASK
FROM "08 Skills"
WHERE !completed
GROUP BY file.link
```
