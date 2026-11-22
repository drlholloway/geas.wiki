# Health

The **Health** view logs each time you take a medication or replace a
sensor, such as a CGM sensor, and shows how often you do. Logging is one
tap; the history and the numbers come from that.

<img src="images/health.png" alt="The Health view: a Metformin card with doses a day and a bar for each of the last 14 days, and a CGM sensor card on day 5 of 10" width="800">

## Tracking something

Choose **Track something** (or the **+** button once you have some), then:

- **Name:** what you call it, like *Metformin* or *CGM sensor*.
- **Medication or Sensor:** a medication is taken once or more a day, so
  Geas counts doses a day. A sensor is replaced every several days, so
  Geas counts how long each one lasted.
- **Take every / Replace every** (optional): how often it's meant to
  happen, like `12h`, `10d` or `2w`. With this set, Geas shows when the
  next one is due, and can [remind you](Reminders).
- **Usual dose** and **Unit** (optional, medications): what a dose is,
  like `500` and `mg`. See [Dose amounts](#dose-amounts).

## Logging

Each card has a **Take** or **Replace** button that logs the time now. A
bar at the bottom of the window confirms it, with **Undo** if you tapped
by mistake.

To log something you forgot to log at the time, open the card and choose
**Log an earlier time**, then pick the day and the time.

## Dose amounts

Give a medication a **Unit** (one word: `mg`, `units`, `ml`) and a
**Usual dose**, and each time you log it carries an amount.

- **Take** logs the usual dose.
- On the medication's own screen, **A different amount** logs another
  amount this once.
- The card and the chart then show **how much**, not how many times:
  *1000 mg today · 857.1 mg a day this week*, and each bar is that day's
  total.
- The history shows each entry's amount.

A unit without a usual dose works too: **Take** then logs the time with
no amount, and **A different amount** logs one.

## What a card shows

| | Medication | Sensor |
|---|---|---|
| Last time | *Taken 3 h 55 min ago · Today 08:05* | *Replaced 4.1 days ago · Nov 4 09:05* |
| How often | *1 today · 1.6 a day this week · 1.7 a day over 30 days* | *Day 5 of 10 · lasts 9.7 days on average* |
| Next | *Next due Today 20:05* | *Next due Sat 09:05* |
| Chart | a bar for each of the last 14 days | none on the card |

- **A day this week** and **over 30 days** are doses divided by days. If
  you started tracking fewer days ago than that, Geas divides by the days
  since the first dose, so a new medication isn't understated.
- **Day 5 of 10** counts the day you replaced the sensor as day 1, and
  needs **Replace every** set in whole days.
- **Lasts … on average** is the average time between your latest
  replacements (up to the last ten).
- **Next due** needs **Take every** or **Replace every**. Once that time
  passes, the line turns amber and reads *Due since …*, and **Health** in
  the sidebar shows a count of what's due.
- Hover over a bar, or press and hold it on a phone, for that day's count.

## One tracker's history

Tap a card to open it.

<img src="images/health-tracker.png" alt="Metformin's own screen: totals, Take now and Log an earlier time, a bar for each of the last 30 days, and every dose with the time since the one before" width="800">

- **A bar for each recent day:** the last 30 days for a medication, the
  last 90 for a sensor.
- **History:** every time logged, newest first, with how long after the
  one before it. **×** removes one.
- **⋮ → Edit** changes the name, kind or how often it's due.
- **⋮ → Stop tracking** deletes it and its whole log, on every device.

## Reordering

Drag a card by the handle on its left edge to move it. Trackers you've
put in a [folder](Folders) are grouped under its name, and a card moves
within its own folder. The order syncs to
your other devices. The handle appears once you track two things.

<img src="images/phone-health.png" alt="The Health view on a phone" width="260">

## On your Android home screen

Geas has a second home-screen widget for Health. Long-press an empty spot
on the home screen, choose **Widgets**, find **Geas** and add **Health**.

<img src="images/android-health-widget.png" alt="The Health widget: Metformin taken today at 03:30 and next due at 15:30 with a Take button, and a CGM sensor with a Replace button" width="400">

- Each row shows when it was last logged and when it's next due. Once
  that passes, the line turns amber and reads *Due since …*.
- **Take** or **Replace** logs it now, with the usual dose if it has one.
  Geas logs it and syncs in the background, even if the app isn't open.
- **For two minutes afterward the button reads Undo**, which takes that
  log back, in case the tap was a slip. An Undo button left on screen
  after that does nothing but turn back into Take.
- Tap a row, or the title, to open Health in Geas.

## Sync

Health syncs like tasks do. Times logged on two devices before they sync
are all kept; a dose logged on your phone and one on your Mac never
conflict.

## In the terminal

`geas health` and `geas log` (or `geas take`); see
[Command line](Command-Line#health).

## The files

Each thing you track is one file, `trackers/<id>.md`, in your data repo;
see [The data repo](Data-Repo#a-tracker-file).
