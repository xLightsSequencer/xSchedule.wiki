# Playlists

A playlist is the list of things xSchedule plays: usually your songs, one after another, but it can also hold animations, videos, announcements, text on a matrix, commands sent to other equipment, and more. A [schedule](Schedules) decides when a playlist plays; this page covers what goes into one and how it plays.

## Playlists, steps and items

A playlist is built from three levels:

| Level | What it is | Example |
|---|---|---|
| **Playlist** | A named, ordered list of steps. | "Christmas 2026" |
| **Step** | One entry in the playlist. Steps play one at a time, in order (or shuffled). | "Carol of the Bells" |
| **Item** | Something that happens while its step plays. A step can hold one item or several that run at the same time. | An FSEQ sequence, its audio, a video, a Text item counting down to the next show |

Most steps hold a single FSEQ item: one song. A step with several items runs them all together, for example an FSEQ sequence plus a Text item scrolling the song title on a matrix plus a Run Process item that posts the song to a website. Every kind of item is described in [Playlist Item Types](Playlist-Item-Types).

## Creating and editing a playlist

In the main window ([Main Window](Main-Window)):

- **Add a playlist:** Edit > Add Playlist, or right-click the playlist tree and choose **Add Playlist**.
- **Edit a playlist:** double-click it, or right-click it and choose **Edit**.
- **Duplicate or delete:** right-click the playlist and choose **Duplicate** or **Delete**.

### Simple and full editors

xSchedule has two playlist editors:

- **Play List - Simple** is for playlists where every step is a single FSEQ, FSEQ & Video, or Audio item. It shows a list of songs and the settings of the selected song.
- **Play List** (the full editor) handles everything: several items per step, every item type, and the step settings.

Which one opens depends on **Advanced Mode** in [Options](Options):

- With Advanced Mode on, the full editor always opens.
- With Advanced Mode off, the simple editor opens for playlists that only contain simple steps, and the full editor opens for any playlist that holds anything else. To use the full editor on a simple playlist, right-click it and choose **Edit Advanced**. To start a new playlist in the full editor, choose **Add Advanced Playlist**.

Changes are only kept when you press **Ok**. **Cancel** puts the playlist back as it was when you opened the editor.

## The playlist editor

The full editor has the playlist tree on the left and the settings of whatever you select on the right.

### The tree

The top of the tree is the playlist, below it are its steps, and below each step are its items. The tree also shows timing:

| Shown | Meaning |
|---|---|
| `[m:ss.mmm]` after a name | Its length: the whole playlist, the step, or the item. |
| `{m:ss.mmm}` after a step name | When that step starts, counted from the start of the playlist. |
| An item in **blue** | The item that sets the length of its step (see [How a step's length is worked out](#how-a-steps-length-is-worked-out)). |
| An item in **red** marked **(missing file)** | A file it needs (sequence, audio, video, image) can't be found. Its step is shown in red too. |

Check for red entries after copying a show to another computer or moving files around.

### Buttons

| Button | What it does |
|---|---|
| **Add FSEQ** | Pick one or more `.fseq` files. Each becomes a new step with an FSEQ item. |
| **Add FSEQ + Video** | Pick one or more `.fseq` files. Each becomes a new step with an FSEQ & Video item; then choose the video in the item's settings. |
| **Add Audio Only** | Pick one or more audio files. Each becomes a new step with an Audio item. |
| **Add Item...** | Opens the menu of every item type and other actions (below). |
| **Clone** | Copies the selected step (with all its items) or the selected item. A cloned step goes straight after the original; a cloned item goes into the same step. |
| **Delete** | Deletes the selected step or item after asking you to confirm. The Delete key does the same. |
| **Ok** / **Cancel** | Keep or throw away your changes. |

New steps from the three **Add** buttons go after the selected step, or at the end of the playlist when the playlist itself is selected.

### The Add Item menu

**Add Item...** and right-clicking the tree open the same menu. It holds:

- **Clone Step** / **Clone Item**, for the selected step or item.
- One entry for each item type: **Add All Set**, **Add ARTNet Trigger**, **Add Audio**, **Add Branch**, **Add Colour Organ**, **Add Command**, **Add CURL**, **Add Delay**, **Add Dim**, **Add ESEQ**, **Add Fade**, **Add File**, **Add FPP Event**, **Add FSEQ**, **Add FSEQ & Video**, **Add Image**, **Add xLights Jukebox**, **Add Microphone**, **Add MIDI**, **Add MQTT**, **Add OSC**, **Add Process**, **Add Projector**, **Add RDS**, **Add Screen Map**, **Add Serial**, **Add Set Colour**, **Add Test**, **Add Text**, **Add Video**.
- **Add Step**: adds an empty step. With the playlist selected it goes at the top; with a step selected it goes after that step.
- **Delete**: deletes the selected step or item.
- **Remove Empty Steps**: deletes every step that has no items.

To add an item to an existing step, select the step first. If a step isn't selected, the new item is put in a new step of its own at the top of the playlist.

### Reordering with drag and drop

- Drag a **step** onto another step to move it into that step's place. Drag it onto the playlist (the top of the tree) to make it the first step.
- Drag an **item** onto a different step (or onto any item in that step) to move it there.

### Dropping files from your computer

You can drag files from Windows Explorer or your file manager onto the tree. Each FSEQ, video or audio file becomes a new step holding an FSEQ, Video or Audio item. Drop a folder and every such file inside it is added. Other kinds of file are ignored.

## Playlist settings

Select the playlist (top of the tree) to see:

| Setting | What it does |
|---|---|
| **Name:** | The playlist's name. It is used by schedules, buttons, commands and the web interface. Quotes (`"`, `'`) and backticks can't be used. |
| **First step once only** | The first step plays only at the start, not again each time the playlist loops. Handy for an intro or welcome message. |
| **Last step once only** | The last step plays only once, when the playlist finishes, not on each loop. Handy for a "goodnight" sequence that turns everything off. |
| **Always Shuffle** | Steps play in random order every time this playlist runs, whatever the schedule or command asked for. |

Looping, how many times to loop, and shuffling for a particular run are set by the [schedule](Schedules) that plays the playlist or by the [command](Commands) that starts it.

## Step settings

Select a step to see:

| Setting | What it does |
|---|---|
| **Name:** | The step's name. Leave it blank to use the name of its first item. Steps are found by name in commands such as "Jump to specified step in current playlist", so give steps you will jump to a clear name. |
| **Exclude from shuffle** | When the playlist is shuffled, this step is never picked. |
| **Run everything in this step in every step** | Turns the step into an "every step" step: it isn't played on its own, and its items play alongside every other step, starting again each time a new step begins. Use it for something that should run during the whole show, such as a Text item or a Dim item. |
| **Exclude First Step If Only Once** | (Only for "every step" steps.) Don't run this step's items while the first step plays, when **First step once only** is set. |
| **Exclude Last Step If Only Once** | (Only for "every step" steps.) Don't run this step's items while the last step plays, when **Last step once only** is set. |
| **Time Code Override** and **Base Time:** | When xSchedule sends SMPTE or MIDI timecode, this step's timecode starts at the **Base Time** you set instead of the usual value. See [Synchronisation](Synchronisation). |

## Item settings

Select an item to see its settings; each type has its own (see [Playlist Item Types](Playlist-Item-Types)). Many types share these:

| Setting | What it does |
|---|---|
| **Name:** | The item's name, shown in the tree. Some items take their name from their file instead. |
| **Delay:** | Seconds after the step starts before the item starts. |
| **Duration:** | Seconds the item runs for (items that have no file of their own). |
| **Priority:** | Decides which item sets the step's length, and the order in which items that send light data are combined. |
| **Blend Mode:** | How the item's light data is combined with what lower-priority items have already produced. See [Blend modes](Playlist-Item-Types#blend-modes). |

## How playing works

### How a step's length is worked out

A step plays until it is done, then the next step starts. Its length comes from one item, the one shown in **blue** in the tree:

1. If the step holds any FSEQ or FSEQ & Video items, the one with the highest **Priority** sets the timing. The step lasts as long as that sequence (plus its delay).
2. Otherwise, if it holds an Audio item (or another item playing audio), the audio sets the timing.
3. Otherwise, the step lasts as long as its longest item, counting each item's **Delay** plus its **Duration**.

Items that finish before the step ends simply stop. Items that would run longer are cut off when the step ends. A Run Process item with **Wait for completion** set is the exception: the step waits for the program to finish.

So for a song, the FSEQ sets the step length; to show a message for 30 seconds between songs, put a Text item with a 30 second **Duration** in its own step; and to hold the lights dark for a minute, use a Delay item.

### Priority and layering

All the items in a step that produce light data (sequences, Set Colour, Text, Test, Dim and so on) are combined into one frame:

- Items are applied from the lowest **Priority** to the highest, so a higher-priority item is applied on top of lower ones.
- Each item's **Blend Mode** decides how it is combined with what is already there. The default, Overwrite, simply replaces it.
- Dim and Fade items change what is already there, so give them a **higher** priority than the items they should dim or fade.

### Order of steps, looping and shuffling

Without shuffle, steps play in order from the top. When the last step finishes, the playlist stops, or starts again from the top if it is looping. A looping playlist can be limited to a number of loops; the schedule or command sets that.

With shuffle on (from the schedule, a command, or **Always Shuffle**):

- Steps are picked at random, and every eligible step plays once before any repeats.
- Steps marked **Exclude from shuffle**, Branch steps, and the first or last step when they are set to play once only, are never picked.
- Shuffle needs at least four eligible steps; with fewer, the steps play in order.
- A **First step once only** step still plays first.

A step can also be repeated on its own: the "Toggle loop current step" command and "Play specified playlist step n times" command do this. See [Commands](Commands).

### Branch steps

A step that holds a **Branch** item is never played itself. When the playlist reaches it, the branch picks the step that plays next: by time of day, on every nth loop, or always; or it plays another playlist first and then carries on. See [Branch](Playlist-Item-Types#branch).

## Starting a playlist

Playlists are normally started by their [schedule](Schedules). You can also start one yourself:

- From the main window's toolbar and the running playlist list (double-click a step in the running playlist to jump to it). See [Main Window](Main-Window).
- From [Buttons](Buttons), [Events](Events), the [Web Interface](Web-Interface) or the [REST API](REST-API), all of which run [Commands](Commands).

Besides plain "Play specified playlist", these commands let a playlist interrupt another and then hand back:

| Command | What happens |
|---|---|
| **Play specified playlist next** | Waits for the current step to finish, plays the chosen playlist, then carries on with the playlist that was playing. |
| **Play specified playlist now then resume** | Pauses the current playlist straight away, plays the chosen playlist, then resumes the paused one where it left off. |
| **Play specified playlist now then restart interrupted step** | As above, but the interrupted step starts again from its beginning. |

The web interface offers the same choices in its playlist menus.

### Queueing songs

xSchedule keeps a queue of songs (steps) waiting to play. The "Enqueue playlist step" command adds a step from any playlist to the end of the queue: the playing playlist pauses at the end of its current step, the queued steps play in turn, and then it carries on. "Clear playlist queue" empties the queue. The web interface and the [Remote Falcon plugin](Remote-Falcon-Plugin) use this for viewer requests.

## Background playlist

A background playlist plays continuously, looping, underneath whatever else is going on. Its light data is combined with the main playlist using each item's **Blend Mode**, so it is well suited to things like:

- an always-on Text item showing the time or a message on a matrix,
- a Set Colour item that keeps some props lit,
- a Dim item that holds some channels at a lower level.

Choose it with Edit > **Background Playlist**: pick a playlist from the list, or **(none)** to turn it off, and press **Ok**. The "Set playlist as background" and "Clear background playlist" commands do the same.

By default the background playlist only plays while another playlist is running. Turn on **Run background playlist when not running sequence** in [Options](Options) to keep it playing when nothing else is.

## See also

- [Playlist Item Types](Playlist-Item-Types): every item and its settings
- [Schedules](Schedules): when playlists play, looping and shuffling
- [Commands](Commands): every command for playing, stopping and jumping between steps
