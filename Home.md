# xSchedule User Manual

xSchedule is a show player and scheduler for computer-controlled lighting. It plays the sequences you create in [xLights](https://xlights.org) (`.fseq` files) with their audio and video, runs them on a schedule, reacts to outside events, and sends the data to your controllers over E1.31 (sACN), Art-Net, DDP, DMX and other protocols. You can control it from its own window, from buttons, from a web browser on your phone, or through its REST API.

- **Download:** [Releases](https://github.com/xLightsSequencer/xSchedule/releases) (Windows installer, Linux AppImage)
- **Report a problem:** [Issue tracker](https://github.com/xLightsSequencer/xSchedule/issues)

## New to xSchedule?

1. [Installation](Installation): install it and find where it keeps its settings
2. [Getting Started](Getting-Started): from an xLights show folder to a scheduled show
3. [Main Window](Main-Window): a tour of the menus, toolbar and tabs

## Building your show

| Page | What it covers |
|---|---|
| [Playlists](Playlists) | Playlists, steps and items; the playlist editor; background playlists |
| [Playlist Item Types](Playlist-Item-Types) | Every kind of item a step can hold (sequences, audio, video, text, commands…) |
| [Schedules](Schedules) | When playlists run: dates, holidays, times, sunset, priorities, the calendar |
| [Buttons](Buttons) | Your own buttons in the main window and web interface |
| [Commands](Commands) | Reference of every command buttons, events and the API can run |
| [Events](Events) | Running commands when something happens (MIDI, OSC, serial, MQTT, E1.31…) |

## Outputs and hardware

| Page | What it covers |
|---|---|
| [Outputs](Outputs) | Controllers, protocols and turning output on and off |
| [Output Processing](Output-Processing) | Dim, gamma, remap, colour order and other changes to the data on its way out |
| [Matrices](Matrices) | Matrices for text and images, and virtual matrices for video |
| [Synchronisation](Synchronisation) | Running as a master or remote: FPP, Art-Net, MIDI and SMPTE timecode, OSC |

## Remote control and add-ons

| Page | What it covers |
|---|---|
| [Web Interface](Web-Interface) | Controlling xSchedule from a browser or phone |
| [REST API](REST-API) | Commands and queries over HTTP and websockets |
| [Plugins](Plugins) | Plugins in general, and writing your own |
| [Remote Falcon Plugin](Remote-Falcon-Plugin) | Let your audience request songs through Remote Falcon |
| [SMS Plugin](SMS-Plugin) | Show text messages from your audience on your display |

## Settings and help

- [Options](Options): everything in the Options dialog
- [Backups](Backups): automatic show backups and restoring them
- [Troubleshooting](Troubleshooting): logs, common problems and how to report a bug
- [FAQ](FAQ)
