# Reminders

Geas can notify you when a task is due, and when a medication or sensor
in [Health](Health) is due again.

## Turning them on

Reminders are off until you turn them on, and the setting is **per
device**: in **Settings**, switch on **Remind me**. The first time, your
phone or Mac asks whether Geas may show notifications. If you say no,
the switch stays off; allow notifications for Geas in the system's
settings and try again.

## What you're reminded of

| | When |
|---|---|
| A task with a due time | at that time |
| A task with a due date but no time | at 9:00 that day, or the time you choose |
| A medication or sensor with **Take every** or **Replace every** set | when the next one is due, counted from the last time you logged it |

- Only open tasks are announced, and each only once. Something already
  overdue when you turn reminders on isn't announced.
- Finishing or deleting a task cancels its reminder. Logging a dose moves
  that medication's reminder to the next one.
- Geas sets reminders again whenever your tasks change, including when a
  sync brings changes from another device.
- Geas keeps the next 48 reminders set; later ones are added as those
  pass.

To change the 9:00, use **Settings → Tasks with no time** (shown once
Remind me is on) and pick a time. Like the switch, it's per device.

## Tapping a reminder

Tapping a reminder opens what it's about, the task or the medication, and
**dismisses it on your other devices too**: each one takes its copy of the
notification down the next time it syncs.

A reminder is also cleared everywhere when you deal with the thing itself:
finish the task, or log the dose or the sensor change.

Swiping a notification away only clears it on that device. Phones and
computers don't tell apps about a swipe, so Geas can't pass it on.

## On each platform

- **Android:** reminders arrive whether or not Geas is open. They can be
  a few minutes late: Android delivers them when it next wakes, which
  saves battery and avoids asking for the alarm permission. Some phone
  makers (Xiaomi, Huawei and others) stop background apps aggressively;
  if reminders don't arrive, exempt Geas from battery optimization.
- **macOS:** reminders arrive whether or not Geas is open.
- **Linux:** reminders arrive whether or not Geas is open, as long as
  you're logged in to your desktop: Geas asks systemd to start it briefly
  when the next one is due. Without systemd they show only while Geas is
  open. Notifications already on screen can't be cleared from another
  device on Linux.

## Each device is separate

Every device with reminders on notifies you on its own, so the same task
can announce itself on your phone and your Mac. Turn reminders on only
where you want them. Tapping one, as above, clears it on the others.

A change made on another device reaches this one's reminders when this
device next syncs. On Android that happens in the background; see
[Sync and conflicts](Sync-and-Conflicts#when-the-app-syncs).
