# Schedules

A schedule tells xSchedule **when** to play a playlist on its own: which dates, which nights of the week, and between which times. Each schedule belongs to one playlist, and a playlist can have as many schedules as you like (for example "Weeknights", "Weekends" and "Christmas Eve").

This page covers creating and editing schedules, how xSchedule decides what plays when schedules overlap, and the tools that show you what your schedules will do: the **Upcoming** tab, the **Calendar** tab, **Check Season** and **Check Schedule**.

For building the playlists themselves see [Playlists](Playlists).

## Adding, editing and removing schedules

Schedules appear in the main window's playlist tree, underneath the playlist they play (see [Main Window](Main-Window)).

| To... | Do this |
|---|---|
| Add a schedule | Select a playlist and click **Schedule**, or right-click the playlist and choose **Schedule**. |
| Add a schedule for one particular night | On the **Calendar** tab, right-click the night and choose **Add a Schedule for This Night**, then the playlist. The new schedule starts with its start and end date set to that night. |
| Edit a schedule | Double-click it in the tree, or select it and click **Edit** (or right-click > **Edit**). You can also double-click its bar on the Calendar tab. |
| Copy a schedule | Select it and click **Clone**. |
| Delete a schedule | Select it and click **Delete** (or right-click > **Delete**). |

Like all show changes, schedules are kept in your show folder when you save (**File > Save**).

### What the tree shows

Each schedule in the tree has its state in square brackets after its name:

| Shown | Meaning |
|---|---|
| `[2026-12-12 17:30]` | Not on now; this is when it next starts. |
| `[NOW until 2026-12-11 22:00]` | On right now, and when it ends. |
| `[Stopped]` | On now, but its playlist was stopped. It will not start again tonight unless you restart it (see [Restarting a stopped schedule](#restarting-a-stopped-schedule)). |
| `[Never]` | It will not run again (disabled, or no matching nights left). |
| `[Done]` | A repeating schedule whose last firing for tonight has passed. |

## The Schedule Playlist dialog

Adding or editing a schedule opens the **Schedule Playlist** dialog. On a small screen the fields scroll, and **Ok** and **Cancel** always stay visible at the bottom. Nothing changes until you click **Ok**.

**Ok** is only available when the schedule has a name, at least one day of the week is ticked, and the start date is not after the end date (see the dates section below for the exceptions).

### Enabled and Name

| Field | What it does |
|---|---|
| **Enabled** | Untick to switch the schedule off without deleting it. A disabled schedule never starts. New schedules are enabled. |
| **Name:** | The schedule's name. Commands such as "Restart named schedule" and "Activate specified schedule" find schedules by this name, so give schedules different names. |

### Dates

| Field | What it does |
|---|---|
| **Start Date:** | The first night the schedule can run. |
| **Or holiday:** (under Start Date) | Instead of a fixed date, follow a holiday. Choose **(use the date)** to use the date above. |
| *days* (start) | Days after the holiday (or before it, if negative), from -100 to 100. Only available when a holiday is chosen. |
| **End Date:** | The last night the schedule can run. |
| **Or holiday:** (under End Date) | As for the start, but for the end of the season. |
| *days* (end) | Offset from the end holiday, -100 to 100. |
| **Every year** | Repeat the season every year. Only the month and day of the dates are used, so you don't need to change the schedule each year. |

New schedules run from 1 January 2017 to 1 January 2099, which in practice means "always".

**Holidays.** When you choose a holiday, the date field next to it changes to show that holiday's date (plus the offset), and the date is worked out again each year. For example, a start of **Thanksgiving (US, 4th Thu in Nov)** with **1** day and an end of **New Year's Day (Jan 1)** with **0** days, with **Every year** ticked, always runs from the day after Thanksgiving until New Year's Day, whatever the year.

The holidays offered come from the **Holidays:** setting in **Edit > Options** (see [Options](Options)):

- **Automatic** uses the country of your show's **Location:**.
- **All countries** lists every holiday xSchedule knows.
- Or pick one of Australia, Belgium, Canada, France, Germany, Ireland, New Zealand, South Africa, United Kingdom or United States.

Holidays that are not specific to one country (for example New Year's Day, Valentine's Day, St. Patrick's Day, Easter Sunday, Halloween, First Sunday of Advent, Christmas Eve, Christmas Day, New Year's Eve) are always offered. A holiday already used by a schedule stays in its list even if you later change country.

**Seasons over New Year.**

- With **Every year** ticked and a holiday at either end, the season may run past New Year (start in November, end in January) whatever years the date fields show.
- With **Every year** ticked and plain dates, set the end date in the following year (for example 25 Nov 2026 to 6 Jan 2027); the season then repeats every year across New Year.
- Without **Every year**, an end holiday that falls before the start is taken from the following year.

### Days of the week and every nth day

| Field | What it does |
|---|---|
| **Days of Week:** (M, Tu, W, Th, F, Sa, Su) | The nights the schedule may run. At least one must be ticked. |
| **Every nth day:** | Run only on every nth day (1 to 14). 1 means every day. |
| **Offset** | Which day of the cycle to run on (0 up to n-1). The date beside it shows the next date that matches. |

Every nth day counts days from 1 January of the year the season starts, and carries on through New Year, so a season from November to January keeps its pattern.

A schedule that runs past midnight belongs to the night it **started**. A Friday and Saturday schedule from 17:00 to 00:30 runs into early Saturday and early Sunday morning, not early Friday. The days of the week, every nth day and skip dates are all checked against the night the show started.

### Skip dates

**Skip dates:** lists nights the schedule does not run, even though they are inside its season. Pick a date with the date picker and click **Add**; select one or more dates and click **Remove** to take them off.

- Skipping a night also skips that night's hours after midnight.
- When **Every year** is ticked, only the month and day of a skip date are used, so the night is skipped every year.

Typical uses: a night you are away, a family party, or a night the local council asks for no show.

### On and off times

| Field | What it does |
|---|---|
| **On Time:** | When the schedule starts. Type a 24-hour time such as `19:30`, or one of `sunrise`, `sunset`, `dawn` or `dusk`. |
| **Off Time:** | When the schedule ends. Same choices as the on time. |
| **Offset Mins:** | Appears beside a sun-based time. Minutes after (or, if negative, before) that sun event, from -120 to 120. For example `sunset` with `-15` starts 15 minutes before sunset. |

- **Dawn** and **dusk** are civil twilight: when the sun is 6 degrees below the horizon. Dusk is a little after sunset and dawn a little before sunrise.
- Sun times are worked out each day for your show's location, set in **Edit > Options** (a city, or **Other location** with a latitude and longitude). If no location is known, sunrise and dawn are taken as 06:00 and sunset and dusk as 20:00.
- If the off time is earlier than the on time (for example 17:00 to 00:30) the schedule runs past midnight.
- If the on and off times are the same, the schedule runs all day (24 hours).

### Interrupting and stopping

| Field | What it does |
|---|---|
| **Gracefully interrupt any lower priority playing schedule** | When this schedule comes on while a lower priority schedule is playing, let the song (step) that is playing finish first, rather than cutting it off mid-song. |
| **At off time:** | What happens when the off time arrives. See below. |

The **At off time:** choices are:

| Choice | What happens at the off time |
|---|---|
| **Stop gracefully (finish the current step)** | The step that is playing finishes, then the playlist stops. This is the default. |
| **Hard stop** | The playlist stops immediately, even mid-song. |
| **Stop at the end of the playlist loop** | The playlist carries on to the end of its current pass, then stops. |

With **Stop gracefully** and **Stop at the end of the playlist loop**, a step set in the playlist to play once at the end (for example a "goodnight" sequence) still plays before the show stops.

### Refire frequency, looping and shuffle

| Field | What it does |
|---|---|
| **Refire frequency:** | **Fire once** (the default) starts the playlist once at the on time. The other choices (**Fire every 90 minutes**, **every hour**, **every 30 minutes**, **every 20 minutes**, **every 15 minutes**, **every 10 minutes**, **every 5 minutes**) start the playlist again at that interval, counted from the on time, for as long as the schedule is on. |
| **Loop** | Play the playlist again from the start when it reaches the end, until the off time. |
| **Max Loops:** | With **Loop** ticked, the most times to play the playlist (1 to 100). 0 means no limit: loop until the off time. |
| **Shuffle** | Play the playlist's steps in random order. |

A repeating schedule starts its playlist again at each interval only if the playlist has finished; it does not cut off a playlist that is still playing. **Loop** and **Max Loops:** are not available (and are cleared) when a refire frequency other than **Fire once** is chosen.

A common use for refiring: a short playlist (an announcement, or a "tune your radio" message) with a higher priority than the main show, set to **Fire every 30 minutes**. Every half hour it interrupts the main show, plays, and the main show then carries on.

### Priority

**Priority:** is a number from 1 to 20 (new schedules get 5). When more than one schedule is on at the same time, the one with the **higher** number plays. See [How overlapping schedules are resolved](#how-overlapping-schedules-are-resolved).

### Next runs

**Next runs:** shows the next three times the schedule will start, worked out from the settings in the dialog as you change them. It is a quick check that a holiday, offset, skip date or day of the week does what you meant. It shows **Not enabled** for a disabled schedule and **None in the next year** if it will not run within a year.

## How overlapping schedules are resolved

Several schedules can be "on" at once, for example a "Christmas Eve" schedule inside the main "Season" schedule. xSchedule handles this as follows:

1. Every schedule that is on gets its playlist ready, but only one plays: the one with the **highest priority**. The others wait, paused.
2. When the higher priority schedule ends (or its playlist finishes), the next highest one carries on from where it was paused.
3. If two overlapping schedules have the **same** priority, the one that started first plays and the other waits. It is best not to rely on this: give schedules that can overlap different priorities. The Calendar tab marks such nights with a red dot, and **Check Season** and **Check Schedule** both warn about it.
4. Normally a higher priority schedule takes over immediately. Tick **Gracefully interrupt any lower priority playing schedule** on the higher one to let the current song finish first.

Other things that play take precedence too:

- **Playing a playlist by hand** (the main window's play buttons, a [button](Buttons) or a [command](Commands) such as "Play specified playlist") plays over all schedules. The schedules wait and carry on when it finishes.
- **Queued songs** (added with the "Enqueue playlist step" command, for example by a jukebox page or the [Remote Falcon plugin](Remote-Falcon-Plugin)) play over schedules with priority **1 to 10**. A schedule with priority **11 to 20** plays over the queue, and queued songs wait until it ends.

### Starting late

If xSchedule is started (or a schedule is enabled) after its on time, a **Fire once** schedule starts straight away (a repeating schedule waits for its next interval). By default its playlist starts from the beginning. Tick **Late starting scheduled sequence uses time to determine start location** in **Edit > Options** to make it start partway through, as though it had started on time (see [Options](Options)).

### Restarting a stopped schedule

If you stop a scheduled playlist (for example with **Stop** or a "Stop all now" button), its schedule stays stopped until its off time; it does not start again by itself that night. To start it again:

- **Restart named schedule** restarts one schedule by name.
- **Restart playlist schedules** restarts the stopped schedules of one playlist.
- **Restart selected schedule** restarts the schedule selected in the tree.
- **Restart all schedules** forgets all running schedules and checks them again from scratch. The default "Reset All Schedules" button does this.

### Changing schedules from buttons, events or the web

These [commands](Commands#schedules) work with schedules:

- **Activate specified schedule** / **Deactivate specified schedule** enable or disable every schedule with that name. **Activate all schedules** / **Deactivate all schedules** do the same for all of them.
- **Add to the current schedule n minutes** extends the playing schedule's off time by that many minutes, for tonight only (the saved schedule is not changed). It can extend past midnight. The default "Add 10 Mins To Schedule" button uses it.

## Upcoming tab

The **Upcoming** tab (beside **Running playlist** in the main window) lists every schedule with what it is doing:

| Column | Shows |
|---|---|
| **When** | `Now until <end>` for a schedule that is on, the date and time it next starts, `Never`, or `-` for a disabled schedule. |
| **Schedule** | The schedule's name. |
| **Playlist** | The playlist it plays. |
| **Status** | `Playing`, `Waiting - lower priority` (on, but a higher priority schedule is playing), `Stopped`, `Next` (the next schedule to start), or `Disabled`. |

The list is sorted with what is playing first, then waiting, stopped, upcoming schedules in time order, and finally disabled schedules and those that will never run. The playing row is highlighted green, waiting rows yellow and stopped rows red; the next schedule is shown in blue and disabled ones in grey.

## Calendar tab

The **Calendar** tab shows a month of nights and which schedules start on each one.

### The controls

| Control | What it does |
|---|---|
| **<** / **>** | Previous / next month (also Page Up / Page Down). |
| **Today** | Go back to today. |
| *Month name* | The month shown. |
| **Show inactive** | Also show disabled schedules. |
| **Check Season...** | Check a range of nights for problems (see [Check Season](#check-season)). |

### Reading the calendar

Each night shows:

- The day of the month. Today is highlighted.
- The names of any holidays that night (for the holiday country chosen in Options).
- A **red dot** if two schedules with the same priority overlap that night.
- A coloured bar for each schedule that starts that night, labelled with its start time and name. Each schedule keeps its own colour.
  - A bar with a dashed outline is a schedule that will not play that night: disabled (only shown with **Show inactive** ticked), or skipped. A skipped night's name is crossed out.
  - If there is not room for all the bars, `+n more` shows how many are hidden.

Hover over a night or a bar for details: the time range, playlist and priority of each schedule, whether it is skipped or inactive, and any same-priority overlap. The line under the calendar summarises the selected night.

### Using the calendar

| Action | Result |
|---|---|
| Click a night | Select it. |
| Double-click a night (or press Enter) | Open the night: what plays, song by song. |
| Double-click a schedule's bar | Edit that schedule. |
| Right-click a night | **Open** the night, or **Add a Schedule for This Night** for one of your playlists. |
| Arrow keys | Move a day (left/right) or a week (up/down). |
| Home / End | First / last day of the month. |

### A night, step by step

Opening a night shows a window titled with the date. It works out what will play that night, step by step, from your schedules and the lengths of the steps in their playlists. It is a prediction: steps played in random order (Shuffle) are shown in playlist order. [Branch](Playlist-Item-Types#branch) steps are followed: the list shows the step the branch picks, and steps from a playlist it plays are marked "Branch: from playlist" and its name.

At the top are any **findings**, timing problems for the night:

| Finding | Meaning |
|---|---|
| *X* runs *m:ss* past its end time | The last step started before the off time runs on for a minute or more after it. |
| *X* starts *m:ss* late, waiting for the playing step to finish | A schedule set to gracefully interrupt waited a minute or more for the song playing to finish. |
| *X* stops at its end time with *m:ss* of the step left | A **Hard stop** cuts a song off. |
| Nothing plays for *m:ss* while *X* is on | The lights go dark for two minutes or more while a schedule is on (for example a non-looping playlist that ends early). |

The list below has the columns **Time**, **Until**, **Schedule**, **Playlist**, **Step** and **Note**. Gaps show as `(nothing playing)`. The **Note** explains anything unusual, such as `Interrupted by <schedule>`, `Resumes`, `Fires again`, `Last step`, `End time: finishing this step`, `End time: finishing the loop`, `After the end time`, `Runs past the end time`, `Stopped at the end time` or `Waited m:ss for the playing step to finish`.

If nothing plays, the list says why: `Skipped this night` for a schedule skipped that night, or `No schedule plays this night`. Very long nights show the first 2000 steps.

Select a row and click **Edit Schedule...** (or double-click the row) to change that step's schedule; the night is worked out again when you close the editor.

## Check Season

**Check Season...** on the Calendar tab checks a range of nights at once. The **From:** and **To:** dates start as three months from the night selected on the calendar; you can check up to 366 nights. Change the dates and click **Check** to run it again.

The results have the columns **Night**, **What**, **Schedule** and **Details**:

| What | Meaning |
|---|---|
| **Runs late**, **Starts late**, **Cut off**, **Goes dark** | The timing problems described above. There is one row per schedule and problem, showing on how many nights it happens and its worst night. |
| **Same priority** | Two schedules are on at the same time with the same priority. The one that starts first plays; the other waits. |
| **Skipped** | A night skipped by one of the schedule's skip dates. |
| **No show** | Nights with nothing on, between nights that do have a show: often a gap you didn't mean to leave. |

If there are no problems the list shows **Nothing found**.

Double-click a row (or select it and click **Open...**): for **Same priority** and **Skipped** rows this edits the schedule; for the other rows it opens that night on the calendar. The check runs again when you come back.

## Check Schedule

**Tools > Check Schedule** checks your whole show set-up, not just schedules, and opens the results as a text file. For schedules it warns when:

- More than one schedule has the same priority ("If these trigger at the same time then it is not certain which we will choose").
- Two schedules in the same playlist have the same name, so commands that use the schedule name may pick the wrong one.

It also checks networks, playlists, files, matrices and the web server; see [Troubleshooting](Troubleshooting).

## Schedules from the web and the API

The web interface and the API can read schedules and the calendar: the `GetPlayListSchedules`, `GetNextScheduledPlayList`, `GetCalendar` and `GetNightPlan` queries return the same information as the tree, the Calendar tab and a night's step-by-step plan. See [REST API](REST-API) and [Web Interface](Web-Interface).

## Tips

- Use **Every year** with holiday-based dates so your season moves with the calendar on its own.
- Give every schedule its own priority unless you are sure they can never overlap.
- After changing schedules, look at the **Calendar** tab and run **Check Season...** for the whole season.
- Use **Next runs:** in the dialog to check a change before clicking **Ok**.
- Use skip dates rather than disabling a schedule for single nights, so you don't forget to switch it back on.
