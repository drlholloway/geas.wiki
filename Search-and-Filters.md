# Search and filters

**Search** in the sidebar finds tasks as you type. A search you use often
can be saved as a **filter**, which gets its own entry in the sidebar on
every device.

<img src="images/search.png" alt="The Search view with the query order ^pedals is:all, one matching task, and a saved filter called Errands in the sidebar" width="800">

## What you can type

Put any of these on one line, in any order. A task has to match all of
them.

| Type | Finds tasks |
|---|---|
| `luthier` | with that word in the title or the notes, in any case |
| `#errands` | with that tag |
| `^pedals` | in that list, by its name or id; use `-` for a space (`^home-repairs`) |
| `!high` | with that priority: `!high`, `!med`, `!low` or `!none` |
| `due:today` | due today or overdue |
| `due:week` | due in the next 7 days or overdue |
| `due:overdue` | overdue |
| `due:none` | with no due date |
| `due:any` | with a due date |
| `is:done` | that are finished, instead of open ones |
| `is:all` | open or finished |

- Several words must all be there: `order hinge` finds tasks with both.
- Several tags, or several lists, find tasks with **any** of them:
  `#tayda #errands`.
- A `^list` that doesn't exist finds nothing, so a typo doesn't quietly
  show you everything.
- Open tasks come first, in the usual order (by due date, then priority);
  finished ones follow, newest first.

## Saved filters

With something typed, the bookmark button at the top right saves the
search as a filter. Give it a name and it appears under **Filters** in the
sidebar with a count of what it matches.

<img src="images/filter.png" alt="A saved filter called Errands showing its two tasks" width="800">

Open a filter to see its tasks. To change it, edit the query in its
search field and choose **Update filter**. Its ⋮ menu renames or deletes
it, or moves it into a [folder](Folders).

Filters are stored in your data repo, so they sync like everything else.

## In the terminal

```sh
geas find order "#tayda" due:week       # search
geas find --save "Tayda orders" "#tayda" order
geas find -f "tayda orders"             # run a saved filter
geas filters                            # list them, with counts
geas filters rm tayda-orders
```

Quote words that start with `#` or `^`, or your shell may read them
itself. See [Command line](Command-Line#search-and-filters).
