# Web Interface

xSchedule has a small built-in web server. It serves a web interface you can open in any browser on your network (a phone, a tablet or another computer) to see what is playing and to control the show. The same server also answers the [REST API](REST-API) used by scripts, apps and plugins.

The web server starts with xSchedule; there is nothing to turn on. You only need to choose the port, and decide whether to protect it with a password.

## Opening the web interface

- On the show computer, choose **Tools > Web Interface**. Your browser opens `http://localhost:<port>`.
- From another device on the same network, browse to `http://<show computer's IP address>:<port>`. The xSchedule main window shows this computer's IP address and the web port (for example `192.168.1.20:80`), so you can read the address straight off the screen.
- If the port is 80 you can leave it off: `http://192.168.1.20`.

Opening the bare address (`/`) or the web folder (`/xScheduleWeb`) redirects you to the **Default Page** set in Options (normally `index.html`).

## Web interface options

The settings are in **Edit > Options**, in the **Web interface** section.

| Option | What it does |
|---|---|
| **Web Server Port** | The port the web server listens on. The default is 80 on Windows and 8080 on Linux. If another program (another web server, Skype, IIS and so on) already uses the port, xSchedule shows "Error starting web server. You may already have a program listening on port ..." at startup; pick another port. A port change takes effect as soon as you press **Ok**. |
| **Web Directory** | The name of the folder holding the web pages. Default `xScheduleWeb`. See [Using your own web pages](#using-your-own-web-pages). It can't be left empty. |
| **Default Page** | The page you get when you open the bare address. Default `index.html`. |
| **API Only** | Serve no web pages at all, only the [REST API](REST-API). Use this if you only control xSchedule from scripts, apps or another system and don't want the web pages available. |
| **Allow guest page bypass of login.** | Lets the guest buttons page work without a login while a password is set. See [Guest buttons page](#guest-buttons-page). |
| **Password** | When set, every browser has to log in before it can see status or control anything. Leave empty for no password. |
| **Timeout (minutes):** | How long a logged-in device stays logged in after its last request (1 to 1440, default 30). |

## Password and logging in

With no password, anyone who can reach the computer on your network can use the web interface and the API.

When you set a **Password**:

- Opening the web interface takes you to a login page. Type the password and press **Login**.
- Logins are per device: once a device (by its IP address) has logged in, it stays logged in until it has made no requests for the **Timeout** period, or until a failed login from it.
- **Logout** in the top bar logs the device out.
- "Lost password?" only reminds you that the password is changed in xSchedule's Options; it can't be reset from the browser.
- After 5 failed logins in a row from a device it is locked out for 30 seconds ("Too many failed logins. Try again later."), and each further failure locks it out again.
- The password is never sent over the network in plain text, but the web server does not use HTTPS. Treat it as protection for a home network, not as internet-grade security.

Requests to the API from web pages on *other* web sites are always refused, so a page on the internet can't use your browser's login to control your show. Scripts and apps that call the API directly are not affected.

### Exposing the web interface to the internet

xSchedule has no option to allow or deny access by network. If you forward a port on your router so the web interface can be reached from outside your home, anyone who finds it can reach the show computer: set a password, and consider the guest buttons page instead of the full interface.

## Using it from a phone

The web interface is built to work on phones and tablets:

- The menu folds into the button at the top right.
- The volume and brightness buttons open a slider when tapped (on a computer you drag up and down on the button instead). The volume slider also has a **Mute / unmute** button.
- On iPhone and Android you can add the page to the home screen; it has its own icon.

Make sure the phone is on the same Wi-Fi network as the show computer, not on mobile data.

## The pages

The top bar has **Home**, **Playlists**, **Calendar**, **Plugins** and **Settings**, plus **Open xSchedule** (brings the xSchedule window to the front on the show computer) and **Logout**. On larger screens a side panel repeats the navigation and shows **Controller Status**.

### Top bar buttons

The buttons at the top right reflect and change the current state. Which ones are shown is chosen on the [Settings page](#settings):

| Button | Action |
|---|---|
| Randomize Playlist | Turns random order on or off for the playing playlist (highlighted when on). |
| Loop Current Step | Turns looping of the current step on or off. |
| Loop Playlist | Turns looping of the playing playlist on or off. |
| Volume | Shows the volume. On a computer, click to mute or unmute and drag up or down to change the volume; on a phone, tap for a slider. |
| Brightness | Shows the brightness. Drag (computer) or tap for a slider (phone) to change it. |
| Toggle Output to lights | Turns output to the lights on (green, open eye) or off (red, closed eye). |
| Toggle Mute | A simple mute button (an alternative to the volume control). |
| (i) | Opens the help for the page. |

The random and loop buttons are greyed out while nothing is playing.

### Home

The **Player Status** panel shows the server's clock and what is happening:

- **Playing**: the step name, its duration, a progress bar with the time left and the next step. Below are buttons for previous step, pause/play, **Stop All** and next step. The list below shows the steps of the playing playlist (with the schedule's end time in the heading when a schedule is running). The playing step is highlighted, the next step is shown in a second colour, and each step has a **Play** button to jump to it.
- **Idle**: the next schedule to run, its playlist and its start and end times, or "Show Not Running!" if nothing is scheduled. If a schedule should be running now but isn't, a **Restart** button appears to restart that playlist's schedules. The list below shows the available playlists with their next scheduled time and length.

Each playlist has a **Play** button with a drop-down of other ways to play it:

| Choice | What happens |
|---|---|
| **Play** | Plays the playlist once. |
| **Play next** | Plays it when the current step finishes, then carries on with what was playing. |
| **Play now, then resume** | Interrupts what is playing and carries on with it afterwards. |
| **Play now, then restart the interrupted step** | Interrupts what is playing and starts its step again afterwards. |

**View** opens the playlist's steps on the Playlists page.

### Playlists

Lists all playlists with their length, a **Play** button (with the same drop-down as on Home) and **View**. The **Playlists** menu in the top bar also lists every playlist by name.

Viewing a playlist lists its steps and lengths. **Play** on a step plays the playlist starting at that step, and takes you back to Home. **Back** returns to the list of playlists.

### Calendar

A month view of what your [schedules](Schedules) will do, the same as the Calendar tab in the xSchedule window:

- Each night lists the schedules that start that night, with their start time. Hover over one to see its playlist, priority and start and end times.
- Holidays are shown on their dates.
- A red warning sign marks a night where schedules with the same priority overlap (only the one that starts first plays).
- Schedules skipped that night (one of their skip dates) are struck through. Inactive schedules are greyed and only shown when **Show inactive** is ticked.
- The arrows move a month back or forward; **Today** returns to the current month. Today's date is highlighted.

Click a night to open it: a step-by-step list of what plays that night (time, until, schedule, step and a note on why a step starts or ends where it does), periods where nothing plays between schedules, and a warning box listing timing problems, such as a schedule running past its end time, a step starting late, a step cut short or the show going dark. The plan is worked out from the schedules and the step lengths; random playlists are taken in order.

The calendar is read-only. Editing schedules is done in xSchedule itself.

### Plugins

The **Plugins** menu lists the web plugin pages found in the `Plugins` folder of the web folder. These are web pages, separate from the [xSchedule plugins](Plugins) in the Plugins menu of the main window, although some of them talk to one. The bundled ones are:

| Page | What it shows |
|---|---|
| **Buttons** | Your user [buttons](Buttons) as large buttons, coloured as set in xSchedule, with the volume, brightness, what is playing and the schedule end time above. Pressing a button runs its command. |
| **Not So Big Buttons** | The same with smaller buttons, to fit more on the screen. |
| **SMS** | The message queue of the [SMS plugin](SMS-Plugin): time, status and text of each message, with **Allow** / **Suppress** buttons when manual moderation is on. **Updating** / **Paused** stops the list refreshing while you moderate. Needs the SMS plugin to be running. |
| **Test** | Lists the models from your xLights layout with **On** and **Reset** buttons, to light a model in the chosen **Test Colour**. It needs the model list that xLights writes into the show folder when you save the layout. |

Buttons whose label starts with `HIDE_`, and buttons running a command that only works in the xSchedule window, are not listed on the web pages.

Adding `&args=noheader` to the address of the Buttons or SMS page (for example `index.html?plugin=Buttons&args=noheader`) hides the top bar and footer, which is handy for a dedicated tablet.

### Settings

Settings for the web interface itself. They are stored in the show folder (in `xScheduleData`), so every browser sees the same settings.

| Setting | What it does |
|---|---|
| **Show Name:** | The name shown in the header and the browser tab. |
| **Nav Color Picker:** | The colour of the top bar. |
| **Notification Level:** | How many pop-up notifications you see: Default, Debug or ALL. |
| **Navigation Control Buttons:** | Which [top bar buttons](#top-bar-buttons) to show: Smart Brightness, Toggle Randomize Playlist, Toggle Output To Lights, Toggle Repeat Playlist, Toggle Repeat Current Step, Smart Volume, Toggle Mute. Smart Volume and Toggle Mute are alternatives; ticking one unticks the other. |

**Save** applies the settings; **Reset to default** puts back the defaults.

## Guest buttons page

`guestbuttons.html` is a separate page meant for visitors, for example a page you share so people can trigger an effect. Open it as `http://<address>:<port>/xScheduleWeb/guestbuttons.html`.

- It shows only the user buttons whose label starts with `GB_` (the `GB_` is not shown). Name buttons this way to choose which ones guests get; your other buttons stay private.
- With no password set, it works like any other page.
- With a password set, tick **Allow guest page bypass of login.** in Options. The page then works without logging in, but it can only list buttons, read the playing status and press `GB_` buttons. Everything else still needs a login.

## Using your own web pages

You can replace or extend the web interface:

- **Add a plugin page**: create a folder in the `Plugins` folder of the web folder, holding a page with the same name as the folder, for example `Plugins/My Page/My Page.html`. It appears in the Plugins menu. The `readme.rtf` in that folder describes what such a page can use. Paths inside it are relative to the web folder (load a script as `Plugins/My Page/js/mypage.js`).
- **Use a completely different site**: put your own folder of pages next to `xScheduleWeb` and enter its name in **Web Directory**. Set **Default Page** to its start page. Your pages control xSchedule through the [REST API](REST-API).

The web folder is looked for next to the xSchedule program: in the installation folder on Windows, and in xSchedule's shared data folder (for example `share/xSchedule`) on Linux. Only files inside the web folder are served. Updating or reinstalling xSchedule may overwrite changes made to the bundled `xScheduleWeb` files, so keep your own pages in their own folder or plugin folder and keep a copy.

## Troubleshooting

| Problem | Things to check |
|---|---|
| Page doesn't load from another device | Use the IP address shown in the xSchedule window, include the port if it isn't 80, make sure both devices are on the same network, and allow xSchedule through the firewall on the show computer. |
| "Error starting web server" at startup | Another program already uses the port. Change **Web Server Port**. |
| Keeps going back to the login page | The login timed out, or the device's IP address changed. Log in again. |
| Pages show but nothing updates | The page normally gets live updates over a websocket and falls back to asking once a second; reload the page. With **Notification Level:** set to Debug or ALL, a "Web Socket: Disconnected" notification tells you when the connection dropped. |
| Plugin page says the plugin is not running | Turn the plugin on in xSchedule's **Plugins** menu (see [Plugins](Plugins)). |

See also [Options](Options), [Buttons](Buttons), [REST API](REST-API) and [Troubleshooting](Troubleshooting).
