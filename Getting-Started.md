# Getting Started

This page walks you through setting up xSchedule for the first time: choosing your show folder, checking it can see your controllers, building a playlist, scheduling it and adding a button. It assumes you have already sequenced your show in xLights and [installed xSchedule](Installation).

## What xSchedule needs from xLights

xSchedule does not sequence anything. It plays what xLights produces:

- **Your controllers and outputs** come from the **xlights_networks.xml** file in your xLights show folder. This is the file xLights writes when you set up controllers on its **Controllers** tab. xSchedule reads it as-is; to add or change a controller, do it in xLights and save there.
- **Your sequences** are the **.fseq** files xLights writes when you save (render) a sequence. Make sure each sequence is fully rendered and saved in xLights before you add it to xSchedule.
- **Audio and video** are the original media files your sequences use.

xSchedule keeps its own settings (playlists, schedules, buttons and options) in a file called **xlights.xschedule** in the same show folder.

## Step 1: Choose the show folder

The first time xSchedule starts, it uses xLights' show folder if xLights is installed on the same PC. Otherwise it asks you to pick one.

Look at the bottom left corner of the main window: it shows the show folder in use.

- If it is shown in **orange bold**, xSchedule's show folder is not the same as the one xLights last used. That may be on purpose. If it isn't, use **File > Switch to xLights Folder**.
- If it ends with **": Missing xlights_networks.xml"** in red, the folder has no controller setup. Either you picked the wrong folder, or you need to set up your controllers in xLights first.

To change folder at any time, use **File > Select Show Folder**. xSchedule remembers the folder you chose next time it starts.

## Step 2: Check xSchedule can see your controllers

Below the playlist tree, on the left, is a list of your controllers with a **Controller** and a **Failures** column. xSchedule pings each controller regularly. A rising failure count means it can't reach that controller over the network. Double-click a controller to open its web page in your browser.

Run **Tools > Check Schedule** once now. It writes a report and opens it in your text editor. The report lists problems such as a missing networks file, the network address xSchedule is sending from, inactive outputs, and two outputs sending to the same place. If your PC has more than one network connection (wired and wireless, for example), check the address it reports is the one your controllers are on. If it isn't, set **Force Local IP** in [Options](Options).

## Step 3: Create your first playlist

A **playlist** is an ordered list of **steps**. A typical step plays one song: its .fseq sequence plus its audio.

1. Click **Add** under the playlist tree (or **Edit > Add Playlist**).
2. The playlist editor opens. Type a **Name:** for the playlist, for example `Main Show`.
3. Click **Add FSEQ** and select one or more .fseq files. Each file becomes its own step. If the sequence was saved in xLights with its audio, the audio plays with it.
   - **Add FSEQ + Video** adds a sequence that also plays a video.
   - **Add Audio Only** adds a step that only plays a song, with no lights.
4. Drag steps to change their order. Select a step and use **Clone** or **Delete** as needed.
5. Click **Ok**.

The editor has two forms:

- **Play List - Simple** shows only the buttons above. It is what you get by default.
- **Play List** (the advanced editor) adds an **Add Item...** button, and right-clicking the tree gives you every kind of step and item: delays, all off, fades, text, commands and more. Right-click a playlist in the main window and choose **Add Advanced Playlist** or **Edit Advanced** to use it. If you always want the advanced editor, tick **Advanced Mode** in [Options](Options).

The advanced editor shows items whose file is missing (and their steps) in red, with "(missing file)" after the name.

See [Playlists](Playlists) and [Playlist Item Types](Playlist-Item-Types) for everything the editor can do.

### Try it

Select the playlist in the tree and click the **Play** button on the toolbar ("Play selected playlist"). The **Running playlist** tab lists the steps: the one playing is highlighted green and the next one yellow. The lights turn on while the playlist plays and off again when it stops (see [Main Window](Main-Window#the-toolbar) for the output button). Click **Stop** when you have seen enough.

## Step 4: Schedule the playlist

A **schedule** tells xSchedule when to play a playlist by itself.

1. Select the playlist in the tree and click **Schedule** (or right-click it and choose **Schedule**).
2. The **Schedule Playlist** dialog opens. Fill in:
   - **Name:** for example `Weeknights`.
   - **Start Date:** and **End Date:** for the season. Tick **Every year** if it should repeat each year. A start or end can also follow a holiday plus some days (**Or holiday:**).
   - **Days of Week:** tick the nights it should run.
   - **On Time:** and **Off Time:**. These can be clock times or sunrise, sunset, dawn or dusk. Set your **Location:** in [Options](Options) so these are worked out for your area.
   - **Loop** so the playlist repeats until the off time.
   - **At off time:** choose what happens at the off time. For example, **Stop gracefully (finish the current step)** lets the song that is playing finish.
3. **Next runs:** at the bottom shows when the schedule will next start. Check it looks right, then click **Ok**.

The schedule appears under its playlist in the tree, with its next start time in brackets.

Open the **Upcoming** tab to see when every schedule next runs, and the **Calendar** tab to see a month of nights at a glance. **Check Season...** on the Calendar tab looks for nights with no show, clashes and timing problems across the season.

See [Schedules](Schedules) for priorities, overlapping schedules, holidays and skip dates.

## Step 5: Add a button

Buttons sit along the bottom of the main window and on the [Web Interface](Web-Interface). Each one runs a command, for example to start a playlist or turn everything off.

1. Open **Edit > Options**.
2. Under **Buttons:** click **Add**.
3. In **Button Details**:
   - **Label:** the text on the button, for example `All Off`.
   - **Command:** pick a command from the list.
   - **Parameters:** fill in if the command needs one (such as which playlist).
   - **Hot Key:** optionally, a key that presses the button from the main window.
   - **Web Color:** the button's colour.
4. Click **Ok**, then **Ok** again to close Options.

See [Buttons](Buttons) and [Commands](Commands) for details.

## Step 6: Save

xSchedule does not save automatically. When there are unsaved changes, a save icon lights up on the toolbar ("Unsaved changes."). Click that icon or use **File > Save**.

Each save first keeps a copy of the previous version, so you can go back with **File > Restore from Backup...** (see [Backups](Backups)).

If you close xSchedule or change show folder with unsaved changes, it asks whether to save first.

## Before show night

- Leave xSchedule running. Schedules only start while it is open.
- Consider ticking **Keep computer screen on** (Windows) and unticking **Check for updates at startup** in [Options](Options), so the PC doesn't sleep and no prompt waits on screen.
- Look at the **Calendar** and **Upcoming** tabs to confirm what plays when.
- If something doesn't light up, see [Troubleshooting](Troubleshooting).
