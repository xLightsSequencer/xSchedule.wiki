# REST API

xSchedule's built-in web server answers simple HTTP requests, so scripts, home automation systems, phone apps, other programs and your own web pages can ask what xSchedule is doing and tell it what to do. The bundled [web interface](Web-Interface) is built entirely on this API.

The port and the web folder are set in **Edit > Options > Web interface** (see [Web Interface](Web-Interface#web-interface-options)). In the examples below, `<host:port>` is something like `192.168.1.20:80`.

## Endpoints

| URL | Purpose |
|---|---|
| `/xScheduleLogin` | Log in when a password is set |
| `/xScheduleQuery` | Ask the scheduler about its state |
| `/xScheduleCommand` | Make the scheduler do something |
| `/xScheduleStash` | Store and retrieve data for web pages |
| `/<plugin folder>` | Requests handled by a running [plugin](Plugins) |
| `/xyzzy`, `/xyzzy2` | A hidden game |
| `/<web folder>/<file>` | The files of the web interface |

The same requests can also be sent over a [websocket](#websockets).

## Request format

Requests are `GET` (or `POST` when they carry data) with the values in the query string.

- The query string is split on `&` into `name=value` pairs, and each name and value is then decoded. Any value containing characters that mean something in a URL **must** be percent-encoded. In particular `&` `=` `%` `#` `?` `+` and spaces must be encoded (`%26` `%3D` `%25` `%23` `%3F` `%2B` `%20`).
- Only `%XX` escapes are decoded: a `+` is **not** turned into a space.
- In JavaScript, use `encodeURIComponent()` on each value:

  ```javascript
  "/xScheduleCommand?Command=" + encodeURIComponent("Play specified playlist") +
      "&Parameters=" + encodeURIComponent("Rock & Roll")
  ```

- Parameter names are case sensitive: `Command`, `Parameters`, `Query`, `Key`, `Credential` and `Reference`.
- Every request can include `Reference=<text>`. It is returned unchanged in the `reference` field of the reply, so a page can match replies to requests (useful over websockets).
- Where a command takes several parameters they are separated by commas, for example `Parameters=<playlist name>,<step name>`. A comma inside a value can be written as `\,` (backslash comma).
- Wherever a playlist, step, schedule, playlist item or button is named you can instead pass `id:<id>`, using the id returned by the queries below. Ids are valid for the current session only. Playlist and schedule names are not case sensitive.

## Replies

All replies are JSON (content type `application/json`), except a successful stash `retrieve`, which returns the stored data as plain text.

- Names and any text from the request (command, reference, messages) are escaped so the reply is valid JSON even when names contain quotes or backslashes.
- Most values are returned as JSON **strings**, including numbers and flags (for example `"true"`/`"false"` or `"TRUE"`/`"FALSE"`). `GetCalendar` uses real JSON numbers and booleans.

A failure looks like:

```json
{"result":"failed","command":"<command>","reference":"<reference>","message":"<why>"}
```

with `"query"`, `"stash"` or `"xyzzy"` in place of `"command"` for those requests.

When a password is set and the client is not logged in, every request other than login returns:

```json
{"result":"not logged in","command":"<command>","reference":"<reference>","ip":"<client ip>"}
```

### Requests from other web sites

API requests (command, query, login, stash, plugin and xyzzy requests, and websocket connections) made by a web page from another site are refused with HTTP 403 and:

```json
{"result":"failed","message":"Requests from pages on other sites are not allowed."}
```

A request counts as from another site when its `Sec-Fetch-Site` header is `cross-site`, or its `Origin` header (or `Referer`, when there is no `Origin`) names a different host than its `Host` header. Scripts and apps that send none of these headers are not affected. Files from the web folder are served to anyone.

## Logging in

```
http://<host:port>/xScheduleLogin?Credential=<credential hash>
```

Only needed when a password is set in Options. Without a password, login always succeeds and isn't needed.

The credential is the **MD5 hash** of the requesting machine's IP address (as seen by xSchedule) followed directly by the password, for example the MD5 of `127.0.0.1Password`.

- To find the IP address xSchedule sees, make any request first: the `not logged in` reply (and a failed login) includes it as `"ip"`. If the address differs from what you expected, try again with the one returned.
- On success: `{"result":"ok","reference":"","command":"login"}`.
- On failure: a `failed` reply with a message and the client's `"ip"`.
- Once logged in, that IP address stays logged in until it has made no request for the **Timeout** set in Options (status messages pushed to its websockets do not count), or until a failed login attempt from it, which logs it out immediately.
- After 5 failed logins in a row from an IP address it is locked out for 30 seconds, and each further failure locks it out for another 30 seconds until it logs in successfully. While locked out every login fails with "Too many failed logins. Try again later." even if the credential is right.

Example (Linux shell):

```bash
IP=192.168.1.50            # the address xSchedule sees for this machine
HASH=$(printf '%s' "${IP}MyPassword" | md5sum | cut -d' ' -f1)
curl "http://192.168.1.20/xScheduleLogin?Credential=$HASH"
```

## Queries

```
http://<host:port>/xScheduleQuery?Query=<query>&Parameters=<parameters>
```

Query names are not case sensitive. Every reply includes `"reference"`. Times such as `length` are formatted as `minutes:seconds.milliseconds` (for example `3:25.120`); the matching `...ms` field gives milliseconds.

### Summary

| Query | Parameters | Returns |
|---|---|---|
| [GetPlayLists](#getplaylists) | none | All playlists |
| [GetPlayListSteps](#getplayliststeps) | playlist | The steps of a playlist |
| [GetPlayingStatus](#getplayingstatus) | none | Everything about what is playing now |
| [GetNextScheduledPlayList](#getnextscheduledplaylist) | none | What will play next |
| [GetPlayListSchedules](#getplaylistschedules) | playlist | The schedules of a playlist |
| [GetPlayListSchedule](#getplaylistschedule) | playlist, schedule | One schedule |
| [GetCalendar](#getcalendar) | first night, last night[, inactive] | Schedules night by night |
| [GetNightPlan](#getnightplan) | night | One night step by step, with timing problems |
| [GetQueuedSteps](#getqueuedsteps) | none | Steps queued with "Enqueue playlist step" |
| [GetPlayingEffects](#getplayingeffects) | none | Running event playlists |
| [GetButtons](#getbuttons) | none | User buttons |
| [GetMatrices](#getmatrices) | none | Matrix names |
| [GetMatrix](#getmatrix) | matrix | One matrix's settings |
| [GetRangesSet](#getrangesset) | none | Channel overlays set by "Set pixels" / "Set pixel range" |
| [ListWebFolders](#listwebfolders) | sub folder (optional) | Folders in the web folder |

### GetPlayLists

The playlists the scheduler can play.

```json
{"playlists":[{"name":"Main Show","id":"12","nextscheduled":"...","length":"42:10.500","lengthms":"2530500"}],"reference":""}
```

| Field | Meaning |
|---|---|
| `name` | Playlist name |
| `id` | Unique id (this session only) |
| `nextscheduled` | When a schedule will next play this playlist |
| `length`, `lengthms` | Length of the playlist |

### GetPlayListSteps

`Parameters=<playlist name>`. The steps in the playlist (if the name is not unique, the first playlist found). Reply: `{"steps":[...]}`.

| Field | Meaning |
|---|---|
| `name`, `id` | Step name and unique id (this session only) |
| `startonly` | `"true"` if this is a first step that only plays at the start of the playlist |
| `endonly` | `"true"` if this is a last step that only plays at the end of the playlist |
| `everystep` | `"true"` if this step plays alongside every other step |
| `offset` | When the step starts within the playlist |
| `length`, `lengthms` | Length of the step |

### GetPlayingStatus

Everything about what the scheduler is playing right now. This is also what xSchedule pushes to websockets.

When nothing is playing: `status` is `idle`, plus `outputtolights`, `volume`, `brightness`, `ip`, `version`, `passwordset`, `time` and `pingstatus` as below.

When something is playing:

| Field | Meaning |
|---|---|
| `status` | `playing` or `paused` |
| `playlist`, `playlistid` | The active playlist |
| `playlistlooping` | Whether the playlist is looping |
| `playlistloopsleft` | Playlist loops left, if a number was given |
| `random` | Whether steps are played in random order |
| `step`, `stepid` | The playing step |
| `steplooping` | Whether the step is looping |
| `steploopsleft` | Step loops left, if a number was given |
| `length`, `lengthms` | Length of the current step |
| `position`, `positionms` | How far into the current step |
| `left`, `leftms` | Time left in the current step |
| `playlistposition`, `playlistpositionms` | How far into the playlist |
| `playlistleft`, `playlistleftms` | Time left in the playlist |
| `trigger` | Why it is playing: `manual`, `queued` or `scheduled` |
| `schedulename`, `scheduleid` | The schedule that is actually playing (`N/A` if not scheduled). Other active schedules are suspended. |
| `scheduleend` | When the schedule will finish (it enters its end state then, it doesn't just stop) |
| `nextstep`, `nextstepid` | The next step, where known |
| `version` | xSchedule version |
| `queuelength` | Songs in the queue, when playing a queue |
| `volume`, `brightness` | Current volume and brightness |
| `time` | Server time, `YYYY-MM-DD HH:MM:SS` |
| `ip` | The client's IP address as seen by the server |
| `autooutputtolights` | `true` if output to lights is managed automatically |
| `passwordset` | `true` if the web interface has a password |
| `outputtolights` | Whether data is being sent to the lights |
| `pingstatus` | The pinged controllers: `controller`, `ip`, `result`, `failcount` |

### GetNextScheduledPlayList

What the scheduler will play next.

| Field | Meaning |
|---|---|
| `playlistname`, `playlistid` | The playlist |
| `schedulename`, `scheduleid` | The schedule |
| `start` | When it will start (`Never` if nothing is scheduled) |
| `end` | When it will end |

### GetPlayListSchedules

`Parameters=<playlist name>`. The schedules of the playlist (if the name is not unique, the first playlist found). Reply: `{"schedules":[...]}`.

| Field | Meaning |
|---|---|
| `name`, `id` | Schedule name and unique id (this session only) |
| `enabled` | `TRUE`/`FALSE`: can it run |
| `active` | `TRUE`/`FALSE`: is it active right now |
| `looping` | `TRUE`/`FALSE`: will it loop |
| `loops` | Limit on the number of loops, if any |
| `random` | `TRUE`/`FALSE`: plays steps randomly |
| `nextactive` | If not active now, when it will next be active |
| `scheduleend` | If active now, when it stops being active (`N/A` otherwise) |

### GetPlayListSchedule

`Parameters=<playlist name>,<schedule name>`. One schedule, with the same fields as an entry of GetPlayListSchedules.

### GetCalendar

`Parameters=<first night>,<last night>[,inactive]`, with nights as `YYYY-MM-DD`, at most 62 nights. What the schedules do night by night, as on the Calendar tab. Add `,inactive` to include schedules that are not enabled. Reply: `{"nights":[...]}`; this query uses real JSON numbers and booleans.

| Field | Meaning |
|---|---|
| `date` | `YYYY-MM-DD` |
| `holidays` | Holidays on that date, comma separated |
| `overlap` | `true` if schedules with the same priority run at the same time that night (only one plays) |
| `schedules` | The schedules that start that night, in start time order |

Each schedule has `id`, `name`, `playlist`, `priority` (a number), `start` and `end` (`YYYY-MM-DD HH:MM`), `enabled` and `skipped` (`true` if this night is one of the schedule's skip dates).

### GetNightPlan

`Parameters=<night>` (`YYYY-MM-DD`). A night played out step by step, as the Calendar tab shows it, worked out from the schedules and the step lengths (random orders are taken in order). Inactive schedules are left out.

| Field | Meaning |
|---|---|
| `date` | `YYYY-MM-DD` |
| `holidays` | Holidays on that date, comma separated |
| `skipped` | Names of schedules skipped this night |
| `plays` | In time order: `start`, `end` (`YYYY-MM-DD HH:MM:SS`), `kind` (`step`, or `dark` when nothing plays between two schedules), and for a step `schedule`, `id`, `playlist`, `step`; `note` says why it starts or ends where it does, when that's not just the step's length |
| `truncated` | `true` if there were more steps than listed (2000) |
| `findings` | Timing problems in time order (below) |

Each finding has `at` (`YYYY-MM-DD HH:MM:SS`), `schedule`, `amountms`, `text` (a description such as "Main runs 20:00 past its end time") and a `kind`:

| kind | Meaning | amountms |
|---|---|---|
| `runslate` | The last step runs a minute or more past the end time | How late |
| `startslate` | It waited a minute or more for another schedule's step to finish | How late |
| `cutoff` | A hard stop cut a step short | How much of the step was left |
| `goesdark` | Nothing plays for two minutes or more while a schedule is on (`schedule` is the highest priority one on, or empty) | How long it was dark |

### GetQueuedSteps

Steps queued by the "Enqueue playlist step" command. Reply: `{"steps":[...]}` with `name`, `id`, `length` and `lengthms` for each.

### GetPlayingEffects

The currently playing event playlists (just the running step names): `{"playingeffects":[{"name":""}]}`.

### GetButtons

The user-defined [buttons](Buttons): `{"buttons":[{"label":"","color":"","id":""}]}`. A page can show them and run one with the `PressButton` command. Buttons whose label starts with `HIDE_`, and buttons running a command that only makes sense in the xSchedule window, are not listed.

### GetMatrices

The [matrices](Matrices) defined for text and other matrix output: `{"matrices":["name",...]}`.

### GetMatrix

`Parameters=<matrix name>`. The matrix settings: `name`, `width`, `height`, `startchannel`, `channels`, `startlocation`, `orientation`, `strings`, `stringlength`, `strandsperstring`. If the matrix is not found all values are blank.

### GetRangesSet

The channel ranges set by the "Set pixel range" and "Set pixels" commands: `{"overlaychannels":[{"startchannel":"","channels":""}]}`.

### ListWebFolders

`Parameters=<sub folder>` (optional). The folders inside the web folder, or inside the given sub folder of it: `{"folders":["",...]}`. The web interface uses it to find its plugin pages (`Parameters=Plugins`).

## Commands

```
http://<host:port>/xScheduleCommand?Command=<command>&Parameters=<parameters>
```

On success the reply is:

```json
{"result":"ok","reference":"","command":"<command>"}
```

- Command names must be spelled exactly as listed in [Commands](Commands), including capitals.
- Before running a command xSchedule checks the number and type of the parameters, that named playlists, steps and schedules exist, and that the command can run right now. If not, the command fails with a message such as "Playlist not playing.", "Command not valid when running in queued mode." or "Command not valid when running in FPP Remote mode.".
- Commands that work on whatever is **selected** in the xSchedule window (for example "Play selected playlist") are meant for buttons in the xSchedule window. They fail through the API, as nothing is selected.
- Data for commands that take it ("Set pixels") is sent as the body of a `POST` request (or the `Data` field over a websocket).

The full list of commands and their parameters is on the [Commands](Commands) page. A few examples:

```
/xScheduleCommand?Command=Play%20specified%20playlist&Parameters=Main%20Show
/xScheduleCommand?Command=Stop%20all%20now
/xScheduleCommand?Command=Set%20volume%20to&Parameters=60
/xScheduleCommand?Command=Play%20playlist%20step&Parameters=Main%20Show,Wizards%20in%20Winter
/xScheduleCommand?Command=Set%20pixel%20range&Parameters=1,150,%23FF0000,Overwrite
/xScheduleCommand?Command=PressButton&Parameters=Lights%20On
```

### Renamed commands

Older pages may still use these names. They now fail with "Unknown command.":

| Old name | Use instead |
|---|---|
| Play specified playlist if not playing | Play specified playlist if not running |
| Play specified playlist if nothing playing | Play specified playlist if nothing running |
| Stop specified playlist at the end of the current step | Stop specified playlist at end of current step |
| Stop specified playlist at the end of the current loop | Stop specified playlist at end of current loop |
| Stop event playlist if running step | Stop event playlist if playing step |
| Set mode Master_FPPMulticast | Not accepted by "Set mode"; FPP multicast master can only be set in the xSchedule window |

## Stash

```
http://<host:port>/xScheduleStash?Command=<command>&Key=<key>
```

Lets a web page store and retrieve data between sessions (the bundled web interface keeps its settings this way). The data is kept in the show folder in `xScheduleData/<key>.dat`. There is no protection on it beyond the password.

The key should be unique to your page. It must be a plain file name of 1 to 128 characters: no `/ \ : * ? " < > |`, no control characters, no leading dot and no trailing dot or space. Any other key fails with "Invalid key.".

| Command (not case sensitive) | What it does |
|---|---|
| `store` | Sent as a `POST`; stores the body of the request under the key. The key `GetModels` is reserved and can't be stored. |
| `retrieve` | Returns the stored data as plain text, exactly as stored. A missing key returns a failure. |
| `retrievejson` | Returns the data wrapped in JSON: `{"reference":"","key":"<key>","value":[<data>]}`. The stored data must be JSON for this to be valid. |

xLights stores a key holding a JSON description of all the models in the show folder (written when the layout is saved in xLights):

```
http://<host:port>/xScheduleStash?Command=retrieve&Key=GetModels
```

## Plugin requests

```
http://<host:port>/<plugin web folder>?Command=<command>&Parameters=<parameters>
```

[Plugins](Plugins) that handle web requests receive requests to the folder name they choose, while they are running. `Command`, `Parameters`, `Reference` and the body of the request (as data) are passed to the plugin, which returns the reply. The folder name is not case sensitive. Login rules are the same as for commands. For example, the [SMS plugin](SMS-Plugin) answers at `/xSMSDaemon`.

## The hidden game

```
http://<host:port>/xyzzy?c=<command>&p=<parameters>&r=<reference>
http://<host:port>/xyzzy2?c=<command>&p=<parameters>&r=<reference>
```

A hidden game played on a matrix. The whole request is lower cased before it is read. Login rules are the same as for commands (the guest Pass does not work). The reference is returned as `r`.

| Command | Action |
|---|---|
| `initialise <matrix name>,<player name>` | Start the game on a matrix |
| `g [player name]` | Start a game |
| `q` | Query the game state |
| `l`, `r`, `s`, `d` (xyzzy) or `l`, `r`, `u`, `d` (xyzzy2) | Move |
| `c` | Quit the game but leave it open |
| `close` | Close the game |
| `reset` | Reset to a pristine state |
| `highscore` | Get the high score |

While a game is open the websocket status messages are game states instead of GetPlayingStatus, and game events are sent as `{"xyzzyevent":"<event>"}`.

## Web files

```
http://<host:port>/<web folder>/<file>
```

Downloads a file (HTML, CSS, JavaScript, images and so on) from the web folder set in Options. Only files inside the web folder are served, and none at all when **API Only** is ticked. Requests for `/` or `/<web folder>` are redirected to the **Default Page**.

## Websockets

Connect a websocket to `ws://<host:port>/` and send JSON messages:

```json
{"Type":"Command","Command":"","Parameters":"","Data":"","Reference":"","Pass":""}
{"Type":"Query","Query":"","Parameters":"","Reference":"","Pass":""}
{"Type":"Stash","Command":"","Key":"","Data":"","Reference":"","Pass":""}
{"Type":"Login","Credential":"","Reference":""}
{"Type":"<plugin web folder>","Command":"","Parameters":"","Data":"","Reference":"","Pass":""}
{"Type":"xyzzy","c":"","p":"","r":""}
{"Type":"xyzzy2","c":"","p":"","r":""}
```

- Values are plain JSON strings and are **not** percent-encoded. `Type` is not case sensitive.
- The reply is sent back on the same websocket and is the same JSON the URL request would return (a stash retrieve returns the stored data).
- An unknown type, or a plugin that is not running, returns `{"result":"failed","reference":"","message":"Unknown request type or plugin not running."}`. A message that isn't valid JSON returns `{"result":"failed","message":"JSON message not well formed."}`.
- xSchedule **pushes** the GetPlayingStatus reply (with a blank reference) to every open websocket from a logged-in IP address (or every websocket when no password is set) each time it refreshes its status, so pages don't need to poll. Pages using the guest Pass should query GetPlayingStatus themselves.
- A websocket from an IP address that is not logged in is closed after 2 minutes without a message from it.

Example (browser JavaScript):

```javascript
const socket = new WebSocket("ws://" + location.host);
socket.onmessage = (e) => {
    const reply = JSON.parse(e.data);
    if (reply.status !== undefined) {
        console.log("Now:", reply.status, reply.step);   // pushed status
    }
};
socket.onopen = () => socket.send(JSON.stringify(
    { Type: "Command", Command: "Play specified playlist", Parameters: "Main Show", Reference: "play1" }));
```

### The guest Pass

`Pass` should be blank unless the page is meant for the public while you have a password set **and** the **Allow guest page bypass of login.** option is ticked. In such a page put:

```javascript
var pass = "!PASS!";
```

When an `.htm`/`.html` or `.js` file is sent to the browser, `!PASS!` is replaced by a value the page must send as `Pass` for the API to work. The value is valid until xSchedule restarts or the option is turned off.

The guest Pass only allows what the guest buttons page needs: the `GetButtons` and `GetPlayingStatus` queries and the `PressButton` command for buttons whose label starts with `GB_`. Every other request still needs a login. See [Guest buttons page](Web-Interface#guest-buttons-page).
