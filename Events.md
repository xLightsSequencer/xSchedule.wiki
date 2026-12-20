# Events

Events let something outside xSchedule (or a change inside it) run a command automatically. Each event **listens** for one thing, such as a DMX channel reaching a value, a MIDI note, an MQTT message or a controller that stops answering pings, and when it happens it runs one of xSchedule's [Commands](Commands) with the parameters you give it.

Some typical uses:

- A push button wired to a DMX or Light-O-Rama input starts a playlist.
- A lighting desk or show-control system sends OSC or MIDI to start, stop or change the volume.
- Home automation publishes an MQTT message that turns the show on.
- An FPP player triggers a command preset and xSchedule plays a song in response.
- A controller drops off the network and xSchedule runs a command to tell you about it.
- xSchedule starts up and immediately turns output to the lights on.

Events belong to your show, so they are saved with it when you save the show (**File > Save**).

## The Events dialog

Open it from **Edit > Events**.

The list shows one row per event with three columns:

| Column | Shows |
|---|---|
| Type | What kind of event it is (E131, MIDI, MQTT and so on). |
| Name | The name you gave it. |
| Action | The command it runs. |

Use the buttons beside the list:

| Button | What it does |
|---|---|
| Add | Create a new event. |
| Edit | Change the selected event. Double-clicking a row does the same. |
| Delete | Remove the selected event. |
| Close | Close the dialog. |

The dialog remembers its size between uses.

## Creating or editing an event

The **Event** dialog has two halves.

### Trigger (left side)

Choose the event type from the drop-down at the top, then fill in that type's settings below it. Each type is described in its own section further down this page.

When you edit an existing event only its own type is offered: to change the type, delete the event and add a new one.

### Action (right side)

| Field | Meaning |
|---|---|
| Name: | A name for the event. Required. |
| Command: | The xSchedule command to run when the event fires. Hover over the list for a hint about the parameters the selected command expects. See [Commands](Commands) for the full list. |
| Parameter 1: | First parameter for the command. |
| Parameter 2: | Second parameter for the command. |
| Parameter 3: | Third parameter for the command. |

Only as many parameter boxes as the command takes are enabled; the others are cleared and greyed out. **Ok** stays greyed out until the event has a name, every parameter the command needs is filled in, and the trigger settings are valid.

The parameters you enter are joined with commas and passed to the command, exactly as if you had typed them in a button or sent them from the [REST API](REST-API).

### Inserting values from the trigger

Most event types let you put a placeholder in a parameter that is replaced with a value from whatever fired the event. For example a parameter of `%CHVALUE100%` on an E1.31 event that drives **Set volume to** makes the DMX fader control the volume. Hover over a parameter box to see the placeholders the selected event type offers. They are listed for each type below.

### Test conditions

Event types that watch a channel value (E1.31, Art-Net, Data, Serial and LOR) have a **Test:** and a **Value:** setting. The event looks at the value each time new data arrives and fires according to the test:

| Test | Fires when |
|---|---|
| Equals | The value changes to exactly **Value**. |
| Not Equals | The value changes to anything other than **Value**. |
| Less Than | The value drops from **Value** or above to below **Value**. |
| Less Than or Equals | The value drops from above **Value** to **Value** or below. |
| Greater Than | The value rises from **Value** or below to above **Value**. |
| Greater Than or Equals | The value rises from below **Value** to **Value** or above. |
| On Change | The value changes at all. **Value** is not used. |
| Continuous | Every time data arrives, whether the value changed or not. **Value** is not used. |

All the tests except **Continuous** fire once when the condition is first met and do not fire again until the value has changed. **Continuous** fires on every packet or frame (often many times a second), so only use it with commands that are safe to repeat, such as setting a volume or brightness level from a fader.

The placeholders available for these channel based events are:

| Placeholder | Replaced with |
|---|---|
| `%CHVALUE%` | The channel value (0-255). |
| `%CHVALUE100%` | The channel value scaled from 0-255 to 0-100. |
| `%CHVALUE255%` | The channel value scaled from 0-100 to 0-255. |

---

## E1.31

Listens for E1.31 (sACN) data arriving on the network and watches one channel of one universe. Use it when a lighting desk, another sequencer or a show-control system sends sACN to the show PC.

| Setting | Meaning |
|---|---|
| Universe: | The E1.31 universe to watch (1-64000). |
| Channel: | The channel within that universe (1-512). |
| Test: | How the value is tested; see [Test conditions](#test-conditions). |
| Value: | The value the test compares against (0-255). Not used by **On Change** and **Continuous**. |

Placeholders: `%CHVALUE%`, `%CHVALUE100%`, `%CHVALUE255%`.

**Example:** a lighting desk sends universe 100. Channel 1 is a button: set **Test** to **Equals**, **Value** to 255 and the command to **Play specified playlist** with the playlist name in Parameter 1. Pressing the button starts the playlist.

## Data

Watches the channel data xSchedule itself is sending to the lights, frame by frame. Nothing needs to be received from outside, so this is a way for a sequence to trigger commands: give a spare channel in your layout a value at the point in the sequence where something should happen.

| Setting | Meaning |
|---|---|
| Channel: | The channel to watch. You can enter an absolute channel number or the same channel formats xLights uses, for example `#universe:channel`, `#ip:universe:channel` or `!controller:channel`. The absolute channel it works out is shown beside the box, or **Invalid** if it is not a channel in your setup. |
| Test: | How the value is tested; see [Test conditions](#test-conditions). |
| Value: | The value the test compares against (0-255). Not used by **On Change** and **Continuous**. |

Placeholders: `%CHVALUE%`, `%CHVALUE100%`, `%CHVALUE255%`.

**Example:** in the last song of the night, a dummy channel goes to full at the end. A Data event on that channel with **Test** **Greater Than**, **Value** 127 runs a command that turns the lights off or starts a closing playlist.

## Serial

Listens for DMX arriving on a serial port, for example from a DMX desk plugged into a USB DMX adapter on the show PC.

| Setting | Meaning |
|---|---|
| Protocol: | **DMX** or **OpenDMX**, to match the adapter. |
| Port: | The serial (COM) port the adapter is on. |
| Speed: | The baud rate of the port. Defaults to 19200. |
| Channel: | The DMX channel to watch (1-512). |
| Test: | How the value is tested; see [Test conditions](#test-conditions). |
| Value: | The value the test compares against (0-255). |

Placeholders: `%CHVALUE%`, `%CHVALUE100%`, `%CHVALUE255%`.

**Example:** a small DMX controller with faders is plugged into the show PC. Channel 3 drives **Set brightness to n%** with Parameter 1 `%CHVALUE100%` and **Test** **On Change**, so the fader sets the show brightness.

## OSC

Listens for Open Sound Control messages with a given path. OSC is sent by many show-control apps, tablet control surfaces and lighting desks.

xSchedule receives OSC on the **Remote** port set in **Modes > Configure OSC** (9000 unless you change it); see [Synchronisation](Synchronisation#configure-osc).

| Setting | Meaning |
|---|---|
| Path: | The OSC path to respond to, for example `/xSchedule/Event`. It must start with `/` and must match the incoming message's path exactly. |
| Parameter 1: | The type of the first value carried by the message: **None**, **String**, **Integer** or **Float**. |
| Parameter 2: | The type of the second value. Available once Parameter 1 is not **None**. |
| Parameter 3: | The type of the third value. Available once Parameter 2 is not **None**. |

Placeholders:

| Placeholder | Replaced with |
|---|---|
| `%P1%`, `%P2%`, `%P3%` | The values carried by the message, unchanged. |
| `%P1I100%` (and `%P2I100%`, `%P3I100%`) | An integer value scaled from 0-255 to 0-100. |
| `%P1I255%` (and P2, P3) | An integer value scaled from 0-100 to 0-255. |
| `%P1F100%` (and P2, P3) | A float value scaled from 0.0-1.0 to 0-100. |
| `%P1F255%` (and P2, P3) | A float value scaled from 0.0-1.0 to 0-255. |
| `%PATH1%`, `%PATH2%`, ... | The parts of the OSC path, in order. |

**Example:** a tablet control surface sends `/xSchedule/volume` with a float fader value from 0.0 to 1.0. An OSC event with that path, Parameter 1 type **Float**, runs **Set volume to** with Parameter 1 `%P1F100%`.

## FPP

Responds to the older numbered FPP events (major and minor IDs). The panel itself says **Use FPPCommandPreset instead.** Newer FPP versions use command presets, so pick the FPP Command Preset type below unless you are working with an older FPP setup.

| Setting | Meaning |
|---|---|
| Id - Major: | The major event ID (1-24). |
| Id - Minor: | The minor event ID (1-24). |

Placeholders:

| Placeholder | Replaced with |
|---|---|
| `%MAJOR%` | The major event ID. |
| `%MINOR%` | The minor event ID. |
| `%ID%` | The full event ID, in the form `MAJOR_MINOR` (for example `01_05`). |

**Example:** an older FPP sends event 01_02 at the start of each show. An FPP event with Major 1 and Minor 2 runs **Play specified playlist**.

## FPPCommandPreset

Fires when an FPP player sends **Trigger Command Preset** or **Trigger Command Preset Slot** either to all hosts or to this computer.

| Setting | Meaning |
|---|---|
| Preset Name or Slot: | For **Trigger Command Preset**, enter the preset name. For **Trigger Command Preset Slot**, enter the slot number. |

Placeholders: `%PRESETNAME%`, replaced with the preset name (or slot) entered above.

**Example:** your FPP has a preset called `StartXS`, triggered by a button on its GPIO input. A FPPCommandPreset event with **Preset Name or Slot** `StartXS` runs **Play specified playlist** in xSchedule.

## ARTNet

Listens for Art-Net DMX data on the network and watches one channel of one universe. It works like the E1.31 event, for devices that send Art-Net instead of sACN.

| Setting | Meaning |
|---|---|
| Universe: | The Art-Net universe to watch (0-32767), counted the way xLights numbers Art-Net universes: Net x 256 + Sub-Net x 16 + Universe. |
| Channel: | The channel within that universe (1-512). |
| Test: | How the value is tested; see [Test conditions](#test-conditions). |
| Value: | The value the test compares against (0-255). Not used by **On Change** and **Continuous**. |

Placeholders: `%CHVALUE%`, `%CHVALUE100%`, `%CHVALUE255%`.

**Example:** an Art-Net capable button panel sends channel 10 at 255 when pressed. An ARTNet event with **Test** **Equals** and **Value** 255 runs **Next step in current playlist**.

## ARTNet Trigger

Responds to Art-Net trigger messages (ArtTrigger), which some controllers and show-control products send instead of DMX values. The event fires when a trigger arrives whose OEM code, key and sub key all match.

| Setting | Meaning |
|---|---|
| OEM: | The OEM code in the trigger message (0-65535). Defaults to 65535. |
| Key: | The trigger key (0-255). |
| Sub Key: | The trigger sub key (0-255). |

Placeholders: `%CHVALUE%` is replaced with the sub key, so one event per key can pass the sub key on to the command (`%CHVALUE100%` and `%CHVALUE255%` also work).

**Example:** a show-control system sends ArtTrigger key 1 with sub keys 1, 2 and 3 for three scenes. Three ARTNet Trigger events, one for each sub key, each start a different playlist.

## Ping

Fires when a controller stops answering pings. xSchedule checks your controllers regularly (the results are shown in the controller list on the [Main Window](Main-Window)), and this event watches those results.

| Setting | Meaning |
|---|---|
| Output: | **All**, or a single controller from your setup that can be pinged. |
| Failures before trigger: | How many pings in a row must fail before the event fires (1-10). |
| Fire once only | When ticked, the event fires once after that many failures and not again until the controller has answered again. When not ticked, it fires again after every further run of that many failures. Ticked by default. |

Placeholders: `%IP%`, replaced with the address of the controller that failed.

**Example:** with **Output** set to **All**, **Failures before trigger** 3 and **Fire once only** ticked, a controller that loses power fires the event once, which runs a command such as **Run process** to send yourself an alert that includes `%IP%`.

## LOR

Reads the inputs of a Light-O-Rama unit connected through a LOR network on a serial port. xSchedule polls the unit for the state of its eight inputs and the event watches one of them.

| Setting | Meaning |
|---|---|
| Unit Id: | The LOR unit ID, in hex (0x1 to 0xF0). |
| Port: | The serial (COM) port the LOR network is on. |
| Speed: | The baud rate of the LOR network. Defaults to 19200. |
| Channel: | The input to watch (1-8). |
| Test: | **Equals**, **Continuous** or **On Change**. |
| Value: | 0 (input off) or 1 (input on). |

Placeholders: `%CHVALUE%`, `%CHVALUE100%`, `%CHVALUE255%` (the input value, 0 or 1).

**Example:** a "press to start" button for visitors is wired to input 1 of LOR unit 0x1. An LOR event with **Channel** 1, **Test** **Equals** and **Value** 1 starts a short playlist each time the button is pressed.

## MIDI

Listens to a MIDI input device, such as a keyboard, pad controller or a MIDI interface fed from another system.

| Setting | Meaning |
|---|---|
| Device: | The MIDI input device to listen to. |
| Status: | The type of MIDI message: **0x8n - Note Off**, **0x9n - Note On**, **0xAn - Polyphonic Key Pressure**, **0xBn - Control Change**, **0xCn - Program Change**, **0xDn - Channel Pressure** or **0xEn - Pitch Bend**. |
| Channel: | The MIDI channel, **0x00** to **0x0F** (channels 1 to 16), or **ANY**. |
| Data 1: | A test for the first data byte (for notes this is the note number, for control changes the controller number) and the value to compare against (0-127). |
| Data 2: | A test for the second data byte (for notes this is the velocity, for control changes the value) and the value to compare against (0-127). |
| Scan | Click it, then press the key, pad or control on your MIDI device. xSchedule fills in **Status**, **Channel** and **Data 1** from the message it receives. |

The tests for **Data 1** and **Data 2** are **Equals**, **Less Than**, **Less Than or Equals**, **Greater Than**, **Greater Than or Equals**, **Not Equals**, **On Change** and **Any**. With **Any** or **On Change** the value box is not used. Unlike the channel based events, the MIDI tests are checked on every matching message, so a key with **Equals** fires each time it is pressed.

**Ok** is unavailable while no device is selected or while a scan is waiting for a message.

Placeholders:

| Placeholder | Replaced with |
|---|---|
| `%DATA1%`, `%DATA2%` | The data byte values (0-127). |
| `%DATA1100%`, `%DATA2100%` | The data byte scaled from 0-127 to 0-100. |
| `%DATA1255%`, `%DATA2255%` | The data byte scaled from 0-127 to 0-255. |

**Example:** a pad controller's first pad sends Note On, note 36. Click **Scan**, hit the pad, then set **Data 2** to **Any** and choose **Play specified playlist**. A second event for a fader (Control Change) runs **Set volume to** with `%DATA2100%`.

## MQTT

Connects to an MQTT broker and fires when a message arrives on a topic. This is a common way to link the show to home automation systems.

| Setting | Meaning |
|---|---|
| Broker IP: | The IP address of the MQTT broker. It must be an IP address. |
| Port: | The broker's port. Defaults to 1883. |
| Client Id: | The name xSchedule uses when connecting to the broker. Required. |
| Topic: | The topic to listen to, for example `xSchedule/Event`. It must not start with `/`. |
| User Name: | The broker user name, if it needs one. |
| Password: | The broker password, if it needs one. |

Placeholders:

| Placeholder | Replaced with |
|---|---|
| `%DATA%` | The whole message payload. |
| `%DATA1%`, `%DATA2%`, `%DATA3%` | The first, second and third comma separated values in the payload. |

**Example:** your home automation publishes the name of a playlist on `xSchedule/play`. An MQTT event on that topic runs **Play specified playlist** with Parameter 1 `%DATA%`.

## State

Fires when xSchedule itself changes state. Nothing is received from outside.

| Setting | Meaning |
|---|---|
| State: | **Lights On** (output to the lights is turned on), **Lights Off** (output to the lights is turned off), **Output Open Error** (output was turned on but could not be opened, for example a USB DMX adapter is unplugged) or **Startup** (xSchedule has started). |

This event type has no placeholders.

**Example:** a State event on **Output Open Error** runs **Run process** to send you an alert when the lights could not be started. Another on **Startup** runs **Set volume to** with Parameter 1 `70`, so the volume is always the same after the show PC restarts.

---

## Tips

- If an event does not seem to fire, check **Tools > View Log**. A listener that cannot start (for example a serial port that is in use, or an MQTT broker that cannot be reached) is reported there. See [Troubleshooting](Troubleshooting).
- Firewalls must allow the incoming traffic for network based events (E1.31, Art-Net, OSC, FPP and MQTT).
- Several events can listen to the same source. For example, several E1.31 events can watch different channels of the same universe.
- The OSC event uses the same receive port as OSC remote mode, and the FPP and FPPCommandPreset events use the same FPP port as FPP remote mode. See [Synchronisation](Synchronisation).
- To run commands from buttons on screen instead, see [Buttons](Buttons). For the commands themselves, see [Commands](Commands).
