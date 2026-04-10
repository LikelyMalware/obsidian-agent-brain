---
type: dashboard
---

# Dashboard

> **Capture flow:** drop anything into `00 - Inbox/` first. Process weekly. Nothing lives in Inbox permanently.

## Active Projects
```dataview
TABLE status, area, tags
FROM "20 - Projects"
WHERE status = "active" AND !contains(file.folder, "Templates")
SORT file.mtime DESC
```

## To Do (not started)
```dataview
TABLE area, tags
FROM "20 - Projects"
WHERE status = "todo"
SORT file.ctime DESC
```

## Projects needing attention (paused or stalled)
```dataview
TABLE status, file.mtime AS "Last Touched"
FROM "20 - Projects"
WHERE status = "paused" OR status = "stalled"
SORT file.mtime ASC
```

## People — recently updated
```dataview
TABLE tags, last-contact, file.mtime AS "Last Updated"
FROM "10 - People"
WHERE !contains(file.folder, "Templates")
SORT file.mtime DESC
LIMIT 10
```

## People — haven't talked to in a while
```dataview
TABLE last-contact
FROM "10 - People"
WHERE last-contact AND (date(today) - date(last-contact)).days > 30
SORT last-contact ASC
```

## Raw Ideas (unprocessed)
```dataview
LIST
FROM "50 - Ideas"
WHERE status = "raw" AND !contains(file.folder, "Templates")
SORT file.ctime DESC
```

## Inbox
```dataview
TABLE file.ctime AS "Added"
FROM "00 - Inbox"
SORT file.ctime DESC
```

---

## Navigation
- [[Areas MOC]]
- [[Projects MOC]]
- [[People MOC]]
- [[Tag Conventions]]
- [[Status Vocabulary]]
