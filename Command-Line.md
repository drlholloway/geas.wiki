# Command line

`geas` works with the same tasks as the app. See
[Installation](Installation#the-command-line-tool) to get it, then run
`geas setup`.

Every command syncs with GitHub first and pushes what it changed. Add
`--offline` to any command to work on the local copy only; the next sync
sends the changes. `geas <command> --help` shows each command's options.

## Task ids

`geas ls` shows a short id for each task, the end of its full id (like
`S13H`). Anywhere a command takes an `<id>`, any unique ending of the full
id works.

## Setup

| Command | |
|---|---|
| `geas setup` | Guided setup: this device, the tasks repo, a token. Run it again to replace a token. See [Setting up](Setting-Up). |
| `geas init <owner/repo> [--device <name>]` | For scripts: connect with the token in `GEAS_TOKEN` (or a stored one). |

## Tasks

```sh
geas add "Order 1N914s" -l pedals -t tayda -t parts -d "fri 5pm" -p high
geas add "Order 1N914s #tayda ^pedals !high fri 5pm"   # the same, typed
geas add "Water the plants" -d today -r 2w             # comes back when done
geas ls                     # open tasks: Overdue, Today, Upcoming, No date
geas ls --today             # overdue and due today (--week, --overdue too)
geas ls -l pedals -t tayda  # one list, one tag
geas ls --done              # completed, newest first
geas show S13H
geas done S13H 7KQ2         # --undo to reopen
geas edit S13H              # the task file in $VISUAL or $EDITOR
geas rm S13H
geas move S13H 1            # to the top of a list sorted by hand
```

- **`-d` due dates:** `today`, `tomorrow` (or `tom`), a weekday (`fri` is
  the next Friday), or `2026-11-14`, optionally followed by a time:
  `17:00`, `5pm`, `5:30am`. A time alone means today.
- **`-p` priority:** `high`, `medium`, `low`, `none`, or `h`, `m`, `l`,
  `n`.
- **`-r` repeat:** `daily`, `weekdays`, `weekly`, `monthly`, `yearly`, or
  a count and unit like `2w`, `10d` or `3m`. `geas done` says when the
  next one is due, and `geas done --undo` removes it again. See
  [Recurring tasks](Tasks-and-Lists#recurring-tasks).
- **In the title:** `#tag`, `^list`, `!high` and a date at the end are
  read out of it, as in the app's
  [quick add](Tasks-and-Lists#quick-add). Options win over the title, and
  tags from both are kept. `--plain` takes the title exactly as typed.
- **`-t` tags:** repeat it, or separate with commas. A leading `#` is fine.
- **`-l` list:** a list's id or name, in any case.
- **`geas move`** places a task in a list
  [sorted by hand](Tasks-and-Lists#sorting-a-list-by-hand); `geas ls -l
  <list>` then shows that order.
- **`geas edit`** opens the Markdown file. If what you save doesn't parse,
  it offers to edit again.

## Folders

```sh
geas folders                        # each folder and what's in it
geas folders add Diabetes
geas folders put diabetes errands refills tracker:insulin
geas folders take refills           # back to no folder
geas folders rename diabetes Health
geas folders nest diabetes medical  # put one folder inside another
geas folders unnest diabetes        # back to the top level
geas folders move medical 1         # first among its neighbors
geas folders rm health              # what was in it stays
```

`put` and `take` name lists, filters and trackers by id or name. If two
kinds share a name, say which: `list:metformin` or `tracker:metformin`.
See [Folders](Folders).

## Search and filters

```sh
geas find order "#tayda" due:week       # words, #tag, ^list, !high, due:, is:
geas find "^pedals" is:done
geas find --save "Tayda orders" "#tayda" order
geas find -f "tayda orders"             # run a saved filter
geas filters                            # saved filters, with counts
geas filters rm tayda-orders
```

What a query can hold is in
[Search and filters](Search-and-Filters#what-you-can-type). Quote words
that start with `#` or `^`. `geas search` is the same command.

## Lists and tags

```sh
geas lists                          # lists with their open-task counts
geas lists add Bass builds --color "#7E57C2"
geas lists rename bass-builds Bass
geas lists sort bass manual         # your order; `due` switches back
geas lists rm bass-builds           # its tasks move to the Inbox
geas tags                           # tags on open tasks, with counts
```

## Matrix

```sh
geas matrix                    # Do, Schedule, Delegate, Drop
geas matrix -t pedals --no-undated
```

See [Eisenhower matrix](Eisenhower-Matrix).

## Orders and packages

```sh
geas order S13H --vendor Tayda --number TE-1234567 --url https://…
geas order S13H --status out-for-delivery
geas order S13H                        # show the order
geas order S13H --number ""            # an empty value clears a field
geas order S13H --remove               # stop tracking the order

geas track S13H 9400111899223397846185 --eta fri
geas track S13H 1Z999AA10123456784 --carrier ups --status delivered
geas track S13H 1Z999AA10123456784 --remove

geas orders                            # open orders by status, with links
geas orders --all                      # delivered and returned too
```

- **Order status:** `ordered`, `shipped`, `out-for-delivery`, `delivered`,
  `problem`, `returned`.
- **Package status:** `in-transit`, `out-for-delivery`, `delivered`,
  `problem`, `returned`.
- **Carrier:** detected from the number; override with `usps`, `ups`,
  `fedex`, `dhl`, `gofo`, `amazon` or `other`.
- `geas track` starts an order if the task has none; the first package
  marks an order at *ordered* as *shipped*.

See [Orders and packages](Orders-and-Packages).

## Health

```sh
geas health add Metformin --every 12h --unit mg --dose 500
geas health add "CGM sensor" --kind sensor --every 10d

geas log metformin                     # log a dose now
geas take met                          # the same; the start of a name is enough
geas log met --at 8am                  # earlier today
geas log met --amount 250              # not the usual dose
geas log met --at "yesterday 9pm" --note "with dinner"
geas log cgm --at "2026-11-04 09:05"
geas log met --undo                    # remove the latest time

geas health                            # each one: last time and how often
geas health show met -n 30             # totals and the last 30 times
geas health move cgm 1                 # put it first
geas health rm metformin               # asks before deleting a log
```

A food log and an exercise log:

```sh
geas health add Food --kind food
geas log food Oatmeal with berries --kcal 300 --carbs 54 --protein 10 --fat 5
geas log food 350kcal 25p Salad        # the numbers as written in the file
geas log food Pizza --kcal 900 --at "yesterday 7pm"
geas health target food --kcal 2000 --protein 120   # daily targets; 0 takes one away
geas health target food                # show them

geas health add Gym --kind exercise --every 2d       # --unit kg for kilograms
geas log gym 30min Walk
geas log gym Row --min 10
geas log gym Squat 5@135 3x5@225 --note "felt strong"

geas health show food                  # a day at a time, each with its total
```

- **`--kind`:** `med` (the default), `sensor`, `food` or `exercise`.
- **Food:** after the log's name comes what you ate. `--kcal`, `--carbs`,
  `--protein` and `--fat` are each optional.
- **Exercise:** after the log's name comes the exercise, then any sets.
  A set is `reps@weight`, or `sets x reps` with or without a weight:
  `5@135`, `3x5@225`, `3x8`. A first word like `30min`, or `--min`, is how
  long it took.
- **Targets:** a day past its calorie, carb or fat target is marked
  `(over on carbs)`.
- **`--every`:** how often it's due: `12h`, `10d` or `2w`.
- **`--unit`** and **`--dose`:** what doses are measured in and the usual
  amount. With a unit, `geas health` totals amounts per day, and
  `--amount` on `geas log` logs a different one.
- **`--at`:** a time today (`8am`, `08:15`), `yesterday` and a time, or
  `YYYY-MM-DD` and a time. A time that hasn't happened yet is refused.
- Names match by id or name, ignoring case, or by how either starts if
  only one matches.

See [Health](Health).

## Sync

```sh
geas sync      # pull, merge and push now
```

## Where things are

- **Settings:** `~/.config/geas/config.yaml` (or `$XDG_CONFIG_HOME/geas`).
- **Local copy of your tasks:** `~/.local/share/geas/<owner>/<repo>`
  (or `$XDG_DATA_HOME/geas`).
- **Token:** the macOS Keychain, or the Secret Service via `secret-tool`
  on Linux. `GEAS_TOKEN` in the environment overrides it.
