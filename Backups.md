# Backups

Every time you save, xSchedule first keeps a copy of your show as it was before the save. If a change goes wrong (a playlist deleted by mistake, a schedule edited the wrong way) you can put the show back as it was.

## What is backed up

xSchedule keeps your playlists, schedules, buttons, options, output processing, matrices and events in one file in your show folder, **xlights.xschedule**. That file is what gets backed up.

Backups do **not** include:

- your sequences (.fseq files), audio or video,
- your controller setup (xlights_networks.xml, which belongs to xLights),
- xSchedule's per-computer settings (see [Troubleshooting](Troubleshooting#where-xschedule-keeps-its-settings)),
- plugin settings.

Back those up yourself, for example by copying the whole show folder to another drive before show season.

## When backups are taken

- A backup is taken each time you save (**File > Save**, the toolbar save icon, or answering Yes to "Unsaved changes to the schedule. Save now?").
- If the show file hasn't changed since the newest backup, no new backup is made, so saving several times without changes doesn't fill the folder with copies.
- The newest **50** backups are kept. Older ones are deleted automatically.
- If a backup can't be taken (for example the folder is read-only), the save still goes ahead, and the problem is written to the log.

The save itself is written to a temporary file first and only replaces your show file once it is complete, so a failed save (full disk, folder not writable) can't damage the show file. If a save fails you get a "Save failed" message and your changes stay open in xSchedule.

## Where backups are kept

In a folder called **xScheduleBackups** inside your show folder. Each backup is named after the show file and the time it was taken, for example:

```
xlights_2026-12-05_183012.xschedule
```

If more than one backup is taken in the same second, `_2`, `_3` and so on are added. Other files you put in this folder are left alone.

## Restoring a backup

1. Choose **File > Restore from Backup...**.
2. The **Restore from Backup** window lists your backups, newest first. For each one it shows:
   | Column | Meaning |
   |---|---|
   | **Saved** | When the backup was taken (that is, the show as it was just before that save). |
   | **Playlists** | How many playlists it holds. |
   | **Schedules** | How many schedules it holds. |
   | **Size** | The file size. |

   A count of **?** means the backup couldn't be read.
3. Select the backup you want and click **Restore** (or double-click it).
4. xSchedule asks you to confirm. Before restoring:
   - the show as it is now is backed up, so you can undo the restore by restoring that backup;
   - any changes you haven't saved are lost;
   - anything playing stops while the show reloads.
5. Click **Yes**. The show reloads from the backup.

If there are no backups yet, the window says "There are no backups yet. One is kept each time the show is saved."

**Open Backup Folder** opens the xScheduleBackups folder in your file manager, for example to copy a backup somewhere safe. **Close** closes the window without restoring.

## If the show file can't be read

If **xlights.xschedule** is damaged (for example by a power cut while it was being written), xSchedule opens without your playlists and schedules, and the bottom of the main window shows in red:

> xlights.xschedule could not be read. Use File > Restore from Backup.

Your backups are not affected. Restore the newest one that shows the number of playlists and schedules you expect.

If you save before restoring, xSchedule asks whether to replace the damaged file with what is open now. Choose **No** to leave the file alone. If you choose **Yes**, the damaged file is kept as a backup first.

## Tips

- After restoring, check the [Upcoming](Main-Window#upcoming-tab) and [Calendar](Main-Window#calendar-tab) tabs to make sure the schedules are what you expect.
- To take a backup to another PC, copy a backup file into that PC's show folder, rename it to `xlights.xschedule` while xSchedule is closed, and start xSchedule.
