# <img src="images/icon.png" width="48" align="absmiddle"> Geas

Geas is a personal task manager in the spirit of TickTick. There is no Geas
server and no Geas account: your tasks are plain Markdown files in a
**private GitHub repository you own**, and every device syncs with it
through GitHub's API.

**Platforms:** Android, macOS (Apple silicon) and Linux (x86-64), plus a
`geas` command-line tool for macOS and Linux.

> In Irish myth, a *geas* is a binding obligation: something you must do,
> or must never do, with ruin following if you break it.

<img src="images/inbox.png" alt="The Inbox on a Mac, with the sidebar of views, lists and tags" width="620">
<img src="images/phone-inbox.png" alt="The Inbox on a phone" width="170">

## What it does

- **Tasks** with lists, tags, due dates (with an optional time),
  priorities, checklists and notes. Inbox, Today and Next 7 days views.
- **An Eisenhower matrix**: Do, Schedule, Delegate and Drop. Drag a task
  to another quadrant to change its priority.
- **Due-date warnings**: tasks due within two days are bold amber, overdue
  ones red, everywhere.
- **A home-screen widget on Android** with the four quadrants: tick tasks
  off without opening the app.
- **Order and package tracking**: vendor, order number and status on a
  task, packages with their carrier and a link to its tracking page, and
  packages arriving today in Today.
- **Health tracking**: log each medication dose and CGM sensor change
  with one tap, and see doses or amounts a day, days of wear and when
  the next is due. On Android, a second home-screen widget logs one
  without opening the app.
- **A food log and an exercise log** in Health: what you ate with its
  calories, carbs, protein and fat against daily targets, and activities
  and strength sets with each day's totals.
- **Recurring tasks** that come back when you finish them, and **quick
  add**: `Order diodes #tayda ^pedals !high fri 5pm`.
- **Folders** that group lists, saved filters and Health trackers, and
  can go inside each other.
- **Search and saved filters**: find tasks by words, tag, list, priority
  and due date, and keep a search in the sidebar.
- **Reminders**: a notification when a task is due, or a medication or
  sensor is due again. Tap one and it clears on your other devices too.
- **Sync with a real merge**: edits on two devices combine field by field.
  When both change the same thing, the newer change wins and the other is
  set aside for you to look at.

## Start here

1. [Installation](Installation): Android, macOS, Linux and the CLI
2. [Setting up](Setting-Up): your tasks repo, a token for each device
3. [Tasks and lists](Tasks-and-Lists): adding, editing, lists and tags
4. [Eisenhower matrix](Eisenhower-Matrix)
5. [Orders and packages](Orders-and-Packages)
6. [Health](Health): medications, sensors, food and exercise
7. [Folders](Folders)
8. [Search and filters](Search-and-Filters)
9. [Reminders](Reminders)
10. [Sync and conflicts](Sync-and-Conflicts)
11. [Command line](Command-Line): every `geas` command
12. [The data repo](Data-Repo): the files, editing them by hand, settings
13. [Troubleshooting](Troubleshooting)
14. [Building from source](Building-from-Source)

## Downloads

Builds are on the [Releases page](https://github.com/drlholloway/geas/releases).
Each release's notes are also in the
[changelog](https://github.com/drlholloway/geas/blob/main/CHANGELOG.md).

- **0.7.0** adds a food log with daily targets and an exercise log to
  Health, and opens YunExpress `YT…` tracking numbers on yuntrack.com.
  Update every device before starting a food or exercise log: 0.6.0
  shows one as a medication.
- **0.6.0** adds lists sorted by hand, folders inside folders, syncing
  while closed on macOS and Linux, a time of your choosing for reminders,
  and reminders that clear on every device when you tap one. Update
  every device together.
- **0.5.0** adds folders that group lists, saved filters and Health
  trackers, and recognizes Amazon tracking numbers. Update every device
  together: 0.4.0 ignores folders and can't read a task with an Amazon
  package.
- **0.4.0** adds recurring tasks, quick add, search and saved filters,
  reminders, dose amounts and a Health widget, and syncing on its own:
  in the background on Android, and on a timer while Geas is open
  everywhere. Update every device together: 0.3.0 ignores a task's
  repeat, so a repeating task finished there doesn't come back.
- **0.3.0** adds the Health view for medications and sensors, and
  recognizes international postal and YunExpress tracking numbers. Update
  every device before adding a `YT…` package: 0.2.0 can't read a task
  that has one.
- **0.2.0** adds the Android home-screen widget for the matrix, About in
  Settings, and a new icon.
- **0.1.0** is the first release: the app on Android, macOS and Linux, and
  the CLI.

## Support

In the app, **Settings → About** has the version, a link back to this
wiki, and the source code. Bugs and ideas go in
[Issues](https://github.com/drlholloway/geas/issues).

Geas is free. If it keeps you on top of things, consider
[buying me a coffee](https://buymeacoffee.com/drlholloway).

<img src="images/about.png" alt="Settings, About: the Geas version, Help, Buy me a coffee and Source code" width="640">
