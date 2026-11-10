# The data repo

Your tasks are plain files in your private GitHub repo, so you can read,
search, back up or edit them with anything.

```
geas-data/
  geas.yaml                 format: 1
  lists/<id>.yaml           a list: id, name, color, order
  tasks/<id>.md             open and recently completed tasks
  archive/<yyyy>/<id>.md    tasks completed more than 30 days ago
```

## A task file

```markdown
---
id: 01JC8ZQ4R7ME2X5Y9V3T6N0B4K
title: Order 1N914s
list: inbox
tags: [tayda, pedals]
due: 2026-11-12                # or 2026-11-12T09:00-06:00 with a time
priority: high                 # none | low | medium | high
created: 2026-11-08T23:41:02Z
updated: 2026-11-08T23:41:02Z
completed: null
order:                         # optional
  vendor: Tayda
  number: TE-1234567
  status: shipped              # ordered | shipped | out-for-delivery |
                               # delivered | problem | returned
  packages:
    - carrier: usps            # usps | ups | fedex | dhl | other
      tracking: "9400111899223397846185"
      eta: 2026-11-14
---
Notes go here as Markdown.

- [ ] check Tayda stock
- [x] pick pots
```

## Editing by hand

You can edit files on GitHub or in a clone, and every device picks the
change up on its next sync. Geas:

- keeps keys it doesn't know about, and your comments and formatting,
  when it rewrites a file;
- matches tasks by `id`, never by file name, so moving a file is fine;
- bumps `updated` when it edits a task. Set it yourself when you edit by
  hand if you want your change to win a conflict.

A file that doesn't parse is skipped (the CLI says which) rather than
breaking the rest.

## Settings

`geas.yaml` holds `format: 1` and, optionally:

```yaml
warn_days: 3     # tasks due within this many days are bold amber (default 2)
```

## History

Every sync is a commit (`sync(mac): 2 updated, 1 added`), so the repo's
history is a full undo log. A deleted task can be recovered from there.
