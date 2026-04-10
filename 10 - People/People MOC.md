---
type: moc
---

# People MOC

## Active
```dataview
TABLE last-contact, tags
FROM "10 - People"
WHERE type = "person" AND status = "active"
SORT file.name ASC
```

## Dormant
```dataview
LIST
FROM "10 - People"
WHERE status = "dormant"
```
