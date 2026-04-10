---
type: moc
---

# Projects MOC

## To Do
```dataview
LIST
FROM "20 - Projects"
WHERE status = "todo"
SORT file.name ASC
```

## Active
```dataview
LIST
FROM "20 - Projects"
WHERE status = "active"
SORT file.name ASC
```

## Paused / Stalled
```dataview
LIST
FROM "20 - Projects"
WHERE status = "paused" OR status = "stalled"
```

## Done
```dataview
LIST
FROM "20 - Projects"
WHERE status = "done"
```
