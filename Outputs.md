# Outputs

Outputs are how xSchedule gets data to your lights: the controllers, universes and serial ports the data is sent to. This page covers where they come from, which protocols are supported, how output to the lights is turned on and off, and the controller list in the main window.

## Where the outputs come from

xSchedule does not have its own controller setup. It reads the controllers you set up on the **Controllers** tab in xLights, which xLights saves in `xlights_networks.xml` in your show folder.

- To add, remove or change a controller, universe, IP address or channel count, do it **in xLights** and save there. xSchedule never edits that file.
- xSchedule reads the file when the show folder is loaded. After changing your controllers in xLights, restart xSchedule, or choose **File > Select Show Folder** and pick the same folder again, so it picks up the changes.
- If the file is missing, the show folder at the top of the main window turns red and reads "*folder* : Missing xlights_networks.xml". Nothing can be sent to the lights until you point xSchedule at a folder that has one (see [Getting Started](Getting-Started)).
- If the show folder is not the same one xLights is using, it is shown in orange and **File > Switch to xLights Folder** becomes available.

Controllers you have made inactive in xLights are still shown in the controller list, but are not pinged.

### Supported protocols

xSchedule can send to the same kinds of output xLights can. It includes:

| Type | Protocols |
|---|---|
| Ethernet | E1.31 (sACN), Art-Net, DDP, ZCPP, KiNet, OPC (Open Pixel Control), Twinkly |
| Serial / USB | DMX (USB DMX adapters), Open DMX, Renard, LOR, LOR Optimised, Pixelnet, Open Pixelnet, Generic Serial |
| Other | Null outputs (channel space with no hardware behind it) |

The settings for each one (IP address, universe, port, baud rate and so on) all come from xLights.

### The controllers folder

xSchedule's installer includes a `controllers` folder with the controller definition files (the same vendor and model descriptions xLights uses). xSchedule uses them to recognise the controllers in your setup, so a standalone install works without xLights on the same computer. You don't need to edit anything in it. If it is missing (as it was from the 2026.05 installer), controllers are not recognised. Reinstall to fix it (see [Installation](Installation)).

## Turning output to the lights on and off

xSchedule only sends data while **output to lights** is on. The output-to-lights button in the main window shows the current state. Its tooltip reads "Lights output ON." or "Lights output OFF.", and the icon also shows whether xSchedule is managing output for you (automatic) or you have forced it on or off.

Each click moves to the next of three settings:

| Setting | What happens |
|---|---|
| **Automatic** (the default) | xSchedule turns output on when a playlist starts (or test mode runs) and off again when nothing is playing. If **Send data when not running sequence** is ticked in [Options](Options), output is turned on when the show loads and left on. |
| **Forced off** | Nothing is sent, even if a playlist is playing. Useful while you work on the lights. |
| **Forced on** | Output stays on even when nothing is playing. |

Clicking goes from Automatic to Forced off, then Forced on, then back to Automatic.

The **Toggle output to lights** command does the same from a [button](Buttons), [event](Events), the [web interface](Web-Interface) or the [REST API](REST-API). It switches between forced on and forced off.

When output is on and nothing is playing, all channels are sent as off (black). The exception is a [background playlist](Playlists) with **Run background playlist when not running sequence** ticked in [Options](Options): its data is sent instead. [Output Processing](Output-Processing) still applies to these frames, so a **Set** process, for example, keeps its channels on.

Things to know:

- **Only one program should send to your lights at a time.** If xSchedule thinks another program already has the lights output open (for example xLights with output to lights on, or a second copy of xSchedule), it warns you: "Warning: Lights output is already open in another process. This will cause issues."
- **One bad output doesn't stop the rest.** If an output won't open (for example a USB DMX adapter that isn't plugged in), xSchedule logs it and carries on with the others. Tick **Continually try to open outputs** in [Options](Options) to have it keep retrying.
- **FPP remotes.** When xSchedule is an FPP master (see [Synchronisation](Synchronisation)), any output whose IP address is also listed as an FPP remote is turned off, so the remote only gets sync packets and not the data as well. This lasts until xSchedule is restarted.
- Opening **Edit > Virtual Matrices** turns output off while the dialog is open and turns it back on when you close it.

### Frame rate

xSchedule sends frames at the rate of whatever is playing. A sequence saved at 40 fps (25 ms) is sent at 40 fps, and one at 20 fps (50 ms) at 20 fps. When nothing is playing, frames go out every 50 ms (20 fps). There is no separate frame-rate setting for outputs. Set the timing when you create the sequence in xLights.

The **Packets/Sec** figure in the main window's status area shows how many network packets are going out each second.

### Output options

These settings are in **Edit > Options**. [Options](Options) explains each one:

| Option | Effect on outputs |
|---|---|
| Send data when not running sequence | Keeps output on, sending blank frames, when nothing is playing (in Automatic mode) |
| Use ArtNet/E1.31 Synchronisation Protocols | Sends the E1.31 / Art-Net sync packet after each frame so controllers update together |
| Multithreaded transmission | Sends to several controllers at once instead of one after the other |
| Continually try to open outputs | Keeps trying outputs that failed to open |
| Disable output on local ping failure | Stops sending to a controller on your local network while it isn't answering pings |
| Force Local IP | Chooses the network card to send from. This overrides any forced IP on all controllers; to put individual controllers on particular network cards, set that in xLights |

The overall brightness of the show can be changed with the **Set brightness to n%** and **Increase brightness by n%** [commands](Commands). Brightness is applied after [Output Processing](Output-Processing). Channels covered by an **Exclude Dim** process are left at full brightness.

## The controller list and ping status

The main window lists your controllers with two columns, **Controller** and **Failures**. xSchedule pings each Ethernet controller in the background to check that it is reachable. The row colour shows the result:

| Colour | Meaning |
|---|---|
| Green | The controller answered |
| Pale green | It answered, but the controller is inactive in xLights |
| Red | It didn't answer. **Failures** counts the failed checks in a row |
| Pale red | It didn't answer, and the controller is inactive |
| Orange | Not checked yet |
| Normal list colours | This kind of output can't be pinged |

How it works:

- Each controller is checked about once a minute. A controller that answered gets up to 3 tries before it counts as failed. Once it has failed, it gets one try per check until it answers again, and then **Failures** clears.
- Serial and USB outputs are listed too. They show green if their port is open (while output is on) or can be opened (while output is off), and red if not. A port set to "NotConnected" is shown in the normal list colours.
- Hover over a row to see the controller's IP address (or serial port).
- Double-click a row to open that IP address in your web browser, which is handy for getting to a controller's own setup page.
- Each ping result can trigger an [event](Events). Use a **Ping** event to run a command when an output fails a given number of times in a row.

### Extra IP addresses to monitor

You can also watch devices that aren't light controllers, such as a router, an FM transmitter, a projector or a Wi-Fi bridge.

1. Right-click the controller list and choose **Edit additional IPs**.
2. The **IPs to Monitor** dialog opens. Click **Add**.
3. In **IP Address to Monitor**, enter the **IP:** (an IP address or host name) and a **Description:**, then click **Ok**.
4. Use **Edit** and **Delete** to change the list, then **Close**.

Extra addresses appear in the list as "*IP description*". If one on your local network stops answering, "(Down)" is added to its name. These addresses are saved with the show, so save afterwards (**File > Save**).

xSchedule also adds these to the list automatically:

- FPP remotes you have set up under **Modes > Configure FPP Remotes**, shown as "FPPRemote"
- the OSC target from **Modes > Configure OSC**, shown as "OSCTarget"
- the IP address of each OSC playlist item, shown as "OSC Play List Item"

## See also

- [Output Processing](Output-Processing): change the data on its way to the controllers
- [Matrices](Matrices): text, images and video on pixel matrices
- [Troubleshooting](Troubleshooting): when the lights don't light
