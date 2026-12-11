# FAQ

## General

### What does xSchedule do?

xSchedule plays your light show. It takes the sequences you created in xLights (.fseq files) along with their music and video, organises them into [playlists](Playlists), plays them at the times you set in [schedules](Schedules), and sends the data to your controllers. It also has a [web interface](Web-Interface) for phones, [buttons](Buttons), [events](Events) that react to outside triggers, and [plugins](Plugins) such as Remote Falcon.

### Which computers does it run on?

Windows 10 or newer, and Linux (Ubuntu 24.04 or newer) as an AppImage for Intel/AMD PCs or ARM boards such as a Raspberry Pi 5. Older Linux releases such as Debian 12 are not supported. See [Installation](Installation).

### Do I need xLights installed on the show PC?

No. xSchedule needs your show folder (with the **xlights_networks.xml** controller setup and your rendered .fseq files) and your media, but not the xLights program. The xSchedule installer includes the controller definitions it needs.

You do need xLights somewhere to create sequences and set up controllers.

### Can xLights and xSchedule run at the same time?

Yes, but only one of them should send to the lights at a time. If both do, the lights flicker. Turn output off in xLights while xSchedule is playing, or turn xSchedule's output to manual off while you test in xLights (see [Main Window](Main-Window#the-output-to-lights-button)).

### Where are my playlists and schedules saved?

In **xlights.xschedule** in your show folder, along with your buttons, events, options and output processing. A few per-computer settings live elsewhere (see [Troubleshooting](Troubleshooting#where-xschedule-keeps-its-settings)).

### Does xSchedule save automatically?

No. Use **File > Save** or click the save icon on the toolbar when it shows **Unsaved changes**. xSchedule asks before closing or changing show folder if there are unsaved changes. Each save keeps a backup of the previous version (see [Backups](Backups)).

### I deleted a playlist by mistake. Can I get it back?

If you haven't saved since, close xSchedule and answer No to saving. If you have saved, use **File > Restore from Backup...** and choose the backup from before that save. See [Backups](Backups).

## Playlists and schedules

### Why do I only see Add FSEQ, Add FSEQ + Video and Add Audio Only in the playlist editor?

That is the simple editor. For delays, fades, text, commands and every other item type, right-click the playlist and choose **Edit Advanced** (or **Add Advanced Playlist** for a new one), or tick **Advanced Mode** in [Options](Options) to always get the full editor. See [Playlists](Playlists) and [Playlist Item Types](Playlist-Item-Types).

### How do I see what will play tonight?

The **Upcoming** tab lists when each schedule next runs. The **Calendar** tab shows a month of nights; double-click a night for a song-by-song list of what plays and any timing problems. See [Main Window](Main-Window#calendar-tab).

### Can my show start at sunset?

Yes. Enter `sunset` (or `sunrise`, `dawn`, `dusk`) as the schedule's **On Time:** or **Off Time:**, with **Offset Mins:** if you want it earlier or later. Set your **Location:** in [Options](Options) so the times are right for where you live. See [Schedules](Schedules).

### Two schedules overlap. Which one plays?

The one with the higher **Priority:**. If they have the same priority, the one that starts first plays. The Calendar tab points out same-priority overlaps, and **Check Season...** lists them. See [Schedules](Schedules).

### What happens at the off time if a song is still playing?

That depends on **At off time:** in the schedule: **Stop gracefully (finish the current step)**, **Hard stop**, or **Stop at the end of the playlist loop**.

### Can I have something play between shows?

Yes, with a background playlist (**Edit > Background Playlist**). To have it play when nothing else is running, tick **Send data when not running sequence** and **Run background playlist when not running sequence** in [Options](Options).

### My computer was off at the start time. Will the show still start?

When xSchedule starts during a schedule's on and off times, the schedule starts. With **Late starting scheduled sequence uses time to determine start location** ticked in [Options](Options), it starts at the point the show would have reached, instead of from the first song.

## Running the show

### How do I start the show automatically when the PC boots?

Put a shortcut to xSchedule in your startup programs. You can add options to the shortcut: `-s "<show folder>"` to open a particular show folder, `-p "<playlist>"` to start a playlist, and `-x` to exit quietly if xSchedule is already running. See [Installation](Installation#command-line-options).

For an unattended PC, also consider:

- unticking **Check for updates at startup** in [Options](Options), so an update prompt doesn't wait on screen;
- setting **Behaviour on crash:** to one of the silent options;
- ticking **Keep computer screen on** (Windows) and turning off sleep in Windows.

### Can I control the show from my phone?

Yes, with the [Web Interface](Web-Interface). The address is shown at the bottom of xSchedule's main window. Set a password in [Options](Options) if the PC can be reached from outside your home network.

### Can visitors request songs?

Yes, through the [Remote Falcon Plugin](Remote-Falcon-Plugin). The [SMS Plugin](SMS-Plugin) lets visitors send text messages to display on your show.

### Can xSchedule work with Falcon Player (FPP)?

Yes. xSchedule can be the master that FPP players follow, or a remote that follows an FPP master. See [Synchronisation](Synchronisation).

### How do I turn the lights off quickly?

Click the brightness figure on the toolbar to switch the lights off, and again to restore them. You can also stop the playing playlist with the **Stop** button, or set up an "all off" [button](Buttons).

### Why are the Prior, Stop and Next buttons greyed out?

They only work while a playlist is playing.

## Updates and versions

### How do I update?

Download the new release from https://github.com/xLightsSequencer/xSchedule/releases and install it over the old one (Windows) or run the new AppImage (Linux). Your show and settings are kept. xSchedule also tells you about new releases at startup, or use **Help > Check for Updates**. See [Installation](Installation).

### Will uninstalling delete my show?

No. Uninstalling on Windows removes the program and xSchedule's settings folder (`%APPDATA%\xSchedule`), but never your show folder.

### Does xSchedule support dark mode?

Yes. On Windows it follows the Windows dark mode setting; tick **Suppress Dark Mode** in [Options](Options) to keep the light appearance. On Linux it follows your desktop theme.

### Where do I report a bug or ask for a feature?

At https://github.com/xLightsSequencer/xSchedule/issues. See [Troubleshooting](Troubleshooting#reporting-a-problem) for what to include.
