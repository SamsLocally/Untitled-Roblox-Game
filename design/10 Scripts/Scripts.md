---
type: index
tags:
  - index
---
# Scripts
Part of [[Home]] · Related: [[Systems]], [[Bugs]]

One note per script or module: where it lives in Roblox, its file in the repo, and which [[Systems]] note it belongs to.

New note: put it in this folder and insert **Script Template**.

## All scripts
```dataview
TABLE status, location, path, system
FROM "10 Scripts"
WHERE type = "script"
SORT file.name ASC
```

## Open tasks
```dataview
TASK
FROM "10 Scripts"
WHERE !completed
GROUP BY file.link
```
