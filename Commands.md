# Commands

Commands are the actions xSchedule can be told to do: play a playlist, stop, skip a song, change the volume, enable a schedule, and so on. The same set of commands is used everywhere you can make xSchedule do something:

| Where | How the command is chosen |
|---|---|
| [Buttons](Buttons) | Each user button runs one command with its parameters. |
| [Events](Events) | An event (a MIDI note, an E1.31 or Art-Net value, an MQTT message, a ping failure, ...) runs a command when it happens. |
| **Run Command** playlist items | A step in a playlist can run a command as it plays (see [Playlist Item Types](Playlist-Item-Types)). |
| [Web Interface](Web-Interface) | The web pages send commands when you press their buttons. |
| [REST API](REST-API) | Scripts, home automation and other programs send commands over the network. |
| [Plugins](Plugins) | Plugins such as the [Remote Falcon plugin](Remote-Falcon-Plugin) send commands to play requested songs. |

## Parameters

Many commands need parameters, such as a playlist name, a step name or a number.

- Several parameters are separated by commas, for example `Main Show,Jingle Bells`. In a Run Command item each parameter has its own box instead.
- If a value itself contains a comma, write it as `\,`.
- Playlist and schedule names are not case sensitive.
- In the Button Details dialog, hovering over **Parameters:** shows what the chosen command expects.

In the tables below:

| Written as | Means |
|---|---|
| `<playlist>` | The name of a playlist. |
| `<step>` | The name of a step in that playlist (or, for commands on the current playlist, in the playlist that is playing). |
| `<schedule>` | The name of a schedule. |
| `<n>` | A whole number. |
| `<text>` | Free text. |

Before running a command xSchedule checks it: the right number of parameters, that named playlists, steps and schedules exist, and that it makes sense right now. If not, the command does nothing and reports why, for example "Playlist not playing." or "Parameter 1: 'Xmas' is not a known playlist.".

Commands marked **(needs playing)** only work while a playlist is playing.

## Playing playlists

Playing a playlist with these commands is a "manual" play: it plays over any [schedule](Schedules) that is on. The schedules wait and carry on when it finishes.

| Command | Parameters | What it does |
|---|---|---|
| Play selected playlist | none | Plays the playlist selected in the xSchedule window once. |
| Play selected playlist looped | none | Plays the selected playlist and loops it. |
| Play selected playlist step | none | Plays the step selected in the **Running playlist** list once. |
| Play selected playlist step looped | none | Plays the selected step over and over. |
| Play specified playlist | `<playlist>` | Plays the playlist once. |
| Play specified playlist looped | `<playlist>` | Plays the playlist and loops it. |
| Play specified playlist n times | `<playlist>,<n>` | Plays the playlist n times. |
| Play specified playlist if not running | `<playlist>` | Plays the playlist once, unless that playlist is already playing. |
| Play specified playlist if nothing running | `<playlist>` | Plays the playlist once, but only if nothing else is playing. |
| Play specified playlist next | `<playlist>` | Plays the playlist once when the current step ends. The playlist that was playing pauses at the end of its step and carries on from its next step afterwards. If nothing is playing it starts straight away. |
| Play specified playlist now then resume | `<playlist>` | Plays the playlist once immediately. Whatever it interrupted pauses and carries on from where it was when this playlist finishes. |
| Play specified playlist now then restart interrupted step | `<playlist>` | As above, but the interrupted step starts again from its beginning. |
| Play playlist starting at step | `<playlist>,<step>` | Plays the playlist from the named step to the end. |
| Play playlist starting at step looped | `<playlist>,<step>` | Plays the playlist from the named step, then loops the whole playlist. |
| Play playlist step | `<playlist>,<step>` | Plays just that one step. |
| Play specified playlist step once only | `<playlist>,<step>` | Plays that one step and then stops. |
| Play specified playlist step n times | `<playlist>,<step>,<n>` | Plays that step n times. |
| Play specified step in specified playlist looped | `<playlist>,<step>` | Plays that step over and over. |
| Play one random step in specified playlist | `<playlist>` | Plays one randomly chosen step, then stops. |
| Jump to random step in specified playlist | `<playlist>` | Starts the playlist at a randomly chosen step and carries on playing from there. |

Random choices skip steps set to play only at the start or end of the playlist, and need at least 4 other steps to be really random.

The "selected" commands work on the xSchedule window's selection, so they are meant for buttons and hot keys in xSchedule itself; they fail from the web or API.

## Stopping

| Command | Parameters | What it does |
|---|---|---|
| Stop all now | none | Stops everything that is playing and all active schedules, and empties the song queue. |
| Stop | none | **(needs playing)** Stops the playlist that is playing. If another schedule is on, the next highest priority one takes over. |
| Stop specified playlist | `<playlist>` | **(needs playing)** Stops that playlist, even if it is paused waiting for a higher priority one. |
| Stop specified playlist at end of current step | `<playlist>` | **(needs playing)** Stops that playlist when its current step finishes. |
| Stop specified playlist at end of current loop | `<playlist>` | **(needs playing)** Stops that playlist when it reaches the end, after any steps set to play once at the end. |
| Stop playlist at end of current step | none | **(needs playing)** Stops the playing playlist when its current step finishes. |
| Stop playlist at end of current loop | none | **(needs playing)** Stops the playing playlist when it reaches the end, after any end steps. |
| Jump to play once at end at end of current step and then stop | none | **(needs playing)** Lets the current step finish, then plays the steps set to play once at the end (for example a "goodnight" sequence), then stops. |

A stopped schedule stays stopped until its off time. See [Schedules](Schedules#restarting-a-stopped-schedule) and the restart commands below.

## Moving around the playing playlist

| Command | Parameters | What it does |
|---|---|---|
| Pause | none | **(needs playing)** Pauses the playing playlist, or resumes it if paused. |
| Next step in current playlist | none | **(needs playing)** Jumps straight to the next step. When playing queued songs, the current song is removed from the queue. |
| Prior step in current playlist | none | **(needs playing)** Jumps back to the step that played before this one. |
| Restart step in current playlist | none | **(needs playing)** Starts the current step again from the beginning. |
| Jump to specified step in current playlist | `<step>` | **(needs playing)** Jumps to the named step now; the playlist carries on from there. |
| Jump to specified step in current playlist at the end of current step | `<step>` | **(needs playing)** Jumps to the named step when the current step finishes. |
| Jump to random step in current playlist | none | **(needs playing)** Jumps to a randomly chosen step (not a start-only or end-only step). |
| Add n Seconds To Current Step Position | `<n>` | **(needs playing)** Moves forward n seconds in the current step (back, if n is negative). |
| Set step position | `<n>` | **(needs playing)** Moves to a point in the current step, where 0 is the start and 255 the end. Values outside that range are taken as 0 or 255. |
| Set step position ms | `<n>` | **(needs playing)** Moves to n milliseconds into the current step. |

## Playlist modes

| Command | Parameters | What it does |
|---|---|---|
| Toggle loop current step | none | **(needs playing)** Turns repeating the current step on or off. |
| Toggle current playlist loop | none | **(needs playing)** Turns looping the playing playlist on or off. |
| Toggle current playlist random | none | **(needs playing)** Turns random order on or off for the playing playlist. Needs at least 4 steps that are not start-only or end-only. |
| Refresh current playlist | none | **(needs playing)** Reloads the playing playlist after you have changed it and starts the current step again (or the playlist from the start if that step no longer exists). |

## Song queue (jukebox)

Queued songs play one after another, over schedules with priority 1 to 10 (see [Schedules](Schedules#how-overlapping-schedules-are-resolved)). This is how jukebox pages and the [Remote Falcon plugin](Remote-Falcon-Plugin) play requests.

| Command | Parameters | What it does |
|---|---|---|
| Enqueue playlist step | `<playlist>,<step>` | Adds the step to the end of the queue. A step that is already last in the queue is not added again. |
| Clear playlist queue | none | **(needs playing)** Empties the queue. |

## Event playlists

Event playlists play a step **on top of** whatever is already playing, without interrupting it. Their data overwrites almost everything underneath. They are used for effects triggered by [events](Events), buttons or visitors.

| Command | Parameters | What it does |
|---|---|---|
| Run event playlist step | `<playlist>,<step>` | Plays the step once over the show. |
| Run event playlist step looped | `<playlist>,<step>` | Plays the step over and over until stopped. |
| Run event playlist step unique | `<playlist>,<step>` | As "Run event playlist step", but first stops anything from the same playlist that is already running as an event. |
| Run event playlist step unique looped | `<playlist>,<step>` | The looped version of the above. |
| Run event playlist step if idle | `<playlist>,<step>` | Plays the step once, unless something from that playlist is already playing as an event. |
| Run event playlist step if idle looped | `<playlist>,<step>` | The looped version of the above. |
| Stop event playlist | `<playlist>` | Stops that playlist if it is running as an event. |
| Stop event playlist if playing step | `<playlist>,<step>` | Stops that event playlist only if the named step is playing. |
| Stop all event playlists | none | Stops every running event playlist. |

## Background playlist

| Command | Parameters | What it does |
|---|---|---|
| Set playlist as background | `<playlist>` | Makes the playlist the background playlist. |
| Clear background playlist | none | Stops the background playlist. |

See [Playlists](Playlists) for what a background playlist is.

## Schedules

| Command | Parameters | What it does |
|---|---|---|
| Activate specified schedule | `<schedule>` | Enables every schedule with that name. |
| Deactivate specified schedule | `<schedule>` | Disables every schedule with that name. |
| Activate all schedules | none | Enables all schedules. |
| Deactivate all schedules | none | Disables all schedules. |
| Restart selected schedule | none | Restarts the schedule selected in the xSchedule window from the start of its playlist, using its latest settings. Useful after editing a schedule. Only works from the xSchedule window. |
| Restart named schedule | `<schedule>` | Restarts a schedule that is on but was stopped, so it plays again tonight. |
| Restart playlist schedules | `<playlist>` | Restarts any of that playlist's active schedules that have stopped. |
| Restart all schedules | none | Forgets all running schedules and checks them again, so any schedule that should be on starts afresh. |
| Add to the current schedule n minutes | `<n>` | **(needs playing)** Moves the playing schedule's off time n minutes later, for tonight only. It can run past midnight. |

## Volume, brightness and output

| Command | Parameters | What it does |
|---|---|---|
| Set volume to | `<n>` | Sets the volume, 0 to 100. |
| Adjust volume by | `<n>` | Turns the volume up by n (down if negative), staying within 0 to 100. |
| Toggle mute | none | Mutes the audio, or unmutes it back to the volume it had. |
| Set brightness to n% | `<n>` | Sets the overall brightness of every channel, 0 to 100. |
| Increase brightness by n% | `<n>` | Changes the overall brightness by n (negative to dim). |
| Toggle output to lights | none | Starts or stops sending data to the lights. |

Brightness applies to every channel, so it is mainly useful in all-pixel shows. To dim only some lights use [Output Processing](Output-Processing).

## Text, matrices and pixel overlays

These commands are mostly used by the [REST API](REST-API) and custom web pages, and are not offered for buttons or events.

| Command | Parameters | What it does |
|---|---|---|
| Set current text | `<text item name>,<text>,<properties>` | Changes the text shown by a Text playlist item that is playing (in the current or background playlist). All three parts must be present, though the properties may be blank (`Greeting,Merry Christmas,`). Properties are `name=value` pairs separated by `\|`: color (or colour), blendmode, speed, orientation, movement, font, x, y. |
| Set pixels | `<start channel>,<blend mode>` | Sets channels from data sent with the request. The data stays on until replaced. |
| Set pixel range | `<start channel>,<channels>,<colour>,<blend mode>` | Sets a range of channels to a colour (a colour name or `#RRGGBB`). A channel count of 0 removes the range. |
| Clear all overlays | none | Removes everything set with "Set pixels" and "Set pixel range". |

The blend modes are: Overwrite, Overwrite if zero, Overwrite if black, Overwrite skip black, Mask out if not zero, Mask out if not black, Mask out if black, Mask out if zero, Average, Maximum, Minimum, Brightness.

See [Matrices](Matrices) for setting up matrices for text.

## Test mode, modes and timing

| Command | Parameters | What it does |
|---|---|---|
| Start test mode | `<mode>\|<model>\|<interval>\|<level 1>\|<level 2>` | Starts test mode. A single parameter with the values separated by `\|`; everything after the mode is optional. Modes are those in the test dialog (for example Alternate, Foreground, A-B-C, A-B-C-All, A-B-C-All-None). A blank model tests all channels; a named model (as saved by xLights) tests only its channels. Interval is in milliseconds; levels are channel values 0 to 255. |
| Stop test mode | none | Leaves test mode. |
| Set mode | `<mode>\|<mode>\|...` | Sets xSchedule's sync mode: Standalone, Test, Master_FPPUnicast, Master_FPPUnicastCSV, Master_FPPBroadcast, Master_Artnet, Master_MIDI, Master_OSC, Remote_FPP, Remote_FPPCSV, Remote_Artnet, Remote_MIDI, Remote_OSC or Remote_SMPTE. You can combine several master modes but only one remote mode. FPP multicast master can only be chosen in the xSchedule window. See [Synchronisation](Synchronisation). |
| Set frame interval to ms | `<n>` | **(needs playing)** Plays frames every n milliseconds (15 to 10000), overriding the sequence's frame rate. 0 goes back to the sequence's own rate. |
| Adjust frame interval by ms | `<n>` | **(needs playing)** Changes the frame interval by n milliseconds. Reaching 0 goes back to the sequence's own rate; anything else is kept between 15 and 10000. |

## Plugins

| Command | Parameters | What it does |
|---|---|---|
| Start plugin | `<plugin>` | Starts the plugin (named as on the **Plugins** menu). |
| Stop plugin | `<plugin>` | Stops the plugin. |
| Fire plugin event | `<plugin>\|<data>` | Sends an event to the named plugin, or to all plugins if the name is `*`. The data is up to the plugin. |
| Send command to plugin | `<plugin>,<command>,<parameters>` | Sends a command to the plugin. The commands and their `\|`-separated parameters (optional) are defined by the plugin. |

See [Plugins](Plugins).

## Other commands

| Command | Parameters | What it does |
|---|---|---|
| Run command at end of current step | `<command>,<parameters>` | **(needs playing)** Runs another command when the current step finishes, rather than straight away. Everything after the first comma is that command's parameters, for example `Play specified playlist,Finale`. |
| Run process | `<playlist>,<step>,<run process item>` | Runs a Run Process item from a playlist without interrupting what is playing. Useful for scripts. |
| PressButton | `<button label>` | Runs a user [button](Buttons)'s command, as if it were pressed. Used by the web interface. Not offered for buttons or events. Buttons that press each other in a loop fail with an error. |
| Save schedule | none | Saves the show (as **File > Save** does). |
| Change show folder | `<folder>` | Switches xSchedule to another show folder, if it exists. Blank reloads the current show folder. |
| Bring to foreground | none | Brings the xSchedule windows to the front on the show computer. Not offered for buttons or events. |
| Close xSchedule | none | Shuts xSchedule down. |

## When commands are not available

- **Playing queued songs.** While the song queue is playing, these commands are refused ("Command not valid when running in queued mode."): Stop, the three "Stop specified playlist" commands, "Stop playlist at end of current step/loop", Prior step in current playlist, Jump to play once at end at end of current step and then stop, the "Jump to random step" and "Jump to specified step" commands, Play one random step in specified playlist, Toggle loop current step, Toggle current playlist random, Toggle current playlist loop and Refresh current playlist. Use "Stop all now", "Next step in current playlist" or "Clear playlist queue" instead.
- **FPP Remote mode.** When xSchedule is a remote following another player (see [Synchronisation](Synchronisation)), only these commands work: the event playlist commands, volume, mute and brightness, Toggle output to lights, Save schedule, PressButton, the Activate/Deactivate schedule commands, the text and pixel overlay commands, Run process, the background playlist commands, Change show folder, Set mode, Fire plugin event, Bring to foreground and Close xSchedule.

## Renamed commands

Some commands were renamed. Old names no longer work and give "Unknown command.", so update any buttons, events, Run Command items or web pages that use them:

| Old name | New name |
|---|---|
| Play specified playlist if not playing | Play specified playlist if not running |
| Play specified playlist if nothing playing | Play specified playlist if nothing running |
| Stop specified playlist at the end of the current step | Stop specified playlist at end of current step |
| Stop specified playlist at the end of the current loop | Stop specified playlist at end of current loop |
| Stop event playlist if running step | Stop event playlist if playing step |
