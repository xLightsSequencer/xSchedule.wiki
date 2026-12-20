# Buttons

User buttons are one-click shortcuts. Each button runs one xSchedule [command](Commands), such as "Stop all now", "Play specified playlist" or "Set volume to", with the parameters you give it. Buttons appear:

- in the main window, in the button area (see [Main Window](Main-Window));
- on the [web interface](Web-Interface), so you can control the show from a phone;
- optionally on a keyboard key (a hot key).

## Default buttons

A show with no buttons gets these to start with. You can change or delete them.

| Label | Command | Parameters |
|---|---|---|
| Play Selected | Play selected playlist | |
| Stop All | Stop all now | |
| Reset All Schedules | Restart all schedules | |
| Next Step | Next step in current playlist | |
| End Gracefully | Jump to play once at end at end of current step and then stop | |
| Add 10 Mins To Schedule | Add to the current schedule n minutes | 10 |

## Adding, editing and removing buttons

Buttons are managed in **Edit > Options**, in the **Buttons:** list (see [Options](Options)). The list shows each button's **Label**, **Command**, **Parameters**, **Hotkey** and **Web Color**.

| To... | Do this |
|---|---|
| Add a button | Click **Add**. |
| Edit a button | Select it and click **Edit**, or double-click it. |
| Delete a button | Select it and click **Delete**, or press the Delete key. |
| Change the order | Drag a button up or down the list. Buttons appear in the main window in this order, five to a row. |
| Save a button to a file | Select it and click **Export**. It is saved as an `.xbutton` file. |
| Load a button from a file | Click **Import** and choose an `.xbutton` file. The button is added to the end of the list. |

Export and Import are handy for sharing a button with another show folder or another xSchedule user.

Changes take effect when you click **Ok** in the Options dialog. Buttons are part of the show, so save the show (**File > Save**) to keep them.

## The Button Details dialog

| Field | What it does |
|---|---|
| **Label:** | The text on the button. Required. Give each button its own label: the web interface and the "PressButton" command find buttons by their label. See [Special label prefixes](#special-label-prefixes). |
| **Command:** | The command the button runs. Required. The list holds every command you can put on a button; see [Commands](Commands) for what each one does. |
| **Parameters:** | The command's parameters, separated by commas, for example `Main Show,Jingle Bells` for "Play playlist step". Hover over the box to see what the chosen command expects, such as `<playlist name>,<playlist step name>`. Leave it empty for commands that take none. |
| **Hot Key:** | A key on the keyboard that presses the button (see [Hot keys](#hot-keys)). |
| **Web Color:** | The button's colour: **default**, **red**, **blue**, **green**, **cyan** or **orange**. The web interface uses it for the button, and in the main window a small swatch of it appears beside the label. **default** means no colour. |

**Ok** becomes available once the button has a label and a command.

## Commands that use the selection

Some commands act on what is selected in the main window rather than on a named playlist:

| Command | Uses |
|---|---|
| Play selected playlist, Play selected playlist looped | The playlist selected in the tree (or the schedule's playlist, if a schedule is selected). |
| Play selected playlist step, Play selected playlist step looped | The step selected in the **Running playlist** list. |
| Restart selected schedule | The schedule selected in the tree. |

These buttons only make sense in the xSchedule window, so they are not shown on the web interface (nor is a "Save schedule" button).

## Hot keys

Choose a letter, a digit or space in **Hot Key:** and pressing that key while the xSchedule window is active runs the button, just as clicking it would. Press the key on its own: Shift and Caps Lock make no difference, and with Ctrl or Alt held the key does not press the button. Keys typed into the playlist filter box go into the box, not to hot keys. Only one button should use each key.

Hot keys work for buttons that are hidden (see below), so you can have keyboard-only actions that don't clutter the button area.

## Special label prefixes

| Label starts with | Effect |
|---|---|
| `HIDE_` | The button is not shown in the main window or on the web interface. Its hot key still works, and it can still be pressed by name with the "PressButton" command (for example from a custom web page or an [event](Events)). |
| `GB_` | The button can be pressed from the **guest buttons page** without logging in, when the web interface has a password and **Allow guest page bypass of login.** is ticked in Options. Use this to give visitors a few safe buttons (for example "Play the kids' song") while keeping the rest of the web interface locked. See [Web Interface](Web-Interface). |

## Buttons on the web interface

The web interface lists your buttons (except `HIDE_` buttons and those that work on the xSchedule window's selection) with their web colours. Pressing one there runs the button's command exactly as clicking it in xSchedule would. Custom web pages and scripts can do the same with the "PressButton" command and the `GetButtons` query; see [REST API](REST-API).

## Examples

| Label | Command | Parameters | Use |
|---|---|---|---|
| Main Show | Play specified playlist looped | `Main Show` | Start the main show by hand and keep it going. |
| Tonight +30 | Add to the current schedule n minutes | `30` | Run the show 30 minutes longer tonight. |
| Volume Down | Adjust volume by | `-10` | Turn the music down 10%. |
| Lights Off | Toggle output to lights | | Stop sending data to the controllers (press again to resume). |
| Radio Message | Play specified playlist now then resume | `Announcement` | Play a message, then carry on with the song that was interrupted. |
| GB_Snow | Run event playlist step | `Effects,Snow` | A guest button that adds a snow effect over whatever is playing. |
