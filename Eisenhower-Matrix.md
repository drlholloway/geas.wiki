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

## In the terminal

`geas matrix` prints the same four quadrants; see
[Command line](Command-Line#matrix).
