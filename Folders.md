# Folders

A folder groups things that belong together: task lists, saved filters,
and the medications and sensors you track in Health. A *Diabetes* folder
might hold a list of errands, a filter for refills, and your insulin and
CGM sensor.

<img src="images/folders.png" alt="The sidebar with a Workbench folder holding the Pedals list and a Tayda orders filter, and a Diabetes folder holding two Health trackers, which Health shows under a Diabetes heading" width="800">

## Making a folder

Use the folder button beside **Lists** in the sidebar, next to the **+**
that adds a list, and give it a name.

You can also make one while moving something: **New folder…** is in the
Move to folder dialog.

## Putting things in a folder

Open the thing and choose **Move to folder** from its menu:

- **A list:** the ⋮ menu at the top right of the list.
- **A saved filter:** the ⋮ menu at the top right of the filter.
- **A medication or sensor:** open it from Health, then its ⋮ menu.

Pick a folder, or **No folder** to take it out again.

<img src="images/move-to-folder.png" alt="The Move to folder dialog listing Workbench and Diabetes, then New folder and No folder" width="800">

A thing is in one folder at a time, and folders don't go inside other
folders. The Inbox and tags can't be put in a folder.

## Where folders show

- **In the sidebar,** each folder is a section with its lists and filters.
  Click the folder's name to collapse or open it. If it holds Health
  trackers, a line like *2 in Health* takes you there.
- **In Health,** trackers are grouped under their folder's name, after
  the ones in no folder. Dragging a card reorders it within its folder.
- Lists and filters in no folder stay under **Lists** and **Filters**, as
  before.

## Renaming and deleting

The ⋮ beside a folder's name in the sidebar renames or deletes it.

**Deleting a folder doesn't delete what's in it.** Its lists, filters and
trackers go back to being in no folder.

## Sync

Folders sync like everything else. Which folder a thing is in is stored
with the thing itself, so filing a list on your phone and a filter on your
Mac never conflict.

## In the terminal

```sh
geas folders                        # each folder and what's in it
geas folders add Diabetes
geas folders put diabetes errands refills tracker:insulin
geas folders take refills           # back to no folder
geas folders rename diabetes Health
geas folders rm health              # what was in it stays
```

See [Command line](Command-Line#folders).
