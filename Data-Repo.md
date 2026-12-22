# The data repo

Your tasks are plain files in your private GitHub repo, so you can read,
search, back up or edit them with anything.

```
geas-data/
  geas.yaml                 format: 1
  dismissed.yaml            reminders dismissed on any device
  lists/<id>.yaml           a list: id, name, color, order, and
                            sort: manual if you order it by hand
  filters/<id>.yaml         a saved search: id, name, query, order
  folders/<id>.yaml         a folder: id, name, order, and parent if
                            it's inside another folder
  tasks/<id>.md             open and recently completed tasks
  archive/<yyyy>/<id>.md    tasks completed more than 30 days ago
  trackers/<id>.md          a medication or sensor, and every time it was logged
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
repeat: weekly                 # optional: daily | weekdays | weekly |
                               # monthly | yearly | 2w, 10d, 3m...
position: 2048                 # optional: its place in a list sorted by
                               # hand, lowest first
created: 2026-11-08T23:41:02Z
updated: 2026-11-08T23:41:02Z
completed: null
order:                         # optional
  vendor: Tayda
  number: TE-1234567
  status: shipped              # ordered | shipped | out-for-delivery |
                               # delivered | problem | returned
  packages:
    - carrier: usps            # usps | ups | fedex | dhl | gofo |
                               # amazon | other
      tracking: "9400111899223397846185"
      eta: 2026-11-14
---
Notes go here as Markdown.

- [ ] check Tayda stock
- [x] pick pots
```

## A tracker file

Each medication, sensor, food log or exercise log in [Health](Health) is
one file: its settings,
then a list item for every time it was logged.

```markdown
---
id: cgm-sensor
name: CGM sensor
kind: sensor                   # med | sensor | food | exercise
every: 10d                     # optional: 12h, 10d, 2w
order: 2                       # position in the Health view
unit: mg                       # optional: what doses are measured in
dose: 500                      # optional: the usual amount
---
- 2026-10-26T09:05:00-05:00
- 2026-11-04T09:05:00-06:00 the old one fell off early
- 2026-11-15T08:02:11-06:00 500mg with dinner
```

Each entry is a local time with its offset from UTC, then an optional
note. When you add one by hand you can leave out the seconds and the
offset (`- 2026-11-04 09:05`); a time with no offset is read in the
device's time zone. Lines that aren't entries are kept as they are.

With a `unit`, a first word that is a number followed by that unit
(`500mg`, no space) is the entry's amount; the rest is the note.

A [food log](Health#food-log) has `kind: food`. Each entry's numbers are
its first words, then what was eaten:

```markdown
---
id: food
name: Food
kind: food
target: 2000kcal 250c 120p 70f # optional: daily targets
order: 3
---
- 2026-12-22T08:02:11-06:00 300kcal 54c 10p 5f Oatmeal with berries
- 2026-12-22T12:30:00-06:00 350kcal 25p Salad
- 2026-12-22T15:00:00-06:00 Coffee
```

`kcal` (or `cal`) is calories, and `c`, `p` and `f` are grams of carbs,
protein and fat. Each is optional and they can come in any order, but
only the words before the name count. `target` is written the same way.

An [exercise log](Health#exercise-log) has `kind: exercise`, and its
`unit` is what weights are in (`lb` or `kg`):

```markdown
---
id: gym
name: Gym
kind: exercise
every: 2d                      # optional
unit: lb
order: 4
---
- 2026-12-22T07:00:00-06:00 30min Walk
- 2026-12-22T18:00:00-06:00 Squat 5@135 3x5@225 felt strong
- 2026-12-22T18:20:00-06:00 Pull-up 3x8
```

A first word like `30min` is how long it took. The name runs up to the
first set. A set is `reps@weight`, or `sets x reps` with or without a
weight; a bare number is part of the name. Anything after the sets is a
note.

## Folders

A [folder](Folders) is a small file, `folders/<id>.yaml`, with an `id`, a
`name` and an `order`. What's in it is recorded on each member: a list
file, a filter file or a tracker's frontmatter has an optional line

```yaml
folder: diabetes
```

naming the folder's id. Remove the line to take it out. A `folder` that
names a folder that doesn't exist is treated as no folder.

A folder inside another has `parent: <id>` in its own file. A `parent`
that doesn't exist, or that would put two folders inside each other,
leaves the folder at the top level.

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
