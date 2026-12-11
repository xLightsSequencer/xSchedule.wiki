# Remote Falcon Plugin

[Remote Falcon](https://remotefalcon.com) is a free web service that lets visitors to your show pick what plays next from their phones, either by requesting songs (jukebox) or by voting. The Remote Falcon plugin connects xSchedule to it: it sends your song list to Remote Falcon, asks it which song the visitors chose, and plays that song in xSchedule.

The plugin is installed with xSchedule. For plugins in general (turning them on and off, closing the window) see [Plugins](Plugins).

## Before you start

1. Create an account and set up your show on remotefalcon.com.
2. Copy your show's remote token from your Remote Falcon account. The plugin needs it to talk to your show.
3. In xSchedule, create a playlist whose steps are the songs visitors can choose from. Each step becomes one song on Remote Falcon, under the step's name. Steps set to play alongside every step are not sent.
4. Make sure the computer running xSchedule can reach the internet.

## Turning it on

Choose **Plugins > Remote Falcon** in the xSchedule main window. The Remote Falcon window opens. The first time, open **Edit > Options** in that window and fill in the settings below. Until the **Token**, the **Playlist** and at least one playlist under **Play during playlists** are set, **Ok** is disabled and the plugin does nothing.

## The Remote Falcon window

| Item | What it does |
|---|---|
| Link at the top | Your visitor page on Remote Falcon (`https://<your subdomain>.remotefalcon.com`) once the plugin has read your settings from Remote Falcon, otherwise `https://remotefalcon.com`. Click to open it. |
| Message log | What the plugin is doing: uploads, the mode, songs requested, errors from Remote Falcon. How much detail is set by **Message Level**. |
| **Stop** / **Start** | Pauses and resumes the plugin without turning it off. While stopped it doesn't ask Remote Falcon for songs. |
| **Edit > Options** | The settings dialog. The plugin stops while the dialog is open and starts again when it closes. |
| **Tools > View Log** | Opens the plugin's log file (`RemoteFalcon_spdlog.log`). |
| **Tools > Remote Falcon Web Page** | Opens remotefalcon.com, where you manage your show. |
| **Tools > Visitor Web Page** | Opens your show's visitor page (available once the subdomain is known). |

Closing the window asks whether to turn Remote Falcon off; see [Plugins](Plugins#closing-a-plugins-window).

## Settings

| Setting | What it does |
|---|---|
| **Token:** | Your Remote Falcon remote token. Required. |
| **Playlist:** | The xSchedule playlist whose steps are the songs offered on Remote Falcon. Requested songs are played from this playlist. Required. |
| **Immediately interrupt schedule** | When ticked, a requested song is queued as soon as it arrives. When unticked, the plugin waits until the current song is nearly over (see **Time to grab next song**) and then plays the request when that song ends. |
| **Clear Remote Falcon queue on start** | Empties the queue of requested songs on Remote Falcon when the plugin starts, so requests left over from an earlier night aren't played. In this version the setting isn't remembered between runs, so the queue is cleared every time the plugin starts. |
| **Enable/Disable Remote Falcon Website** | Lets the plugin turn viewer control on the Remote Falcon site on and off: on while the plugin is running and one of the **Play during playlists** is playing from a schedule, off when it stops or something else plays. Without it, you manage viewer control on remotefalcon.com yourself. |
| **Play as an overlay effect** | Instead of queuing the requested song as the next song, plays it at once as an event playlist on top of whatever is playing (useful for short effects rather than songs). |
| **Send first playing effect as playing song** | With **Play as an overlay effect**, tells Remote Falcon the name of the effect that is playing instead of the main song. |
| **Effect mode:** | With **Play as an overlay effect**, how the effect is started (see below). |
| **Time to grab next song (seconds):** | How many seconds before the end of the current song the plugin asks Remote Falcon for the next one. Default 5. |
| **Play during playlists:** | The playlists during which requests are taken. Requests are only played while one of the ticked playlists is playing from a [schedule](Schedules). Right-click the list for Select All, Select None, Select Highlighted and Deselect Highlighted. Ticking all of them means "any playlist", including ones you add later. |
| **Message Level:** | How much the message log shows: Error, Warn (default), Info or Debug. Use Debug when something isn't working. |

### Effect modes

| Choice | Event playlist command it is meant to use |
|---|---|
| Immediate | **Run event playlist step unique**: plays the effect once now, replacing any effect from the same playlist that is still running. |
| Immediate Looped | **Run event playlist step unique looped**: the same, but the effect keeps looping. |
| Immediate If Idle | **Run event playlist step if idle**: plays the effect once, but only if no effect from that playlist is already playing. |

Note: in 2026.08 the second and third choices are swapped in the plugin: choosing **Immediate Looped** plays the effect only if idle, and **Immediate If Idle** plays it looped.

See [Commands](Commands) for the event playlist commands.

## How it works

While the plugin is running:

- **Song list.** When it starts, after you change the settings, and every 10 seconds if the playlist changed, the plugin uploads the steps of the chosen **Playlist** (name, position and length) to Remote Falcon.
- **Mode.** When it starts, it reads your show's settings from Remote Falcon: the viewer control mode and your subdomain. In **voting** mode it plays the song with the most votes; in any other mode (jukebox) it plays the next song in the request queue. If Remote Falcon can't be reached or doesn't say, it assumes jukebox.
- **Now playing.** Whenever the playing song changes, it tells Remote Falcon what is playing.
- **When requests are played.** About every 2 seconds it looks at what xSchedule is playing. It only plays requests while a playlist is playing from a schedule (or from the song queue), and that playlist is one of the **Play during playlists**. When you start a playlist by hand, requests are not played.
- **Asking for the next song.** With **Immediately interrupt schedule** ticked and nothing waiting in xSchedule's queue, it asks Remote Falcon every time it checks. Otherwise it asks only when the current song has **Time to grab next song** seconds or less left.
- **Playing the request.** If Remote Falcon returns a song that isn't the one playing, the plugin adds that step of the **Playlist** to xSchedule's song queue, either at once (**Immediately interrupt schedule**) or at the end of the current step. In jukebox mode it then tells Remote Falcon the request has been taken off its queue; if xSchedule refused the song (for example because no step has that name), the request is removed from the queue anyway and a warning is logged.
- **Overlay mode.** With **Play as an overlay effect**, the requested step is played as an event playlist using the **Effect mode**, on top of the scheduled show.

Because songs are matched by name, keep the step names in xSchedule and the song names on Remote Falcon the same. The plugin keeps them in step by uploading the playlist; if you rename steps, give it a few seconds to upload the change.

## Controlling it from xSchedule

The plugin accepts these commands through the **Send command to plugin** command (from a [button](Buttons), an [event](Events) or the [API](REST-API)). The first parameter is always the plugin's menu label, `Remote Falcon`:

| Parameters | What it does |
|---|---|
| `Remote Falcon,Set playlist,<playlist name>` | Changes the **Playlist** the songs come from, and uploads it. |
| `Remote Falcon,interrupt_schedule,on` or `off` | Turns **Immediately interrupt schedule** on or off. |
| `Remote Falcon,viewer_control,start` or `stop` | Turns viewer control on the Remote Falcon site on or off. |
| `Remote Falcon,enable,start` or `stop` | Starts or stops the plugin, like its **Start** / **Stop** button. |
| `Remote Falcon,managed_psa,on` or `off` | Turns Remote Falcon's managed PSA setting on or off. |
| `Remote Falcon,purge_queue` | Clears the queue of requested songs on Remote Falcon. |

For example, a button that closes requests at the end of the night could run **Send command to plugin** with `Remote Falcon,viewer_control,stop`.

You can also start and stop the plugin with the **Start plugin** / **Stop plugin** commands and the parameter `Remote Falcon`.

## Where the settings are kept

The settings are stored with xSchedule's own settings on this computer (on Windows in `RemoteFalcon.json` in `%APPDATA%\xSchedule`), not in the show folder.

## Troubleshooting

| Problem | Things to check |
|---|---|
| Nothing is uploaded or requests never play | Set **Message Level** to Debug and read the message log. "Remote Falcon rejected the request (HTTP ...)" usually means a wrong token. |
| Requests show on Remote Falcon but don't play | Is the playlist playing from a schedule, and is it ticked in **Play during playlists**? Is the plugin running (button shows **Stop**)? Do the song names match the step names? |
| Requests play too late or cut songs off | Adjust **Immediately interrupt schedule** and **Time to grab next song**. |
| The site stays closed or open at the wrong times | Tick **Enable/Disable Remote Falcon Website**, or manage viewer control on remotefalcon.com yourself. |

See also [Plugins](Plugins) and [Troubleshooting](Troubleshooting).
