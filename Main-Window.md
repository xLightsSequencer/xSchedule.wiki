# Main Window

This page describes everything in xSchedule's main window, from top to bottom: the menus, the toolbar, the playlist tree and controller list on the left, the tabs on the right, the row of user buttons and the status line at the bottom.

## Layout at a glance

| Area | What it shows |
|---|---|
| Menu bar | **File**, **Edit**, **Tools**, **Modes**, **Plugins**, **Help** |
| Toolbar | Playback buttons, output to lights, status icons, brightness and volume |
| Left, top | Playlist filter, the tree of playlists and their schedules, and the **Add**, **Edit**, **Clone**, **Delete**, **Schedule** buttons |
| Left, bottom | Controller list with ping **Failures** |
| Right | Tabs: **Running playlist**, **Upcoming**, **Calendar** |
| Below | Your user buttons (see [Buttons](Buttons)) |
| Bottom | Show folder, web address, mode warning, packets per second, sync time, clock, web and "slow" icons, and a line for short messages |

The two panes and the split between the playlist tree and the controller list can be resized by dragging the dividers. xSchedule remembers the window size and divider positions. **Tools > Reset Window Locations** puts them back to their defaults.

## Menus

### File

| Item | What it does |
|---|---|
| **Select Show Folder** | Choose the show folder xSchedule loads. Anything playing stops while the show reloads. You are asked to save first if there are unsaved changes. |
| **Switch to xLights Folder** | Load the show folder xLights is using. Only enabled when xSchedule's folder differs from xLights'. |
| **Save** | Save your playlists, schedules, buttons and options to the show folder. A backup of the previous version is kept first (see [Backups](Backups)). |
| **Restore from Backup...** | Put the show back as it was before an earlier save (see [Backups](Backups)). |
| **Quit** (Alt+F4) | Close xSchedule. You are asked to save if there are unsaved changes. |

### Edit

| Item | What it does |
|---|---|
| **Add Playlist** | Create a new playlist (same as the **Add** button). See [Playlists](Playlists). |
| **Output Processing** | Change channel data on its way to the lights: dim, gamma, colour order, remap and more. See [Output Processing](Output-Processing). |
| **Background Playlist** | Choose a playlist to play underneath whatever else is playing. A tick shows when one is set. See [Playlists](Playlists). |
| **Matrices** | Define matrices that text and image items can draw on. See [Matrices](Matrices). |
| **Virtual Matrices** | Show part of your channel data in a window on screen. See [Matrices](Matrices). |
| **Events** | Make xSchedule react to outside triggers (E1.31, Art-Net, MIDI, OSC, MQTT, serial and so on). See [Events](Events). |
| **Options** | Program options and the list of buttons. See [Options](Options). |

### Tools

| Item | What it does |
|---|---|
| **View Log** | Open xSchedule's log file in your default app for text files. See [Troubleshooting](Troubleshooting#the-log-file). |
| **Check Schedule** | Check the show for common problems and open the report (see below). |
| **Web Interface** | Open the [Web Interface](Web-Interface) in your browser. Disabled when **API Only** is ticked in [Options](Options). |
| **Import xLights Playlist** | Import playlists from an old xLights scheduler file (`xlights_schedule.xml`). |
| **Reset Window Locations** | Forget saved window sizes and positions (main window, playlist editor, Events and Virtual Matrices dialogs) and divider positions. |

#### Check Schedule

**Check Schedule** writes a text report and opens it. Each section ends in "No problems found" or lists what it found. It covers:

- the network address xSchedule sends data from (important if the PC has more than one network connection),
- a missing networks file, and whether xSchedule's show folder matches xLights',
- inactive outputs, and several outputs sending to the same destination,
- duplicate playlist, step, schedule, matrix and virtual matrix names,
- empty playlists and empty steps, and missing referenced files,
- steps with more than one audio file, more than one FSEQ, or many videos,
- several schedules with the same priority,
- matrices and virtual matrices larger than the available channels,
- output processing that is present,
- web server settings: no password, a non-standard port, API-only mode, a blank web folder or a missing `index.html`.

### Modes

The **Modes** menu controls how xSchedule works with other players and timecode sources. The details are on [Synchronisation](Synchronisation).

| Item | What it does |
|---|---|
| **Test** | Turn test mode on or off. In test mode xSchedule sends a test pattern to the lights instead of playing, and the status line shows **Test** in red. |
| **Master** | Send sync to other players while xSchedule plays. Tick one or more of: **FPP Broadcast**, **FPP Multicast (Preferred)**, **FPP Unicast**, **FPP Unicast CSV**, **ARTNet Timecode**, **OSC**, **MIDI Timecode**. |
| **Remote** | Follow another player instead of the schedule. Choose one of: **Disabled**, **FPP**, **FPP CSV**, **ARTNet Timecode**, **OSC**, **MIDI Timecode**, **SMPTE LTC**. While xSchedule is a remote the status line shows **Remote** in red. |
| **Remote > Configure** | Opens **Remote Mode Settings**: **Remote Offset (milliseconds):** and **Ignore Jitter (milliseconds):**. |
| **Configure FPP Remotes** | The list of FPP remotes to unicast sync packets to. |
| **Configure OSC** | OSC master and remote settings. |
| **Configure MIDI Timecode** | MIDI timecode device and format. |
| **Configure Test** | Test mode settings: **Mode:**, **Foreground:**, **Background:** and **Interval (ms):**. |

### Plugins

Lists the plugins found, for example the Remote Falcon and SMS plugins. Tick a plugin to start it; untick it to stop it. xSchedule remembers which plugins were on and starts them again next time. See [Plugins](Plugins), [Remote Falcon Plugin](Remote-Falcon-Plugin) and [SMS Plugin](SMS-Plugin).

### Help

| Item | What it does |
|---|---|
| **About** (F1) | Shows the xSchedule version. |
| **Download** | Opens the xSchedule GitHub page. |
| **Donate** | Opens the page to donate to the xLights project. |
| **Check for Updates** | Checks for a newer xSchedule release now. Works even when the startup check is turned off in [Options](Options). |

## The toolbar

From left to right:

| Control | What it does |
|---|---|
| **Prior step** | Go back to the previous step in the playing playlist. |
| **Play / Pause / Resume** | When nothing is playing: plays the playlist selected in the tree ("Play selected playlist"). While playing: pauses. While paused: resumes. |
| **Stop** | Stops the playing playlist. |
| **Next step** | Skips to the next step. |
| Output to lights | Shows whether data is being sent to your controllers, and lets you take control of it (see below). |
| Playing | Shows **Playing**, **Paused** or **Idle**. Click it to pause or resume. |
| Scheduled | Shows why the current playlist is playing: **Scheduled playlist playing**, **Queued playlist playing**, **Manually started playlist playing**, or which kind of remote xSchedule is in remote mode. |
| Random | **Randomly choosing steps** or **Sequentially played steps**. Click it to switch. |
| Playlist loop | **Playlist looping** or **Playlist not looping**. Click it to switch. |
| Step loop | **Playlist step looping** or **Playlist step not looping**. Click it to switch. |
| Unsaved | Lit when there are **Unsaved changes**. Click it to save. |
| Brightness - / + | Lower or raise the overall brightness in steps of 5%. Click the brightness figure between them to switch the lights off, and again to restore. |
| Volume - / + | Lower or raise the volume in steps of 10. Click the volume figure to mute, and again to unmute. |

Prior, Stop and Next are greyed out when nothing is playing. Hover over any icon to see its current state as a tooltip.

### The output to lights button

xSchedule only sends data to your controllers when it needs to. Clicking the button cycles through three settings:

| Setting | Behaviour |
|---|---|
| Automatic (the default) | Output turns on when a playlist starts and off when nothing is playing. With **Send data when not running sequence** ticked in [Options](Options), it stays on all the time. |
| Manual off | Output stays off, even if a schedule starts. Use this to stop xSchedule sending while you work on the lights or run xLights. |
| Manual on | Output stays on, even when nothing is playing. |

The icon shows whether output is on or off, and whether it is in automatic or manual mode. The tooltip says **Lights output ON.** or **Lights output OFF.**

If you see "Warning: Lights output is already open in another process", another program (often xLights with its output turned on) is already sending to the same controllers. Turn one of them off; two programs sending at once makes the lights flicker.

## Playlist tree

The left pane lists your playlists, with each playlist's schedules under it. A schedule's name is followed by its state in brackets:

- `[<date and time>]`: when it next starts.
- `[NOW until <time>]`: it is active now.
- `[Stopped]`: it was active but has been stopped.

### Filter

Type in the search box above the tree to show only playlists and schedules whose names contain that text. A playlist whose name matches shows all its schedules; otherwise only matching schedules are shown. Clear the box to see everything.

### Buttons under the tree

| Button | What it does |
|---|---|
| **Add** | Create a new playlist. |
| **Edit** | Edit the selected playlist or schedule. Double-clicking an item does the same. |
| **Clone** | Make a copy of the selected playlist or schedule. |
| **Delete** | Delete the selected playlist or schedule, after asking. |
| **Schedule** | Add a schedule to the selected playlist. |

### Right-click menu

Right-click in the tree for **Add Playlist**, **Schedule**, **Delete**, **Duplicate** and **Edit**. When **Advanced Mode** is off in [Options](Options), there are also **Add Advanced Playlist** and **Edit Advanced**, which open the full playlist editor instead of the simple one.

### Keyboard

| Key | What it does |
|---|---|
| Delete | Delete the selected playlist or schedule. |
| Ctrl+C, Ctrl+V | Copy the selected playlist or schedule and paste a copy. A pasted schedule goes into the selected playlist. |
| A button's hot key | Presses that user button (see [Buttons](Buttons)). |

## Controller list

Below the tree is the list of controllers from your show's networks file, plus any extra addresses you add. xSchedule pings each one regularly. The **Failures** column counts pings that weren't answered. Hover over a row to see the controller's address.

- Double-click a controller to open its web page in your browser.
- Right-click and choose **Edit additional IPs** to add other devices to watch (for example a network switch or an FPP player). The dialog is called **IPs to Monitor**.

With **Disable output on local ping failure** ticked in [Options](Options), xSchedule stops sending to a controller on your local network while it doesn't answer pings.

## Running playlist tab

Lists the steps of the playlist that is playing (or, when nothing is playing, of the playlist selected in the tree). The columns are:

| Column | Meaning |
|---|---|
| **Step** | The step name. |
| **Offset** | When the step starts within the playlist. |
| **Offset - Remote** | The timecode at which the step starts when xSchedule follows a timecode master (see [Synchronisation](Synchronisation)). |
| **Duration** | How long the step lasts. |
| (status) | For the playing step: **Time:** played, **Left:** remaining and **FPS:** frame rate. For the other steps: the date and time the step's FSEQ file was saved, with its channel count in brackets, so you can check you are playing the latest render. |

The step that is playing is highlighted green, and the next step yellow. If the playing step is highlighted red, its audio is not playing because no audio device was found (the tooltip says so). See [Troubleshooting](Troubleshooting#no-sound).

Double-click a step to jump to it while the playlist is playing. User buttons whose command acts on a step use the step selected here.

## Upcoming tab

Lists every schedule with when it runs next, sorted with the most relevant first.

| Column | Meaning |
|---|---|
| **When** | "Now until ..." for an active schedule, or the next start: "Today 18:00", "Tomorrow 17:30", a weekday, or a date. "Never" if it won't run again; "-" if it is disabled. |
| **Schedule** | The schedule name. |
| **Playlist** | The playlist it plays. |
| **Status** | **Playing** (green), **Waiting - lower priority** (yellow: active, but a higher priority schedule is playing), **Stopped** (red), **Next** (blue text: the next schedule to start), or **Disabled** (grey). |

## Calendar tab

Shows a month of nights, with the schedules that start each night, holidays, skipped nights and overlaps.

| Control | What it does |
|---|---|
| **<** and **>** | Previous and next month (or Page Up and Page Down). |
| **Today** | Go back to the current month. |
| **Show inactive** | Also show disabled schedules. |
| **Check Season...** | Check a range of nights for problems (see below). |

Below the calendar is a one-line summary of the selected night.

- **Hover** over a night to see what starts and when. Two schedules that overlap at the same priority are pointed out: the one that starts first plays.
- **Double-click a night** to open the **Night** window: a step-by-step list of what plays (**Time**, **Until**, **Schedule**, **Playlist**, **Step**, **Note**), worked out from the schedules and the length of each step, plus **Findings** about timing problems such as a show that runs late, starts late, is cut off or leaves the lights dark. Double-click a row, or use **Edit Schedule...**, to edit that schedule.
- **Double-click a schedule** in a night to edit it.
- **Right-click a night** for **Open** (the Night window) and **Add a Schedule for This Night**, which lists your playlists and creates a schedule that starts and ends on that night.

### Check Season

**Check Season...** checks every night between **From:** and **To:** for:

- nights without a show,
- clashes between schedules at the same priority,
- skipped nights,
- song timing problems.

Click **Check** to run it. The results list **Night**, **What**, **Schedule** and **Details**. Double-click a row, or use **Open...**, to open that night or edit its schedule.

## User buttons

The buttons you define in [Options](Options) appear in a row below the tabs. A button with a colour chosen for it shows a small colour swatch beside its label. Clicking a button runs its command; commands that act on a playlist, schedule or step use what is selected in the tree and the Running playlist tab. See [Buttons](Buttons).

## Status line

Along the bottom of the window:

| Item | Meaning |
|---|---|
| Show folder | The show folder in use. Normal text when it matches xLights' folder; **orange bold** when it is different; **red** with ": Missing xlights_networks.xml" when the folder has no controller setup, or with "xlights.xschedule could not be read" when the show file is damaged (see [Backups](Backups#if-the-show-file-cant-be-read)). |
| Address | This PC's IP address and the web server port, for example `192.168.1.20:80`. Use this in a phone's browser to reach the [Web Interface](Web-Interface). |
| Mode warning | **Remote** or **Test** in red when xSchedule is in remote or test mode. |
| **Packets/Sec:** | How many data packets per second xSchedule is sending to your controllers. 0 means nothing is being sent. |
| Sync time | The timecode received when xSchedule is following a timecode source. |
| Clock | The current time. |
| Web icon | Flashes when a web or API request arrives. |
| Slow icon | Appears when xSchedule has recently fallen behind on sending frames (for example because the PC was busy). If you see it often, see [Troubleshooting](Troubleshooting#the-show-stutters-or-the-slow-icon-appears). |

Below that, the window's status bar shows short messages (for example why a command failed) for a few seconds.

With **Minimise runtime UI updates for performance** ticked in [Options](Options), the packets per second, web and slow icons and the controller list are not updated.
