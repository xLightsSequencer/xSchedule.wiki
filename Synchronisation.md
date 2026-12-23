# Synchronisation

xSchedule can keep other players in step with it, or follow another player, so that several computers, FPP players or show-control systems play the same show at the same moment.

- As a **master**, xSchedule plays the show and sends out where it is up to. FPP players, other copies of xSchedule, or anything that understands timecode follow along.
- As a **remote**, xSchedule does not run its own schedules. It waits for a master and plays whatever the master tells it to, at the position the master is at.

A typical use is a show PC running xSchedule as the master, with FPP players around the yard as remotes playing the same sequences on their own controllers. Another is xSchedule as a remote following a lighting desk, a video server or a DAW that sends timecode.

All the settings are in the **Modes** menu.

## The Modes menu

| Menu item | What it does |
|---|---|
| Test | Turns on test mode (see [Main Window](Main-Window)). While it is ticked all master and remote modes are switched off; unticking it puts them back as they were. |
| Master > | A sub-menu of master modes. Tick as many as you need: xSchedule sends to all of them at once. |
| Remote > | A sub-menu of remote modes. Only one can be chosen at a time; **Disabled** means xSchedule is not a remote. The sub-menu also holds **Configure**, the remote timing settings. |
| Configure FPP Remotes | The list of FPP players to send unicast sync to. |
| Configure OSC | OSC timecode settings, for both master and remote. |
| Configure MIDI Timecode | MIDI timecode device, format and offset, for both master and remote. |
| Configure Test | Test mode settings. |

The modes you choose are remembered when xSchedule restarts.

You can be a master and a remote at the same time, for example a remote that follows Art-Net timecode while also sending FPP sync on to FPP players.

## Master modes

Under **Modes > Master**:

| Menu item | What it sends | Who can follow it |
|---|---|---|
| FPP Broadcast | FPP MultiSync packets to every device on the local network (broadcast). | FPP players set to remote mode, and xSchedule in **FPP** remote mode. |
| FPP Multicast (Preferred) | FPP MultiSync packets to the FPP multicast group. This is the recommended choice for FPP. | FPP players set to remote mode, and xSchedule in **FPP** remote mode. |
| FPP Unicast | FPP MultiSync packets sent directly to each address in **Configure FPP Remotes**. Use it when broadcast or multicast does not reach your players, for example across routers or on Wi-Fi that drops them. | The players listed in **Configure FPP Remotes**. |
| FPP Unicast CSV | Sync in FPP's older text (CSV) format, sent to each address in **Configure FPP Remotes**. Only sent for steps that play an FSEQ. | Players that need the CSV format, and xSchedule in **FPP CSV** remote mode. |
| ARTNet Timecode | Art-Net timecode, broadcast on the local network. The frame rate is set by **ARTNet Time Code Format** in [Options](Options). | Anything that follows Art-Net timecode, including xSchedule in **ARTNet Timecode** remote mode. |
| OSC | An OSC message carrying the time or frame position, sent to the address and port in **Configure OSC**. | Show-control software and xSchedule in **OSC** remote mode. |
| MIDI Timecode | MIDI timecode (MTC) and MIDI clock on the output device chosen in **Configure MIDI Timecode**. | DAWs, lighting desks and other MIDI gear, and xSchedule in **MIDI Timecode** remote mode. |

### What the FPP modes send

For each step that is playing, the FPP modes send the name of the step's FSEQ file and how far into it the show is. For a step without an FSEQ (for example an audio only step) they send the media file's name instead. The FPP players must have files with the **same names** for them to play.

### What the timecode modes send

Art-Net and MIDI timecode count from the start of the playlist, not from the start of each song, so a remote must have the same playlist with the same step lengths to land on the right song. Two settings change this:

- **Use Song#:MM:SS timecode format** in [Options](Options): the hours part of the timecode carries the step's position in the playlist (the first step is 0) and the minutes, seconds and frames carry the time within that step. If the MIDI timecode offset is an hour or more, its whole hours are added to the step's position, so set the same offset on the master and the remote. This only applies to Art-Net and MIDI timecode.
- **Time Code Override** on a playlist step (see [Playlists](Playlists)): with it ticked, the step's **Base Time** is added to the Art-Net and MIDI timecode sent while that step plays. Use it to move a song to the timecode the receiving system expects.

The OSC master sends the time within the current step; see [Configure OSC](#configure-osc).

### FPP remotes and your own outputs

When any FPP master mode is on and you turn on output to the lights, xSchedule turns off any of its own network outputs whose IP address is in the **Configure FPP Remotes** list. This stops xSchedule sending channel data to a player that is already playing the sequence itself. The only way to turn those outputs back on is to restart xSchedule.

## Remote modes

Under **Modes > Remote**:

| Menu item | Follows | How it finds what to play |
|---|---|---|
| Disabled | Nothing. xSchedule runs its own schedules as normal. | |
| FPP | FPP MultiSync from an FPP master or another xSchedule (broadcast, multicast or unicast). | Looks through all your playlists for a step that plays an FSEQ with the same file name the master sent, and plays that step at the master's position. |
| FPP CSV | FPP sync in the CSV format. | The same as **FPP**. |
| ARTNet Timecode | Art-Net timecode on the network. | Uses the timecode as a position in a playlist (see below). |
| OSC | OSC timecode messages, received on the remote port in **Configure OSC**. | The OSC path names the step (or timing item) to play, and the message value gives the position in it. |
| MIDI Timecode | MIDI timecode from the input device chosen in **Configure MIDI Timecode**. | Uses the timecode as a position in a playlist (see below). |
| SMPTE LTC | SMPTE linear timecode (LTC) arriving as audio on an input device, for example from a timecode generator or a track of the show audio. Set the device and frame rate with **SMPTE Input Device** and **SMPTE Timecode Frame Rate** in [Options](Options). | Uses the timecode as a position in a playlist (see below). |
| Configure | Opens **Remote Mode Settings** (below). | |

### Timecode remotes (Art-Net, MIDI and SMPTE)

Timecode is just a time, so xSchedule needs a playlist to place it in:

- If a playlist is already playing, the timecode is treated as a position in that playlist. xSchedule works out which step should be playing at that time, jumps to it if needed, and moves it to the right position.
- If nothing is playing, xSchedule uses the **first playlist** in your list, starting the step that falls at that time.
- If the timecode is beyond the end of the playlist, the playlist stops.
- With **Use Song#:MM:SS timecode format** ticked in Options, the hours part of the timecode picks the step (0 is the first step) and the rest is the position within it.

Put the playlist the remote should follow at the top of your list, with step lengths that match the master's.

### How xSchedule behaves as a remote

- **Schedules do not run.** The master decides what plays and when. The main window shows **Remote**, and the scheduled indicator's tooltip says which remote mode is active (for example "FPP remote.").
- When the master starts a song, xSchedule starts the matching step; when the master moves on, xSchedule follows.
- On a MIDI Timecode remote, a MIDI Stop message pauses the playlist and a MIDI Start message resumes it.
- When the master stops, the lights are turned off if **When in remote mode turn off lights when master stops** is ticked in [Options](Options); otherwise the last frame is left showing.
- With **Suppress audio on remotes** ticked in Options, the remote plays sequences and video without playing their audio, which is usual when the master or another device plays the sound.
- With **Timecode remote wait for next song** ticked in Options, a timecode remote stops at the end of a step and waits for the timecode to start the next one, instead of moving on to the next step by itself.
- Small differences between the remote and the master are smoothed out: xSchedule only moves its position when it is out by more than **Ignore Jitter** (below).

### Remote Mode Settings

**Modes > Remote > Configure** opens **Remote Mode Settings**:

| Setting | Meaning |
|---|---|
| Remote Offset (milliseconds): | Added to every time received from the master (-5000 to 5000). Use a positive value if the remote's lights run behind the master, for example because of delays in the network or controllers, and a negative value if they run ahead. |
| Ignore Jitter (milliseconds): | How far (0 to 1000 ms) the remote's position may differ from the master's before xSchedule corrects it. A small value keeps things tight; a larger one avoids constant small jumps on a busy or wireless network. |

## Configure FPP Remotes

**Modes > Configure FPP Remotes** opens **FPP Remote IP Addresses**, the list of players that **FPP Unicast** and **FPP Unicast CSV** send to.

| Button | What it does |
|---|---|
| Add | Add a player. Enter its IP address or host name. The broadcast address 255.255.255.255 and duplicates are not accepted. |
| Edit | Change the selected address. |
| Delete | Remove the selected address. |
| Close | Close the dialog. Changes take effect straight away. |

Remember that while an FPP master mode is on, xSchedule's own outputs to these addresses are turned off (see [FPP remotes and your own outputs](#fpp-remotes-and-your-own-outputs)).

## Configure OSC

**Modes > Configure OSC** opens **Open Sound Control Configuration**.

### Message Content

What the OSC master sends in each message:

| Setting | Meaning |
|---|---|
| Time | Send the time within the current step, as **Seconds (float)** or **Milliseconds (int)**. |
| Frames | Send the frame number within the current step, as **Default (int)** (the show's own frame rate), **24 fps (int)**, **25 fps (int)**, **29.97 fps (int)**, **30 fps (int)** or **60 fps (int)**, or **Progress (float)**, which is how far through the step it is, from 0.0 to 1.0. |

### Master

| Setting | Meaning |
|---|---|
| Path | The OSC path to send. `%STEPNAME%` is replaced with the name of the playing step and `%TIMINGITEM%` with the timing item name. The default is `/Timecode/%STEPNAME%`. The path must start with `/` and must not end with `/`. |
| Broadcast | Send to every device on the local network instead of one address. |
| IP Address | The address to send to when **Broadcast** is not ticked. |
| Port | The port to send to (default 9000). |

### Remote

| Setting | Meaning |
|---|---|
| Path | The form of path to expect from the master: `/Timecode/%STEPNAME%` (the path ends with the step name) or `/Timecode/%TIMINGITEM%` (the path ends with a timing item name). |
| Port | The port xSchedule listens on for OSC (default 9000). [OSC events](Events#osc) are received on this port too. |

For two copies of xSchedule, set the master's **Port** and the remote's **Port** to the same number, and use matching paths.

## Configure MIDI Timecode

**Modes > Configure MIDI Timecode** opens **Configure MIDI Timecode**.

| Setting | Meaning |
|---|---|
| Midi Device: | The MIDI device to use. Pick an **Output** device for the **MIDI Timecode** master and an **Input** device for the **MIDI Timecode** remote. |
| Format: | The timecode frame rate: **24 fps**, **25 fps**, **29.97 fps** or **30 fps**. |
| Time offset (milliseconds): | Added to the time the master sends, and taken off the time a remote receives. Use it when the other system expects the show to start at a set timecode, for example 3600000 to start at one hour. |

## Related options

These settings in [Options](Options) affect synchronisation:

| Option | Meaning |
|---|---|
| When in remote mode turn off lights when master stops | Turn the lights off when the master stops, rather than leaving the last frame showing. |
| Suppress audio on remotes | Do not play audio while xSchedule is a remote. |
| Use Song#:MM:SS timecode format | Art-Net and MIDI timecode use the hours for the step number and the rest for the time within the step. Applies to both master and remote. |
| Timecode remote wait for next song | A timecode remote waits at the end of a step for the timecode to start the next one. |
| ARTNet Time Code Format | The frame rate of Art-Net timecode sent as master: **Film - 24 fps**, **EBU - 25 fps**, **DF - 29.97 fps** or **SMPTE - 30 fps**. |
| SMPTE Timecode Frame Rate | The frame rate of the SMPTE LTC xSchedule listens to. |
| SMPTE Input Device | The audio input that carries the SMPTE LTC signal. |
| Force Local IP | On a PC with more than one network card, which one xSchedule sends and listens on, including for sync. |

## Example setups

### xSchedule master with FPP players

1. Copy the same FSEQ files (and media, if the players play audio) to each FPP player.
2. Put each FPP player into remote mode in FPP's own settings.
3. In xSchedule tick **Modes > Master > FPP Multicast (Preferred)**.
4. If a player does not follow, also add it in **Modes > Configure FPP Remotes** and tick **FPP Unicast**.
5. Play a playlist. The players start, follow and stop with xSchedule.

### Two copies of xSchedule

1. On both PCs, use playlists whose steps play FSEQ files with the same names.
2. On the master, tick **Modes > Master > FPP Multicast (Preferred)**.
3. On the remote, choose **Modes > Remote > FPP**.
4. On the remote, use **Modes > Remote > Configure** to adjust **Remote Offset** if its lights run slightly ahead or behind.

### Following a timecode source

1. On the xSchedule remote, make the playlist to follow the first playlist in the list, with step lengths that match the source's song lengths.
2. Choose **Modes > Remote > ARTNet Timecode**, **MIDI Timecode** or **SMPTE LTC** to match the source. For MIDI choose the input device in **Configure MIDI Timecode**; for SMPTE choose the audio input and frame rate in Options.
3. Start the source. xSchedule starts the playlist at the matching position.

## Troubleshooting

- **Remote does nothing:** check that the firewall on the remote PC allows the incoming traffic, and that **Force Local IP** (if set) is the network the master is on. An FPP remote only plays files it has a playlist step for: check that one of its playlists has a step playing an FSEQ with exactly the name the master sends. **Tools > View Log** can help.
- **Wrong song on a timecode remote:** the remote's first playlist (or the playlist already playing) must have the same steps and step lengths as the master's, or turn on **Use Song#:MM:SS timecode format** on both.
- **Lights flicker or stutter on a remote:** increase **Ignore Jitter** in **Remote Mode Settings**.

See also [Troubleshooting](Troubleshooting) and [FAQ](FAQ).
