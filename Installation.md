# Installation

xSchedule runs on **Windows 10 or newer** and on **Linux (Ubuntu 24.04 or newer)**. It is a separate download from xLights: you can install it on the PC that runs your show without installing xLights there as well.

All releases are on the GitHub releases page:
**https://github.com/xLightsSequencer/xSchedule/releases**

Each release lists its files under **Assets**. Pick the one for your computer:

| Computer | File to download |
|---|---|
| Windows 10/11 (64-bit) | `xSchedule_YYYY_NN.exe` (for example `xSchedule_2026_08.exe`) |
| Linux, Intel/AMD PC | `xSchedule-YYYY.NN-x86_64.AppImage` |
| Linux, ARM (for example a Raspberry Pi 5) | `xSchedule-YYYY.NN-aarch64.AppImage` |

Versions are numbered by year and release, for example `2026.08`.

## Windows

1. Download the `.exe` installer from the releases page.
2. Run it. Windows SmartScreen may warn about a downloaded program; choose **More info** then **Run anyway** if you trust the download.
3. Choose the install folder (the default is `C:\Program Files\xSchedule`) and whether you want a desktop icon.
4. The installer also installs the Microsoft Visual C++ runtime that xSchedule needs.
5. Tick **Launch application** at the end, or start xSchedule from the Start menu.

The installer puts these in the install folder:

- `xSchedule.exe`, the program itself.
- `xScheduleWeb`, the pages for the [Web Interface](Web-Interface).
- `controllers`, the controller definitions xSchedule uses to talk to your controllers. A standalone install does not need xLights for these.
- The **Remote Falcon** and **SMS** plugins (see [Plugins](Plugins)).

### Upgrading on Windows

Run the newer installer over the top of the old one. Your show folder and settings are not touched.

### Uninstalling on Windows

Use **Settings > Apps** (or **Add or remove programs**). Uninstalling also removes xSchedule's settings folder, `%APPDATA%\xSchedule`. Your show folder (playlists, schedules, sequences) is never removed.

## Linux (AppImage)

xSchedule for Linux is an AppImage: a single file that contains the program and everything it needs. Nothing is installed system wide.

1. Download the AppImage for your machine (`x86_64` for a normal PC, `aarch64` for ARM boards such as a Raspberry Pi 5).
2. Make it executable, either from your file manager (**Properties > Permissions > Allow executing file as program**) or in a terminal:
   ```
   chmod +x xSchedule-2026.08-x86_64.AppImage
   ```
3. Run it by double-clicking it, or from a terminal:
   ```
   ./xSchedule-2026.08-x86_64.AppImage
   ```

Ubuntu 24.04 or newer is required. Older releases such as Debian 12 are not supported, because xSchedule needs FFmpeg 6 or newer.

If the AppImage does not start at all on a fresh Ubuntu install, AppImages generally need the FUSE 2 library; on Ubuntu 24.04 it is the `libfuse2t64` package.

To upgrade, download the newer AppImage and run that instead of the old one. You can delete the old file.

## Checking for updates

xSchedule can tell you when a newer release is out:

- At startup it checks GitHub and offers the newer version if there is one. You can choose to ignore a version. To stop the check (useful on an unattended show PC, so the prompt doesn't sit on screen), untick **Check for updates at startup** in **Edit > Options** (see [Options](Options)).
- **Help > Check for Updates** checks on demand, even when the startup check is off.

On Windows the update check offers the new installer; on Linux it offers the AppImage for your machine's architecture.

## Nightly builds

The releases page also has a **nightly** pre-release, rebuilt from the latest code on nights when there were changes. It is for testing new fixes before they are released. Don't run your live show on a nightly build unless you have been asked to try one. The update check never offers nightly builds.

## Only one copy at a time

xSchedule only lets one copy of itself run. If you start it a second time you get "Another instance of xSchedule is already running" and the second copy exits.

## Command line options

These are mostly useful for starting xSchedule automatically when the show PC boots.

| Option | What it does |
|---|---|
| `-s <folder>` or `--show <folder>` | Open this show folder instead of the last one used. |
| `-p <name>` or `--playlist <name>` | Start playing this playlist. |
| `-w` or `--wipe` | Wipe xSchedule's saved settings (show folder location, window positions and similar) and the plugins' settings, and start fresh. Your show folder is not touched. |
| `-x` or `--exit` | If another copy is already running, exit quietly instead of showing a message. |
| `-h` or `--help` | List the options. |

Example (Windows): `"C:\Program Files\xSchedule\xSchedule.exe" -s "D:\Christmas 2026" -p "Main Show"`

## Next steps

Once xSchedule is installed, follow [Getting Started](Getting-Started) to point it at your show folder and build your first playlist and schedule.
