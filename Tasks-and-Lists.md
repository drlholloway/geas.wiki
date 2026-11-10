# Tasks and lists

## The sidebar

- **Inbox:** tasks not in any other list. New tasks land here.
- **Today:** overdue tasks and those due today, from every list, plus
  [packages arriving today](Orders-and-Packages).
- **Next 7 days:** overdue tasks and the coming week, a section per day.
- **Matrix** and **Orders:** see [Eisenhower matrix](Eisenhower-Matrix)
  and [Orders and packages](Orders-and-Packages).
- **Lists** and **Tags**, each with its count of open tasks.

On a phone (or a window narrower than 720 px) the sidebar is in the menu
at the top left.

<img src="images/phone-drawer.png" alt="The sidebar open as a menu on a phone" width="220">

The foot of the sidebar shows how the last sync went, a **Sync now**
button and **Settings**.

## Adding a task

Type in the field at the top of any task screen and press Enter. The new
task goes in that list, gets that tag, or (in Today) is due today.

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
- **Tags:** **Add tag** to type a new one or pick one used elsewhere (a
  leading `#` is dropped and spaces become dashes); the × on a tag removes
  it.
- **Checklist:** tick items, remove one with its ×, or type in **Add an
  item**.
- **Notes:** tap them to edit the whole body as Markdown. Lines like
  `- [ ] item` are the checklist.
- **Order:** see [Orders and packages](Orders-and-Packages).
- **Delete:** in the ⋮ menu, after a confirm.

## Lists

- **Add:** the **+** beside *Lists* in the sidebar. Give it a name and
  pick a color.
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
