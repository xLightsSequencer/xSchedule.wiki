# Output Processing

Output processing changes the channel data on its way from xSchedule to your controllers, without touching your sequences. For example, you can dim a prop that is too bright, correct a string wired with the wrong colour order, hold a DMX channel at a fixed value, or turn RGB sequence data into RGBW.

Processes apply to everything xSchedule sends: sequences, background playlists, test mode, text and other playlist items, and the blank frames sent when nothing is playing.

> **If xSchedule's output looks different from xLights, check here first.** Output processing is the usual reason. **Tools > Check Schedule** warns when any output processes are set up.

## The Output Processing dialog

Open it with **Edit > Output Processing**.

The list shows one row per process:

| Column | Shows |
|---|---|
| Type | The kind of process |
| (2nd column) | Its start channel, as you typed it |
| (3rd column) | Its first setting: the number of channels or nodes, or for Remap the To Channel |
| (4th column) | Its second setting, if it has one: brightness, value, colour order and so on |
| Description | Your own note |

Disabled processes are shown greyed out.

- **Add a process:** click one of the **Add ...** buttons along the bottom. **Add Remap**, **Add Set**, **Add Dead Channel**, **Add Dim**, **Add Exclude Dim**, **Add Dim White**, **Add Color Order**, **Add Reverse**, **Add Gamma**, **Add 3 to 4 Channel Map** and **Add Sustain** each open that process's settings. If you click Cancel there, nothing is added.
- **Edit:** select a row and click **Edit**, or double-click the row.
- **Delete:** select a row and click **Delete**, or press the Delete key.
- **Reorder:** drag a row up or down.
- **Ok** keeps your changes and **Cancel** throws them away. The processes are saved with the show, so use **File > Save** afterwards.

### Settings every process has

- **Start Channel** (**Node Start Channel** for Dead Channel, **From Channel** for Remap): where the process starts. You can type any of the channel formats xLights uses:
  - an absolute channel number, such as `1537`
  - `#universe:channel`, such as `#4:1` (channel 1 of universe 4)
  - `#ip:universe:channel`, such as `#192.168.1.50:4:1`
  - `!controller:channel`, such as `!Garage:1` (channel 1 of the controller named Garage)

  The number shown next to the box is the absolute channel it works out to. **Ok** stays greyed out until the channel is valid and within your outputs.
- **Description:** a note for yourself, shown in the list.
- **Enabled:** turns the process on or off without deleting it. See the note below.

> **Note:** in this version, only Color Order, Dead Channel, Dim, Dim White, Gamma and Three To Four obey the **Enabled** box. Remap, Reverse, Set and Sustain keep running even when it is unticked. To stop one of those, delete it. An Exclude Dim always protects its channels.

### Nodes and channels

Some processes count **Channels** and some count **Nodes**. A node is one RGB pixel, which is 3 channels, so 50 nodes covers 150 channels. Processes that count nodes expect RGB data, 3 channels per pixel.

## Order of processing

Each frame goes through these steps:

1. The sequence and playlist items create the frame. Overlays such as **Set pixels** / **Set pixel range** commands and text items are added.
2. The output processes run **in list order, top to bottom**. Each one works on the result of the ones above it.
3. Overall brightness (the **Set brightness to n%** command) is applied, skipping channels covered by an Exclude Dim.
4. The finished frame goes to the [virtual matrices](Matrices#virtual-matrices) and the controllers.

Order matters when processes overlap. For example, Set followed by Dim gives a dimmed value, while Dim followed by Set gives exactly the Set value. Exclude Dim is the exception: it protects its channels wherever it sits in the list.

## Process types

### Remap

Dialog: **Remap Channels**. Settings: **From Channel:**, **To Channel:**, **Channels:**.

Copies a block of channels to another place. The source channels are left as they are, and the destination channels are overwritten with the copy.

*Example:* you have two identical mini trees, but only one is in your xLights layout. Remap the first tree's 150 channels onto the second tree's channels so both show the same thing.

> For **To Channel**, type a plain absolute channel number. The dialog accepts the other formats, but only a plain number is kept when you click Ok.

### Set

Dialog: **Set Channels**. Settings: **Channels:**, **Value:** (0 to 255).

Forces a block of channels to a fixed value on every frame, whatever the sequence says.

*Example:* a DMX fixture whose master dimmer channel must be at 255 before it lights. Set that channel to 255.

### Dead Channel

Dialog: **Dead Channel**. Settings: **Node Start Channel:**, **Channel:** (1, 2 or 3).

For one pixel with a dead colour. **Node Start Channel** is that pixel's first channel, and **Channel** says which of its three colours is dead (1 = first, 2 = second, 3 = third). Whenever the sequence asks for any of that colour, the whole pixel is turned off. You see a dark pixel rather than one showing the wrong colour.

*Example:* pixel 37 on a string has lost its red. Add a Dead Channel at that pixel's start channel with Channel 1. When the sequence asks for yellow, the pixel goes dark instead of showing green.

### Dim

Dialog: **Dim**. Settings: **Channels:**, **Brightness:** (0 to 100%).

Scales a block of channels to a percentage of their value. 100 leaves them alone and 0 turns them off.

*Example:* a prop near the road is much brighter than the rest of the yard. Dim its channels to 60.

### Exclude Dim

Dialog: **Exclude Dim**. Settings: **Channels:**.

Protects a block of channels from Dim, Dim White, Gamma and the overall brightness command. It doesn't change any data itself.

*Example:* you dim the whole show to 50% with a Dim process or the brightness command, but your DMX fixtures' pan, tilt and gobo channels must not change. Add an Exclude Dim over those channels.

### Dim White

Dialog: **Dim White**. Settings: **Nodes:**, **Brightness:** (0 to 100%).

Like Dim, but only affects pixels that are white or grey, where red, green and blue are equal. Coloured pixels are left alone.

*Example:* full white on your pixels is harsh and draws too much power. Dim White at 70% tames the whites while leaving reds and greens at full strength.

### Color Order

Dialog: **Reorder Colors**. Settings: **Nodes:**, **Color Order:** (132, 213, 231, 312 or 321).

Changes the order in which each pixel's three colours are sent. The digits give which of the sequence's colours goes out first, second and third, where 1 = red, 2 = green and 3 = blue:

| Color Order | Sent as |
|---|---|
| 132 | red, blue, green |
| 213 | green, red, blue |
| 231 | green, blue, red |
| 312 | blue, red, green |
| 321 | blue, green, red |

*Example:* you replaced one string with pixels from another batch, and red shows as green. Fix just those nodes here, rather than changing the whole port on the controller.

### Reverse

Dialog: **Reverse Nodes**. Settings: **Nodes:**.

Reverses the order of a run of pixels, so the last pixel gets the first one's data and so on. Each pixel's colours stay in their order.

*Example:* a string was hung from the other end, so chases run the wrong way. Reverse its nodes.

### Gamma

Dialog: **Gamma**. Settings: **Nodes:**, **Simple** with one value, or separate **R**, **G** and **B** values.

Applies a gamma curve to the pixels, which changes how quickly brightness rises at the low end. 1.0 leaves the data unchanged. Values above 1.0 make low levels dimmer, which usually gives smoother fades on pixels. Values below 1.0 make them brighter.

- Tick **Simple** to use one value for all three colours.
- Untick it to give **R**, **G** and **B** their own values, for example to balance a string whose blue looks too strong.

Exclude Dim channels are skipped.

*Example:* fades on a pixel tree look like they jump to bright and then barely change. Add a Gamma of about 2.2 over the tree's nodes.

### Three To Four

Dialog: **Three To Four**. Settings: **Nodes:**, **Order:** (RGBW or WRGB). The list shows it as "Three To Four".

Turns RGB data (3 channels per pixel) into RGBW data (4 channels per pixel) for pixels with a separate white LED. When a pixel's red, green and blue are equal (white or grey), it is sent on the white channel only, with RGB off. Other colours are sent on RGB with white off. **Order** says whether white comes last (RGBW) or first (WRGB).

The output takes 4 channels per node instead of 3, so it uses **Nodes × 4** channels from the start channel. Make sure the channels after the RGB data aren't needed by another prop.

*Example:* you sequence a wreath in xLights as 100 RGB nodes, but the wreath is RGBW pixels. Add Three To Four for 100 nodes, so its whites come from the white LEDs.

### Sustain

Dialog: **Sustain**. Settings: **Channels:**.

When one of these channels drops to 0, the last non-zero value is sent instead, so the channel holds its level rather than going to off.

*Example:* a moving head's pan and tilt channels go back to 0 between songs and the head swings back to its home position. Sustain those channels so it stays where the last song left it.

## See also

- [Outputs](Outputs): controllers, brightness and output options
- [Commands](Commands): **Set brightness to n%**, **Set pixels**, **Set pixel range**
- [Troubleshooting](Troubleshooting)
