# Matrices

xSchedule has two features with "matrix" in the name. They work in opposite directions:

| | What it does | Where |
|---|---|---|
| **Matrix** | Describes a grid of pixels in your display, so xSchedule can draw onto it: scrolling text, or a part of the computer screen | **Edit > Matrices** |
| **Virtual matrix** | Takes the channel data for a grid of pixels and shows it as a picture in a window on the computer screen, for example on a TV or projector | **Edit > Virtual Matrices** |

Both can be set up by hand or copied from a model in your xLights layout.

## Matrices

A matrix tells xSchedule how a pixel grid is wired: how many strings, how long they are, where the first pixel is, and which way the strings run. With that, xSchedule knows which channel lights the pixel at a given row and column.

Matrices are used by:

- **Text** playlist items, which draw text (including scrolling messages) onto the matrix you pick in their **Matrix:** setting
- **Screen Map** playlist items, which copy an area of the computer screen onto the matrix you pick in their **Matrix:** setting
- the [REST API](REST-API) queries **GetMatrices** (the names of your matrices) and **GetMatrix** (one matrix's size, start channel and layout), for web pages and add-ons

See [Playlist Item Types](Playlist-Item-Types) for the Text and Screen Map items.

### The Matrices dialog

Open **Edit > Matrices**. The list shows each matrix's **Name**, **Orientation**, **Strings**, **String Lengths**, **Strands Per String**, **Start Location** and **Start Channel**.

- **Add** creates a matrix. **Edit** (or double-click a row) changes the selected one. **Delete** (or the Delete key) removes it.
- Click **Ok** to keep your changes, then save the show with **File > Save**.

### Matrix Configuration

| Setting | Meaning |
|---|---|
| **Name:** | The name you pick in Text and Screen Map items. Required. |
| **From Model:** | **Manually Define**, or a model from your xLights layout (see below) |
| **Strings:** | How many strings make up the matrix |
| **String Length:** | Pixels on each string |
| **Strands Per String:** | How many times each string folds back and forth. A string of 100 pixels zig-zagged into 2 rows of 50 has 2 strands |
| **Start Channel:** | The first channel of the matrix, in any xLights channel format (`1537`, `#4:1`, `!Controller:1`, and so on). The number next to it is the absolute channel, or "Invalid" |
| **Start Location:** | The corner where the first pixel is: **Bottom Left**, **Bottom Right**, **Top Left** or **Top Right** |
| **Orientation:** | Whether the strings run **Vertical** (up and down) or **Horizontal** (side to side) |

These are the same ideas as the matrix settings in xLights, so if a prop is a matrix in xLights you can copy its values across.

### Using a model from xLights

Instead of typing the settings, pick a model in **From Model**. The list holds the **Matrix**, **Tree** and **Sphere** models in your xLights layout (the `xlights_rgbeffects.xml` in your show folder), plus **Custom** models that are flat (2D). Once you pick one, the size, start channel, start location and orientation come from the model and are greyed out.

The model is read from xLights when the show loads, so after changing it in xLights, restart xSchedule or reselect the show folder to pick up the changes. If you rename or delete the model in xLights, edit the matrix and pick it again.

### Example: a scrolling message on a pixel matrix

1. Your 48 × 20 pixel matrix is a model called "Mega Matrix" in xLights.
2. Open **Edit > Matrices**, click **Add**, name it "Matrix", choose "Mega Matrix" in **From Model**, and click **Ok** twice. Then save.
3. In a playlist, add a **Text** item, pick "Matrix" in its **Matrix:** setting and type your message.

## Virtual Matrices

A virtual matrix shows lights data on the computer screen. Each one opens its own window, reads a block of channels, and draws them as a picture: one dot per pixel, scaled up to fill the window. Put the window on a second monitor, TV or projector, or on the video input of an LED wall controller, and that screen becomes part of your display, in time with everything else.

The channels don't have to belong to real lights. You can set up a block of channels in xLights (for example on a Null output) just for the screen, and sequence a "matrix" model onto it.

Virtual matrix windows open when output to the lights is turned on and close when it is turned off (see [Outputs](Outputs#turning-output-to-the-lights-on-and-off)). They show the data after [Output Processing](Output-Processing).

### The Virtual Matrices dialog

Open **Edit > Virtual Matrices**. Output to the lights is turned off while this dialog is open and turned back on when you close it.

The list shows **Name**, **Width**, **Height**, **Topmost**, **Rotation**, **Size**, **Location**, **Start Channel**, **Quality**, **Matrix Multiplier** and **Pixel**. Use **Add**, **Edit** (or double-click) and **Delete** (or the Delete key), then **Ok**, and save the show with **File > Save**. The dialog remembers its size.

### Virtual matrix settings

The settings dialog is also titled **Matrix Configuration**.

| Setting | Meaning |
|---|---|
| **Name:** | Required |
| **From Model:** | **Manually Define**, or a Matrix, Tree, Sphere or flat Custom model from your xLights layout |
| **Width:** / **Height:** | Size of the picture in pixels (columns and rows) |
| **Pixel channels:** | **RGB** (3 channels per pixel) or **RGBW** (4 channels per pixel). For RGBW, any pixel whose white channel is on is drawn as grey or white at that level |
| **Rotation:** | **None**, **90 CW**, **90 CCW**, **Flip Vertical** or **Flip Horizontal**. Use it to match how the screen is mounted, or to turn the picture the right way round |
| **Scaling Quality:** | How the small picture is enlarged to the window: **Normal**, **High**, **Bicubic**, **Bilinear** or **Box Average**. Try a few: some give crisp blocks, others blend the pixels together |
| **Start Channel:** | First channel to read, in any xLights channel format. The number next to it is the absolute channel, or "Invalid" |
| **Position Window** | Choose where the window appears and how big it is (see below) |
| **Topmost Window** | Keep the window above all other windows |

**Manually defined** virtual matrices read the channels in rows: the first pixel is the top left, then left to right along the top row, then the next row down.

**From a model**, the picture is laid out the way the model is wired in xLights, so it looks the way it does in the xLights preview. Width, height and start channel come from the model (they are looked up again each time output starts). Rotation and Pixel channels are not used, and the data must be RGB.

### Positioning the window

**Position Window** opens the **Video Window Position** dialog: "Position and size window where you want the content displayed." Drag and resize that dialog to where the virtual matrix should appear, for example filling the TV screen. It shows the resulting X, Y, W and H. Then click **Ok**.

- **Set size basd on matrix size** (spelled this way in the app) with a **Size Multiplier:** sizes the window to exactly Width × multiplier by Height × multiplier, so each pixel becomes an equal-sized block. The window can then be moved but not resized.
- **Make Default** saves this position and size as the default for new video and virtual matrix windows. **Apply Default** moves the window back to that default.

### Hiding virtual matrices during a video or image

Video, Image and FSEQ & Video playlist items have a **Suppress Virtual Matrix** option. When it is ticked, virtual matrix windows are hidden while that item plays and shown again afterwards, so the video or picture can use the same screen. See [Playlist Item Types](Playlist-Item-Types).

### Example: a TV in the window

1. In xLights, add a 64 × 36 matrix model on its own channels and sequence it like any other prop.
2. In xSchedule, open **Edit > Virtual Matrices**, click **Add**, name it "TV", and choose that model in **From Model**.
3. Click **Position Window**, drag the dialog onto the TV (your second monitor), resize it to fill the screen, and click **Ok**.
4. Tick **Topmost Window**, click **Ok** twice, and save.

When the show plays, the TV shows that part of the sequence.

## Checking for problems

**Tools > Check Schedule** reports any matrix or virtual matrix that runs past the last channel of your outputs. If a Text item or virtual matrix shows nothing, check that its start channel is valid and that the model it uses still exists in xLights. See also [Troubleshooting](Troubleshooting).
