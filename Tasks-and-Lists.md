# Tasks and lists

## The sidebar

- **Inbox:** tasks not in any other list. New tasks land here.
- **Today:** overdue tasks and those due today, from every list, plus
  [packages arriving today](Orders-and-Packages).
- **Next 7 days:** overdue tasks and the coming week, a section per day.
- **Matrix**, **Orders** and **Health:** see
  [Eisenhower matrix](Eisenhower-Matrix),
  [Orders and packages](Orders-and-Packages) and [Health](Health).
- **Search** and your saved **Filters:** see
  [Search and filters](Search-and-Filters).
- **[Folders](Folders)**, if you've made any, each with the lists and
  filters you've put in it.
- **Lists** and **Tags**, each with its count of open tasks.

On a phone (or a window narrower than 720 px) the sidebar is in the menu
at the top left.

<img src="images/phone-drawer.png" alt="The sidebar open as a menu on a phone" width="220">

The foot of the sidebar shows how the last sync went, a **Sync now**
button and **Settings**.

## Adding a task

Type in the field at the top of any task screen and press Enter. The new
task goes in that list, gets that tag, or (in Today) is due today.

### Quick add

You can set more as you type:

| Type | To |
|---|---|
| `#tayda` | add a tag |
| `^pedals` | put it in that list, by name or id (`-` for a space) |
| `!high` | set the priority: `!high`, `!med`, `!low`, or `!!!`, `!!`, `!` |
| a date at the end | set when it's due |

So `Order diodes #tayda ^pedals !high fri 5pm` adds *Order diodes* to
Pedals, tagged, high priority, due Friday at 17:00.

- **The date has to be the last thing on the line** (tags, lists and
  priorities don't count). It can be `today`, `tomorrow`, a weekday, or
  `2026-12-01`, optionally with a time (`fri 5pm`, `tomorrow 17:00`), or
  a time alone for today. A date in the middle, as in *Plan tomorrow with
  Sam*, stays in the title.
- What you type wins over what the screen would give the task: `^home`
  typed in Pedals files it in Home.
- Anything Geas doesn't recognize stays in the title, such as a `^` with
  no list of that name.

## Task screens

Open tasks are grouped into **Overdue**, **Today**, **Upcoming** and
**No date**, sorted by due date, then priority, then age. Done tasks are
under a collapsed **Completed** section.

Each row shows the checkbox (outlined in the priority's color: red high,
amber medium, blue low), the title, and then the due date, list, tags,
checklist progress and any order. A task due within two days has a bold
amber title; an overdue one is red. (The two days can be changed; see
[The data repo](Data-Repo#settings).)

<img src="images/today.png" alt="Today: an overdue task in red, tasks due today in amber, and a package arriving" width="800">

## Editing a task

Tap a task to open its sheet. Everything saves as you change it.

<img src="images/task-sheet.png" alt="A task sheet with list, due date, priority and tag chips, a checklist and notes" width="800">

- **Title:** edit it in place.
- **List** and **priority:** tap the chip and pick from the menu.
- **Due date:** Today, Tomorrow or **Pick a date…**; **Add a time…** or
  **Remove the time**; **No date**. Changing the day keeps the time. Times
  are in this device's time zone.
- **Repeat:** see [Recurring tasks](#recurring-tasks).
- **Tags:** **Add tag** to type a new one or pick one used elsewhere (a
  leading `#` is dropped and spaces become dashes); the × on a tag removes
  it.
- **Checklist:** tick items, remove one with its ×, or type in **Add an
  item**.
- **Notes:** tap them to edit the whole body as Markdown. Lines like
  `- [ ] item` are the checklist.
- **Order:** see [Orders and packages](Orders-and-Packages).
- **Delete:** in the ⋮ menu, after a confirm.

## Recurring tasks

Tap **Repeat** in a task's sheet and choose how often: every day, every
weekday, every week, every 2 weeks, every month, every 3 months or every
year. **Other…** takes anything else, typed like `10d`, `6 weeks` or
`2 months`. **Don't repeat** turns it off.

<img src="images/repeat-menu.png" alt="The Repeat menu on a task sheet: every day, every weekday, every week and so on" width="800">

When you finish a repeating task, Geas marks it done and adds the next
one: the same title, list, tags, priority and notes, with its checklist
unticked.

- **When the next one is due:** on the next date after today, counted
  from the old due date. A weekly task due Wednesday is next due the
  following Wednesday, even if you finish it on Friday; and one you're
  three weeks late on skips ahead to the next one still to come.
- A task with no due date counts from today.
- A due time is kept.
- Monthly tasks stay within the month: one due January 31 is next due on
  the last day of February.
- The finished one stays under Completed as a record.

**Changed your mind?** Untick the finished one and Geas removes the next
one it added, as long as you haven't renamed or finished that one.

## Sorting a list by hand

A list normally groups its tasks by due date. To put them in your own
order, open the list's ⋮ menu and choose **Sort by hand**. The list
becomes one flat list; drag a task by the handle on its left to move it.

- New tasks go on top.
- Tasks that were in the list before you switched start out below, in
  their due-date order, until you move them.
- **Sort by due date** in the same menu switches back. Your order is kept
  for the next time.
- The order syncs to your other devices. Moving one task usually changes
  only that task's file.

Only lists can be sorted by hand; Today, Next 7 days and tags stay in
due-date order.

## Lists

- **Add:** the **+** beside *Lists* in the sidebar. Give it a name and
  pick a color.
- **Move to folder:** in the list's ⋮ menu; see [Folders](Folders).
- **Edit or delete:** open the list and use the ⋮ menu at the top right.
  Deleting moves its tasks to the Inbox. The Inbox can be renamed or
  recolored but not deleted.

<img src="images/new-list.png" alt="The New list dialog with a name and a row of colors" width="390"> <img src="images/list-menu.png" alt="A list's menu with Edit list and Delete list" width="390">

## Tags

Tags come from the tasks; there's nothing to create. Open a tag from the
sidebar and use its ⋮ menu to **rename** it on every task that has it, or
**remove** it from all of them (the tasks stay). Tags match regardless of
case.

## Completed tasks

Checking a task moves it to Completed. Thirty days after completion its
file moves to `archive/` in the data repo; it's still there if you need
it, and unchecking it brings it back.
