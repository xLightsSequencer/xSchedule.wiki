# Playlist Item Types

Every step in a [playlist](Playlists) holds one or more items. This page describes each kind of item and its settings, as they appear in the playlist editor. To add one, select a step and use **Add Item...** (or right-click the tree); see [The Add Item menu](Playlists#the-add-item-menu).

## Settings most items share

| Setting | Meaning |
|---|---|
| **Name:** | Name shown in the playlist tree. Items that play a file (FSEQ, Audio, Video, Image, ESEQ) take their name from the file instead. |
| **Delay:** | Seconds after the step starts before this item starts (for example `2.500`). |
| **Duration:** | Seconds the item runs for, for items without a file of their own. The step lasts at least as long as **Delay** plus **Duration** unless something else sets its length (see [How a step's length is worked out](Playlists#how-a-steps-length-is-worked-out)). |
| **Priority:** | Higher-priority items are applied on top of lower ones. Among FSEQ items, the highest priority sets the step's timing. Default 5. |
| **Blend Mode:** | How this item's light data is combined with what lower-priority items have already produced. See [Blend modes](#blend-modes). |
| **Start Channel:** | First channel the item works on. You can type an absolute channel number, `#universe:channel`, `#ip:universe:channel` or `!controller:channel`; the number shown beside the box is the absolute channel it works out to. |
| **Audio Device:** | Which sound output plays the item's audio. **(Default)** uses the computer's default output. |
| **Override Volume** | Play this item at the volume set on the slider (0 to 100) instead of xSchedule's current volume. |

### Variables

Many text fields (URLs, MQTT and serial data, file names and contents, process command lines, text to display) can include variables that are filled in when the item runs. Hover over the field in the editor to see the full list for that item. The common ones are:

| Variable | Replaced with |
|---|---|
| `%RUNNING_PLAYLIST%` | Name of the playing playlist |
| `%RUNNING_PLAYLISTSTEP%`, `%STEPNAME%` | Name of the current step |
| `%NEXTSTEPNAME%` | Name of the next step |
| `%RUNNING_PLAYLISTSTEPMS%` | Position in the current step, in milliseconds |
| `%RUNNING_PLAYLISTSTEPMSLEFT%` | Time left in the current step, in milliseconds |
| `%RUNNING_SCHEDULE%` | Name of the running schedule |
| `%TITLE%`, `%ARTIST%`, `%ALBUM%` | Tags from the song's MP3 file |
| `%DATE%`, `%TIME%`, `%TIMESTAMP%` | Current date, time, timestamp |
| `%MACHINENAME%` | The computer's name |
| `%SHOWDIR%` | The show folder (File, OSC and Run Process items) |

## Blend modes

Items that send light data (FSEQ, FSEQ & Video, ESEQ, All Set, Set Colour, Text, Screen Map, Colour Organ, Microphone) have a **Blend Mode:**. Within a step, items are applied from the lowest **Priority** to the highest; the blend mode says how each item is combined with what the lower-priority items (and, for a [background playlist](Playlists#background-playlist), the main playlist) have already put there. "Existing" below means what is already there; "this item" means the item being applied.

| Blend mode | Result |
|---|---|
| **Overwrite** | This item replaces the existing data. The default for most items. |
| **Overwrite if zero** | Each channel is replaced only where the existing value is 0. |
| **Overwrite skip black** | Each pixel is replaced only where this item's pixel is not black, so black areas of this item are "transparent". |
| **Overwrite if black** | Each pixel is replaced only where the existing pixel is black. |
| **Mask out if not zero** | Channels are turned off wherever this item's channel is not 0. |
| **Mask out if zero** | Channels are turned off wherever this item's channel is 0. |
| **Mask out if not black** | Pixels are turned off wherever this item's pixel is not black. |
| **Mask out if black** | Pixels are turned off wherever this item's pixel is black. |
| **Average** | Each channel becomes the average of the existing value and this item's. |
| **Maximum** | Each channel takes the higher of the two values. |
| **Minimum** | Each channel takes the lower of the two values. |
| **Brightness** | This item acts as a brightness level: 0 turns the channel off, 255 leaves it unchanged, values in between dim it in proportion. |

"Channel" modes work on each channel separately. "Pixel" modes (black / not black) treat each group of three channels as one RGB pixel.

---

## Sequences

### FSEQ

Plays an xLights sequence (`.fseq`) and, normally, the audio it was sequenced to. This is the item used for songs. When a step holds an FSEQ, it sets how long the step lasts.

| Setting | Meaning |
|---|---|
| **FSEQ File:** | The sequence to play. |
| **Blend Mode:** | See [Blend modes](#blend-modes). |
| **Limit Channels** | Only send part of the sequence: the channels from **Start Channel:** for **Channels:** channels. Without it, every channel in the sequence is sent. |
| **Start Channel:** / **Channels:** | The range used when **Limit Channels** is ticked. |
| **Override Audio** | Play the file chosen in **Audio File:** instead of the audio named inside the sequence. |
| **Audio File:** | Audio used when **Override Audio** is ticked. Otherwise it shows the audio the sequence refers to. |
| **Fast start audio** | Decode the audio ahead of time, so the song starts without a pause. Uses more memory. |
| **Override Volume** | Play at the slider's volume instead of the current volume. |
| **Audio Device:** | Sound output for this song. |
| **Priority:** | When a step holds several FSEQ items, the one with the highest priority sets the timing. |
| **Delay:** | Seconds after the step starts before the sequence starts. |

### FSEQ & Video

Plays a sequence and a video together, for example a song with matching video on a projector or a screen in the yard. The sequence sets the step's timing; the video is shown in a window that you position on screen.

All the FSEQ settings above, plus:

| Setting | Meaning |
|---|---|
| **Video File:** | The video to play alongside the sequence. |
| **Position Window** | Opens a window you move and size to where the video should appear. The current position and size are shown next to the button. |
| **Topmost Window** | Keep the video window above other windows. |
| **Suppress Virtual Matrix** | Hide [virtual matrices](Matrices) while this video plays. |
| **Cache Video** | Decode the video ahead of time for smoother playback, at the cost of memory. |
| **Loop video** | Start the video again if it ends before the step does. |
| **Use Media Player** | Play the video with the system media player instead of xSchedule's own video player. **Cache Video** and the fades are not available with it. |
| **Fade In MS:** / **Fade Out MS:** | Fade the video in from black and out to black over this many milliseconds. |

### ESEQ

Plays an effect sequence (`.eseq`) exported from xLights. An ESEQ holds the data for part of a show and the channels it belongs on, so it is typically layered over another item, for example to add an effect to one prop on top of a running sequence.

| Setting | Meaning |
|---|---|
| **ESEQ File:** | The effect sequence to play. |
| **Blend Mode:** | See [Blend modes](#blend-modes). |
| **Priority:** | Give it a higher priority than the item it should be layered over. |
| **Delay:** | Seconds after the step starts before it plays. |

---

## Audio, video and pictures

### Audio

Plays an audio file with no lights of its own: for an announcement, music between shows, or audio with lights provided by other items in the step. The audio sets the step's length unless the step also holds an FSEQ.

| Setting | Meaning |
|---|---|
| **Audio File:** | The file to play. |
| **Override Volume** | Play at the slider's volume instead of the current volume. |
| **Fast Start Audio** | Decode the audio ahead of time so it starts without a pause. |
| **Audio Device:** | Sound output to use. |
| **Priority:** | Used when deciding which item sets the step's timing. |
| **Delay:** | Seconds after the step starts before it plays. |

### Video

Plays a video file in a window on screen, for a projector or a TV. Combined with [virtual matrices](Matrices), the picture can also be sent to pixel props.

| Setting | Meaning |
|---|---|
| **Video File:** | The video to play. |
| **Position Window** | Opens a window you move and size to where the video should appear. The current position and size are shown next to the button. |
| **Topmost Window** | Keep the video window above other windows. |
| **Suppress Virtual Matrix** | Hide [virtual matrices](Matrices) while this video plays. |
| **Cache Video** | Decode the video ahead of time for smoother playback. |
| **Loop Video** | Start the video again if it ends before the step does. |
| **Use Media Player** | Play the video with the system media player instead of xSchedule's own video player. **Cache Video** and the fades are not available with it. |
| **Fade In MS:** / **Fade Out MS:** | Fade the video in from black and out to black over this many milliseconds. |
| **Delay:** | Seconds after the step starts before it plays. |

### Image

Shows a picture in a window on screen, the same way as a video.

| Setting | Meaning |
|---|---|
| **Image File:** | The picture to show. |
| **Position Window** | Opens a window you move and size to where the picture should appear. |
| **Topmost Window** | Keep the picture window above other windows. |
| **Suppress Virtual Matrix** | Hide [virtual matrices](Matrices) while the picture is shown. |
| **Duration:** | Seconds to show it for. |
| **Delay:** | Seconds after the step starts before it appears. |

---

## Light effects

These items produce or change light data without a sequence file. Most work on a range of channels or pixels. Remember that items are applied in **Priority** order: items that change what is already there (Dim, Fade) need a higher priority than the items they act on.

### All Set

Listed as **Add All Set** in the menu. Sets every channel (or a range of channels) to one value, for example 0 to blank everything, or 255 to turn everything fully on.

| Setting | Meaning |
|---|---|
| **Duration:** | Seconds to hold the value. |
| **Value:** | Level from 0 to 255 to set the channels to. |
| **Fade to zero** | Fade from **Value** down to 0 over the duration. |
| **Limit Channels** | Only set the channels from **Start Channel:** for **Channels:** channels. Without it, every channel is set. |
| **Start Channel:** / **Channels:** | The range used when **Limit Channels** is ticked. |
| **Blend Mode:** | See [Blend modes](#blend-modes). |
| **Priority:** | Order of layering within the step. |
| **Delay:** | Seconds after the step starts before it starts. |

### Set Colour

Sets every pixel (or a range of pixels) to one colour.

| Setting | Meaning |
|---|---|
| **Duration:** | Seconds to hold the colour. |
| **Value:** | The colour, chosen with the colour picker. |
| **Fade to black** | Fade from the colour to black over the duration. |
| **Limit Nodes** | Only set the pixels from **Start Channel:** for **Nodes:** pixels. Without it, every pixel is set. |
| **Start Channel:** / **Nodes:** | The range used when **Limit Nodes** is ticked. A node is one RGB pixel (three channels). |
| **Blend Mode:** | See [Blend modes](#blend-modes). |
| **Priority:** | Order of layering within the step. |
| **Delay:** | Seconds after the step starts before it starts. |

### Fade

Fades the lights produced by the step's other items in or out, for example to fade the end of a song to black.

| Setting | Meaning |
|---|---|
| **Duration:** | Seconds the fade takes. |
| **Remainder of step time** | Fade over the rest of the step, from the item's delay to the end of the step, instead of a fixed duration. |
| **Mode:** | **Fade In** (from dark up to full) or **Fade Out** (from full down to dark). |
| **Limit Channels** | Only fade the channels from **Start Channel:** for **Channels:** channels. Without it, every channel is faded. |
| **Start Channel:** / **Channels:** | The range used when **Limit Channels** is ticked. |
| **Priority:** | Must be higher than the items being faded. |
| **Delay:** | Seconds after the step starts before the fade begins. To fade out the last 5 seconds of a song, set the delay to the song length minus 5, or tick **Remainder of step time**. |

### Dim

Dims a range of channels to a percentage of their level, for example to bring down props that are too bright, or as an "every step" step so the whole show is dimmed.

| Setting | Meaning |
|---|---|
| **Name:** | Name shown in the tree. |
| **Dim:** | Percentage of the current level to keep: 100 leaves it unchanged, 50 halves it. |
| **Start Channel:** / **Channels:** | The channels to dim. |
| **Priority:** | Must be higher than the items being dimmed. |
| **Duration:** | Seconds to keep dimming. |

To dim outputs permanently, rather than from a playlist, see [Output Processing](Output-Processing).

### Text

Draws text on a [matrix](Matrices): a song title, a message, the time, or a countdown to the next show. The text can scroll.

| Setting | Meaning |
|---|---|
| **Name:** | Name shown in the tree. The "Set current text" command finds a Text item by this name to change its text while it plays. |
| **Matrix:** | The matrix to draw on. Set matrices up first in Edit > Matrices. |
| **Type:** | **Normal**: shows the text. **Countdown**: counts down to a date and time. **Countdown Seconds**: counts down a number of seconds. **File Read**: shows the contents of a text file, read again every second, so changes to the file show up within a second. |
| **Text:** | Depends on **Type:**. The label changes to **Text**, **To Date/Time**, **Seconds** or **File Path** to match. |
| **Format:** | What to display, using variables (see below). Hover over it for the full list for the chosen type. |
| **Font:** | Font, size and text colour. |
| **Orientation:** | **Normal**, **Vertical Up**, **Vertical Down**, **Rotate Up 90** or **Rotate Down 90**. |
| **Movement:** | **None**, **Right to Left**, **Left to Right**, **Bottom to Top** or **Top to Bottom**. |
| **Speed:** | How fast the text moves. |
| **Blend Mode:** | See [Blend modes](#blend-modes). |
| **Render when text is blank** | Still draw on the matrix when there is no text to show, which blanks it. Untick it to leave the matrix alone (for example to let what is underneath show) while the text is empty. |
| **X Position:** / **Y Position:** | Where on the matrix the text starts. |
| **Priority:** | Order of layering within the step. |
| **Duration:** | Seconds to show the text. |
| **Delay:** | Seconds after the step starts before the text appears. |
| **Parameter 1:** | Extra value used by some variables. |

Besides the common [variables](#variables), **Format:** accepts:

| Variable | Replaced with |
|---|---|
| `%TEXT%` | The **Text:** field |
| `%DAY%`, `%MONTH%`, `%YEAR4%`, `%YEAR2%`, `%HOUR24%`, `%HOUR12%`, `%MIN%`, `%SEC%`, `%MS%`, `%AMPM%` | Parts of the current date and time |
| `%CDD_DAYS%`, `%CDD_HOURS%`, `%CDD_MINS%`, `%CDD_SECS%`, `%CDD_MS%`, `%CDD_TSECS%` | Time left until the countdown date (Countdown type) |
| `%CDS_MINS%`, `%CDS_SECS%`, `%CDS_TSECS%` | Time left of the countdown seconds (Countdown Seconds type) |
| `%FILE_DATA%` | The text file's contents (File Read type) |
| `%CD_DAYS%` … `%CD_TSECS%` | Time left until this item ends |
| `%CU_DAYS%` … `%CU_TSECS%` | Time since this item started |

### Screen Map

Copies part of the computer's screen onto a [matrix](Matrices), so anything shown on screen (a web page, a game, a video player) appears on your pixels. While you edit the item, an outline on screen shows the area that will be captured.

| Setting | Meaning |
|---|---|
| **Name:** | Name shown in the tree. |
| **Matrix:** | The matrix to draw on. |
| **Blend Mode:** | See [Blend modes](#blend-modes). |
| **Rescale** | Capture an area of **Width:** by **Height:** and scale it to fit the matrix. Without it, the area captured is the same size as the matrix (one screen pixel per light). |
| **Rescale Quality:** | **Normal**, **High**, **Bicubic**, **Bilinear** or **Box Average**. |
| **X Position:** / **Y Position:** | Top left corner of the area to capture. |
| **Width:** / **Height:** | Size of the area to capture, when **Rescale** is ticked. |
| **Priority:** | Order of layering within the step. |
| **Duration:** | Seconds to keep copying. |
| **Delay:** | Seconds after the step starts before it starts. |

### Test

Runs a simple test pattern on a range of channels, for checking wiring and props.

| Setting | Meaning |
|---|---|
| **Name:** | Name shown in the tree. |
| **Mode:** | **Value 1** or **Value 2**: hold every channel at that value. **Alternate**: alternate channels between Value 1 and Value 2, swapping over at each **Frame Duration**. **A-B-C**: turn on every third channel in turn, so RGB pixels cycle red, green, blue. **A-B-C-All**: as A-B-C, then all on. **None-A-B-C**: all off, then A-B-C. **Node-A-B-C-All**: all off, A-B-C, then all on. |
| **Value 1:** / **Value 2:** | The two levels (0 to 255) used by the modes. |
| **Start Channel:** / **Channels:** | The channels to test. |
| **Duration:** | Seconds to run the test. |
| **Frame Duration:** | Seconds each pattern change is held for. |

> **Known problem (2026.08):** the **Value 1**, **Value 2** (the default) and **Node-A-B-C-All** modes currently send nothing, so choose another mode. See [issue #57](https://github.com/xLightsSequencer/xSchedule/issues/57).

For testing without building a playlist, see the test mode in [Main Window](Main-Window).

### Colour Organ

Lights a range of pixels in one colour, brighter or dimmer with the sound coming into the computer (a microphone or line input) in a chosen pitch range.

| Setting | Meaning |
|---|---|
| **Name:** | Name shown in the tree. |
| **Mode:** | **Maximum**: uses the loudest level in the note range. |
| **Input Audio Device:** | Which sound input to listen to. |
| **Colour:** | Colour at full level. |
| **Blend Mode:** | See [Blend modes](#blend-modes). |
| **Start Channel:** / **Pixels:** | The pixels to light. |
| **Start Note:** / **End Note:** | The pitch range to react to, as MIDI note numbers (1 to 127). |
| **Fade Frames:** | How many frames the light takes to die away when the sound drops, instead of going dark straight away. |
| **Priority:** | Order of layering within the step. |
| **Threshold:** | Sound below this level is ignored (lights off). |
| **Duration:** | Seconds to keep running. |

### Microphone

Like Colour Organ, but follows the overall sound level from a sound input rather than a pitch range.

| Setting | Meaning |
|---|---|
| **Name:** | Name shown in the tree. |
| **Mode:** | **Maximum**: uses the loudest level in each frame. |
| **Input Audio Device:** | Which sound input to listen to. |
| **Colour:** | Colour at full level. |
| **Blend Mode:** | See [Blend modes](#blend-modes). |
| **Start Channel:** / **Pixels:** | The pixels to light. |
| **Priority:** | Order of layering within the step. |
| **Duration:** | Seconds to keep running. |

---

## Playlist control

### Delay

Does nothing for a set time. Use it on its own in a step for a gap between songs, or in a step with other items to make the step last at least that long.

| Setting | Meaning |
|---|---|
| **Duration:** | Seconds to wait. |

### Branch

Decides which step plays next. A step holding a Branch item never plays itself: when the playlist reaches it, the branch checks its condition and moves straight on to the step it picks. Branch steps are never picked when shuffling.

Use it for things like "after 9pm, skip the loud songs", "every third time round, play the long finale", or "on each loop, play the announcement playlist and then carry on".

| Setting | Meaning |
|---|---|
| **If:** | The condition: **The time is between**, **It is every nth loop**, or **Always**. |
| **Between:** … **and** | (Time condition.) The time window. It can run past midnight; the same start and end time means all day. |
| **Every:** … **loops, starting with loop** | (Loop condition.) For example every 2 loops starting with loop 2 is true on loops 2, 4, 6 and so on. Loops are counted from 1, the first time through the playlist. |
| **Then:** | What to do when the condition is true: **Go to step**, or **Play playlist, then carry on** (plays another playlist, then continues with the step after the branch). |
| **Step:** / **Playlist:** | The step to go to, or the playlist to play. **(carry on with the next step)** just continues. |
| **Otherwise go to:** | The step to go to when the condition is false, or **(carry on with the next step)**. Not used with **Always**. |

If a target step has been deleted or renamed it is shown as "(missing)", and the playlist carries on with the next step. A chain of branches that keep pointing at each other is stopped after 16 hops.

### Run Command

Runs one of xSchedule's own [commands](Commands) when it starts, for example to start another playlist, change the volume, or press a button.

| Setting | Meaning |
|---|---|
| **Name:** | Name shown in the tree. |
| **Command:** | The command to run. Hover over it for what its parameters mean. |
| **Parameter 1:** … **Parameter 3:** | The command's parameters. Only the ones the command uses can be filled in. |
| **Delay:** | Seconds after the step starts before it runs. |

### Play xLights Jukebox Button

Listed as **Add xLights Jukebox** in the menu. Presses a Jukebox button in xLights running on the same computer, and turns on xLights' output to the lights first.

| Setting | Meaning |
|---|---|
| **Name:** | Name shown in the tree. |
| **Port:** | **A** or **B**: which of xLights' automation ports to talk to. |
| **Button:** | The Jukebox button number to press. |
| **Delay:** | Seconds after the step starts before the button is pressed. |

---

## Talking to other equipment and software

These items send something once, when the item starts (after its **Delay:**). They don't affect the step's length.

### Run Process

Runs a program or script on the computer.

| Setting | Meaning |
|---|---|
| **Name:** | Name shown in the tree. The "Run process" [command](Commands) can run this item by name from a button or event. |
| **Command:** | The command line to run. [Variables](#variables) such as `%STEPNAME%` and `%SHOWDIR%` can be used. Backslashes in Windows paths are left as typed. |
| **Wait for completion** | Keep the step going until the program finishes, even past the step's normal end. |
| **Delay:** | Seconds after the step starts before it runs. |

### CURL

Sends a web (HTTP) request, for example to update a website with the current song or to trigger a smart home device.

| Setting | Meaning |
|---|---|
| **Name:** | Name shown in the tree. |
| **URL:** | Address to send the request to. [Variables](#variables) can be used. |
| **Post:** | **GET** or **POST**. |
| **Body:** | (POST only.) What to send. Variables can be used. |
| **Content Type:** | (POST only.) **TEXT**, **JSON**, **XML**, **TEXT XML**, **HTML** or **FORM**. |
| **Delay:** | Seconds after the step starts before it is sent. |

### MQTT

Publishes a message to an MQTT broker, for home automation systems such as Home Assistant.

| Setting | Meaning |
|---|---|
| **Name:** | Name shown in the tree. |
| **Client Id:** | The client name xSchedule uses on the broker. |
| **Topic:** | The topic to publish to. [Variables](#variables) can be used. |
| **Broker IP Address:** / **Port:** | The broker's address and port (default 1883). |
| **User name:** / **Password:** | Login for the broker, if it needs one. |
| **Data:** | The message. Variables can be used; type `\xAA` for a byte with hexadecimal value AA. |
| **Delay:** | Seconds after the step starts before it is sent. |

### OSC

Sends an OSC (Open Sound Control) message over the network, to audio, video or lighting software that understands OSC.

| Setting | Meaning |
|---|---|
| **Name:** | Name shown in the tree. |
| **Path:** | The OSC address, for example `/cue/1/go`. [Variables](#variables) can be used. |
| **IP Address:** / **Port:** | Where to send it (default port 9000). |
| **Parameter 1:** … **Parameter 5:** | Up to five values to send. Choose the type (**None**, **Integer**, **Float** or **String**) and type the value. Each parameter is available once the one before it is set. |
| **Delay:** | Seconds after the step starts before it is sent. |

### MIDI

Sends a MIDI message to a MIDI device, for example to trigger a sound module or lighting desk.

| Setting | Meaning |
|---|---|
| **Name:** | Name shown in the tree. |
| **Device:** | The MIDI output to send to. |
| **Status:** | The message type: Note Off, Note On, Polyphonic Key Pressure, Control Change, Program Change, Channel Pressure or Pitch Bend. |
| **Channel:** | MIDI channel (0x00 to 0x0F). |
| **Data 1:** / **Data 2:** | The message's two data bytes, for example note number and velocity. |
| **Delay:** | Seconds after the step starts before it is sent. |

### Serial

Sends data out of a serial (COM) port, for equipment controlled that way.

| Setting | Meaning |
|---|---|
| **Name:** | Name shown in the tree. |
| **Comm Port:** | The serial port. |
| **Configuration:** | **8N1** or **8N2**. |
| **Speed:** | Baud rate. |
| **Data:** | What to send. [Variables](#variables) can be used; type `\xAA` for a byte with hexadecimal value AA. |
| **Delay:** | Seconds after the step starts before it is sent. |

### ARTNet Trigger

Sends an Art-Net trigger (ArtTrigger) message over the network, for Art-Net equipment that can start cues or macros from one.

| Setting | Meaning |
|---|---|
| **Name:** | Name shown in the tree. |
| **IP Address:** | Where to send it. The default, 255.255.255.255, broadcasts to the whole network. |
| **OEM:** | Manufacturer code the trigger is for; 65535 means any equipment. |
| **Key:** / **Sub Key:** | The trigger's key and sub key, as the receiving equipment expects them. |
| **Data:** | Optional data sent with the trigger. |
| **Delay:** | Seconds after the step starts before it is sent. |

### FPP Event

Tells a Falcon Player (FPP) to run an event or a command preset, for example to start something on an FPP-driven prop. See also [Synchronisation](Synchronisation).

| Setting | Meaning |
|---|---|
| **Name:** | Name shown in the tree. |
| **Method:** | **FPP 4 and older: event**, **FPP 4: Trigger Event command**, or **FPP 5 and newer: command preset slot** (the default). |
| **IP Address:** | The FPP's IP address or host name. Leave blank to send to every FPP on the network. |
| **Id - Major:** / **Id - Minor:** | The event number (major and minor). For a command preset slot, **Id - Major** is the slot number and **Id - Minor** isn't used. |
| **Delay:** | Seconds after the step starts before it is sent. |

### Projector

Sends a command to a video projector: power on or off, change input, mute picture or sound. Projectors are controlled over the network (PJLink or other network protocols) or a serial port, depending on the model.

| Setting | Meaning |
|---|---|
| **Projector Protocol:** | The projector type: PJLink, a generic network protocol, or one of a list of specific projector models. |
| **Command:** | The command to send. The list depends on the projector type (for PJLink: power on or off, choose input, video and audio mute on or off). |
| **Parameter:** | 1 to 9, for commands that need a number (for example which input). |
| **IP Address:** | (Network projectors.) The projector's address. |
| **Password:** | (PJLink.) The projector's password, if it has one. |
| **Comm Port:** | (Serial projectors.) The serial port the projector is connected to. |
| **Delay:** | Seconds after the step starts before it is sent. |

### RDS

Sends the station name and song text to an RDS encoder on an FM transmitter, so car radios tuned to your show display them. The encoder is connected to a serial port.

| Setting | Meaning |
|---|---|
| **Serial Port:** | The port the RDS encoder is on. |
| **Station Name:** | The station name shown on radios. Names longer than 8 characters scroll. |
| **Text:** | The radio text (up to 64 characters). Can use `%STEPNAME%`, `%NEXTSTEPNAME%`, `%TITLE%`, `%ARTIST%` and `%ALBUM%`. |

### File

Writes text to a file, for example the current song name for a website, a streaming overlay or another program to pick up.

| Setting | Meaning |
|---|---|
| **Name:** | Name shown in the tree. |
| **File Name:** | The file to write. [Variables](#variables) can be used, including `%SHOWDIR%`. |
| **Content:** | The text to write. Variables can be used. |
| **Append** | Add the text to the end of the file instead of replacing what was there. |
| **Delay:** | Seconds after the step starts before the file is written. |
