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

A thing is in one folder at a time. The Inbox and tags can't be put in a
folder.

## Folders inside folders

A folder can go inside another: choose **Move into folder** from the ⋮
beside its name in the sidebar and pick the folder it belongs in, or
**Top level** to bring it back out. A folder can't go inside itself or
anything inside it.

In the sidebar, a folder's contents are indented under it, and closing a
folder hides everything inside. In Health, a nested folder's heading shows
the whole path, like *Medical / Diabetes*.

## Where folders show

- **In the sidebar,** each folder is a section with its lists and filters.
  Click the folder's name to collapse or open it; Geas remembers which
  are closed on this device. If it holds Health
  trackers, a line like *2 in Health* takes you there.
- **In Health,** trackers are grouped under their folder's name, after
  the ones in no folder. Dragging a card reorders it within its folder.
- Lists and filters in no folder stay under **Lists** and **Filters**, as
  before.

## Reordering folders

Choose **Reorder folders** from a folder's ⋮ menu. It lists that folder
and the ones beside it at the same level; drag them into order by the
handle on the right, then **Done**.

## Renaming and deleting

The ⋮ beside a folder's name in the sidebar renames or deletes it.

**Deleting a folder doesn't delete what's in it.** Its lists, filters,
trackers and any folders inside it move up one level: into the folder it
was in, or to no folder if it was at the top.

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
geas folders nest diabetes medical    # put one folder inside another
geas folders unnest diabetes          # back to the top level
geas folders move medical 1           # first among its neighbors
geas folders rm health              # what was in it stays
```

See [Command line](Command-Line#folders).
