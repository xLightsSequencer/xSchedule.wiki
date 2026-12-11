# Options

Open **Edit > Options** to change how xSchedule behaves. The dialog has four sections: **General**, **Buttons:**, **Web interface**, and **Audio, timecode & location**. Click **Ok** to apply your changes or **Cancel** to throw them away.

**Ok** is greyed out while **Web Directory:** is empty, or while **Other location** is chosen without a valid latitude and longitude.

## Where options are kept

Most options belong to the show: they are saved in the show folder with your playlists and schedules, so you need to **save** the show (**File > Save**) to keep them. Changing show folder gives you that show's options.

A few options belong to this computer instead and are kept in xSchedule's settings file (see [Troubleshooting](Troubleshooting#where-xschedule-keeps-its-settings)). They take effect without saving the show:

- **Suppress Dark Mode**
- **Check for updates at startup**
- **Force Local IP:**

## General

| Option | What it does |
|---|---|
| **Advanced Mode** | Open the full playlist editor (with **Add Item...** and every item type) when you add or edit a playlist. When off, the simple editor opens, and right-clicking a playlist offers **Add Advanced Playlist** and **Edit Advanced** for the full one. See [Playlists](Playlists). |
| **Send data when not running sequence** | Keep sending data to the lights all the time, even when nothing is playing (the lights get "off" data). When off, xSchedule only sends while a playlist is playing. See [Main Window](Main-Window#the-output-to-lights-button). |
| **Run background playlist when not running sequence** | Play the background playlist (**Edit > Background Playlist**) when nothing else is playing, instead of leaving the lights dark. Use it with **Send data when not running sequence** so output stays on. |
| **Use ArtNet/E1.31 Synchronisation Protocols** | Send the Art-Net or E1.31 sync packet after each frame, so controllers that support it update all their outputs at the same moment. Only tick this if your controllers support it. |
| **Multithreaded transmission** | Send to several controllers at once rather than one after another. Can help large shows with many controllers keep up. |
| **Continually try to open outputs** | Keep retrying an output that couldn't be opened (for example a USB DMX adapter that was unplugged) instead of giving up on it. |
| **When in remote mode turn off lights when master stops** | When xSchedule is following another player (Modes > Remote) and the master stops, turn the lights off. When off, the last frame is held. On by default. See [Synchronisation](Synchronisation). |
| **Suppress audio on remotes** | When xSchedule is a remote, don't play audio; the master plays it. On by default. |
| **Use hardware accelerated video** | Use the graphics card to decode video. On by default. Turn it off if videos don't play or look wrong. |
| **Late starting scheduled sequence uses time to determine start location** | If a schedule starts more than a few seconds after its on time (for example because xSchedule was started late or the PC was restarted), start the playlist at the point it would have reached, rather than from the beginning. |
| **Keep computer screen on** | Windows only. Stop the screen turning off while xSchedule runs. (xSchedule always stops the PC going to sleep while it is running.) |
| **Minimise runtime UI updates for performance** | Stop updating the packets per second, web and "slow" icons and the controller ping list in the main window, to save effort on a slow PC. |
| **Disable output on local ping failure** | Stop sending to a controller on your local network while it isn't answering pings. Sending resumes when it answers again. |
| **Use Song#:MM:SS timecode format** | For timecode sync: read and send timecode as a song (step) number in the hours position, plus minutes and seconds into that song, instead of a time from the start of the playlist. See [Synchronisation](Synchronisation). |
| **Timecode remote wait for next song** | When following timecode as a remote, don't move on to the next step when a song ends; wait for the timecode to call for it. |
| **Suppress Dark Mode** | Windows only. Use the light appearance even when Windows is set to dark mode. Restart xSchedule for this to take effect. |
| **Check for updates at startup** | On this computer, check for a newer xSchedule release each time it starts. Turn it off on an unattended show PC so an update prompt doesn't sit on screen. **Help > Check for Updates** still works when this is off. |
| **Log file:** | How much xSchedule writes to its log file: **Normal**, **Errors and warnings only**, or **Off**. Without a log, problems are much harder to track down, so leave it on **Normal** unless you have a reason. See [Troubleshooting](Troubleshooting#the-log-file). |

## Buttons

The **Buttons:** list holds the buttons shown along the bottom of the main window and on the [Web Interface](Web-Interface). Its columns are **Label**, **Command**, **Parameters**, **Hotkey** and **Web Color**.

| Button | What it does |
|---|---|
| **Add** | Create a button in the **Button Details** dialog. |
| **Edit** | Change the selected button. Double-clicking a button does the same. |
| **Delete** | Remove the selected button (or press Delete). |
| **Export** | Save the selected button to an `.xbutton` file, to share or reuse in another show. |
| **Import** | Add a button from an `.xbutton` file. |

Drag a button up or down the list to change the order the buttons appear in.

**Button Details** has:

- **Label:** the text on the button.
- **Command:** what the button does. See [Commands](Commands).
- **Parameters:** extra information the command needs, such as a playlist name.
- **Hot Key:** a single key that presses the button while the main window has focus.
- **Web Color:** **default**, **red**, **blue**, **green**, **cyan** or **orange**. The colour is used on the web interface, and as a small swatch beside the button's label in the main window.

See [Buttons](Buttons) for more.

## Web interface

These settings control xSchedule's built-in web server, used by the [Web Interface](Web-Interface), the [REST API](REST-API) and some plugins.

| Option | What it does |
|---|---|
| **Web Server Port:** | The port the web server listens on. The default is **80** on Windows and **8080** on Linux. Changing it restarts the web server straight away. If another program already uses the port, pick a different one. |
| **Web Directory:** | The folder holding the web pages, relative to where xSchedule is installed. The default is `xScheduleWeb`. Hover over the label to see the install folder it is relative to. |
| **Default Page:** | The page shown when you browse to xSchedule's address without naming a page. The default is `index.html`. |
| **API Only** | Serve only the API, not the web pages. **Tools > Web Interface** is disabled while this is on. |
| **Allow guest page bypass of login.** | Let guest pages be used without logging in, even when a password is set. A guest can only list and press buttons whose labels start with `GB_`. |
| **Password:** | If set, the web interface asks for this password. Strongly recommended if the web server can be reached from outside your home network. |
| **Timeout (minutes):** | How long a login lasts without activity before the password is asked for again (1 to 1440). The default is 30. |

## Audio, timecode & location

| Option | What it does |
|---|---|
| **Default Audio Output Device:** | Which sound device plays your music. **(Default)** uses the system's default device. Choose a specific device if your show audio goes to an FM transmitter or a USB sound card that isn't the system default. |
| **Default Input Audio Device:** | Which input (for example a microphone or line-in) items that listen to sound use. **(Default)** uses the system's default input. |
| **SMPTE Timecode Frame Rate:** | The frame rate of the SMPTE LTC timecode xSchedule reads when following SMPTE (Modes > Remote > SMPTE LTC). |
| **SMPTE Input Device:** | The audio input the SMPTE LTC timecode arrives on. |
| **ARTNet Time Code Format:** | The frame rate of Art-Net timecode, sent or received: **Film - 24 fps**, **EBU - 25 fps** (the default), **DF - 29.97 fps** or **SMPTE - 30 fps**. |
| **Behaviour on crash:** | What happens if xSchedule crashes: **Prompt user** (ask whether to send the crash report), **Silently exit after sending crash log**, or **Silently exit without sending crash log**. The silent choices suit an unattended show PC, where a prompt would sit unanswered. |
| **Location:** | The nearest city in the list, used to work out sunrise, sunset, dawn and dusk for schedule times (see [Schedules](Schedules)). If your town isn't close to one listed, choose **Other location** and enter your own coordinates. |
| **Holidays:** | Which country's holidays schedules can start or end on. **Automatic** (the default) uses the country of the location and shows which one in brackets; you can also choose **All countries** or a specific country. |
| **Latitude:** and **Longitude:** | Show the coordinates of the chosen city. With **Other location** you can type your own, in decimal degrees as map sites show them: north and east positive, south and west negative, for example `40.7128` and `-74.0060`. |
| **Force Local IP:** | On a PC with more than one network connection, choose which of this PC's addresses xSchedule sends from. Leave blank to let the computer decide. This overrides any address set on individual controllers; to set different network cards per controller, do it in xLights instead. After changing it, stop and restart output to lights. |
| **Set Default Video/Virtual Matrix Location** | Set where new video windows and virtual matrices appear on screen, and their size. |

## Related pages

- [Main Window](Main-Window)
- [Buttons](Buttons)
- [Web Interface](Web-Interface)
- [Synchronisation](Synchronisation)
- [Schedules](Schedules)
- [Troubleshooting](Troubleshooting)
