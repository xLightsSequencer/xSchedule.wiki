# Plugins

Plugins are add-ons that run inside xSchedule and extend what it can do. A plugin usually has its own window, can control xSchedule through the same commands and queries as the [REST API](REST-API), is told what xSchedule is playing every second, and can answer web requests.

xSchedule comes with two plugins:

| Plugin | Menu label | What it does |
|---|---|---|
| [Remote Falcon](Remote-Falcon-Plugin) | **Remote Falcon** | Lets visitors request or vote for songs through remotefalcon.com. |
| [SMS](SMS-Plugin) | **SMS** | Shows text messages sent by visitors on a matrix, through an SMS service such as Twilio or Voip.ms. |

Don't confuse these with the *web plugin pages* in the web interface's Plugins menu (Buttons, SMS, Test and so on), which are just web pages. See [Web Interface](Web-Interface#plugins).

## Where xSchedule looks for plugins

When xSchedule starts (and whenever the show folder is loaded again), it looks for plugin files, `.dll` on Windows and `.so` on Linux, in:

1. the folder xSchedule is installed in, and
2. the top of the show folder.

Subfolders are not searched. If both places hold a plugin with the same name, the installed one is used. The bundled plugins are installed beside xSchedule, so they are always found.

Other libraries in those folders that aren't plugins are ignored.

## Turning a plugin on and off

Every plugin found is listed in the **Plugins** menu of the main window. If none are found, the menu shows "No plugins found".

- **Turn on**: choose the plugin in the **Plugins** menu so it is ticked. Its window opens.
- **Turn off**: choose it again so it is unticked. Its window closes and it stops working.
- If a plugin can't start, its menu item is unticked again.

xSchedule remembers which plugins were on and starts them again the next time it starts.

Plugins can also be started and stopped from a [button](Buttons), an [event](Events) or the API, with the **Start plugin** and **Stop plugin** commands, which take the plugin's menu label (for example `Remote Falcon`). See [Commands](Commands).

### Closing a plugin's window

Closing a plugin's window with its close button doesn't just hide it. The Remote Falcon and SMS plugins ask whether to turn the plugin off:

- **Turn off**: the plugin stops and is unticked in the Plugins menu, as if you had unticked it yourself. It stays off (also after a restart) until you turn it on again.
- **Keep running**: the window is minimised and the plugin carries on.

The question doesn't hold up the show: xSchedule keeps sending frames to the lights while it waits for your answer.

## Talking to plugins from xSchedule

| Command | What it does |
|---|---|
| **Start plugin** | Starts the named plugin. |
| **Stop plugin** | Stops the named plugin. |
| **Send command to plugin** | Sends a plugin-defined command, for example to change the Remote Falcon playlist. Parameters: `<plugin menu label>,<command>,<pipe separated parameters>`. |
| **Fire plugin event** | Sends an event to a plugin: `<plugin>|<plugin parameters>`. Use `*` as the plugin name to send it to all plugins. |

A playlist can also fire a plugin event at a point in the show; see [Playlist Item Types](Playlist-Item-Types). What each plugin does with commands and events is up to the plugin; see its own page.

## For plugin developers

This section summarises the plugin interface. The full description is in `Plugin Documentation.txt` in the xSchedule source, and the DemoPlugin (C#) and the SMS plugin (C++) are working examples.

A plugin is a shared library (`.dll` / `.so`) that exports C functions (`extern "C"`, or StdCall on Windows). It can be written in any language that can export C functions and handle 8-bit and 16-bit character strings.

### Functions a plugin exports

Only `xSchedule_Load` is required; a library without it is not recognised as a plugin. Missing functions are simply not called, though in practice `xSchedule_Start` and `xSchedule_Stop` are needed too.

| Function | Called |
|---|---|
| `bool xSchedule_Load(char* showDir)` | When the library is first loaded. The plugin is not active yet and should do nothing. |
| `void xSchedule_GetMenuLabel(char* buffer, size_t bufferSize)` | To get the text shown in the Plugins menu. |
| `void xSchedule_GetVirtualWebFolder(char* buffer, size_t bufferSize)` | To get the folder name whose web requests go to the plugin (for example `MyPlugin` for `http://<ip>:<port>/MyPlugin?Command=...`). Return an empty string to receive no web requests. |
| `bool xSchedule_HandleWeb(const char* command, const wchar_t* parameters, const wchar_t* data, const wchar_t* reference, wchar_t* response, size_t responseSize)` | For each web request to the plugin's folder. Return true and fill `response` if handled. `responseSize` counts `wchar_t` characters, not bytes: write at most `responseSize - 1` and always terminate the string. Return the reference, in the same format as the SMS plugin, so the reply works in the web interface. |
| `bool xSchedule_Start(char* showDir, char* xScheduleURL, p_xSchedule_Action action)` | When the plugin is turned on. Keep the URL if you want to call the web API, and the `action` function pointer to call xSchedule directly. The web API can't be called from inside any of these calls, as xSchedule can't serve requests while it waits for the plugin. |
| `void xSchedule_Stop()` | When the plugin is turned off. Close all windows. |
| `void xSchedule_Unload()` | Just before xSchedule exits. |
| `void xSchedule_ManipulateBuffer(uint8_t* buffer, size_t bufferSize)` | Every output frame, after everything is rendered but before output processing and global dimming. The plugin can change the channel data directly. |
| `void xSchedule_NotifyStatus(const char* statusJSON)` | Once a second, with the same JSON as the GetPlayingStatus query. |
| `xSchedule_FireEvent(const char* type, const char* parameters)` | When a playlist plugin item, an event, a button or the API fires a plugin event. |
| `bool xSchedule_SendCommand(const char* command, const char* parameters, char message[4096])` | For **Send command to plugin**. Return true if handled; on error return false and put a message (at most 4095 characters) in `message`. Command names and parameters are up to the plugin, but must not contain commas or XML special characters; the pipe character is recommended to separate several parameters. |

### Calling xSchedule from a plugin

The `action` function passed to `xSchedule_Start`:

```c
bool Action(const char* command, const wchar_t* parameters, const char* data, char* buffer, size_t bufferSize);
```

`command` is any command or query from the [REST API](REST-API) / [Commands](Commands); `data` is what would be in the body of a POST request. The reply is placed in `buffer`.

It also accepts one plugin-only command, **Stop plugin**, with your menu label as the parameter. xSchedule then turns the plugin off once the current call has returned, exactly as unticking it in the Plugins menu does. Use it to make your window's close button turn the plugin off: veto the close event, hide the window and send "Stop plugin". Ask first, since a plugin turned off by accident stays off.

### Rules for plugins with windows

- **No modal dialogs.** A plugin runs its own copy of wxWidgets, so a modal loop (`ShowModal`, `wxMessageBox`) in it stops xSchedule's event loop and no frames go out to the lights until it closes. Ask questions with a modeless window. `PluginTurnOffPrompt.h`, used by both bundled plugins, does this for the "turn off?" question.
- **Dark mode on Windows.** A plugin with its own copy of wxWidgets doesn't get xSchedule's dark mode. Call `MSWEnableDarkMode()` in your app's `OnInit`, unless xSchedule's **Suppress Dark Mode** option is ticked (the `SuppressDarkMode` setting). The bundled plugins do this.

### A web page for your plugin

To add a page to the web interface, create `xScheduleWeb/Plugins/<yourname>/<yourname>.html` holding the body of the page, and add JavaScript to talk to your plugin through its web folder or the websocket (`{"Type":"<your web folder>", ...}`). The page then appears in the web interface's Plugins menu. The bundled SMS page is an example. See [Web Interface](Web-Interface#using-your-own-web-pages).
