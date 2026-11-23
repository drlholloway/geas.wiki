# Sync and conflicts

## When the app syncs

- when it starts,
- when it comes back to the foreground,
- about 5 seconds after you change something (several quick edits go out
  as one commit), and
- when you click **Sync now** at the foot of the sidebar, and
- on its own every 30 minutes while it's open.

It also syncs **while it's closed**, about that often, so your
[reminders](Reminders) and the home-screen widgets keep up with your
other devices:

- **Android:** whenever there's a network. Android chooses the exact
  moment and may put a sync off to save battery.
- **macOS** (13 or later): macOS starts Geas briefly, with no window,
  every 15 minutes, and Geas syncs if your interval has passed. It's
  listed under **Login Items & Extensions** in System Settings, where it
  can also be turned off.
- **Linux:** a systemd user timer, `geas-sync.timer`, starts Geas briefly
  with no window. It runs while you're logged in to your desktop.

**Settings → Sync on its own** turns all of this off, or changes how
often, from every 15 minutes to every 4 hours. The setting is per device.

On macOS, after installing a new version of Geas you may be asked once to
let it use its token from the Keychain. Choose **Always Allow**; until you
do, the syncs in the background can't run.

The CLI syncs before and after every command.

Edits are saved on the device first, so nothing is lost offline. The
sidebar then says **Offline**, and the changes go out with the next sync.

## How merging works

Sync never does a textual git merge. Geas compares each task with the
version from the last sync and with what's on GitHub:

- **Changed on one side:** that side wins.
- **Different fields changed on each side:** both changes are kept. Change
  the due date on your phone and the title on your Mac, and you get both.
- **The notes changed on both sides:** merged line by line, like git;
  edits to different lines combine.
- **The same field changed on both sides to different values:** a
  conflict. The version with the newer edit wins and the other is set
  aside.
- **Edited on one device, deleted on the other:** the edited version is
  kept and flagged.
- **[Health](Health) logs:** times logged on two devices are all kept,
  so logging never conflicts.

## The Conflicts view

<img src="images/sync-conflict.png" alt="The sidebar foot saying Sync kept one side of 1 conflict. Review" width="640">

When sync sets something aside, the foot of the sidebar says *Sync kept
one side of 1 conflict. Review* (also in Settings). The Conflicts view
shows, for each one:

- what collided (*Both changed the title. Sync kept this device's
  version.*),
- for each colliding field, the value **Now** and the value **Set aside**,
  and **Show set-aside version** for the whole file.

Then choose:

- **Keep this:** what sync kept stays; the conflict is dismissed.
- **Use set-aside version:** the other version becomes current (and syncs).
  For an edit that won over a deletion, this is **Delete it after all**.

<img src="images/conflicts.png" alt="The Conflicts view: both changed the title, with the Now and Set aside values and the three buttons" width="800">

The CLI reports conflicts as it syncs; the set-aside versions are saved in
`conflicts.json` in the local copy.

## Sync errors

The sidebar shows **Sync failed** with the reason on hover, and Settings
says what to do. A rejected or expired token needs replacing:
**Settings → GitHub token → Replace**. See
[Troubleshooting](Troubleshooting).
