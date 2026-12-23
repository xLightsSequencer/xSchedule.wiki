# Troubleshooting

Start here when something isn't working. The log file is usually the quickest way to find out what xSchedule was doing, so that comes first.

## The log file

xSchedule writes what it is doing to a log file called **xschedule_spdlog.log**.

| Platform | Location |
|---|---|
| Windows | `%APPDATA%\xschedule_spdlog.log` (usually `C:\Users\<you>\AppData\Roaming\xschedule_spdlog.log`) |
| Linux | `~/.local/state/xSchedule/xschedule_spdlog.log` (or `$XDG_STATE_HOME/xSchedule/` if you have set `XDG_STATE_HOME`) |

To open it, use **Tools > View Log**. It opens in your default app for text files.

The Remote Falcon and SMS plugins write their own logs (`RemoteFalcon_spdlog.log`, `xSMSDaemon_spdlog.log`) in the same folder.

Versions before 2026.09 wrote the Linux log to `/tmp`, which is usually emptied when the computer restarts.

### What's in the log

- Each line starts with the date and time, the level (info, warning, error and so on), and the part of xSchedule that wrote it.
- Commands are logged with who sent them (a button, a hot key, the main window, the web interface, an event).
- A **Health** line every 10 minutes says how long xSchedule has been running, what is playing, whether output to lights is on, and how many web connections there are. These are useful when a show runs for weeks.
- A warning such as "The main thread ran no frames for ... ms. It was busy with ..." means the show stalled for half a second or more, and what it was busy with at the time.
- The same line repeated many times is written once every 10 seconds, followed by how many repeats were skipped.

### Log size and old logs

The log grows to 10 MB, then is renamed and a new one started. The three most recent old logs are kept beside it.

### How much is logged

Set **Log file:** in **Edit > Options** (see [Options](Options)):

- **Normal**: the default. Keep this unless you have a reason not to.
- **Errors and warnings only**: less detail.
- **Off**: nothing. Problems are much harder to track down without a log.

If you are asked for a more detailed log to chase a problem, create a file called **special.options** in your show folder containing:

```xml
<options>
  <option name="xschedule_logger" value="debug"/>
</options>
```

Then reopen the show (or restart xSchedule). A level set in special.options takes priority over the **Log file:** option. Remove the file when you're done, because debug logging writes a lot.

## Where xSchedule keeps its settings

Your show (playlists, schedules, buttons, events, options) is in **xlights.xschedule** in the show folder. See [Backups](Backups).

Settings that belong to this computer rather than the show (which show folder to open, window positions, which plugins are turned on, the update check, dark mode, the forced local IP) are in a settings file:

| Platform | Location |
|---|---|
| Windows | `%APPDATA%\xSchedule\settings.json` |
| Linux | `~/.config/xSchedule/settings.json` |

On Windows the Remote Falcon and SMS plugins keep their settings in `RemoteFalcon.json` and `xSMSDaemon.json` in the same folder.

Versions before 2026.08 kept these settings in the Windows registry. The first time a newer version starts it copies them over and leaves the registry as it was, so an older version still finds them.

To start again with fresh settings, run xSchedule with the `-w` option (see [Installation](Installation#command-line-options)). This doesn't touch your show folder.

## My playlists and schedules are gone

If the bottom of the main window says "xlights.xschedule could not be read", the show file is damaged. Don't save. Use **File > Restore from Backup...** instead: see [Backups](Backups#if-the-show-file-cant-be-read).

Otherwise, check the show folder at the bottom of the main window is the one you expect, and change it with **File > Select Show Folder** if not.

## The lights don't come on

Work through these in order.

1. **Is the show folder right?** The bottom left of the main window shows it. If it is red with ": Missing xlights_networks.xml", xSchedule has no controllers to send to. Pick the right folder with **File > Select Show Folder** or **File > Switch to xLights Folder**. If it is orange, it is a different folder from the one xLights uses; make sure that is what you want.
2. **Is anything being sent?** Look at **Packets/Sec:** at the bottom of the window. If it stays at 0 while a playlist plays, xSchedule isn't sending.
3. **Is output to lights turned off?** Check the output to lights button on the toolbar. Its tooltip says **Lights output ON.** or **Lights output OFF.** If it has been set to manual off, click it until it is back to automatic or on. See [Main Window](Main-Window#the-output-to-lights-button).
4. **Is xLights sending too?** If you see "Warning: Lights output is already open in another process", turn off output in xLights (or close it). Two programs sending to the same controllers makes the lights flicker or go dark.
5. **Does the PC have more than one network connection?** Run **Tools > Check Schedule** and look at "IP Address we are outputing data from". It must be the address of the network your controllers are on. If not, set **Force Local IP:** in [Options](Options), then stop and restart output to lights.
6. **Can xSchedule reach the controllers?** Look at the **Failures** column in the controller list. Rising counts mean the controller isn't answering: check cables, power and its IP address. Double-click the controller to open its web page.
7. **Are outputs disabled?** Check Schedule lists inactive outputs. Also, if **Disable output on local ping failure** is ticked in [Options](Options), xSchedule stops sending to a controller that isn't answering pings.
8. **Is the brightness at zero?** The brightness figure on the toolbar can be clicked to switch the lights off. Click it again to restore.
9. **Is the sequence up to date?** The [Running playlist](Main-Window#running-playlist-tab) tab shows each step's FSEQ file date and channel count. If you've changed your controller setup in xLights, re-render and save the sequences.
10. **Is a USB DMX adapter unplugged?** An output that won't open is skipped and logged, and the rest still play. Tick **Continually try to open outputs** in [Options](Options) to keep retrying it.

## Every controller shows as disconnected

xSchedule needs the **controllers** folder (the controller definitions) from its install folder. If it is missing, the log contains "Controllers folder not found" and every controller shows disconnected. The Windows installer and current Linux AppImages include this folder: reinstall the latest release from https://github.com/xLightsSequencer/xSchedule/releases.

## No sound

- If the playing step on the **Running playlist** tab is highlighted **red**, xSchedule found no audio device. The tooltip says "Audio not playing due to no audio device found." Plug in or enable a sound device and restart xSchedule.
- Check **Default Audio Output Device:** in [Options](Options). If it names a device that has since been unplugged or renamed, choose the right one or **(Default)**.
- Check the volume on the toolbar: click the volume figure to unmute, and use the + button to raise it.
- If xSchedule is in remote mode, **Suppress audio on remotes** in [Options](Options) stops it playing audio; the master plays it.
- Use **Tools > Check Schedule** to find missing audio files.
- On Windows, versions before 2026.08 couldn't play audio or video files with accented characters in their names (for example "Michael Bublé"). Upgrade to fix this.

## The web interface can't be reached

- The address to use is shown at the bottom of the main window, for example `192.168.1.20:80`. On the PC itself, use **Tools > Web Interface**.
- **Firewall:** allow xSchedule through Windows Defender Firewall (or your Linux firewall) for the web server port, on private networks at least. Windows usually asks the first time xSchedule starts; if you clicked Cancel, add the rule by hand.
- **Port:** the default is 80 on Windows and 8080 on Linux. If another program (for example another web server) already uses the port, xSchedule can't start its web server and the log says "Error starting web server." Choose another **Web Server Port:** in [Options](Options), and add `:port` to the address in your browser.
- If **API Only** is ticked in [Options](Options), only the API is served, not the pages.
- If you set a **Password:**, you need to log in. Repeated failed logins are locked out for a while.
- Check Schedule warns about a blank web folder or a missing `index.html`.

See [Web Interface](Web-Interface).

## A schedule didn't start

- xSchedule must be running for schedules to start.
- Check the **Upcoming** tab. **Never** means the schedule won't run again (check its dates); **Disabled** means **Enabled** is unticked in the schedule; **Waiting - lower priority** means a higher priority schedule is playing.
- Check the **Calendar** tab and **Check Season...** for skipped nights and clashes.
- For sunset, sunrise, dawn or dusk times, check **Location:** in [Options](Options).
- If Modes > Remote is set to anything other than **Disabled**, xSchedule follows the master instead of its own schedule.
- See [Schedules](Schedules).

## The show stutters or the slow icon appears

The "slow" icon at the bottom of the window appears when xSchedule has recently fallen behind on sending frames.

- Close other programs, especially ones that use the disk or the graphics card heavily.
- Turn off Windows sleep and screen savers, and tick **Keep computer screen on** in [Options](Options).
- Try **Multithreaded transmission** for shows with many controllers.
- If videos are involved, try turning **Use hardware accelerated video** off (or on).
- Tick **Minimise runtime UI updates for performance** on a slow PC.
- Look in the log for "ran no frames" warnings: they say what xSchedule was busy with.

## "Another instance of xSchedule is already running"

Only one copy of xSchedule can run at a time. Look for it in the taskbar, or end it in Task Manager if it is stuck. To start xSchedule from a startup script without this message, use the `-x` option (see [Installation](Installation#command-line-options)).

## Windows open off screen or at the wrong size

Use **Tools > Reset Window Locations**, which is useful after changing monitors or display scaling.

## xSchedule crashed

When xSchedule crashes it can make a crash report, which includes the log, your show file and your networks file. What happens is set by **Behaviour on crash:** in [Options](Options). Sending the report helps the developers find the cause.

## Reporting a problem

Report problems at **https://github.com/xLightsSequencer/xSchedule/issues**. Include:

- the xSchedule version (**Help > About**) and whether you use Windows or Linux,
- what you did, what you expected and what happened,
- the log file (see above), ideally covering the time of the problem,
- if relevant, your **xlights.xschedule** and **xlights_networks.xml** files.

Remove passwords from anything you attach.
