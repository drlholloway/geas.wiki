# Health

The **Health** view logs each time you take a medication or replace a
sensor, such as a CGM sensor, and shows how often you do. Logging is one
tap; the history and the numbers come from that. It also keeps a
[food log](#food-log) and an [exercise log](#exercise-log).

<img src="images/health.png" alt="The Health view: a Metformin card with doses a day and a bar for each of the last 14 days, and a CGM sensor card on day 5 of 10" width="800">

## Tracking something

Choose **Track something** (or the **+** button once you have some), then:

- **Name:** what you call it, like *Metformin* or *CGM sensor*.
- **Medication or Sensor:** a medication is taken once or more a day, so
  Geas counts doses a day. A sensor is replaced every several days, so
  Geas counts how long each one lasted. **Food log** and **Exercise log**
  are filled in each time; see [Food log](#food-log) and
  [Exercise log](#exercise-log).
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

## Food log

A food log records what you eat, with its calories, carbs, protein and
fat. Choose **Track something**, name it (like *Food*) and pick **Food
log**. You can keep more than one.

<img src="images/health-logs.png" alt="The Health view with a Food card showing today against its targets and a bar of calories for each day, and a Gym card with this week's minutes, sets and weight lifted" width="800">

**Log** on the card, or **Log food** on the log's own screen, asks:

- **What:** what you ate. Start typing something you've logged before and
  Geas offers it; picking it fills in the numbers it had last time.
- **Calories, Carbs, Protein, Fat:** each optional. Leave out what you
  don't know or don't track.
- **Another time:** for something you ate earlier. Otherwise it's logged
  now.

<img src="images/health-food-log.png" alt="Log food: typing Oat offers Oatmeal with berries from an earlier day" width="800">

The card shows today's totals, the average day this week and a bar of
calories for each of the last 14 days. **A day this week** averages over
the days you logged something, so a day you skipped doesn't count as a
day of eating nothing.

Tap the card for the whole log: every day with its total, newest first.
Tap an entry to change it, or **×** to remove it.

<img src="images/health-food.png" alt="A food log's screen: a bar for calories, carbs, protein and fat against the daily targets, calories for each of the last 30 days, and each day's entries under its total" width="800">

### Daily targets

**⋮ → Edit** on a food log has a daily target for calories, carbs,
protein and fat. Each is optional; set only the ones you care about.

- Today then reads against them: *770 of 2000 kcal · 72 of 250 g carbs*.
- The log's screen shows a bar for each, with how much is left or how
  far over.
- Each earlier day's total reads against them too. They're compared
  with the targets you have now, so changing a target changes how past
  days read.
- **Going over on calories, carbs or fat is flagged** in amber: on the
  bar, on the card (*Over on carbs today*) and under an earlier day's
  total. More protein than planned isn't flagged.

Empty every target to take them away.

## Exercise log

An exercise log records activities and how long they took, and strength
exercises with their sets. Choose **Track something**, name it (like
*Gym*) and pick **Exercise log**. Then:

- **Exercise every** (optional): how often you mean to, like `2d`. Geas
  then shows when the next is due and can [remind you](Reminders).
- **Weights in:** `lb` or `kg`.

**Log** on the card, or **Log exercise** on the log's own screen, asks:

- **Exercise:** what you did, like *Walk* or *Squat*. An exercise you've
  logged before is offered as you type, and picking it starts from the
  minutes and sets it had last time.
- **Minutes** (optional): how long it took.
- **Add a set:** for strength work, a row for each set with its **Reps**
  and **Weight**. A new row starts as a copy of the one above. Leave the
  weight empty for bodyweight exercises.

<img src="images/phone-exercise-log.png" alt="Log exercise on a phone: Squat, 20 minutes, and four sets with reps and weight in pounds" width="260">

One entry is one activity or one exercise, so a workout is several
entries on the same day.

The card shows today and this week: days you exercised, minutes, sets
and the weight lifted (reps times weight, added up). The bars are minutes
a day; if you only log sets, they count exercises instead.

<img src="images/health-exercise.png" alt="An exercise log's screen: this week's totals, minutes for each of the last 30 days, and each day's exercises with their sets" width="800">

On the log's screen each day has its total, and each exercise its sets,
written like *5 @ 135 lb · 3×5 @ 225 lb*: one set of 5 at 135, then three
sets of 5 at 225. **New best** marks an entry that lifts more than any
earlier one of the same exercise. Tap an entry to change it, or **×** to
remove it.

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
- Food and exercise logs aren't on the widget, since logging one takes
  more than a tap.

## Sync

Health syncs like tasks do. Times logged on two devices before they sync
are all kept; a dose logged on your phone and one on your Mac never
conflict.

## In the terminal

`geas health` and `geas log` (or `geas take`), for food and exercise
logs too; see
[Command line](Command-Line#health).

## The files

Each thing you track is one file, `trackers/<id>.md`, in your data repo;
see [The data repo](Data-Repo#a-tracker-file).
