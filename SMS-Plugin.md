# SMS Plugin

The SMS plugin lets visitors send a text message to a phone number and see it scroll across a matrix in your show. It fetches the messages from an online SMS service, filters them, and shows them one after another in one or more Text items of a playlist. It can also reply to the sender, and certain "magic words" can trigger xSchedule commands.

The plugin is installed with xSchedule; its menu label is **SMS** and its window is titled **xSMSDaemon**. For plugins in general (turning them on and off, closing the window) see [Plugins](Plugins).

## What you need

1. **An SMS phone number** from one of the supported services, with API access. Visitors text this number.
2. **A matrix** set up in xSchedule (see [Matrices](Matrices)).
3. **A Text playlist item** that shows text on that matrix (see [Playlist Item Types](Playlist-Item-Types)), with a unique **Name:**. The plugin changes this item's text, so the item **must be playing** when messages are shown: put it in a playlist that plays during your show, for example as the background playlist or a step that runs alongside every step. If no Text item with that name is playing, the messages are not shown.

## How messages reach the matrix

- Every **Message Retrieve Interval** seconds the plugin fetches new messages from the SMS service.
- Each new message is checked against the filters in the settings. Accepted messages join the queue; rejected ones are dropped (and the sender gets the **Reject Response**, if one is set).
- Every **Display Durations** seconds the plugin puts the next message into the Text item. Messages shown the fewest times go first, oldest first among equals. When there is nothing to show, the **Default Message** is shown instead.
- Messages stay in the queue and keep being repeated until they are older than **Maximum Message Age**, or have been shown **Times To Display** times.
- With several Text items, each turn shows a different message in each item.
- Commas are removed from messages before they are shown.

The SMS plugin only changes the text; the font, colour, movement and position come from the Text item's settings.

## The SMS window

| Item | Meaning |
|---|---|
| **Phone:** | The SMS number in use. |
| **Text Item:** | The Text item(s) the messages go to. |
| **Messages last retrieved:** | When messages were last fetched from the service. |
| **Message last displayed:** | When a message was last put on the matrix. |
| Message list | Each message in the queue: **Timestamp**, **Status** (its age in minutes and how often it has been displayed), **Message** (sender and text) and, with manual moderation on, a **Moderate** tick box. |
| **Pause** / **Start** | Stops and restarts showing messages. Paused, the Text items are cleared. |
| **Edit > Options** | The settings dialog. Showing messages stops while it is open. |
| **Tools > View Log** | Opens the plugin's log file (`xSMSDaemon_spdlog.log`). |
| **Tools > Insert Test Messages** | Adds messages by hand, to try out your setup. |

Closing the window asks whether to turn SMS off; see [Plugins](Plugins#closing-a-plugins-window).

## Settings

Open **Edit > Options** in the SMS window. For a real service, **Ok** is only enabled once the Text item and the service's sign-in fields are filled in. The plugin only runs once the settings are complete.

### Service

| Setting | What it does |
|---|---|
| **Target text item(s):** | The **Name** of the Text playlist item to show messages in. For several items, separate the names with commas. Required. |
| **SMS Service:** | Bandwidth, Twilio, Voip.ms or Test (see below). |
| **Message Retrieve Interval (secs):** | How often to fetch new messages. Default 10. |
| **Display Durations (secs):** | How long each message is shown before the next. Default 30. |
| The three sign-in fields | Their labels change with the service; see the table below. |
| **Phone:** | Your SMS number at the service, the number visitors text. Replies are sent from it. |
| **Timezone Adjust (mins):** | Minutes added to the times the service gives messages, if they come out wrong for your time zone. This affects message ages. |

| Service | Fields |
|---|---|
| Twilio | **Account SID:**, **API Key SID:**, **Auth Token:** (from your Twilio console). Messages are read with the Account SID and Auth Token. |
| Voip.ms | **Email:** (your voip.ms login) and **API Password:** (the API password set in your voip.ms account). The third field is unused. |
| Bandwidth | **User Id:**, **API Token:**, **API Secret:** |
| Test | No sign-in. Nothing is fetched; use **Tools > Insert Test Messages** to add messages. Good for setting up the matrix and filters before you have an account. |

### Filters

| Setting | What it does |
|---|---|
| **Manual message moderation** | Messages are only shown after you approve them, by ticking **Moderate** in the message list or with **Allow** on the web interface's SMS page. Unticking hides a message again. |
| **Use PurgoMalum online profanity filter** | Sends each message to the free PurgoMalum service. On its own, rude words are replaced with asterisks. |
| **Reject messages containing profanity** | With PurgoMalum on, messages containing profanity are rejected instead of censored. |
| **Use local blacklist** | Rejects messages containing any word from `Blacklist.txt`. |
| **Use local whitelist** | Only accepts messages in which every word is in `Whitelist.txt`. |
| **Use phone blacklist** | Rejects messages from the numbers in `PhoneBlacklist.txt`. |
| **Maximum Messages Per Phone Number:** | Limits how many messages one phone can send (0 = no limit). Messages over the limit are dropped without a reply. |
| **Maximum Message Length:** | Longer messages are cut to this length (0 = no limit). |
| **Ignore oversized messages** | Rejects messages over the maximum length instead of cutting them. |
| **One word only** | Rejects messages with more than one word. |
| **Display in upper case** | Shows messages in capitals. |
| **Maximum Message Age (mins):** | Messages older than this are not shown and are removed from the queue (0 = never). Default 10. |
| **Maximum Message Age For Response (mins):** | Replies are only sent for messages younger than this, so people don't get replies to old texts (0 = always). Default 10. |
| **Times To Display:** | How many times each message is shown (0 = until it is too old). |

### Messages

| Setting | What it does |
|---|---|
| **Default Message:** | Shown when there are no messages to show, for example "Text your message to 555-0123". Leave empty to show nothing. |
| **Success Response:** | Text sent back to the sender when their message is accepted (with moderation on, when you approve it). Leave empty for no reply. |
| **Reject Response:** | Text sent back when a message is rejected by a filter. Leave empty for no reply. |
| **Setup Magic Words** | Opens the magic words list (below). |

Replies are not sent to your own number. Each reply is a text message sent through your service, which may cost money.

### Blacklist, whitelist and phone blacklist files

`Blacklist.txt`, `Whitelist.txt` and `PhoneBlacklist.txt` are plain text files with one entry per line, installed in the xSchedule program folder. Words are compared without regard to case. The installed blacklist holds a starter list of words to block, and the whitelist a long list of first names (suiting "One word only" name displays). The phone blacklist starts empty: add phone numbers exactly as the service reports them.

The lists are read once, the first time they're needed, so restart xSchedule after editing them.

## Magic words

A magic word is a message that runs an xSchedule command instead of being shown. For example, a text of "snow" could start a snow effect playlist.

**Setup Magic Words** opens the list, with **Add**, **Edit**, **Delete** and **Close**. Each magic word has:

| Field | Meaning |
|---|---|
| **Magic Words:** | The word. Enter it in lower case. The whole message must be exactly this word (in any case) to match. |
| **Command :** | The xSchedule command to run. See [Commands](Commands). Hover over the list for the command's parameters. |
| **Parameter 1 :** to **Parameter 3 :** | The command's parameters. Only as many boxes as the command needs are enabled, and they must be filled in. |

A message that matches a magic word runs its command and is not shown. It passes the filters first, so a blacklisted or over-limit message can't fire a magic word.

## Testing

1. Choose **Test** as the **SMS Service:** (or keep your real service).
2. Make sure the Text item is playing.
3. Choose **Tools > Insert Test Messages**, type one message per line and press **Ok**.

Test messages go through the same filters, moderation and magic words as real ones, but no replies are sent for them. They should appear in the list and then on the matrix.

## Moderating from a phone

The web interface has an **SMS** page under its Plugins menu that lists the queue and has **Allow** / **Suppress** buttons when manual moderation is on. See [Web Interface](Web-Interface#plugins). It needs the SMS plugin to be running.

## Where the settings are kept

The SMS settings, including magic words, are saved in the show folder in `xSMSDaemon.xSMSDaemon`, so each show folder has its own. Note that the sign-in details for your SMS service are stored there in plain text.

## Troubleshooting

| Problem | Things to check |
|---|---|
| Messages are in the list but not on the matrix | Is the Text item with exactly that name playing right now? Is the plugin running (button shows **Pause**)? With manual moderation on, have you approved the message? |
| No messages arrive | Check the sign-in fields and **Phone:**, look at **Messages last retrieved:**, and read the log (**Tools > View Log**). |
| Messages disappear quickly | Raise **Maximum Message Age (mins):**, or set it to 0. |
| Messages have the wrong age or vanish at once | Adjust **Timezone Adjust (mins):**. |
| A magic word doesn't fire | Enter the word in lower case, and make sure the text is just that word. |

See also [Plugins](Plugins), [Matrices](Matrices) and [Troubleshooting](Troubleshooting).
