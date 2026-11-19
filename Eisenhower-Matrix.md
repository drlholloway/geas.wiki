# Eisenhower matrix

**Matrix** in the sidebar sorts your open tasks into four quadrants. Each
quadrant is one priority:

| Quadrant | Meaning | Priority |
|---|---|---|
| **Do** | Urgent and important | High |
| **Schedule** | Important, not urgent | Medium |
| **Delegate** | Urgent, not important | Low |
| **Drop** | Neither | None |

Due dates don't move tasks between quadrants, but a task close to its due
date is bold amber and an overdue one is red, so urgency still shows.

<img src="images/matrix-grid.png" alt="The matrix with all four quadrants on one screen" width="800">

## Moving a task

Drag it to another quadrant to set its priority. On a phone, press and
hold to start the drag. The quadrant you're over lights up.

You can also change priority from the task's sheet.

## Layout

The switch at the top right picks:

- **All four on one screen**, a 2×2 grid, or
- **One quadrant at a time**, as tabs with their counts.

It starts with the grid on a wide window and tabs on a narrow one, and
remembers your choice until you quit.

<img src="images/matrix-columns.png" alt="The matrix one quadrant at a time, with tabs and counts" width="620">
<img src="images/phone-matrix.png" alt="The four-box matrix on a phone" width="170">

## Filters

Above the quadrants:

- **List:** only one list's tasks.
- **Tag:** only tasks with that tag.
- **Undated:** turn off to leave out tasks with no due date.

## On your Android home screen

Geas has a home-screen widget with the four quadrants. Long-press an empty
spot on the home screen, choose **Widgets**, find **Geas** and add
**Eisenhower matrix**. Resize it as you like; each quadrant scrolls.

<img src="images/android-widget.png" alt="The matrix widget on an Android home screen: Do, Schedule, Delegate and Drop with their tasks and due dates" width="400"> <img src="images/android-widget-dark.png" alt="The same widget in dark mode" width="400">

- **Tick a checkbox** to finish the task. It disappears at once, and Geas
  finishes it and syncs in the background, even if the app isn't open.
  Offline, it goes out with the next sync.
- **Tap a task** to open it in Geas, or **a quadrant's title** to open
  the Matrix.
- Due-soon tasks are bold amber and overdue ones red, as in the app. The
  widget redraws every half hour, so the colors and labels like *Today*
  stay right even on days you don't open Geas.

The widget updates whenever Geas has synced, and Geas syncs in the
background about every half hour, so changes from your other devices show
up without opening it. See
[Sync and conflicts](Sync-and-Conflicts#when-the-app-syncs).

## In the terminal

`geas matrix` prints the same four quadrants; see
[Command line](Command-Line#matrix).
